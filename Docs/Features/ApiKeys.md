# API Key Design & UX Baseline

Personal and application API keys allow scripts, CI/CD pipelines, and external integrations to call your Aiursoft Template web application without relying on browser cookies.

Because API keys bypass interactive login and CSRF tokens, an ad-hoc implementation can easily leak secrets, serve stale revocations from EF Core caches, or frustrate users during key rotation. This document defines the **standard security, lifecycle, telemetry, and UX baseline** for every Aiursoft web project that issues API keys.

For a complete hands-on walkthrough implementing this baseline in the tutorial project, see [Step 11 - Add Personal API Keys and an HTTP API](../Tutorial/step11.md).

---

## 1. Core Security Rules

### 1.1 Hash-Only Storage + Safe Display Prefix

Never store plaintext API keys in the database.

- **Secret generation**: Generate at least **256 bits** of cryptographic randomness using `System.Security.Cryptography.RandomNumberGenerator.GetBytes(32)`, hex-encoded (64 characters) with a short application-specific prefix (for example, `mth_<64 hex chars>`).
- **Database storage**: Persist **only** the SHA-256 hash (`KeyHash`, 64 uppercase or lowercase hex characters) with a **unique index** on `KeyHash`, plus a short display `Prefix` (for example, the first 12 characters such as `mth_a1b2c3d4`) so users can recognize which key is which without exposing secret entropy.
- **No plaintext recovery**: Once a user leaves the post-creation page, the plaintext key must be unrecoverable. If lost, the user creates a replacement key and revokes the old one.

### 1.2 Header-Only Authentication (Never Query Strings)

Accept API keys only via HTTP headers—prefer standard `Authorization: Bearer <token>` (or a dedicated header such as `X-API-Key` when an upstream protocol requires it).

- **Never accept API keys in query strings** (`?api_key=...`). Query parameters leak into reverse-proxy logs, browser history, `Referer` headers, and error reports.
- **Validate both the key and its owner**: Reject unknown hashes, expired keys (`ExpirationTime <= DateTime.UtcNow`), missing owners, and locked-out Identity users (`User.LockoutEnabled && User.LockoutEnd > DateTimeOffset.UtcNow`).

### 1.3 One-Time Secret Reveal and Cache Prevention

- **Per-key `TempData` handoff**: After `POST Create`, store the newly minted plaintext key under a key-scoped `TempData` entry (`TempData[$"NewApiKey:{entity.Id}"] = rawKey`) and redirect (`302`) to `Usage(id)`.
- **Consume once**: Read `TempData[$"NewApiKey:{id}"]` on `GET Usage(id)` without calling `TempData.Keep()`. Render the reveal alert and copyable `curl` snippet containing the real key only on that single visit; subsequent visits or page refreshes must display `<YOUR_API_KEY>` instead.
- **Never render secrets on `Index`**: The management list page must display only the masked `Prefix` (e.g., `mth_a1b2c3d4…`), never the plaintext secret or full hash.
- **Disable HTTP caching**: Decorate the API key management controller with:

```csharp
[ResponseCache(Duration = 0, Location = ResponseCacheLocation.None, NoStore = true)]
```

This prevents browsers and shared proxies from caching secret-bearing pages or restoring them via the Back button.

### 1.4 Strict Owner Isolation (`404`, Not `403`)

Every single-key action (`Usage`, `Edit`, `Delete`) must query by **both** primary key and current authenticated user ID:

```csharp
var key = await db.PersonalApiKeys
    .FirstOrDefaultAsync(k => k.Id == id && k.UserId == userId);
if (key == null)
{
    return NotFound();
}
```

Returning `404 Not Found` instead of `403 Forbidden` prevents cross-user ID enumeration.

---

## 2. Lifecycle Policy

### 2.1 Bounded Expiration (100-Year Cap Instead of "Never Expires")

Avoid offering an unbounded "Never expires" toggle or nullable `ExpirationTime`:

- Require an explicit UTC `ExpirationTime` on every key.
- Enforce a `1` to `36500` day range (`[Range(1, 36500)]`, up to 100 years) on creation and the same `<= DateTime.UtcNow.AddDays(36500)` upper bound on edits.
- Provide **six quick-preset buttons** on `Create`: **1 day**, **7 days**, **30 days**, **1 year (365 days)**, **10 years (3650 days)**, and **100 years (36500 days)**, with a sensible default such as `365` days.

This gives long-lived internal automation a practical ceiling while keeping every key queryable, sortable, and auditable by expiration timestamp without `null` special cases.

### 2.2 Non-Rotating `Edit`

Users frequently need to rename a key or extend/shorten its expiration window without breaking live integrations:

- `Edit` updates **only** metadata (`Name` and `ExpirationTime`) and **never** rotates `KeyHash` or `Prefix`.
- Normalize submitted `ExpirationTime` values to UTC (`DateTime.SpecifyKind(value, DateTimeKind.Utc)` or `.ToUniversalTime()`) and validate that the resulting timestamp does not exceed `DateTime.UtcNow.AddDays(36500)`.
- Follow [DateTime Rendering](./DateTime.md): store UTC on the server and convert `<input type="datetime-local" data-utc-input>` between UTC and the browser's local timezone on the client using a `_UtcInput.cshtml` partial (or shared script) placed **after** the `<input data-utc-input>` element in the DOM.
- Offer quick-extend buttons on `Edit` (**+30 days**, **+1 year**, **+10 years**, **+100 years**) that advance the expiration input cleanly from the current timestamp.

### 2.3 Zero-Downtime Key Rotation

Because `Edit` does not rotate secrets and a user can hold multiple active keys simultaneously, recommend this zero-downtime rotation procedure in your Usage page:

1. **Create** a new API key and deploy it to your scripts or CI/CD secrets.
2. **Observe** the old key's **Last Used** and **Total Calls** telemetry on the API Keys dashboard until traffic shifts completely to the new key.
3. **Delete** the old key once it is no longer receiving calls.

### 2.4 Dedicated `Delete` Confirmation Page

Never rely on browser `window.confirm()` dialogs for revoking credentials:

- Provide a dedicated `GET /ApiKeys/Delete/{id}` confirmation view paired with `[HttpPost]` + `[ValidateAntiForgeryToken]` `DeleteConfirmed`.
- Display the key's **Name**, masked **Prefix**, **Created**, **Expires**, **Last Used**, and **Total Calls** on the confirmation screen so the user can verify they are revoking the right credential before permanent deletion.

---

## 3. Atomic Usage Telemetry and Second-Level Cache Safety

Every authenticated API request should record `LastUsed = DateTime.UtcNow` and increment `UsageCount` so operators can distinguish active keys from stale ones.

### 3.1 Bypass EF Core Second-Level Cache on Authentication Lookups

Aiursoft Template enables `EFCoreSecondLevelCacheInterceptor` (`"AllowCache": "True"`). If an API key authentication query is served from cache, a **revoked or expired key could remain accepted** until the cache entry expires.

Always call `.NotCacheable()` on the authentication lookup:

```csharp
var apiKey = await db.PersonalApiKeys
    .Include(k => k.User)
    .NotCacheable()
    .FirstOrDefaultAsync(k => k.KeyHash == keyHash);
```

### 3.2 Atomic `ExecuteUpdateAsync` with InMemory Test Fallback

Under concurrent API traffic, loading an entity, incrementing `UsageCount++` in memory, and calling `SaveChangesAsync()` loses increments and causes write contention. On relational databases (SQLite, MySQL, PostgreSQL, SQL Server), use EF Core's atomic `ExecuteUpdateAsync`. Because the EF Core `InMemory` provider used in integration tests does not support `ExecuteUpdateAsync`, branch cleanly on `Database.IsRelational()`:

```csharp
var now = DateTime.UtcNow;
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
```

---

## 4. Unified Frontend UX Contract

To keep API key management consistent, fast, and maintainable across all Aiursoft Template applications, the `ApiKeys/Index` view follows a single zero-dependency UX contract (no jQuery plugins, no DataTables, and no inline `<script>` blocks).

### 4.1 Summary KPI Cards

Render four KPI cards above the table:

1. **Total Keys**: total count of the user's keys.
2. **Active**: keys with `ExpirationTime > DateTime.UtcNow`.
3. **Expired**: keys with `ExpirationTime <= DateTime.UtcNow`.
4. **Total Calls**: sum of `UsageCount` across the user's keys.

### 4.2 Filtering, Live Search, and Dual-Control Sorting

- **Status filter pills**: `All`, `Active`, `Expiring Soon` (active keys expiring within 30 days), and `Expired`, each showing a live count badge.
- **Live search box**: Filters rows instantaneously by key `Name` and `Prefix` (case-insensitive).
- **Sort dropdown + clickable column headers**: Keep a `<select>` sort dropdown synchronized with clickable `<th data-sort-key="...">` column headers (`name`, `created`, `expires`, `lastUsed`, `calls`), toggling ascending/descending indicators on click.

### 4.3 Automatic Client-Side Pagination (50 Rows per Page)

Attach `data-page-size="50"` to the table container. When filtered rows exceed 50, render Previous / Page N of M / Next controls and a localized range summary (`Showing 1-50 of 73`).

!!! warning "Toggle both `d-none` and `hidden` on table rows"

    Bootstrap's `.d-none` utility uses `display: none !important`, which can override or conflict with the HTML `hidden` attribute depending on stylesheets. Always toggle **both** `row.classList.toggle('d-none', !visible)` and `row.hidden = !visible` inside `api-keys.js` so filtered and off-page rows never flash or remain visible.

### 4.4 Safe Placeholder Localization (`#api-keys-loc`)

Pass localized UI strings to `wwwroot/scripts/api-keys.js` through a hidden `#api-keys-loc` element rather than embedding Razor syntax inside `.js` files.

!!! warning "Pass literal placeholder arguments to `IViewLocalizer`"

    ASP.NET Core's `IViewLocalizer[name, params object[] arguments]` calls `string.Format` whenever arguments are supplied, and some resource pipelines validate format placeholders eagerly. For template strings filled in by JavaScript (such as pagination ranges), pass the placeholder tokens explicitly:

    ```html
    <div id="api-keys-loc" hidden
         data-showing="@Localizer["Showing {0}-{1} of {2}", "{0}", "{1}", "{2}"]"
         data-page-of="@Localizer["Page {0} of {1}", "{0}", "{1}"]"
         data-no-match="@Localizer["No API keys match your current filter."]"></div>
    ```

    This avoids runtime `FormatException` errors while still letting `Aiursoft.Dotlang` extract and translate the exact template string cleanly across all supported languages.

### 4.5 Zero-Dependency Client Scripts

Split client behavior into two small static scripts under `wwwroot/scripts/` and include them via `@section scripts`:

- **`wwwroot/scripts/api-keys.js`**: Handles KPI-aligned status pills, live search, synchronized dropdown + header sorting, and 50-row pagination.
- **`wwwroot/scripts/command-copy.js`**: Handles one-click copy buttons (`[data-copy-target]` or `[data-copy-text]`) with localized `Copied!` feedback and clipboard fallback for the `Usage` reveal page.

### 4.6 Entity, View, and DateTime Compliance

- **Entity modeling**: Follow [Entity Design Guidelines](./EntityDesign.md)—`[Key] public Guid Id { get; init; }`, explicit `required string UserId` + `[JsonIgnore] [ForeignKey(nameof(UserId))] [NotNull] public User? User { get; set; }` (no `virtual`), `DbSet<PersonalApiKey> PersonalApiKeys => Set<PersonalApiKey>();`.
- **View rendering**: Follow [View Development Best Practices](./Views.md)—inherit every ViewModel from `UiStackLayoutViewModel`, set `PageTitle` in the constructor, and always return `this.StackView(model)`.
- **UTC timestamps**: Follow [DateTime Rendering](./DateTime.md)—render `CreationTime`, `ExpirationTime`, and `LastUsed` via `data-utc-time="@key.CreationTime.ToHtmlDateTime()"`.

---

## 5. Verification Checklist

Before shipping an API key implementation, verify every item below:

- [ ] Plaintext keys are never written to the database, logs, or `Index` HTML.
- [ ] `Usage` reveals the plaintext secret exactly once after `Create` and hides it on reload (`NoStore = true` response header present).
- [ ] Requests without `Authorization: Bearer <token>`, with an invalid token, with an expired token, or with a revoked token return `401 Unauthorized` immediately (no second-level cache bleed).
- [ ] `Edit` updates `Name` and UTC `ExpirationTime` (`<= 100` years) while keeping existing tokens valid.
- [ ] `Delete` uses a dedicated confirmation page with `[ValidateAntiForgeryToken]` and immediately invalidates the key.
- [ ] Attempting to access another user's `Usage`, `Edit`, or `Delete` route returns `404 Not Found`.
- [ ] Authenticated API calls atomically update `LastUsed` and `UsageCount` on both relational databases and the `InMemory` test provider.
- [ ] `Index` supports KPI summary cards, filter pills, live search, dropdown + header sorting, and 50-row pagination without console errors.
- [ ] All user-facing strings (including `#api-keys-loc`) use `@Localizer[...]` and localize cleanly with `dotlang`.

---

Ready to build this step by step? Follow [Step 11 - Add Personal API Keys and an HTTP API](../Tutorial/step11.md).
