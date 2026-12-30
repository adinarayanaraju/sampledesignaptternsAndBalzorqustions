# Blazor Interview Q&A (100) - Based on Ingestion Management (Lens Workflow CST UI)

Reference code: `SubmissionIngestionsPage.razor(.cs)`, `SubmissionIngestionCorrectionPage`, `IngestionAuditDialog`, `IngestionClient`, `IngestionsAllDataGridColumns`, `IngestionDisplayHelper`, tests in `CstUi.Test.L0`.
Stack: .NET 9/10, Blazor Server, Radzen, Auth0, bUnit/NUnit.

Format: **Q**, short answer, then **Best** vs **Worst** code where relevant.

---

## Section 1 - Blazor Fundamentals

### 1. What is Blazor Server and why did we use it for CST UI?
UI logic runs on the server; UI diffs are sent over a SignalR circuit. Benefits: small download, direct access to internal services/APIs, secrets stay on the server. Trade-off: needs a persistent connection, server memory per circuit, latency per interaction.

### 2. Blazor Server vs WebAssembly vs Interactive Auto?
- Server: fast startup, server resources per user.
- WASM: runs in browser, offline capable, bigger download, API calls need exposed endpoints.
- Auto: starts Server, then switches to WASM.
We chose Server because it is an internal tool behind Auth0 with large grids.

### 3. What is a circuit?
A server-side session for one browser tab holding component state, DI scoped services, and the SignalR connection. Scoped services live per circuit.

### 4. What is the component lifecycle?
`SetParametersAsync` -> `OnInitialized(Async)` -> `OnParametersSet(Async)` -> `BuildRenderTree` -> `OnAfterRender(Async)`. `Dispose` at removal.

### 5. Where do we load data in the ingestion page and why?
Lookups (status, teams) in `OnInitializedAsync`; the ingestion grid fetch is deferred to after URL filters are rehydrated, so the first API call has the filters.
```csharp
// Best
protected override async Task OnInitializedAsync()
	=> await Task.WhenAll(LoadStatusOptionsAsync(), LoadAllUnderwritingTeamOptionsAsync());

// Worst: sequential awaits, and loads grid before filters known (double API call)
protected override async Task OnInitializedAsync()
{
	await LoadStatusOptionsAsync();
	await LoadAllUnderwritingTeamOptionsAsync();
	await LoadIngestionsAsync();
}
```

### 6. Why `Task.WhenAll` for lookups?
Independent calls run in parallel -> lower latency. Do not use it for dependent calls or shared non-thread-safe state (e.g. same DbContext).

### 7. When to use `OnAfterRenderAsync(firstRender)`?
For JS interop, DOM-dependent work, and things needing rendered refs (`@ref`). Guard with `firstRender`, and call `StateHasChanged` only if state changed, else you loop.
```csharp
// Best
protected override async Task OnAfterRenderAsync(bool firstRender)
{
	if (!firstRender) return;
	QueryStringService.UpdateColumnsFromQueryString(uri.Query, _columns);
	_isInitialLoad = false;
	StateHasChanged();
}
// Worst: StateHasChanged every render => infinite render loop
protected override void OnAfterRender(bool firstRender) => StateHasChanged();
```

### 8. Difference between `OnInitialized` and `OnParametersSet`?
`OnInitialized` once; `OnParametersSet` every time parameters may change. Put parameter-dependent reloads in the latter (e.g. `IngestionId` route parameter change).

### 9. What does `StateHasChanged` do?
Queues a re-render. Automatically called after event handlers and lifecycle methods; manually needed after non-Blazor callbacks (timers, events from services) and must be wrapped in `InvokeAsync`.

### 10. Why `InvokeAsync(StateHasChanged)`?
Callbacks from other threads must marshal onto the renderer's sync context.
```csharp
// Best
await InvokeAsync(StateHasChanged);
// Worst
StateHasChanged(); // from timer/event thread => InvalidOperationException
```

### 11. What is `ShouldRender`?
Override to skip re-renders when nothing visible changed. Useful in heavy grids. Do not break UI by returning false when state changed.

### 12. What is `@key` and when to use it?
Helps diffing preserve elements/components for list items.
```razor
@* Best *@ @foreach (var i in _ingestions) { <IngestionRow @key="i.Id" Item="i" /> }
@* Worst: no key, or @key="Guid.NewGuid()" (recreates everything each render) *@
```

### 13. Code-behind vs inline `@code`?
We use code-behind (`.razor.cs`) with `partial class` for complex logic - matches repo standards, testable, readable. Inline only for tiny components.

### 14. Why `sealed partial class` for pages?
Prevents unintended inheritance, allows JIT/analyzer benefits, communicates intent. Components rarely need subclassing.

### 15. Why `[ExcludeFromCodeCoverage]` on pages?
Done with justification, because UI markup glue is covered by bUnit selectively; logic is extracted into helpers (`IngestionDisplayHelper`) with high unit coverage. Worst: using it to hide untested business logic.

---

## Section 2 - Components, Parameters, Events

### 16. `[Parameter]` vs `[CascadingParameter]`?
Parameter = explicit from parent. Cascading = implicit from ancestor (e.g. `Task<AuthenticationState>`). Use cascading for cross-cutting context only.

### 17. How is `AuthenticationStateTask` used?
```csharp
[CascadingParameter] private Task<AuthenticationState> AuthenticationStateTask { get; set; } = null!;
AuthenticationState state = await AuthenticationStateTask;
string? userId = state.User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
```
Worst: injecting `IHttpContextAccessor` in Blazor Server - HttpContext is unreliable after the first request.

### 18. `EventCallback` vs `Action`/`Func`?
`EventCallback` triggers re-render of the receiver automatically and handles async. Prefer `EventCallback<T>`.
```csharp
// Best
[Parameter] public EventCallback<IngestionItem> OnSelected { get; set; }
await OnSelected.InvokeAsync(item);
// Worst
[Parameter] public Action<IngestionItem>? OnSelected { get; set; } // no auto re-render, no async
```

### 19. Two-way binding in components?
`@bind-Value` needs `Value` + `ValueChanged` (+ optional `ValueExpression`).
```csharp
[Parameter] public string? Value { get; set; }
[Parameter] public EventCallback<string?> ValueChanged { get; set; }
```

### 20. Why not modify parameters inside the child?
Parent overwrites on re-render. Copy into private state or raise `ValueChanged`.
```csharp
// Worst
Item.Status = "Done"; // mutating parent object silently, or assigning [Parameter] property
```

### 21. How do you pass many parameters cleanly?
Use a model object or `[Parameter(CaptureUnmatchedValues = true)]`. Avoid 15 individual parameters.

### 22. `RenderFragment` and `ChildContent`?
Allow templated components (dialogs, grid cell templates). Use `RenderFragment<T>` for typed templates.

### 23. How did we build the row action menu?
Tracked `_openMenuId`, `_menuItem`, `_menuTop`, `_menuLeft` in page state - one menu instance for all rows instead of one per row (fewer components, better performance).
Worst: rendering a hidden menu component in each of thousands of rows.

### 24. How do you handle double-click / double-submit?
Guard with an in-flight set: `HashSet<Guid> _reviewLinkingRequestsInFlight`.
```csharp
// Best
if (!_reviewLinkingRequestsInFlight.Add(id)) return;
try { await ClientCall(); } finally { _reviewLinkingRequestsInFlight.Remove(id); StateHasChanged(); }
// Worst: no guard; user double clicks -> duplicate API calls/duplicate side effects
```

### 25. Why use constants like `PageSize = 25`?
Avoid magic numbers (repo standard, Sonar). Also `SearchDebounceMilliseconds = 400`.

### 26. How to extract big components?
Pages > 200-300 lines should be split (toolbar, grid, column picker, menu). Our page is 790 lines in code-behind; partial extraction into child components/helpers is the improvement area (be honest about this in interviews).

### 27. Component vs helper class?
UI markup -> component. Pure formatting/logic -> static or injected helper (`IngestionDisplayHelper`), unit-testable without a renderer.

### 28. What are `@ref` and `ElementReference`?
`@ref` captures a component/element instance (`RadzenDataGrid<IngestionItem> _grid`). Only available after first render; null-check before use.

### 29. Why `= null!` on `[Inject]` properties?
Framework sets them; silences nullable warnings. Alternative: primary constructor injection is not supported for components in the same way, so keep `[Inject]`.

### 30. `@inject` vs `[Inject]`?
Same effect; `[Inject]` used in code-behind.

---

## Section 3 - Data Grid (Radzen), Paging, Filtering

### 31. Why server-side paging/sorting/filtering?
Large dataset; only fetch 25 rows per request. Use `LoadData` with `Skip/Top/Filters/OrderBy`.
```csharp
// Worst: fetch all ingestions and filter in memory
_ingestions = (await client.GetAll()).Where(...).Skip(..).Take(..).ToList();
```

### 32. How is `LoadData` implemented?
Convert `args.Skip/args.Top` to page number, map filters/sort to a request DTO, call client, set `_ingestions` and `_totalCount`.
```csharp
page = args.Skip!.Value / args.Top!.Value + 1;
```
Bug seen in this branch (pagination fix): division by zero if `Top` is 0/null - guard it.

### 33. What was the pagination issue class?
Typical: off-by-one (0 vs 1-indexed), stale `Count`, page not reset after filter change. Fix: reset to first page on filter/search (`_grid.FirstPage()`), keep `Count=_totalCount` from server.

### 34. Why reset to page 1 on filter change?
Otherwise you can be on page 5 of a result with 1 page -> empty grid.

### 35. Why does `Count` matter?
Radzen pager needs total server rows; set `Count="@_totalCount"`. Worst: setting Count to `_ingestions.Count` (page size) -> pager shows 1 page.

### 36. How did we preserve grid state in the URL?
`QueryStringService.ConvertToQueryString(settings)` and `UpdateColumnsFromQueryString`. Makes filtered views shareable/bookmarkable.
```csharp
NavigationManager.NavigateTo($"ingestions{queryString}");
```
Worst: storing state in static fields (shared across users!).

### 37. Why `_saveStateEnabled` flag?
Avoids `SaveState` (navigation) during initial hydration of settings, preventing redirect loops / extra loads.

### 38. Why does Settings setter compare `_settings == value`?
Avoid redundant navigation and re-render.

### 39. What is `IngestionsAllDataGridColumns`?
Central column definitions (property, title, filter operator, visibility). Single source of truth for grid, URL mapping, and column picker. Tested in `IngestionsAllDataGridColumnsTests`.

### 40. How is the column picker implemented?
`Dictionary<string,bool> _columnVisibility` and `_columnPickerOpen`; grid columns use `Visible="@_columnVisibility["Status"]"`.
Worst: duplicate grid markup per visibility combo.

### 41. How do we handle list filters (multi-select dropdown)?
`OnListFilterChanged<T>`: convert empty list to `null`, then `FirstPage()`.

### 42. Why map filter operators (Contains -> Equals) in some columns?
Dropdown filters should be exact match; Radzen defaults to Contains. We normalise.

### 43. How to display lookup name for ID columns?
`UnderwritingTeamIdByName` dictionary built with `OrdinalIgnoreCase` comparer, and `GroupBy` to be safe against duplicate names (vs `ToDictionary` which throws on duplicates).
```csharp
// Best
.GroupBy(x => x.Name, StringComparer.OrdinalIgnoreCase).ToDictionary(g => g.Key, g => g.First().Id, StringComparer.OrdinalIgnoreCase);
// Worst
.ToDictionary(x => x.Name, x => x.Id); // throws on duplicates, case-sensitive
```

### 44. Why `Distinct(StringComparer.OrdinalIgnoreCase)`?
Avoid duplicate options differing only by case.

### 45. Virtualization?
For huge lists use `<Virtualize>` or Radzen `AllowVirtualization`. With server paging 25 rows, not needed.

### 46. Why `AllowColumnResize`, `AllowSorting` need server hook?
Sorting must be passed in `LoadData` `args.OrderBy`/`Sorts`; otherwise sorting applies only to the current page.

### 47. How to refresh the grid?
`await _grid.Reload();` Worst: reassigning data and hoping it refreshes, or calling `NavigationManager.Refresh(true)` (full reload, loses circuit state).

### 48. Handling real-time row update (Operations page)?
`TaskEventService.AddHandler` + update the row via reflection/mapping, `InvokeAsync(() => grid.UpdateRow(...))`. Must remove handler in `Dispose`.
Worst: not unsubscribing -> memory leak, updates to disposed components.

### 49. Reflection copy of properties - good or bad?
Concise but slow/fragile. Better: explicit mapper (AutoMapper/`Mapster`) or `record with`. Cache `PropertyInfo[]` (we did) to reduce cost.

### 50. How do we show loading state?
`_isLoading` flag with skeleton/`IsLoading` on grid; set in `try/finally`.
```csharp
// Best
_isLoading = true;
try { ... } finally { _isLoading = false; }
// Worst: set false only on success -> spinner forever after exception
```

---

## Section 4 - Search, Debounce, Async

### 51. How does debounced search work?
```csharp
private async Task OnSearchInput(string? text)
{
	_searchCts?.Cancel();
	_searchCts?.Dispose();
	_searchCts = new CancellationTokenSource();
	try
	{
		await Task.Delay(SearchDebounceMilliseconds, _searchCts.Token);
		_searchText = text;
		await _grid.FirstPage();
	}
	catch (TaskCanceledException) { }
}
```
Worst: calling API on every keystroke (`oninput`) with no cancellation.

### 52. Why dispose `CancellationTokenSource`?
It holds resources/timers. Dispose old one, and in component `Dispose`.

### 53. `async void` - why bad?
Exceptions crash the process/circuit and can't be awaited. Only acceptable for legacy event handlers; in Blazor use `async Task`.
```csharp
// Worst
private async void Search() { await Load(); }
// Best
private async Task SearchAsync() => await Load();
```

### 54. `.Result` / `.Wait()` - why bad?
Deadlocks / thread starvation in Blazor Server's sync context. Always `await`.

### 55. `Task.Run` in Blazor Server?
Avoid; no benefit for I/O, loses context, exceptions swallowed.

### 56. How to pass `CancellationToken` for page navigation away?
Create CTS, cancel in `Dispose`; pass into HTTP calls. Prevents updating a disposed component.

### 57. Race condition in search/filter - how handled?
Cancel previous token and check token before assigning results (last-request-wins).
Worst: older slow response overwrites newer results.

### 58. `ConfigureAwait(false)` in components?
Not needed/harmful: must return to renderer context to touch state.

### 59. `Task.WhenAll` exception handling?
Only first exception is thrown on await; inspect tasks for all. Wrap lookups with individual error handlers (`onError` callbacks as we did).

### 60. Why `FilterDebounceMilliseconds = 500`?
Typing in filter boxes shouldn't call API per char.

---

## Section 5 - Dependency Injection, Services, API Clients

### 61. Service lifetimes in Blazor Server?
- Singleton: app-wide.
- Scoped: per circuit (not per request!).
- Transient: per resolve.
Keep user-specific state in scoped, never singleton.

### 62. How is `IngestionClient` designed?
Interface `IIngestionClient`, class inherits `BaseServiceClient`, uses `SendRequestAsync`, with callbacks `onAuthorizationFailed` & `onError`. BaseAddress configured in `Program.cs`, no URLs in client.
```csharp
// Worst
var http = new HttpClient(); http.BaseAddress = new Uri("https://...");  // socket exhaustion + hard-coded
```

### 63. Why `IHttpClientFactory`/typed clients?
Handler pooling, DNS refresh, central config (auth handler, retries).

### 64. Why name it `Client` not `Service`?
Repo convention: external API callers end in `Client`.

### 65. Why wrappers (`INotificationServiceWrapper`, `IDialogServiceWrapper`, `INavigationManagerWrapper`)?
Radzen/NavigationManager types are hard to mock (non-virtual/static extensions). Wrappers enable L0 tests.

### 66. Why `IOptions<T>` rather than `IConfiguration`?
Strongly typed, validated, testable.
```csharp
// Worst
public Foo(IConfiguration c) { var url = c["Api:Url"]; }
```

### 67. Where do DTOs live?
Shared DTOs in `Lens.ApiContract`. UI-only models in `CstUi/Api/Models/Ingestions` exist; ideally shared ones move to ApiContract (avoid duplication).

### 68. How are auth failures handled?
Callback `onAuthorizationFailed: NavigationManager.Logout` - single consistent policy; no exception-driven UI.

### 69. How are errors surfaced?
`LoadErrorHandler.Create(NotificationService, "Failed to retrieve ...")` returns a reusable handler -> consistent toast + logging.
```csharp
// Worst
catch (Exception) { }   // swallow
catch (Exception ex) { throw ex; } // destroys stack trace; use `throw;`
```

### 70. Logging in components?
Inject `ILogger<T>`, structured logging with templates.
```csharp
// Best
Logger.LogWarning(ex, "Failed to update columns. Url: {Url}", uri);
// Worst
Logger.LogWarning("Failed: " + ex.Message); // string concat, loses stack & structure
```

### 71. Why not inject `DbContext` into components?
Components violate clean architecture and DbContext lifetime in circuits is long -> concurrency/stale data. Call API/application layer through a client.

### 72. Clean architecture mapping to UI?
UI -> Client -> API Controller -> Application (commands/queries) -> Domain/Infrastructure. UI doesn't know EF/SQL.

### 73. How is `IJSRuntime` used?
`JsRuntime.InvokeVoidAsync("open", url, "_blank")` to open new tab. Only after render (not prerender). Constants for function names (`WindowOpenFunction`).
```csharp
// Worst: calling JS in OnInitializedAsync during prerender -> exception
```

### 74. Why prefer `NavigationManager` over JS for navigation?
Handled in framework, testable. Use JS only for new tab.

### 75. AutoMapper use in UI?
Used to map Radzen filters -> request DTO. Keep mapping profiles tested.

---

## Section 6 - Forms, Validation, Dialogs

### 76. `EditForm`, `EditContext`, `DataAnnotationsValidator`?
Standard form pipeline. Use `OnValidSubmit` to ensure validation. Use `FluentValidation` for complex rules.
```razor
@* Worst: button @onclick submits without validation *@
```

### 77. How does the correction page (`SubmissionIngestionCorrectionPage`) work?
Loads ingestion + errors, user edits fields (HITL), saves via `UpdateSubmissionIngestionRequest`, tracks changed fields (`HitlFieldChanges`) and displays associated policies.

### 78. Why track field changes (HITL)?
Audit - send only changed fields, allow audit trail (`IngestionAuditDialog`, `IngestionActivityLog`, `IngestionTimelineEntry`).

### 79. Dialog implementation?
`DialogService.OpenAsync<IngestionAuditDialog>(title, parameters, options)` via wrapper. Dialog returns results via `DialogService.Close(result)`.

### 80. Confirm before destructive actions?
Delete uses `IngestionDeleteRequest` and a confirm dialog.
```csharp
// Worst: delete on single click without confirmation or reason
```

### 81. Optimistic vs pessimistic UI updates?
We reload/patch after server success (pessimistic) to avoid inconsistent state with workflow processing.

### 82. Concurrency on edits?
Use row version/ETag; show conflict message. Worst: last-write-wins silently.

### 83. Input sanitisation / XSS?
Blazor encodes by default. Danger: `MarkupString`.
```razor
@* Best *@ @item.EmailSubject
@* Worst *@ @((MarkupString)item.EmailSubject)  @* email subjects are untrusted input! *@
```

### 84. Display formatting logic location?
`IngestionDisplayHelper` (status -> badge class, date formatting) - pure, tested.
Worst: long ternaries in markup.

### 85. Scoped CSS?
`.razor.css` is isolated per component; use `::deep` for child components (Radzen).

---

## Section 7 - Security

### 86. How is authentication done?
Auth0 OIDC; cookie auth in Blazor Server; `AuthorizeRouteView`, `[Authorize]` on pages.

### 87. Authorization best practice?
Policy-based (`[Authorize(Policy = "...")]`) and `CstFeaturePermissions` checks; enforce again on the API - UI hiding is not security.
```razor
@* Worst: only hiding a button for non-admins, API unprotected *@
```

### 88. Token handling?
Authenticated HttpClient attaches token via delegating handler (`AddAuthenticatedHttpClient`). Never store tokens in `localStorage` for Server apps.

### 89. Secrets?
Env vars/Key Vault, never in appsettings committed.

### 90. CSRF/circuit hijack?
Antiforgery for form posts; circuits are bound to the authenticated user; keep `DetailedErrors` off in production.

---

## Section 8 - Performance & Memory

### 91. How to reduce re-render cost?
Small components, `@key`, `ShouldRender`, avoid heavy computation in markup.
```razor
@* Worst *@ @foreach (var x in _ingestions.Where(...).OrderBy(...).ToList()) { ... }  @* recomputed every render *@
```
Best: precompute when data changes.

### 92. Memory leaks in Blazor Server?
Un-disposed event handlers, timers, CTS, static events. Implement `IDisposable`/`IAsyncDisposable`.
```csharp
public void Dispose() { _searchCts?.Cancel(); _searchCts?.Dispose(); _filterCts?.Cancel(); _filterCts?.Dispose(); }
```

### 93. `IDisposable` on sealed class - pattern?
Sealed -> simple `Dispose()`; no need for `Dispose(bool)`/virtual (the Operations page is non-sealed, hence the full pattern).

### 94. SignalR message size/latency?
Keep UI diffs small, avoid rendering huge tables, limit to 25 rows, avoid large `byte[]` over the circuit (use download endpoints).

### 95. Prerendering considerations?
Component initializes twice (prerender + interactive) -> duplicate API calls. Use `PersistentComponentState` or disable prerender for data-heavy pages.

### 96. What happens on circuit disconnect?
State lost after retention timeout; user must reload. Reason to keep state in the URL (our query-string approach).

---

## Section 9 - Testing (bUnit/NUnit)

### 97. How do we test components?
bUnit `TestContext`, register mocks for `IIngestionClient`, wrappers, then `RenderComponent<T>()`. See `IngestionAuditDialogTestFixture` and `IngestionAuditDialogOnInitializedTests`.
```csharp
// Best: fixture + one behaviour per test, Arrange/Act/Assert, [TestCategory("L0")]
// Worst: one giant test asserting 20 things, real HTTP calls, Thread.Sleep
```

### 98. What do you mock and what do you extract?
Mock clients/wrappers; extract logic (display helper, columns) into plain classes so tests need no renderer.

### 99. Test categories?
L0 fast/isolated, L1 DB/external, L3 end-to-end. Interviewer-friendly: "pyramid - mostly L0".

### 100. How would you improve the ingestion page today?
1. Split 790-line code-behind into child components (toolbar, grid, menu, column picker).
2. Move shared DTOs to `Lens.ApiContract`.
3. Replace reflection copies with explicit mapping.
4. Add cancellation tokens to all client calls and dispose CTS.
5. Add bUnit tests for search debounce, pagination reset, in-flight guard.
6. Avoid prerender double-fetch; guard `args.Top` zero.

---

## Quick "Best vs Worst" Cheat Sheet

| Topic | Best | Worst |
|---|---|---|
| Async | `async Task`, `await` | `async void`, `.Result` |
| Thread marshalling | `InvokeAsync(StateHasChanged)` | `StateHasChanged()` from timer |
| Data loading | server paging, parallel lookups | load all, filter in memory |
| Search | debounce + cancel | call per keystroke |
| Cleanup | `IDisposable`, unsubscribe | static/event leaks |
| HTTP | typed client + BaseServiceClient | `new HttpClient()` |
| Config | `IOptions<T>` | `IConfiguration` + magic strings |
| Errors | central handler + structured log | empty catch, `throw ex` |
| HTML | default encoding | `MarkupString` on user data |
| Lists | `@key` stable id | no key / random key |
| Dictionary | `GroupBy` + comparer | `ToDictionary` on dupes |
| Security | server policy + UI hide | UI hide only |
| Testing | bUnit + mocks, L0 | real services, sleeps |
