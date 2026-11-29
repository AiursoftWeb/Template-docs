# Step 11 - Add Personal API Keys and an HTTP API

So far, users can only convert Markdown and manage saved notes interactively through the browser. In this step, you will expose an authenticated HTTP API (`GET /api/documents` and `POST /api/documents`) powered by personal API keys, together with a production-grade API key management UI.

For the full design rationale behind hash-only storage, bounded expiration, atomic telemetry, cache bypass, and the unified management UX, see [API Key Design & UX Baseline](../Features/ApiKeys.md).

Stop the server with **Ctrl+C** before editing.

```bash
cd ~/Source/MyOrg.MarkToHtml
```

This returns to the repository root. All file paths below start there.

**Our goal:** mint a personal API key, call `POST /api/documents` and `GET /api/documents` with `curl`, verify atomic usage telemetry and non-rotating edits, and confirm immediate revocation on delete.

## 11.1 Model `PersonalApiKey` and generate migrations

Create `src/MyOrg.MarkToHtml.Entities/PersonalApiKey.cs` following [Entity Design Guidelines](../Features/EntityDesign.md):

```csharp title="src/MyOrg.MarkToHtml.Entities/PersonalApiKey.cs"
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using System.Diagnostics.CodeAnalysis;
using Newtonsoft.Json;

namespace MyOrg.MarkToHtml.Entities;

public class PersonalApiKey
{
    [Key]
    public Guid Id { get; init; }

    [MaxLength(100)]
    public required string Name { get; set; }

    /// <summary>
    /// SHA-256 hex digest of the plaintext API key. The plaintext secret is never stored.
    /// </summary>
    [MaxLength(64)]
    public required string KeyHash { get; init; }

    /// <summary>
    /// First 12 characters of the API key (for example, "mth_a1b2c3d4") for safe identification in the UI.
    /// </summary>
    [MaxLength(16)]
    public required string Prefix { get; init; }

    public DateTime CreationTime { get; init; } = DateTime.UtcNow;

    public DateTime ExpirationTime { get; set; }

    /// <summary>
    /// UTC timestamp of the most recent authenticated API request. Null means the key has never been used.
    /// </summary>
    public DateTime? LastUsed { get; set; }

    public long UsageCount { get; set; }

    [MaxLength(64)]
    public required string UserId { get; set; }

    [JsonIgnore]
    [ForeignKey(nameof(UserId))]
    [NotNull]
    public User? User { get; set; }
}
```

Open `src/MyOrg.MarkToHtml.Entities/User.cs`. Inside `public class User : IdentityUser`, add the inverse navigation property next to `CreatedDocuments`:

```csharp
[JsonIgnore]
[InverseProperty(nameof(PersonalApiKey.User))]
public IEnumerable<PersonalApiKey> PersonalApiKeys { get; init; } = new List<PersonalApiKey>();
```

Open `src/MyOrg.MarkToHtml.Entities/MarkToHtmlDbContext.cs`. Inside `TemplateDbContext`, add the `DbSet` next to `MarkdownDocuments`:

```csharp
public DbSet<PersonalApiKey> PersonalApiKeys => Set<PersonalApiKey>();
```

Then, inside `OnModelCreating` (keeping Step 10's soft-delete query filter on `MarkdownDocument`), add a unique index on `KeyHash`:

```csharp
protected override void OnModelCreating(ModelBuilder builder)
{
    base.OnModelCreating(builder);
    builder.Entity<MarkdownDocument>().HasQueryFilter(d => !d.IsDeleted);
    builder.Entity<PersonalApiKey>().HasIndex(k => k.KeyHash).IsUnique();
}
```

### Make a migration for each provider

First confirm `src/MyOrg.MarkToHtml/appsettings.json` is set to `Sqlite`, as at the end of Step 10.

```bash
cd src/MyOrg.MarkToHtml.Sqlite
```

```bash
dotnet ef migrations add AddPersonalApiKeys --context SqliteContext -s ../MyOrg.MarkToHtml/MyOrg.MarkToHtml.csproj
```

**Expected:** `Done`, creating a migration that adds the `PersonalApiKeys` table and unique index on `KeyHash`.

```bash
cd ../..
```

Now start the disposable MySQL container to generate the matching MySQL migration:

```bash
sudo docker run -d --name tutorial-mysql \
  -e MYSQL_RANDOM_ROOT_PASSWORD=true \
  -e MYSQL_DATABASE=template \
  -e MYSQL_USER=template \
  -e MYSQL_PASSWORD=template_password \
  -p 127.0.0.1:3306:3306 \
  mysql:9.7.0
```

Wait until MySQL answers the readiness check:

```bash
sudo docker exec tutorial-mysql sh -c 'MYSQL_PWD="$MYSQL_PASSWORD" mysql -u "$MYSQL_USER" "$MYSQL_DATABASE" -e "SELECT 1"'
```

**Expected:** `1` without a connection error.

In `src/MyOrg.MarkToHtml/appsettings.json`, temporarily update **only** the `ConnectionStrings` object:

```json
"ConnectionStrings": {
  "AllowCache": "True",
  "DbType": "MySql",
  "DefaultConnection": "Server=localhost;Database=template;Uid=template;Pwd=template_password;"
},
```

Save the file, then generate the MySQL migration:

```bash
cd src/MyOrg.MarkToHtml.MySql
```

```bash
dotnet ef migrations add AddPersonalApiKeys --context MySqlContext -s ../MyOrg.MarkToHtml/MyOrg.MarkToHtml.csproj
```

**Expected:** `Done`, again creating the `PersonalApiKeys` table and unique `KeyHash` index.

```bash
cd ../..
```

Restore **only** the `ConnectionStrings` object in `src/MyOrg.MarkToHtml/appsettings.json` back to SQLite:

```json
"ConnectionStrings": {
  "AllowCache": "True",
  "DbType": "Sqlite",
  "DefaultConnection": "DataSource=app.db;Cache=Shared"
},
```

Save the file and clean up the disposable MySQL container:

```bash
sudo docker stop tutorial-mysql
```

```bash
sudo docker rm -v tutorial-mysql
```

## 11.2 Add Bearer API key authentication with atomic telemetry

Create `src/MyOrg.MarkToHtml/Services/Authentication/ApiKeyAuthenticationHandler.cs`:

```csharp title="src/MyOrg.MarkToHtml/Services/Authentication/ApiKeyAuthenticationHandler.cs"
using System.Security.Claims;
using System.Security.Cryptography;
using System.Text;
using System.Text.Encodings.Web;
using EFCoreSecondLevelCacheInterceptor;
using Microsoft.AspNetCore.Authentication;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Options;
using MyOrg.MarkToHtml.Entities;

namespace MyOrg.MarkToHtml.Services.Authentication;

public class ApiKeyAuthenticationHandler(
    IOptionsMonitor<AuthenticationSchemeOptions> options,
    ILoggerFactory logger,
    UrlEncoder encoder,
    TemplateDbContext db)
    : AuthenticationHandler<AuthenticationSchemeOptions>(options, logger, encoder)
{
    public const string SchemeName = "ApiKey";

    protected override async Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        if (!Request.Headers.TryGetValue("Authorization", out var headerValues))
        {
            return AuthenticateResult.NoResult();
        }

        var header = headerValues.ToString();
        if (!header.StartsWith("Bearer ", StringComparison.OrdinalIgnoreCase))
        {
            return AuthenticateResult.NoResult();
        }

        var rawKey = header["Bearer ".Length..].Trim();
        if (string.IsNullOrEmpty(rawKey))
        {
            return AuthenticateResult.Fail("API key is empty.");
        }

        var keyHash = ComputeSha256Hex(rawKey);
        var now = DateTime.UtcNow;

        // Bypass EF Core second-level cache so revoked or expired keys are rejected immediately.
        var apiKey = await db.PersonalApiKeys
            .Include(k => k.User)
            .NotCacheable()
            .FirstOrDefaultAsync(k => k.KeyHash == keyHash);

        if (apiKey == null)
        {
            return AuthenticateResult.Fail("Invalid API key.");
        }

        if (apiKey.ExpirationTime <= now)
        {
            return AuthenticateResult.Fail("API key has expired.");
        }

        if (apiKey.User == null ||
            (apiKey.User.LockoutEnabled && apiKey.User.LockoutEnd.HasValue && apiKey.User.LockoutEnd > DateTimeOffset.UtcNow))
        {
            return AuthenticateResult.Fail("User account is locked out.");
        }

        // Record usage atomically on relational DBs; fall back cleanly for InMemory test providers.
        if (db.Database.IsRelational())
        {
            await db.PersonalApiKeys
                .Where(k => k.Id == apiKey.Id)
                .ExecuteUpdateAsync(setters => setters
                    .SetProperty(k => k.LastUsed, now)
                    .SetProperty(k => k.UsageCount, k => k.UsageCount + 1));
        }
        else
        {
            apiKey.LastUsed = now;
            apiKey.UsageCount++;
            await db.SaveChangesAsync();
        }

        var claims = new[]
        {
            new Claim(ClaimTypes.NameIdentifier, apiKey.UserId),
            new Claim(ClaimTypes.Name, apiKey.User.UserName ?? apiKey.User.Email ?? apiKey.UserId),
            new Claim("api_key_id", apiKey.Id.ToString())
        };

        var identity = new ClaimsIdentity(claims, Scheme.Name);
        var principal = new ClaimsPrincipal(identity);
        var ticket = new AuthenticationTicket(principal, Scheme.Name);
        return AuthenticateResult.Success(ticket);
    }

    public static string ComputeSha256Hex(string rawKey) =>
        Convert.ToHexString(SHA256.HashData(Encoding.UTF8.GetBytes(rawKey)));
}
```

!!! warning "Why `.NotCacheable()` is mandatory"

    `appsettings.json` enables EF Core second-level caching (`"AllowCache": "True"`). Without `.NotCacheable()`, a deleted or expired `PersonalApiKey` could stay valid in memory until the cache expires.

Open `src/MyOrg.MarkToHtml/Startup.cs`. Add these imports at the top of the file:

```csharp
using Microsoft.AspNetCore.Authentication;
using MyOrg.MarkToHtml.Services.Authentication;
```

In `ConfigureServices`, register the `"ApiKey"` authentication scheme alongside the existing Identity configuration:

```csharp
services.AddAuthentication()
    .AddScheme<AuthenticationSchemeOptions, ApiKeyAuthenticationHandler>(
        ApiKeyAuthenticationHandler.SchemeName,
        null);
```

Calling `AddAuthentication().AddScheme<...>()` adds the `"ApiKey"` scheme without overriding ASP.NET Core Identity's default cookie scheme, so browser sign-in continues working unchanged while API controllers can opt in via `[Authorize(AuthenticationSchemes = ApiKeyAuthenticationHandler.SchemeName)]`.

## 11.3 Expose the Markdown HTTP API

Create `src/MyOrg.MarkToHtml/Controllers/DocumentsApiController.cs`. It reuses Step 3's `MarkToHtmlService` to convert Markdown into clean, sanitized HTML, persists the note under the key owner's account, and automatically honors Step 10's soft-delete filter when listing notes:

```csharp title="src/MyOrg.MarkToHtml/Controllers/DocumentsApiController.cs"
using System.ComponentModel.DataAnnotations;
using System.Security.Claims;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using MyOrg.MarkToHtml.Entities;
using MyOrg.MarkToHtml.Services;
using MyOrg.MarkToHtml.Services.Authentication;

namespace MyOrg.MarkToHtml.Controllers;

[ApiController]
[Route("api/documents")]
[Authorize(AuthenticationSchemes = ApiKeyAuthenticationHandler.SchemeName)]
public class DocumentsApiController(
    TemplateDbContext db,
    MarkToHtmlService markToHtmlService) : ControllerBase
{
    [HttpGet]
    public async Task<ActionResult<IEnumerable<DocumentSummaryDto>>> List()
    {
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
        if (string.IsNullOrEmpty(userId))
        {
            return Unauthorized();
        }

        // Step 10's global query filter automatically excludes soft-deleted notes.
        var documents = await db.MarkdownDocuments
            .Where(d => d.UserId == userId)
            .OrderByDescending(d => d.CreationTime)
            .Select(d => new DocumentSummaryDto(
                d.Id,
                d.Title ?? string.Empty,
                d.CreationTime,
                d.Content == null ? 0 : d.Content.Length))
            .ToListAsync();

        return Ok(documents);
    }

    [HttpPost]
    public async Task<ActionResult<CreateDocumentResponseDto>> Create(
        [FromBody] CreateDocumentRequestDto request)
    {
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
        if (string.IsNullOrEmpty(userId))
        {
            return Unauthorized();
        }

        var sanitizedHtml = markToHtmlService.ConvertMarkdownToHtml(request.Content);

        var document = new MarkdownDocument
        {
            Id = Guid.NewGuid(),
            Title = request.Title.Trim(),
            Content = request.Content,
            UserId = userId
        };

        db.MarkdownDocuments.Add(document);
        await db.SaveChangesAsync();

        var response = new CreateDocumentResponseDto(
            document.Id,
            document.Title ?? string.Empty,
            sanitizedHtml,
            document.CreationTime);

        return Created($"/api/documents/{document.Id}", response);
    }
}

public class CreateDocumentRequestDto
{
    [Required]
    [MaxLength(100)]
    public required string Title { get; set; }

    [Required]
    [MaxLength(65535)]
    public required string Content { get; set; }
}

public record DocumentSummaryDto(
    Guid Id,
    string Title,
    DateTime CreationTime,
    int ContentLength);

public record CreateDocumentResponseDto(
    Guid Id,
    string Title,
    string Html,
    DateTime CreationTime);
```

Notice that `DocumentsApiController` accepts only JSON request DTOs and returns flat response DTOs—never raw EF entities—and authenticates strictly with Bearer API keys.

## 11.4 Build the API key management ViewModels and controller

Create the five ViewModels under `src/MyOrg.MarkToHtml/Models/ApiKeysViewModels/`, following [View Development Best Practices](../Features/Views.md) (every ViewModel inherits from `UiStackLayoutViewModel` and initializes `PageTitle` in its constructor).

Create `src/MyOrg.MarkToHtml/Models/ApiKeysViewModels/IndexViewModel.cs`:

```csharp title="src/MyOrg.MarkToHtml/Models/ApiKeysViewModels/IndexViewModel.cs"
using Aiursoft.UiStack.Layout;
using MyOrg.MarkToHtml.Entities;

namespace MyOrg.MarkToHtml.Models.ApiKeysViewModels;

public class IndexViewModel : UiStackLayoutViewModel
{
    public IndexViewModel()
    {
        PageTitle = "Personal API Keys";
    }

    public IReadOnlyList<PersonalApiKey> ApiKeys { get; set; } = [];
    public int TotalCount { get; set; }
    public int ActiveCount { get; set; }
    public int ExpiringSoonCount { get; set; }
    public int ExpiredCount { get; set; }
    public long TotalCalls { get; set; }
}
```

Create `src/MyOrg.MarkToHtml/Models/ApiKeysViewModels/CreateViewModel.cs`:

```csharp title="src/MyOrg.MarkToHtml/Models/ApiKeysViewModels/CreateViewModel.cs"
using System.ComponentModel.DataAnnotations;
using Aiursoft.UiStack.Layout;

namespace MyOrg.MarkToHtml.Models.ApiKeysViewModels;

public class CreateViewModel : UiStackLayoutViewModel
{
    public CreateViewModel()
    {
        PageTitle = "Create API Key";
    }

    [Required(ErrorMessage = "The {0} is required.")]
    [MaxLength(100, ErrorMessage = "The {0} cannot exceed {1} characters.")]
    [Display(Name = "Key Name")]
    public string Name { get; set; } = string.Empty;

    [Range(1, 36500, ErrorMessage = "Expiration must be between {1} and {2} days (up to 100 years).")]
    [Display(Name = "Expires In (Days)")]
    public int ExpirationDays { get; set; } = 365;
}
```

Create `src/MyOrg.MarkToHtml/Models/ApiKeysViewModels/UsageViewModel.cs`:

```csharp title="src/MyOrg.MarkToHtml/Models/ApiKeysViewModels/UsageViewModel.cs"
using Aiursoft.UiStack.Layout;
using MyOrg.MarkToHtml.Entities;

namespace MyOrg.MarkToHtml.Models.ApiKeysViewModels;

public class UsageViewModel : UiStackLayoutViewModel
{
    public UsageViewModel()
    {
        PageTitle = "API Key Usage";
    }

    public required PersonalApiKey ApiKey { get; set; }

    /// <summary>
    /// Populated exactly once immediately after Create via per-key TempData; null on all subsequent visits.
    /// </summary>
    public string? NewPlaintextKey { get; set; }

    public required string ApiBaseUrl { get; set; }
}
```

Create `src/MyOrg.MarkToHtml/Models/ApiKeysViewModels/EditViewModel.cs`:

```csharp title="src/MyOrg.MarkToHtml/Models/ApiKeysViewModels/EditViewModel.cs"
using System.ComponentModel.DataAnnotations;
using Aiursoft.UiStack.Layout;

namespace MyOrg.MarkToHtml.Models.ApiKeysViewModels;

public class EditViewModel : UiStackLayoutViewModel
{
    public EditViewModel()
    {
        PageTitle = "Edit API Key";
    }

    public Guid Id { get; set; }

    public string Prefix { get; set; } = string.Empty;

    [Required(ErrorMessage = "The {0} is required.")]
    [MaxLength(100, ErrorMessage = "The {0} cannot exceed {1} characters.")]
    [Display(Name = "Key Name")]
    public string Name { get; set; } = string.Empty;

    [Required]
    [Display(Name = "Expiration Time")]
    public DateTime ExpirationTime { get; set; }
}
```

Create `src/MyOrg.MarkToHtml/Models/ApiKeysViewModels/DeleteViewModel.cs`:

```csharp title="src/MyOrg.MarkToHtml/Models/ApiKeysViewModels/DeleteViewModel.cs"
using Aiursoft.UiStack.Layout;
using MyOrg.MarkToHtml.Entities;

namespace MyOrg.MarkToHtml.Models.ApiKeysViewModels;

public class DeleteViewModel : UiStackLayoutViewModel
{
    public DeleteViewModel()
    {
        PageTitle = "Revoke API Key";
    }

    public required PersonalApiKey ApiKey { get; set; }
}
```

Now create `src/MyOrg.MarkToHtml/Controllers/ApiKeysController.cs`:

```csharp title="src/MyOrg.MarkToHtml/Controllers/ApiKeysController.cs"
using System.Security.Cryptography;
using Aiursoft.UiStack.Navigation;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using MyOrg.MarkToHtml.Entities;
using MyOrg.MarkToHtml.Models.ApiKeysViewModels;
using MyOrg.MarkToHtml.Services;
using MyOrg.MarkToHtml.Services.Authentication;

namespace MyOrg.MarkToHtml.Controllers;

[Authorize]
[ResponseCache(Duration = 0, Location = ResponseCacheLocation.None, NoStore = true)]
public class ApiKeysController(
    TemplateDbContext db,
    UserManager<User> userManager) : Controller
{
    private const int MaxExpirationDays = 36500;
    private static string NewKeyTempDataKey(Guid id) => $"NewApiKey:{id}";

    [HttpGet]
    [RenderInNavBar(
        NavGroupName = "Features",
        NavGroupOrder = 1,
        CascadedLinksGroupName = "API Keys",
        CascadedLinksIcon = "key-round",
        CascadedLinksOrder = 3,
        LinkText = "Personal API Keys",
        LinkOrder = 1)]
    public async Task<IActionResult> Index()
    {
        var userId = userManager.GetUserId(User);
        if (string.IsNullOrEmpty(userId))
        {
            return Unauthorized();
        }

        var keys = await db.PersonalApiKeys
            .Where(k => k.UserId == userId)
            .OrderByDescending(k => k.CreationTime)
            .ToListAsync();

        var now = DateTime.UtcNow;
        var expiringThreshold = now.AddDays(30);

        var model = new IndexViewModel
        {
            ApiKeys = keys,
            TotalCount = keys.Count,
            ActiveCount = keys.Count(k => k.ExpirationTime > now),
            ExpiringSoonCount = keys.Count(k => k.ExpirationTime > now && k.ExpirationTime <= expiringThreshold),
            ExpiredCount = keys.Count(k => k.ExpirationTime <= now),
            TotalCalls = keys.Sum(k => k.UsageCount)
        };

        return this.StackView(model);
    }

    [HttpGet]
    public IActionResult Create()
    {
        return this.StackView(new CreateViewModel());
    }

    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Create(CreateViewModel model)
    {
        if (!ModelState.IsValid)
        {
            return this.StackView(model);
        }

        var userId = userManager.GetUserId(User);
        if (string.IsNullOrEmpty(userId))
        {
            return Unauthorized();
        }

        var rawSecret = "mth_" + Convert.ToHexString(RandomNumberGenerator.GetBytes(32)).ToLowerInvariant();
        var keyHash = ApiKeyAuthenticationHandler.ComputeSha256Hex(rawSecret);

        var entity = new PersonalApiKey
        {
            Id = Guid.NewGuid(),
            Name = model.Name.Trim(),
            KeyHash = keyHash,
            Prefix = rawSecret[..12],
            CreationTime = DateTime.UtcNow,
            ExpirationTime = DateTime.UtcNow.AddDays(model.ExpirationDays),
            UserId = userId
        };

        db.PersonalApiKeys.Add(entity);
        await db.SaveChangesAsync();

        // Store plaintext secret once under a key-scoped TempData entry.
        TempData[NewKeyTempDataKey(entity.Id)] = rawSecret;
        return RedirectToAction(nameof(Usage), new { id = entity.Id });
    }

    [HttpGet]
    public async Task<IActionResult> Usage(Guid id)
    {
        var userId = userManager.GetUserId(User);
        var apiKey = await db.PersonalApiKeys
            .FirstOrDefaultAsync(k => k.Id == id && k.UserId == userId);

        if (apiKey == null)
        {
            return NotFound();
        }

        // Consuming TempData here ensures reloading the page hides the plaintext secret permanently.
        var plaintext = TempData[NewKeyTempDataKey(id)] as string;
        var baseUrl = $"{Request.Scheme}://{Request.Host}";

        return this.StackView(new UsageViewModel
        {
            ApiKey = apiKey,
            NewPlaintextKey = plaintext,
            ApiBaseUrl = baseUrl
        });
    }

    [HttpGet]
    public async Task<IActionResult> Edit(Guid id)
    {
        var userId = userManager.GetUserId(User);
        var apiKey = await db.PersonalApiKeys
            .FirstOrDefaultAsync(k => k.Id == id && k.UserId == userId);

        if (apiKey == null)
        {
            return NotFound();
        }

        return this.StackView(new EditViewModel
        {
            Id = apiKey.Id,
            Prefix = apiKey.Prefix,
            Name = apiKey.Name,
            ExpirationTime = DateTime.SpecifyKind(apiKey.ExpirationTime, DateTimeKind.Utc)
        });
    }

    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Edit(EditViewModel model)
    {
        var userId = userManager.GetUserId(User);
        var apiKey = await db.PersonalApiKeys
            .FirstOrDefaultAsync(k => k.Id == model.Id && k.UserId == userId);

        if (apiKey == null)
        {
            return NotFound();
        }

        model.Prefix = apiKey.Prefix;

        var normalizedUtc = model.ExpirationTime.Kind switch
        {
            DateTimeKind.Utc => model.ExpirationTime,
            DateTimeKind.Local => model.ExpirationTime.ToUniversalTime(),
            _ => DateTime.SpecifyKind(model.ExpirationTime, DateTimeKind.Utc)
        };

        var now = DateTime.UtcNow;
        if (normalizedUtc <= now)
        {
            ModelState.AddModelError(nameof(model.ExpirationTime), "Expiration time must be in the future.");
        }
        else if (normalizedUtc > now.AddDays(MaxExpirationDays))
        {
            ModelState.AddModelError(nameof(model.ExpirationTime), "Expiration time cannot be more than 100 years from now.");
        }

        if (!ModelState.IsValid)
        {
            return this.StackView(model);
        }

        // Non-rotating edit: KeyHash and Prefix remain untouched so active callers keep working.
        apiKey.Name = model.Name.Trim();
        apiKey.ExpirationTime = normalizedUtc;
        await db.SaveChangesAsync();

        return RedirectToAction(nameof(Index));
    }

    [HttpGet]
    public async Task<IActionResult> Delete(Guid id)
    {
        var userId = userManager.GetUserId(User);
        var apiKey = await db.PersonalApiKeys
            .FirstOrDefaultAsync(k => k.Id == id && k.UserId == userId);

        if (apiKey == null)
        {
            return NotFound();
        }

        return this.StackView(new DeleteViewModel { ApiKey = apiKey });
    }

    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> DeleteConfirmed(Guid id)
    {
        var userId = userManager.GetUserId(User);
        var apiKey = await db.PersonalApiKeys
            .FirstOrDefaultAsync(k => k.Id == id && k.UserId == userId);

        if (apiKey == null)
        {
            return NotFound();
        }

        db.PersonalApiKeys.Remove(apiKey);
        await db.SaveChangesAsync();

        return RedirectToAction(nameof(Index));
    }
}
```

## 11.5 Add views, UTC input helper, and zero-dependency scripts

### Shared UTC input helper

Create `src/MyOrg.MarkToHtml/wwwroot/scripts/utc-input.js` so `<input type="datetime-local" data-utc-input>` converts seamlessly between UTC hidden values and the user's browser timezone:

```javascript title="src/MyOrg.MarkToHtml/wwwroot/scripts/utc-input.js"
(function () {
    function toLocalInputValue(date) {
        const pad = (n) => String(n).padStart(2, '0');
        return `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(date.getDate())}T${pad(date.getHours())}:${pad(date.getMinutes())}`;
    }

    function syncUtcInputs() {
        document.querySelectorAll('input[data-utc-input]').forEach((visibleInput) => {
            const group = visibleInput.getAttribute('data-utc-input');
            const hiddenInput = document.querySelector(`input[data-utc-hidden="${group}"]`);
            if (!hiddenInput) return;

            if (hiddenInput.value) {
                const parsed = new Date(hiddenInput.value);
                if (!Number.isNaN(parsed.getTime())) {
                    visibleInput.value = toLocalInputValue(parsed);
                }
            }

            const pushToHidden = () => {
                if (!visibleInput.value) return;
                const localDate = new Date(visibleInput.value);
                if (!Number.isNaN(localDate.getTime())) {
                    hiddenInput.value = localDate.toISOString();
                }
            };

            visibleInput.addEventListener('change', pushToHidden);
            visibleInput.addEventListener('input', pushToHidden);

            const form = visibleInput.closest('form');
            if (form) {
                form.addEventListener('submit', pushToHidden);
            }
        });
    }

    if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', syncUtcInputs);
    } else {
        syncUtcInputs();
    }
})();
```

Create `src/MyOrg.MarkToHtml/Views/Shared/_UtcInput.cshtml` to load that script consistently right after `<input data-utc-input>` elements:

```html title="src/MyOrg.MarkToHtml/Views/Shared/_UtcInput.cshtml"
<script src="~/scripts/utc-input.js"></script>
```

### API Key Views

Create `src/MyOrg.MarkToHtml/Views/ApiKeys/Index.cshtml`:

```html title="src/MyOrg.MarkToHtml/Views/ApiKeys/Index.cshtml"
@using Aiursoft.WebTools
@model MyOrg.MarkToHtml.Models.ApiKeysViewModels.IndexViewModel

@{
    var now = DateTime.UtcNow;
    var expiringSoonThreshold = now.AddDays(30);
}

<div class="d-flex justify-content-between align-items-center mb-3">
    <div>
        <h1 class="h3 mb-1">@Localizer["Personal API Keys"]</h1>
        <p class="text-muted mb-0">@Localizer["Create and manage API keys for calling the Markdown HTTP API."]</p>
    </div>
    <a asp-action="Create" class="btn btn-primary">
        <i class="align-middle me-1" data-lucide="plus"></i> @Localizer["Create API Key"]
    </a>
</div>

<div class="row g-3 mb-4">
    <div class="col-6 col-lg-3">
        <div class="card mb-0"><div class="card-body">
            <div class="text-muted small">@Localizer["Total Keys"]</div>
            <div class="h3 mb-0">@Model.TotalCount</div>
        </div></div>
    </div>
    <div class="col-6 col-lg-3">
        <div class="card mb-0"><div class="card-body">
            <div class="text-muted small">@Localizer["Active"]</div>
            <div class="h3 mb-0 text-success">@Model.ActiveCount</div>
        </div></div>
    </div>
    <div class="col-6 col-lg-3">
        <div class="card mb-0"><div class="card-body">
            <div class="text-muted small">@Localizer["Expired"]</div>
            <div class="h3 mb-0 text-danger">@Model.ExpiredCount</div>
        </div></div>
    </div>
    <div class="col-6 col-lg-3">
        <div class="card mb-0"><div class="card-body">
            <div class="text-muted small">@Localizer["Total Calls"]</div>
            <div class="h3 mb-0">@Model.TotalCalls</div>
        </div></div>
    </div>
</div>

<div class="card" id="api-keys-manager" data-page-size="50">
    <div class="card-header">
        <div class="row g-2 align-items-center">
            <div class="col-12 col-lg-5">
                <div class="btn-group btn-group-sm" role="group" aria-label="@Localizer["Filter keys by status"]">
                    <button type="button" class="btn btn-outline-secondary active" data-filter-status="all">
                        @Localizer["All"] <span class="badge bg-secondary ms-1">@Model.TotalCount</span>
                    </button>
                    <button type="button" class="btn btn-outline-secondary" data-filter-status="active">
                        @Localizer["Active"] <span class="badge bg-success ms-1">@Model.ActiveCount</span>
                    </button>
                    <button type="button" class="btn btn-outline-secondary" data-filter-status="expiring">
                        @Localizer["Expiring Soon"] <span class="badge bg-warning text-dark ms-1">@Model.ExpiringSoonCount</span>
                    </button>
                    <button type="button" class="btn btn-outline-secondary" data-filter-status="expired">
                        @Localizer["Expired"] <span class="badge bg-danger ms-1">@Model.ExpiredCount</span>
                    </button>
                </div>
            </div>
            <div class="col-12 col-md-7 col-lg-4">
                <input type="search" id="api-keys-search" class="form-control form-control-sm"
                       placeholder="@Localizer["Search by name or prefix..."]" />
            </div>
            <div class="col-12 col-md-5 col-lg-3">
                <select id="api-keys-sort" class="form-select form-select-sm" aria-label="@Localizer["Sort keys"]">
                    <option value="created:desc">@Localizer["Newest created"]</option>
                    <option value="created:asc">@Localizer["Oldest created"]</option>
                    <option value="name:asc">@Localizer["Name (A-Z)"]</option>
                    <option value="expires:asc">@Localizer["Expiring soonest"]</option>
                    <option value="lastUsed:desc">@Localizer["Most recently used"]</option>
                    <option value="calls:desc">@Localizer["Most calls"]</option>
                </select>
            </div>
        </div>
    </div>

    <div class="table-responsive">
        <table class="table table-hover align-middle mb-0" id="api-keys-table">
            <thead>
                <tr>
                    <th role="button" data-sort-key="name">@Localizer["Name"]</th>
                    <th>@Localizer["Prefix"]</th>
                    <th>@Localizer["Status"]</th>
                    <th role="button" data-sort-key="created">@Localizer["Created"]</th>
                    <th role="button" data-sort-key="expires">@Localizer["Expires"]</th>
                    <th role="button" data-sort-key="lastUsed">@Localizer["Last Used"]</th>
                    <th role="button" data-sort-key="calls" class="text-end">@Localizer["Calls"]</th>
                    <th class="text-end">@Localizer["Actions"]</th>
                </tr>
            </thead>
            <tbody id="api-keys-tbody">
                @foreach (var key in Model.ApiKeys)
                {
                    var isExpired = key.ExpirationTime <= now;
                    var isExpiringSoon = !isExpired && key.ExpirationTime <= expiringSoonThreshold;
                    var statusKey = isExpired ? "expired" : (isExpiringSoon ? "expiring" : "active");

                    <tr data-status="@statusKey"
                        data-name="@key.Name.ToLowerInvariant()"
                        data-prefix="@key.Prefix.ToLowerInvariant()"
                        data-created="@key.CreationTime.Ticks"
                        data-expires="@key.ExpirationTime.Ticks"
                        data-last-used="@(key.LastUsed?.Ticks ?? 0)"
                        data-calls="@key.UsageCount">
                        <td class="fw-semibold">@key.Name</td>
                        <td><code>@key.Prefix&hellip;</code></td>
                        <td>
                            @if (isExpired)
                            {
                                <span class="badge bg-danger">@Localizer["Expired"]</span>
                            }
                            else if (isExpiringSoon)
                            {
                                <span class="badge bg-warning text-dark">@Localizer["Expiring Soon"]</span>
                            }
                            else
                            {
                                <span class="badge bg-success">@Localizer["Active"]</span>
                            }
                        </td>
                        <td><span data-utc-time="@key.CreationTime.ToHtmlDateTime()"></span></td>
                        <td><span data-utc-time="@key.ExpirationTime.ToHtmlDateTime()"></span></td>
                        <td>
                            @if (key.LastUsed.HasValue)
                            {
                                <span data-utc-time="@key.LastUsed.Value.ToHtmlDateTime()"></span>
                            }
                            else
                            {
                                <span class="text-muted">@Localizer["Never"]</span>
                            }
                        </td>
                        <td class="text-end">@key.UsageCount</td>
                        <td class="text-end text-nowrap">
                            <a asp-action="Usage" asp-route-id="@key.Id" class="btn btn-sm btn-outline-info">@Localizer["Usage"]</a>
                            <a asp-action="Edit" asp-route-id="@key.Id" class="btn btn-sm btn-outline-primary">@Localizer["Edit"]</a>
                            <a asp-action="Delete" asp-route-id="@key.Id" class="btn btn-sm btn-outline-danger">@Localizer["Delete"]</a>
                        </td>
                    </tr>
                }
            </tbody>
        </table>
    </div>

    <div id="api-keys-empty" class="text-center text-muted py-4 d-none" hidden></div>

    <div id="api-keys-pagination" class="card-footer d-flex justify-content-between align-items-center d-none" hidden>
        <span id="api-keys-range" class="small text-muted"></span>
        <div class="btn-group btn-group-sm">
            <button type="button" id="api-keys-prev" class="btn btn-outline-secondary">@Localizer["Previous"]</button>
            <span id="api-keys-page-label" class="btn btn-outline-secondary disabled"></span>
            <button type="button" id="api-keys-next" class="btn btn-outline-secondary">@Localizer["Next"]</button>
        </div>
    </div>
</div>

<div id="api-keys-loc" hidden
     data-showing="@Localizer["Showing {0}-{1} of {2}", "{0}", "{1}", "{2}"]"
     data-page-of="@Localizer["Page {0} of {1}", "{0}", "{1}"]"
     data-no-match="@Localizer["No API keys match your current filter."]"></div>

@section scripts {
    <script src="~/scripts/api-keys.js"></script>
}
```

Create `src/MyOrg.MarkToHtml/Views/ApiKeys/Create.cshtml`:

```html title="src/MyOrg.MarkToHtml/Views/ApiKeys/Create.cshtml"
@model MyOrg.MarkToHtml.Models.ApiKeysViewModels.CreateViewModel

<h1 class="h3 mb-3">@Localizer["Create API Key"]</h1>

<div class="card">
    <div class="card-body">
        <form asp-action="Create" method="post">
            <div asp-validation-summary="ModelOnly" class="text-danger mb-3"></div>

            <div class="mb-3">
                <label asp-for="Name" class="form-label"></label>
                <input asp-for="Name" class="form-control" placeholder="@Localizer["e.g. CI Markdown Publisher"]" />
                <span asp-validation-for="Name" class="text-danger"></span>
            </div>

            <div class="mb-3">
                <label asp-for="ExpirationDays" class="form-label"></label>
                <input asp-for="ExpirationDays" type="number" min="1" max="36500" class="form-control" id="expiration-days-input" />
                <span asp-validation-for="ExpirationDays" class="text-danger"></span>
                <div class="mt-2 d-flex flex-wrap gap-1">
                    <button type="button" class="btn btn-sm btn-outline-secondary" data-preset-days="1">@Localizer["1 day"]</button>
                    <button type="button" class="btn btn-sm btn-outline-secondary" data-preset-days="7">@Localizer["7 days"]</button>
                    <button type="button" class="btn btn-sm btn-outline-secondary" data-preset-days="30">@Localizer["30 days"]</button>
                    <button type="button" class="btn btn-sm btn-outline-secondary" data-preset-days="365">@Localizer["1 year"]</button>
                    <button type="button" class="btn btn-sm btn-outline-secondary" data-preset-days="3650">@Localizer["10 years"]</button>
                    <button type="button" class="btn btn-sm btn-outline-secondary" data-preset-days="36500">@Localizer["100 years"]</button>
                </div>
                <div class="form-text">@Localizer["Keys require an explicit expiration date (maximum 100 years)."]</div>
            </div>

            <div class="d-flex gap-2">
                <button type="submit" class="btn btn-primary">@Localizer["Create Key"]</button>
                <a asp-action="Index" class="btn btn-outline-secondary">@Localizer["Cancel"]</a>
            </div>
        </form>
    </div>
</div>

@section scripts {
    <script src="~/scripts/api-keys.js"></script>
}
```

Create `src/MyOrg.MarkToHtml/Views/ApiKeys/Usage.cshtml`:

```html title="src/MyOrg.MarkToHtml/Views/ApiKeys/Usage.cshtml"
@using Aiursoft.WebTools
@model MyOrg.MarkToHtml.Models.ApiKeysViewModels.UsageViewModel

@{
    var displayToken = Model.NewPlaintextKey ?? "<YOUR_API_KEY>";
    var postCmd = $"curl -X POST \"{Model.ApiBaseUrl}/api/documents\" \\\n  -H \"Authorization: Bearer {displayToken}\" \\\n  -H \"Content-Type: application/json\" \\\n  -d '{{\"title\":\"API Note\",\"content\":\"# Hello via API\\n\\nConverted with **MarkToHtml**.\"}}'";
    var listCmd = $"curl \"{Model.ApiBaseUrl}/api/documents\" \\\n  -H \"Authorization: Bearer {displayToken}\"";
}

<div class="d-flex justify-content-between align-items-center mb-3">
    <h1 class="h3 mb-0">@Localizer["API Key Usage"]: @Model.ApiKey.Name</h1>
    <a asp-action="Index" class="btn btn-outline-secondary">@Localizer["Back to API Keys"]</a>
</div>

@if (!string.IsNullOrEmpty(Model.NewPlaintextKey))
{
    <div class="alert alert-warning" role="alert">
        <h2 class="h5 alert-heading">@Localizer["Copy your new API key now"]</h2>
        <p class="mb-2">@Localizer["This secret is shown only once. If you reload or leave this page, it cannot be recovered."]</p>
        <div class="input-group">
            <input type="text" id="new-api-key-value" class="form-control font-monospace" readonly value="@Model.NewPlaintextKey" />
            <button type="button" class="btn btn-dark" data-copy-target="#new-api-key-value" data-copied="@Localizer["Copied!"]">
                @Localizer["Copy Key"]
            </button>
        </div>
    </div>
}
else
{
    <div class="alert alert-info" role="alert">
        @Localizer["For your security, plaintext API keys are never stored and cannot be displayed again. Replace <YOUR_API_KEY> below with the secret you saved on creation."]
    </div>
}

<div class="card mb-3">
    <div class="card-body">
        <dl class="row mb-0">
            <dt class="col-sm-3">@Localizer["Prefix"]</dt>
            <dd class="col-sm-9"><code>@Model.ApiKey.Prefix&hellip;</code></dd>
            <dt class="col-sm-3">@Localizer["Expires"]</dt>
            <dd class="col-sm-9"><span data-utc-time="@Model.ApiKey.ExpirationTime.ToHtmlDateTime()"></span></dd>
            <dt class="col-sm-3">@Localizer["Total Calls"]</dt>
            <dd class="col-sm-9">@Model.ApiKey.UsageCount</dd>
        </dl>
    </div>
</div>

<div class="card mb-3">
    <div class="card-header d-flex justify-content-between align-items-center">
        <span>@Localizer["Convert & Save Markdown (POST /api/documents)"]</span>
        <button type="button" class="btn btn-sm btn-outline-primary" data-copy-target="#curl-post" data-copied="@Localizer["Copied!"]">
            @Localizer["Copy"]
        </button>
    </div>
    <div class="card-body">
        <pre id="curl-post" class="mb-0"><code>@postCmd</code></pre>
    </div>
</div>

<div class="card mb-3">
    <div class="card-header d-flex justify-content-between align-items-center">
        <span>@Localizer["List Saved Documents (GET /api/documents)"]</span>
        <button type="button" class="btn btn-sm btn-outline-primary" data-copy-target="#curl-list" data-copied="@Localizer["Copied!"]">
            @Localizer["Copy"]
        </button>
    </div>
    <div class="card-body">
        <pre id="curl-list" class="mb-0"><code>@listCmd</code></pre>
    </div>
</div>

<div class="card">
    <div class="card-body">
        <h2 class="h6">@Localizer["Zero-Downtime Key Rotation"]</h2>
        <p class="mb-0 text-muted">@Localizer["To rotate a key without interrupting clients: create a new key, update your scripts, confirm the old key's Last Used timestamp stops advancing, and then delete the old key."]</p>
    </div>
</div>

@section scripts {
    <script src="~/scripts/command-copy.js"></script>
}
```

Create `src/MyOrg.MarkToHtml/Views/ApiKeys/Edit.cshtml` (placing `<partial name="_UtcInput" />` **after** `<input data-utc-input>`):

```html title="src/MyOrg.MarkToHtml/Views/ApiKeys/Edit.cshtml"
@model MyOrg.MarkToHtml.Models.ApiKeysViewModels.EditViewModel

<h1 class="h3 mb-3">@Localizer["Edit API Key"]</h1>

<div class="card">
    <div class="card-body">
        <p class="text-muted">
            @Localizer["Editing a key's name or expiration date does not change its secret token. Existing integrations continue working without interruption."]
        </p>

        <form asp-action="Edit" method="post">
            <input type="hidden" asp-for="Id" />
            <div asp-validation-summary="ModelOnly" class="text-danger mb-3"></div>

            <div class="mb-3">
                <label class="form-label">@Localizer["Prefix"]</label>
                <input type="text" class="form-control font-monospace" value="@Model.Prefix..." readonly />
            </div>

            <div class="mb-3">
                <label asp-for="Name" class="form-label"></label>
                <input asp-for="Name" class="form-control" />
                <span asp-validation-for="Name" class="text-danger"></span>
            </div>

            <div class="mb-3">
                <label asp-for="ExpirationTime" class="form-label"></label>
                <input type="hidden" asp-for="ExpirationTime"
                       value="@Model.ExpirationTime.ToString("yyyy-MM-ddTHH:mm:ssZ")"
                       data-utc-hidden="expiration" />
                <input type="datetime-local" class="form-control" id="expiration-local-input" data-utc-input="expiration" />
                <span asp-validation-for="ExpirationTime" class="text-danger"></span>
                <div class="mt-2 d-flex flex-wrap gap-1">
                    <button type="button" class="btn btn-sm btn-outline-secondary" data-extend-days="30">@Localizer["+30 days"]</button>
                    <button type="button" class="btn btn-sm btn-outline-secondary" data-extend-days="365">@Localizer["+1 year"]</button>
                    <button type="button" class="btn btn-sm btn-outline-secondary" data-extend-days="3650">@Localizer["+10 years"]</button>
                    <button type="button" class="btn btn-sm btn-outline-secondary" data-extend-days="36500">@Localizer["+100 years"]</button>
                </div>
            </div>

            <div class="d-flex gap-2">
                <button type="submit" class="btn btn-primary">@Localizer["Save Changes"]</button>
                <a asp-action="Index" class="btn btn-outline-secondary">@Localizer["Cancel"]</a>
            </div>
        </form>
    </div>
</div>

@section scripts {
    <partial name="_UtcInput" />
    <script src="~/scripts/api-keys.js"></script>
}
```

Create `src/MyOrg.MarkToHtml/Views/ApiKeys/Delete.cshtml`:

```html title="src/MyOrg.MarkToHtml/Views/ApiKeys/Delete.cshtml"
@using Aiursoft.WebTools
@model MyOrg.MarkToHtml.Models.ApiKeysViewModels.DeleteViewModel

<h1 class="h3 mb-3 text-danger">@Localizer["Revoke API Key"]</h1>

<div class="card border-danger">
    <div class="card-body">
        <p>@Localizer["Are you sure you want to permanently revoke this API key? Any script or service using it will immediately receive 401 Unauthorized."]</p>

        <dl class="row">
            <dt class="col-sm-3">@Localizer["Name"]</dt>
            <dd class="col-sm-9 fw-semibold">@Model.ApiKey.Name</dd>
            <dt class="col-sm-3">@Localizer["Prefix"]</dt>
            <dd class="col-sm-9"><code>@Model.ApiKey.Prefix&hellip;</code></dd>
            <dt class="col-sm-3">@Localizer["Created"]</dt>
            <dd class="col-sm-9"><span data-utc-time="@Model.ApiKey.CreationTime.ToHtmlDateTime()"></span></dd>
            <dt class="col-sm-3">@Localizer["Expires"]</dt>
            <dd class="col-sm-9"><span data-utc-time="@Model.ApiKey.ExpirationTime.ToHtmlDateTime()"></span></dd>
            <dt class="col-sm-3">@Localizer["Total Calls"]</dt>
            <dd class="col-sm-9">@Model.ApiKey.UsageCount</dd>
        </dl>

        <form asp-action="DeleteConfirmed" asp-route-id="@Model.ApiKey.Id" method="post" class="d-flex gap-2">
            <button type="submit" class="btn btn-danger">@Localizer["Revoke Permanently"]</button>
            <a asp-action="Index" class="btn btn-outline-secondary">@Localizer["Cancel"]</a>
        </form>
    </div>
</div>
```

### Zero-dependency client scripts

Create `src/MyOrg.MarkToHtml/wwwroot/scripts/api-keys.js`:

```javascript title="src/MyOrg.MarkToHtml/wwwroot/scripts/api-keys.js"
(function () {
    document.addEventListener('DOMContentLoaded', () => {
        // 1. Create page expiration presets
        const daysInput = document.getElementById('expiration-days-input');
        if (daysInput) {
            document.querySelectorAll('[data-preset-days]').forEach((btn) => {
                btn.addEventListener('click', () => {
                    daysInput.value = btn.getAttribute('data-preset-days');
                    daysInput.dispatchEvent(new Event('input', { bubbles: true }));
                });
            });
        }

        // 2. Edit page quick-extend presets
        const localExpInput = document.getElementById('expiration-local-input');
        const hiddenExpInput = document.querySelector('input[data-utc-hidden="expiration"]');
        if (localExpInput && hiddenExpInput) {
            const pad = (n) => String(n).padStart(2, '0');
            document.querySelectorAll('[data-extend-days]').forEach((btn) => {
                btn.addEventListener('click', () => {
                    const days = Number(btn.getAttribute('data-extend-days')) || 30;
                    const target = new Date(Date.now() + days * 86400000);
                    localExpInput.value = `${target.getFullYear()}-${pad(target.getMonth() + 1)}-${pad(target.getDate())}T${pad(target.getHours())}:${pad(target.getMinutes())}`;
                    hiddenExpInput.value = target.toISOString();
                });
            });
        }

        // 3. Index table: filter pills, live search, dropdown + header sort, 50-row pagination
        const manager = document.getElementById('api-keys-manager');
        const tbody = document.getElementById('api-keys-tbody');
        if (!manager || !tbody) return;

        const pageSize = Number(manager.getAttribute('data-page-size')) || 50;
        const searchInput = document.getElementById('api-keys-search');
        const sortSelect = document.getElementById('api-keys-sort');
        const emptyBox = document.getElementById('api-keys-empty');
        const paginationBar = document.getElementById('api-keys-pagination');
        const rangeLabel = document.getElementById('api-keys-range');
        const pageLabel = document.getElementById('api-keys-page-label');
        const prevBtn = document.getElementById('api-keys-prev');
        const nextBtn = document.getElementById('api-keys-next');
        const locEl = document.getElementById('api-keys-loc');

        const showingTpl = locEl?.dataset.showing || 'Showing {0}-{1} of {2}';
        const pageOfTpl = locEl?.dataset.pageOf || 'Page {0} of {1}';
        const noMatchMsg = locEl?.dataset.noMatch || 'No API keys match your current filter.';

        const allRows = Array.from(tbody.querySelectorAll('tr'));
        let activeFilter = 'all';
        let sortKey = 'created';
        let sortDir = 'desc';
        let currentPage = 1;

        function setVisible(el, visible) {
            if (!el) return;
            el.classList.toggle('d-none', !visible);
            el.hidden = !visible;
        }

        function compareRows(a, b) {
            const mult = sortDir === 'asc' ? 1 : -1;
            if (sortKey === 'name') {
                return (a.dataset.name || '').localeCompare(b.dataset.name || '') * mult;
            }
            const map = {
                created: 'created',
                expires: 'expires',
                lastUsed: 'lastUsed',
                calls: 'calls'
            };
            const field = map[sortKey] || 'created';
            const av = Number(a.dataset[field] || 0);
            const bv = Number(b.dataset[field] || 0);
            return (av - bv) * mult;
        }

        function render() {
            const query = (searchInput?.value || '').trim().toLowerCase();

            const matched = allRows.filter((row) => {
                const status = row.dataset.status || 'active';
                const statusOk =
                    activeFilter === 'all' ||
                    (activeFilter === 'active' && (status === 'active' || status === 'expiring')) ||
                    status === activeFilter;

                if (!statusOk) return false;
                if (!query) return true;

                const name = row.dataset.name || '';
                const prefix = row.dataset.prefix || '';
                return name.includes(query) || prefix.includes(query);
            });

            matched.sort(compareRows);
            matched.forEach((row) => tbody.appendChild(row));

            const total = matched.length;
            const totalPages = Math.max(1, Math.ceil(total / pageSize));
            if (currentPage > totalPages) currentPage = totalPages;

            const startIdx = (currentPage - 1) * pageSize;
            const endIdx = startIdx + pageSize;
            const visibleSet = new Set(matched.slice(startIdx, endIdx));

            allRows.forEach((row) => setVisible(row, visibleSet.has(row)));

            if (emptyBox) {
                emptyBox.textContent = noMatchMsg;
                setVisible(emptyBox, total === 0);
            }

            const showPagination = total > pageSize;
            setVisible(paginationBar, showPagination);
            if (showPagination) {
                const from = startIdx + 1;
                const to = Math.min(endIdx, total);
                rangeLabel.textContent = showingTpl
                    .replace('{0}', String(from))
                    .replace('{1}', String(to))
                    .replace('{2}', String(total));
                pageLabel.textContent = pageOfTpl
                    .replace('{0}', String(currentPage))
                    .replace('{1}', String(totalPages));
                prevBtn.disabled = currentPage <= 1;
                nextBtn.disabled = currentPage >= totalPages;
            }
        }

        manager.querySelectorAll('[data-filter-status]').forEach((btn) => {
            btn.addEventListener('click', () => {
                manager.querySelectorAll('[data-filter-status]').forEach((b) => b.classList.remove('active'));
                btn.classList.add('active');
                activeFilter = btn.getAttribute('data-filter-status') || 'all';
                currentPage = 1;
                render();
            });
        });

        searchInput?.addEventListener('input', () => {
            currentPage = 1;
            render();
        });

        sortSelect?.addEventListener('change', () => {
            const [key, dir] = sortSelect.value.split(':');
            sortKey = key || 'created';
            sortDir = dir || 'desc';
            currentPage = 1;
            render();
        });

        manager.querySelectorAll('thead th[data-sort-key]').forEach((th) => {
            th.addEventListener('click', () => {
                const clicked = th.getAttribute('data-sort-key');
                if (sortKey === clicked) {
                    sortDir = sortDir === 'asc' ? 'desc' : 'asc';
                } else {
                    sortKey = clicked;
                    sortDir = clicked === 'name' ? 'asc' : 'desc';
                }
                if (sortSelect) {
                    const candidate = `${sortKey}:${sortDir}`;
                    if (Array.from(sortSelect.options).some((o) => o.value === candidate)) {
                        sortSelect.value = candidate;
                    }
                }
                currentPage = 1;
                render();
            });
        });

        prevBtn?.addEventListener('click', () => {
            if (currentPage > 1) {
                currentPage--;
                render();
            }
        });

        nextBtn?.addEventListener('click', () => {
            currentPage++;
            render();
        });

        render();
    });
})();
```

Create `src/MyOrg.MarkToHtml/wwwroot/scripts/command-copy.js`:

```javascript title="src/MyOrg.MarkToHtml/wwwroot/scripts/command-copy.js"
(function () {
    document.addEventListener('DOMContentLoaded', () => {
        document.querySelectorAll('[data-copy-target]').forEach((btn) => {
            btn.addEventListener('click', async () => {
                const selector = btn.getAttribute('data-copy-target');
                const target = selector ? document.querySelector(selector) : null;
                if (!target) return;

                const text = 'value' in target ? target.value : (target.textContent || '');
                try {
                    await navigator.clipboard.writeText(text);
                } catch {
                    const ta = document.createElement('textarea');
                    ta.value = text;
                    document.body.appendChild(ta);
                    ta.select();
                    document.execCommand('copy');
                    document.body.removeChild(ta);
                }

                const original = btn.textContent;
                btn.textContent = btn.getAttribute('data-copied') || 'Copied!';
                setTimeout(() => {
                    btn.textContent = original;
                }, 1500);
            });
        });
    });
})();
```

## Checkpoint 11A - Create a key and call the Markdown HTTP API

Save all files and verify `appsettings.json` is back on SQLite.

```bash
dotnet build ./MyOrg.MarkToHtml.sln
```

**Expected:** `Build succeeded.` with no errors.

```bash
dotnet run --project ./src/MyOrg.MarkToHtml/MyOrg.MarkToHtml.csproj
```

**Expected:** startup applies the `AddPersonalApiKeys` migration without errors.

1. Sign in via the browser and open **API Keys → Personal API Keys** (`/ApiKeys`).
2. Click **Create API Key**, name it `Local CLI`, click the **30 days** preset, and submit.
3. On the **Usage** page, copy the plaintext key shown in the warning banner and store it in a shell variable in a second terminal:

```bash
read -rsp 'Paste API key: ' API_KEY; printf '\n'
```

4. Reload the **Usage** page in your browser. **Expected:** the warning banner is gone and the `curl` examples now show `<YOUR_API_KEY>`.
5. Call `POST /api/documents` with Markdown containing an XSS attempt:

```bash
curl -i -X POST "http://localhost:5000/api/documents" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title":"API Note","content":"# Hello API\n\n<script>alert(1)</script>**Bold**"}'
```

**Expected:** `HTTP/1.1 201 Created`, with JSON containing sanitized HTML (`<h1 ...>Hello API</h1>` and `<strong>Bold</strong>`, with `<script>` stripped).

6. List your notes through the API:

```bash
curl -i "http://localhost:5000/api/documents" \
  -H "Authorization: Bearer $API_KEY"
```

**Expected:** `HTTP/1.1 200 OK` returning a JSON array containing `"API Note"`. Open **My documents** (`/Home/History`) in the browser and confirm `"API Note"` appears there too.

7. Refresh `/ApiKeys`. **Expected:** **Total Calls** is `2`, the key's **Calls** column shows `2`, and **Last Used** renders in your browser's local timezone.

## Checkpoint 11B - Non-rotating edit, immediate revocation, and owner isolation

1. On `/ApiKeys`, click **Edit** on `Local CLI`. Rename it to `Local CLI (Extended)`, click **+1 year**, and click **Save Changes**.
2. Re-run `curl "http://localhost:5000/api/documents" -H "Authorization: Bearer $API_KEY"`.
   **Expected:** still `HTTP/1.1 200 OK`—editing metadata did not invalidate the active token.
3. Click **Delete** on the key to open the dedicated confirmation page, verify the prefix and call count, and click **Revoke Permanently**.
4. Immediately re-run `curl -i "http://localhost:5000/api/documents" -H "Authorization: Bearer $API_KEY"`.
   **Expected:** `HTTP/1.1 401 Unauthorized` immediately, proving `.NotCacheable()` prevented EF Core second-level cache from accepting the revoked key.
5. Sign in as a second user and attempt to open the first user's `/ApiKeys/Usage/{id}`, `/ApiKeys/Edit/{id}`, or `/ApiKeys/Delete/{id}` URL directly.
   **Expected:** `404 Not Found` (not `403`).

Press **Ctrl+C** when you are done checking.

Continue with [Step 12](./step12.md).
