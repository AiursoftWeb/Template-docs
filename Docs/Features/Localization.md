# 🌐 Localization with Dotlang

Aiursoft Template applications keep **English (`en-US`) as the single source of truth** in C# and Razor source code. Instead of maintaining `.resx` files by hand, [`Aiursoft.Dotlang`](https://github.com/AiursoftWeb/Dotlang) statically scans your project, extracts localizable English keys, and generates `.resx` resource files for **28 target languages** (29 cultures total including default `en-US`).

For a hands-on tutorial running Dotlang against the sample project, see [Step 12 - Localize the Application for a Global Audience](../Tutorial/step12.md).

---

## 1. How Dotlang Extracts Keys

Dotlang scans four well-defined sources in your ASP.NET Core web project (the directory containing your web `.csproj`):

| Source | What Dotlang Matches | Target `.resx` Location |
|---|---|---|
| **Razor Views (`.cshtml`)** | `@Localizer["..."]` and `Localizer["..."]` (with or without format arguments) | `Resources/Views/<Controller>/<View>.<culture>.resx` |
| **C# Files (`.cs`)** | `localizer["..."]`, `_localizer["..."]`, and `Localizer["..."]` (with or without format arguments) | `Resources/<NamespacePath>/<ClassName>.<culture>.resx` |
| **DataAnnotations (`Models` / `ViewModels`)** | `Name = "..."` and `ErrorMessage = "..."` inside attributes such as `[Display]` and `[Required]` | Model/ViewModel resource files under `Resources/` |
| **Navigation & Page Titles** | `[RenderInNavBar(NavGroupName = "...", CascadedLinksGroupName = "...", LinkText = "...")]` and `PageTitle = "..."` | Injected into `ViewModelArgsInjector._useless_for_localizer()` so `generate-resx-csharp` picks them up |

### Core Principle: Static String Literals Only

Dotlang is intentionally a **static scanner**, not a compiler or runtime tracer. It does **not** evaluate ternary expressions, follow variables across methods, or reflect over enums.

Whenever a non-literal expression is passed into `Localizer[...]`, Dotlang silently skips it. The code still compiles and runs—but users who switch to Chinese, Japanese, or any other language see **untranslated English fallback** on that element.

---

## 2. Five Common Pitfalls (and How to Write Them Properly)

### Pitfall 1: Conditional / Ternary Expressions Inside `Localizer[...]`

This is the single most frequent cause of missing translations in Razor views.

```cshtml
<!-- ❌ Wrong: Dotlang cannot extract keys from a ternary expression -->
<a asp-action="List" asp-route-showRetired="@(!Model.ShowRetired)">
    @Localizer[Model.ShowRetired ? "Hide retired" : "Show retired"]
</a>

<!-- ✅ Correct: put the condition outside, keep static literals inside -->
<a asp-action="List" asp-route-showRetired="@(!Model.ShowRetired)">
    @(Model.ShowRetired ? Localizer["Hide retired"] : Localizer["Show retired"])
</a>
```

**Rule:** *Conditions outside, string literals inside.*

---

### Pitfall 2: Enums and Status Values via `.ToString()` or Variables

Calling `@Localizer[item.Status.ToString()]` or `@Localizer[statusText]` gives Dotlang no string literals to extract.

```cshtml
<!-- ❌ Wrong: runtime enum name cannot be statically scanned -->
<span class="badge">@Localizer[item.Status.ToString()]</span>

<!-- ✅ Correct (single view): map every enum member with an explicit switch -->
@{
    var statusLabel = item.Status switch
    {
        ServiceStatus.Running => Localizer["Running"],
        ServiceStatus.Retired => Localizer["Retired"],
        ServiceStatus.Maintenance => Localizer["Maintenance"],
        _ => Localizer["Unknown"]
    };
}
<span class="badge">@statusLabel</span>
```

When the same enum is displayed across multiple views, avoid repeating the same `switch` block in every `.cshtml` file. Create a small, injectable helper service (for example, `EnumLocalizer`) that injects `IStringLocalizer<EnumLocalizer>`:

```csharp title="Services/EnumLocalizer.cs"
public class EnumLocalizer(IStringLocalizer<EnumLocalizer> localizer)
{
    public string Localize(ServiceStatus status) => status switch
    {
        ServiceStatus.Running => localizer["Running"],
        ServiceStatus.Retired => localizer["Retired"],
        ServiceStatus.Maintenance => localizer["Maintenance"],
        _ => localizer["Unknown"]
    };
}
```

Dotlang extracts all keys cleanly into a single `Resources/Services/EnumLocalizer.<culture>.resx`, and views simply inject `@inject EnumLocalizer EnumLocalizer` and render `@EnumLocalizer.Localize(item.Status)`.

---

### Pitfall 3: Passing Raw English Strings from a Controller to a View

Never construct an English sentence in a Controller (or Service) and pass it through a ViewModel or `TempData` hoping the View will translate it with `@Localizer[Model.Message]`.

```csharp title="❌ Wrong: literal in Controller, Localizer call in View"
// Controller
model.Message = "No verifiable issuance record was found.";

// View (Dotlang sees a variable, not a literal!)
<div class="alert-message">@Localizer[Model.Message]</div>
```

```csharp title="✅ Correct: localize right where the string literal is defined"
// Controller (inject IStringLocalizer<MyController> localizer)
model.Message = localizer["No verifiable issuance record was found."];

// View (renders the already-localized string)
<div class="alert-message">@Model.Message</div>
```

**Rule:** *Call `localizer["..."]` at the exact place where the English string literal is written*—or pass a strongly-typed enum / boolean to the View and map it with explicit `Localizer["..."]` literals there.

---

### Pitfall 4: String Interpolation or Concatenation Inside `Localizer[...]`

Interpolated strings (`$"..."`) and `+` concatenation cannot be extracted as static resource keys and also break word-order flexibility across languages.

```cshtml
<!-- ❌ Wrong: interpolated string or concatenation -->
<p>@Localizer[$"Showing {Model.Count} services"]</p>
<p>@Localizer["Error: " + Model.ErrorDetail]</p>

<!-- ✅ Correct: use composite format placeholders -->
<p>@Localizer["Showing {0} services", Model.Count]</p>
<p>@Localizer["Error: {0}", Model.ErrorDetail]</p>
```

Dotlang extracts `"Showing {0} services"` verbatim, and translators for languages with different word orders can place `{0}` wherever it reads naturally.

---

### Pitfall 5: Non-Standard Localizer Identifier Names

Dotlang deliberately checks the identifier name so that secondary localizers (such as `PermissionLocalizer` or `SettingsLocalizer`, which own their own `.resx` files) are not merged into the wrong resource file:

- **In Razor views (`.cshtml`)**: Dotlang extracts `Localizer["..."]` / `@Localizer["..."]` (capital `L`).
- **In C# files (`.cs`)**: Dotlang extracts `localizer["..."]`, `_localizer["..."]`, and `Localizer["..."]`. Identifiers with an alphanumeric prefix such as `myLocalizer["..."]` or `statusLocalizer["..."]` are **not** matched.

```csharp
// ❌ Wrong: alphanumeric prefix prevents CSharpKeyExtractor from matching
public class ReportService(IStringLocalizer<ReportService> reportLocalizer)
{
    public string GetTitle() => reportLocalizer["Monthly Report"];
}

// ✅ Correct: name the primary localizer `localizer` or `_localizer`
public class ReportService(IStringLocalizer<ReportService> localizer)
{
    public string GetTitle() => localizer["Monthly Report"];
}
```

---

## 3. DataAnnotations, Navigation Bar, and Page Titles

### Model Display Names and Validation Messages

Keep `Name` and `ErrorMessage` values as string literals inside DataAnnotation attributes:

```csharp title="Models/ServicesViewModels/CreateViewModel.cs"
public class CreateViewModel : UiStackLayoutViewModel
{
    public CreateViewModel()
    {
        PageTitle = "Create Service";
    }

    [Required(ErrorMessage = "The {0} field is required.")]
    [Display(Name = "Service Name")]
    public string Name { get; set; } = string.Empty;
}
```

Dotlang's `generate-resx-annotations` extracts both `"Service Name"` and `"The {0} field is required."`, while `auto-generate-view-injections-for-aiursoft-template` extracts `PageTitle = "Create Service"`.

### Navigation Bar Items (`[RenderInNavBar]`)

Attributes decorated on controllers use literal strings for `NavGroupName`, `CascadedLinksGroupName`, and `LinkText`:

```csharp
[RenderInNavBar(
    NavGroupName = "Administration",
    CascadedLinksGroupName = "Infrastructure",
    LinkText = "Services",
    ...)]
```

Running `dotlang auto-generate-view-injections-for-aiursoft-template --path .` scans all `[RenderInNavBar]` attributes and `PageTitle = "..."` assignments across C# files and updates `ViewModelArgsInjector._useless_for_localizer()` so `generate-resx-csharp` translates them automatically.

---

## 4. Passing Localized Strings to JavaScript

Browser `.js` files are static assets and cannot evaluate Razor syntax. Render localized strings into hidden HTML `data-*` attributes in your `.cshtml` view and read them via `element.dataset` in JavaScript:

```cshtml
<div id="service-list-loc" class="d-none"
     data-copied="@Localizer["Copied to clipboard"]"
     data-summary="@Localizer["Showing {0}-{1} of {2}", "{0}", "{1}", "{2}"]">
</div>
```

```javascript
const loc = document.getElementById('service-list-loc').dataset;
const text = loc.summary
    .replace('{0}', start)
    .replace('{1}', end)
    .replace('{2}', total);
```

Notice the literal placeholder arguments (`"{0}", "{1}", "{2}"`) passed to `@Localizer[...]`. Passing them prevents `IViewLocalizer` from throwing a `FormatException` when a format string is meant to be interpolated on the client side.

---

## 5. Never Hand-Edit `.resx` Files (Workflow & Automation)

Do **not** manually add or edit entries in `.resx` files to patch a missing translation. A missing `.resx` key is almost always a symptom of a non-extractable call site in `.cshtml` or `.cs`—if you patch `.resx` by hand without fixing the source code, future automated runs can drop or drift from your manual edit.

### Automated Evergreen Workflow (`NugetNinja`)

In Aiursoft repositories tracked by `NugetNinja`, you normally only need to write clean, Dotlang-extractable English literals in your feature PR. On its scheduled run, `NugetNinja` executes the full Dotlang pipeline for all 28 target languages and opens an evergreen localization merge request automatically.

### Running Dotlang Manually (Local Verification)

When you want to generate or verify translations locally (for example, testing a single language such as `zh-CN`), install Dotlang and run the five commands from the **web project directory** (where the web `.csproj` lives, **not** the solution root):

```bash
dotnet tool install --global Aiursoft.Dotlang
cd src/YourOrg.YourApp

# 1. Sync [RenderInNavBar] and PageTitle literals into ViewModelArgsInjector
dotlang auto-generate-view-injections-for-aiursoft-template --path .

# 2. Translate C# localizer["..."] keys
dotlang generate-resx-csharp --path . --languages zh-CN --instance https://ollama.aiursoft.com/api/chat --model aiursoft-localization:latest --token "$OLLAMA_API_KEY" -c 2

# 3. Translate Razor @Localizer["..."] keys
dotlang generate-resx-view --path . --languages zh-CN --instance https://ollama.aiursoft.com/api/chat --model aiursoft-localization:latest --token "$OLLAMA_API_KEY" -c 2

# 4. Translate DataAnnotations (Name / ErrorMessage)
dotlang generate-resx-annotations --path . --languages zh-CN --instance https://ollama.aiursoft.com/api/chat --model aiursoft-localization:latest --token "$OLLAMA_API_KEY" -c 2

# 5. Deduplicate redundant resource keys
dotlang auto-dedup-resx-keys --path .
```

See [Step 12](../Tutorial/step12.md) for safe token handling and step-by-step verification.

---

## 6. Pre-PR Localization Checklist

Before opening a merge request that adds or edits user-facing UI:

- [ ] Every `@Localizer[...]` / `localizer[...]` call takes a compile-time double-quoted string literal as its first argument.
- [ ] All conditional labels place `?:` or `if` **outside** `Localizer["..."]`, never inside the brackets.
- [ ] All user-facing enums and status codes are mapped via an explicit `switch` expression or a shared `EnumLocalizer`, never via `.ToString()`.
- [ ] Controller messages are localized with `IStringLocalizer<T>` at the literal definition site instead of passing raw English strings to `@Localizer[Model.Message]`.
- [ ] Parameterized strings use `{0}` composite format arguments rather than `$""` interpolation or string concatenation.
- [ ] Localizer variables follow Dotlang's naming convention (`Localizer` in `.cshtml`, `localizer` / `_localizer` in `.cs`).
- [ ] When visually inspecting a new page, switch the UI language once (for example, to `zh-CN`) to catch any English fallback immediately.
