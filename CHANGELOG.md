# Changelog

Change log of the PXTools skills (documentation for AIs).

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This repository does not version software but documentation, so entries are grouped by the date they
were published to `master`.

## [Unreleased]

Nothing pending.

## 2026-12-16

### Fixed
- **`pxtools/modules/messaging.md`** — the linking panel links a user's chat to the assistant's bot:
  - the bot is now named by the installation through the new `Personalized/` hook `RetMessagingLinkAccountId`; the panel used to read the bot of the user's own company, which is the one its end customers talk to;
  - when no bot can be resolved the panel reports the channel unavailable instead of failing on the foreign key of the link code;
  - §2 says which bot a link belongs to, and §8 lists the hook.

## 2026-12-15

### Fixed
- **`pxtools/modules/oauthservice.md`** — the purge no longer deletes an authorization the installation still references:
  - before deleting an expired or revoked authorization, `PurgeExpiredTokens` asks the new `Personalized/` hook `ChkOAuthServiceAuthorizationInUse`, which ships answering "not in use"; an installation whose tables hold a foreign key to `OAuthServiceAuthorization` must check them there;
  - without it a single referencing row made the whole purge fail on the foreign key and roll back, every run;
  - §8 Traps: the purge task cannot be scheduled until `RetDynamicCallReferencesOAuthService` is registered in `AddDynamicCallReferences`; without that line the Task Manager does not offer it and the token tables grow without limit;
  - verified on GeneXus 17: before the fix the task failed with the foreign key of a chat link; after it, it deleted 1855 tokens and 1138 authorizations and kept the authorization an active link still points at.
- **`pxtools/modules/messaging.md`** — unlinking now sets the link's authorization to null, so the revoked authorization can be purged; an installation using Messaging implements the OAuth hook over `MessagingLink`, in every status.

## 2026-12-14

### Changed
- **`pxtools/modules/oauthservice.md`** — §5 "Refresh": the refresh token **is now rotated**:
  - every refresh disables the previous refresh token of the authorization and issues a new one whose lifetime counts from that moment, so an authorization in use never expires and one left unused for the policy's refresh lifetime does;
  - the client must store the new `refresh_token` of every response: the old one answers `invalid_grant`, and of two simultaneous refreshes with the same token the second gets `invalid_grant`;
  - verified on GeneXus 17: exchange the code (A), refresh with A (B ≠ A), refresh with A again (`invalid_grant`), refresh with B (OK).

### Added
- **`pxtools/modules/oauthservice.md`** — §3 and §5 "Client credentials": the client's optional **Acts As Account** (`OAuthServiceClientAccountReference`):
  - when filled, a `client_credentials` token carries it as its account reference instead of the client id, so a machine-to-machine client works as a service account and a resource server that resolves the account to a user (the MCP server does) sees that user with that user's permissions;
  - it is set by hand from the back office only: `Register` (open dynamic registration) never fills it;
  - disabling the client cuts its tokens off at once (`RetDataFromToken`);
  - verified on GeneXus 17 against the MCP server: filled → `tools/list` and `tools/call` answer with that user's data; empty → 403 as before; client disabled → the issued token gets 401.

## 2026-12-05

### Added
- **`pxtools/01-pxworkwith.md`** — "Multi-row actions: Selected Rows or All Rows":
  - what `selectRows` does: `Selected Rows` (the default) adds the `&Selected` checkbox column and runs only the checked lines; `All Rows` shows no checkbox and runs every line;
  - when the user's choice is already in an editable cell of each line (for example a combo per line), use `All Rows`: with `Selected Rows` the user has to pick the value and also tick the line, and a line with a value but not ticked is skipped;
  - with `All Rows` the called object runs for every line, so it must skip the lines with nothing picked without an error or a message.

## 2026-12-01

### Changed
- **`pxtools/modules/taskmanager.md`** — §5.2, how to run a `Once` task again:
  - it no longer says that `Once` tasks are re-run with **Retry**: Retry only appears while the last execution is `Fail` or `KillRequested`, so a `Once` task that succeeded was left with no action;
  - it documents the new **Run Again** action of the Executions tab: it shows when `ChkTaskManagerCanRunAgain` says the task is `Once` and has no `Suspended` execution, and queues an execution of type `Task` (a user-requested run, not counted against `RetryTimes`). Verified on GeneXus 17.

## 2026-11-30

### Added
- **`pxtools/12-pattern-ui-actions.md`** — "`refreshAction` values":
  - what each value generates: `Grid Refresh` → `Grid1.Refresh()`, `Form Refresh` → `Form.Refresh()`, `Local Refresh` → the `Refresh` command;
  - for an action that opens a popup, use `Local Refresh`. GeneXus defers a `Refresh` placed after `Window.Open()` until the popup closes. Verified: with `Grid Refresh` the grid did not show the rows the popup added.
- **`pxtools/02-pxparameterrequest.md`** — "Uploading a file: a `Blob` variable on the form" (verified on GeneXus 17, Java):
  - the value arrives as `gxupload:<id>`, not as a path, and is resolved with the PXTools API `RetBlobPath`;
  - the path is valid only during the request;
  - for a Blob variable, `FileName` already includes the extension and `FileType` is `tmp`.
- **`pxtools/02-pxparameterrequest.md`** — "`previousCode` is generated only with a `condition`": without `evaluateCondition="Event"` and a `condition`, the pattern emits no previousCode, and the build gives no warning (verified).
- **`pxtools/01-pxworkwith.md`** — §8.4:
  - a transaction-less instance that leaves `Display` at its default fails with *"Modes node is defined and no Transaction is asociated"* (verified);
  - how to link from a View section to the View of another instance with a `callType="Link"` action, since `autolink` only reaches the instance's own level.

## 2026-11-28

### Added
- **`pxtools/modules/ai.md`** — section 6, "Usage and quota: CompanyTokens":
  - the unit (1 CompanyToken = US$ 0.000001 of provider cost) and the two token weights per account, each being the model's US$ price per million tokens;
  - the `AIUsage` table, `AddAIUsage`, the `RetAIUsageBalance` hook (ships unlimited), and the `RetAIModelCosts` price list (ships empty), copied onto the accounts by `UpdAIAccountsTokenWeights`.
- **`pxtools/modules/messaging.md`** — section 5.1, "Documents": how a received PDF is filtered and offered to the new `MessagingHandleDocument` hook before any model is called, and otherwise passed to the model as text.
- **`pxtools/modules/messaging.md`** — section 5.2, "AI quota": the balance check before the model, the fixed thanks / quota answers, and the usage recorded after every model call.
- **`pxtools/modules/apis.md`** — the **PDFs** group in the utility catalogue: `PDFReaderGetText`, `PDFReaderGetInfo`, `PDFReaderGetRegionsText`. Each method of the `PDFReader` External Object must declare its return `DataType`; without it GeneXus generates a `void` call and the callers do not compile.

### Changed
- **`pxtools/modules/ai.md`** — the account table lists the two weights; "What a project registers" adds the quota pieces; "Adding a provider" adds the price-list step.

## 2026-11-21

### Added
- **`pxtools/01-pxworkwith.md`** — "Declaring a `<variable>`": `dataType="Image"` (and other media
  types) is rejected by the pattern with `Variable <name> has an invalid Data Type`; an image variable
  is based on an image attribute (`basedOn`).

## 2026-11-20

### Added
- **`pxtools/01-pxworkwith.md`** — section 4.5: variables placed on the transaction form are generated
  read-only and need an `Accept(&Var);` rule in the instance's `transaction/rules`. It includes the
  recipe for editing data of another table on the form: load in `code Start` for Update/Delete, `Accept`,
  and save with `AfterInsert` / `AfterUpdate` rules.
- **`pxtools/01-pxworkwith.md`** — section 4.5: the transaction node's code and rules cannot contain a
  `For Each`, because they end up in a transaction; other tables are read through a procedure. The
  mistake only shows at build time, as a failed pattern apply while saving the `RTrn…` transaction.

## 2026-11-19

### Added
- **`pxtools/01-pxworkwith.md`** — section 7.6, *Adding rows from a section without a transaction:
  `insertVariables`*. A view section whose rows link existing entities declares insert variables
  (placed left of the "+"), a nameless action that calls an add procedure and refreshes the grid, and
  an in-grid `Delete`; no transaction, no Update. It covers where the node goes (directly under
  `section`, not in `fixedData`), a suggest as the insert variable, when to use it instead of 7.4, and
  that each action is gated by `PIsAuthorized`, which for an object with no security defined depends on
  the project's security policy (often authorized by default). The in-grid `Delete` needs
  `forceInGrid="True"` too, or `ConvertInGridActions` can move it out of the grid. A suggest's
  conditions filter by a variable loaded in `Start`: with `&Context.…` the suggest returned nothing
  (verified). Actions take `&Context.…` directly, and the "+" (outside the grid) takes the view
  parameters or `&Context.…`, never grid attributes, which carry the last loaded row.
- **`pxtools/00-overview.md`** — the `InsertVariables` template element points to that section.

## 2026-11-18

### Changed
- **`pxtools/modules/taskmanager.md`** — an empty `TaskManagerCycleExpire` now means the task never
  expires (it used to be mandatory, and an empty value ended the cycle). Section 5.2 explains why a
  cyclic task with no `Suspended` execution never runs again, and that confirming an enabled task in
  its transaction now schedules the next one through the new `AddTaskManagerNextExecution`
  (section 8). `Once` tasks are left alone and are run again with Retry.

## 2026-11-16

### Added
- **`pxtools/01-pxworkwith.md`** — when `ConvertInGridActions` moves in-grid actions out of the grid
  (`Outside grid checking row selection`), an action's `condition` with `evaluateCondition="Load"`
  is generated in `Grid1.OnLineActivate`. That event also sees the selected row only through the
  grid's columns. An attribute in the condition that is not a column arrives empty, and the button
  disappears as soon as any row is selected. The fix is the existing rule: make it a hidden column.

## 2026-11-04

### Added
- **`pxtools/01-pxworkwith.md`** — section 7.4: a view section can declare **its own `transaction`
  node** for a subordinated transaction. It gives the section's grid insert, update and delete, and its
  `layouts` define that transaction's form. A separate instance (an `externalComponent` section) is
  justified only when the view has so many sections that applying the pattern becomes slow, not to
  get a CRUD or a form.
- **`pxtools/01-pxworkwith.md`** — section 7.5: a section's `condition` that depends on the viewed
  record uses a variable computed in the view's `Load` code, which runs before the tab conditions are
  checked. Attributes are not read in `Refresh` or `Start`.

## 2026-11-02

### Changed
- **`pxtools/modules/oauthservice.md`** — known gap 2 is **fixed**: the purge no longer deletes
  authorizations that still own live tokens. An authorization's expiration stays creation + 10 minutes
  (the code's lifetime); the purge now deletes an expired authorization only when the new
  `ChkAuthorizationHasTokens` says it owns no token. Section 6 lists the new procedure under
  `APIs/Basic/`.

## 2026-10-28

### Added
- **`pxtools/02-pxparameterrequest.md`** — new rule in section 5: **do not duplicate the form's
  variables**. A variable placed on the form is already declared there; the level's `variables` node only
  holds what the code uses with no control on the form (typically the `in` parameters). Re-declaring it
  produces *"Variable X is declared twice"* and lets the two declarations drift apart — changing the form
  variable's `domain` leaves the copy with the old type. PXWorkWith already documented the same rule.

## 2026-10-06

### Added
- **`pxtools/modules/security.md`** — section 6.5 now says that default-allow is a **default, not a law**:
  `PIsAuthorized` lives in `Personalized`, so the policy is one line the installation owns, and turning
  that `When None` into `False` makes the system default-deny. What that costs is why the default exists
  — every object a user touches then needs an ACL row, the framework's own dialogs included, and a
  missing one shows up as an access denied that names nothing.
- **`pxtools/modules/security.md`** — new section 6.6: **Responsive screens have no ACLs of their own**.
  An ACL is defined once against the Desktop object and the Responsive menu resolves it that way on
  purpose (`LeftMenusResponsive` filters the menu rows by `ApplicationPlatform.WebDesktop`), which is
  why `SystemObjects` holds `TrCustomers` and not `RTrCustomers`. Entering a page does not: the master
  page asks with `&Pgmname`, the object actually running, and under default-allow a name nobody
  restricted is authorized. The two together mean that in Responsive **the menu hides the option and the
  URL still opens it** — not reachable by clicking, which is what makes it look protected, and reachable
  by typing. The entry closes with how an installation shuts it: retry the lookup with the Desktop twin,
  using the prefixes `RetNodeTypePlatformPrefix` emits, testing `RTrn` before `RTr` because a
  Transaction's Desktop prefix is empty.

## 2026-10-05

### Added
- **`pxtools/01-pxworkwith.md`** — section 9.5 now covers what `inGrid="True"` actually produces. The
  `ConvertInGridActions` pattern setting can move every in-grid action out of the grid and have the
  pattern demand a selected row instead, and the action's code is generated in the grid's Load either
  way. So whatever the action uses — its `<parameters>`, its `previousCode`, its `condition` — has to be
  a grid column, hidden with `visible="False"` when it should not be seen, the key included. Leaving the
  key out builds green and makes every row act on the last one loaded, which reads like a wiring bug.
- **`pxtools/12-pattern-ui-actions.md`** — `inGrid`, `forceInGrid` and `checkRowSelected` added to the
  action property table, pointing at the account above.

## 2026-10-04

### Fixed
- **`pxtools/01-pxworkwith.md`** — section 6.2 *Orders* described `order` with `expression` and `default`
  properties. They do not exist in the pattern schema, and an element the schema does not know is dropped
  on import without a message, so following the page produced an instance with no orders and no error.
  The section now shows the real structure, verified against `PXWorkWithInstance.xml`: `order` with
  `name` and an optional `condition`, `orderAttribute` children with `name` and `ascending="False"` for
  descending, and `orders/@showCombo="False"` to hide the generated selector.

### Added
- **`pxtools/01-pxworkwith.md`** — two verified traps with conditional orders. The grid sorts by
  `&OrderSelected`, and when the applicable condition changes the **Responsive** object updates only
  `&OrderedBy`, so a "descending" choice keeps listing ascending while the Desktop object behaves; the fix
  is to set `&OrderSelected` from the instance's Refresh code. And a **Data Selector with its own
  `#Orders` wins over the grid's order** while the navigation lists both, which makes the instance's
  order look applied when it is not.
- **`pxtools/01-pxworkwith.md`** — new section 6.3 on `forceGridLoad`, written from a screen rebuilt with
  it. What it generates and how rows are matched on restore; why an action processing the edits must
  iterate `&GridRows` and not `For Each Line` (multi-row, `saveRows="SDT Nowhere"`, `callType="Subroutine"`);
  that combining it with `initializeSelectedVariable="False"` generates a `'ReloadGridRows'` whose
  `For Each` **omits the selection's `dataSelector`** — a full scan of every tenant that keeps the screen
  from loading; that with the default the selection is reset *after* the user's Load code and restored
  only from `&GridRows`; that clearing the edits requires emptying the session copy before
  `Grid1.Refresh()`, which runs immediately; that `&ClearGridRowsRequested` survives between requests;
  and that the Load code runs for every row of every page. All verified on a real instance and its
  generated code.

## 2026-09-30

### Added
- **`pxtools/01-pxworkwith.md`** — new section on the three ways a `<variable>` of an instance is typed, written after three builds were spent discovering them one at a time: a basic type takes `dataType` with `length`/`decimals` as **separate attributes**, an attribute or domain takes `basedOn`/`domain`, and an SDT takes `SDT="Root, Module"` with `SDTStructure="ItemName"` for one item of a collection. It names the two forms that look right and are not — `dataType="Numeric(2.0)"`, which belongs to `.gxSource` and not to a pattern, and `SDT="Root.Item, Module"`, which does not resolve — together with the build message each produces. The entry closes with what makes the mistake expensive rather than merely wrong: **GeneXus drops the attribute it does not recognise** when it externalizes the instance, so the declaration comes back as a bare `<variable name="X" />` with no type. Read the file a second time and the thing you are hunting for is not wrong, it is gone, and the error ("no variable definition type found") describes the file accurately while saying nothing about what was rejected. Checking that the attribute survived the import is the only notice available
- **`pxtools/13-grid-webpanel-semantics.md`** — new section on what the `Load` command actually tells
  you about a grid. Reading `Load` and concluding "this grid is built by code" is wrong, and it is
  wrong in both directions: it makes you reject screens the pattern can produce and design ones it
  cannot. A grid has no base table only when **all three** hold — no attributes among the columns, no
  attributes outside a `For Each` anywhere in the level's code or actions, and a `Load` command
  present. The absence of attributes is what removes the base table; `Load` then emits one row per
  invocation, so the grid shows whatever the code decides, including several rows for the same entity
  or rows matching no record at all. **With a base table the same keyword means the opposite**: the
  `Code Load` runs once per record of the scan and a record that never reaches `Load` is not
  displayed — a per-record filter, not a row generator. The entry closes with the framework's own
  worked example, `PXWorkWithSecurityObjectAccess` level `SecurityObjectAccess01_W02`, whose three
  columns are variables and whose Load emits two fixed rows plus one per declared security function,
  none of them a record of anything.

## 2026-09-29

### Added
- **`pxtools/01-pxworkwith.md`** — the Dynamic Combo Box section now covers narrowing a combo by
  another attribute of the same screen, and states that the condition has to name the **attribute**.
  The alternative that suggests itself — declare a variable, load it from the attribute in `code Start`,
  and compare against `&Var` — does not work, and it fails in the most expensive way available: the
  combo comes out **empty for every value**, which reads as "the filter works and there is nothing of
  this type" rather than as a broken filter. A `ControlEvent` with `Refresh` does not rescue it, because
  the variable is loaded once in `Start` while the condition resolves when the combo builds. The entry
  also removes the reason people reach for the variable at all: two different domains are not an
  obstacle, since `Character(n)` domains carrying the same values compare on the value, so the
  `FromString` bridge solves a problem that does not exist.
- **`pxtools/01-pxworkwith.md`** — section 9.6 documented `descriptionAttribute` as the way to link a
  Selection column to its View, and said nothing about the other route: an eye icon written as an in-grid
  `<action>` pointing at `instanceLevelNode="View"`. Both are valid and they can coexist on the same grid,
  so choosing between them is style. What the section now states is the part that is not optional — the
  action's `<parameters>` node. An action passes **exactly what it declares**, and pointing it at a View
  does not make the row's key travel on its own. Omit the node and the build is green while the icon does
  nothing: the generated `Link()` is positional, so the missing key leaves no hole and every remaining
  argument shifts up one place, landing the window type in the id. The entry shows the action written
  correctly, then both generated forms side by side, and names the only signal — a `spc0023` on the
  Selection about a `Character` parameter linked where a `Numeric` is expected, which reads like noise
  from a generated object and on a Selection means the link is losing the key.
- **`pxtools/01-pxworkwith.md`** — the same section gained a note on **which** column to give the link
  when using `descriptionAttribute`. It has to be one a person can see and aim at, and an identifier is
  the obvious choice and often the worst: a short number is a small target and nothing about it suggests
  it can be clicked. A date or a name reads as a label and gives the pointer something to land on.

## 2026-09-28

### Added
- **`pxtools/modules/systemparameters.md`** — the *declare, seed, read* section now states what happens
  when a module is registered in `AddSystemParameters` but not in `RetSystemParameters`. The two are not
  interchangeable: the first creates the parameter rows, the second serves the **combo options**, live, on
  every paint of the preferences screen (`RetSystemParameterComboValues` → `RetSystemParameters`). A module
  in the first only gets its parameters created and editable, and any `Combo` or `Chosen` parameter it
  declares comes out as an **empty dropdown** — nothing errors, and the screen looks built. The entry names
  the wrong turn the symptom invites, which is to read an empty combo as "the seeding has not run" or "there
  is no data yet" and go debug `AddSystemParameters` and the table behind the options, both of which are
  fine. It also explains why the omission survives so long: it only shows on `Combo` and `Chosen`
  parameters, so a module whose parameters are all strings, numbers or booleans behaves identically
  registered or not — the aggregator drifts module after module, and the first combo parameter added to any
  of them is the one that pays.

- **`pxtools/modules/taskmanager.md`** — the *how to integrate a batch task* recipe gained the step it was
  missing: registering the procedure in the application's `RetDynamicCallReference<App>` provider is not
  enough if that provider is not itself invoked from `AddDynamicCallReferences`, the single place where
  every module's provider is gathered into `TDynamicCallReferences`. A provider nobody calls feeds nothing
  — the code never reaches the table, the combo does not offer it, the runner cannot resolve it — so the
  task compiles and simply never runs, with nothing reporting the omission. A brand-new module's provider
  has to be added to that list; an existing module's is already there.
- **`pxtools/modules/webserviceslog.md`** — new section on what the `WebServiceLogStatus` values mean,
  because the natural reading of `Failed` is wrong. The status records **how the call went, not whether the
  business answer was the one somebody hoped for**: `WithoutResponse` is what `AddWebServiceLog` writes when
  it opens the row, so a row left in that state is a call that never reached its end; `Success` covers a
  service that ran and returned what it was supposed to, **including returning nothing** when empty is the
  correct answer; `Failed` is only for something breaking internally. Using `Failed` for a correct negative
  answer fills the log with problems that do not exist and buries the calls that really did break.

## 2026-09-28

### Added
- **`pxtools/modules/messaging.md`** — new module document for `@PXTools/@Messaging` (88 objects, 7
  transactions), written around the two ideas the module is unreadable without: a row of
  `MessagingAccounts` **is** one bot, so everything is scoped by account; and a row of `MessagingLink`
  is not a directory entry but **the credential** — it issues an internal authorization and hands out
  a live access token on every turn, which is why unlinking must revoke rather than flag, and why an
  expired authorization under an active link is reissued in silence. Covers the inbound path (the
  header secret that authenticates the origin *and* identifies the bot in one query), the
  conversation memory living in the message table itself, the two-level outbox with its
  classification of provider errors by code, pending actions, and the Mini App's two halves — a
  replayable signed payload plus an invitation that expires and is spent once, neither sufficient
  alone.
- **`pxtools/modules/ai.md`** — new module document for `@PXTools/@AI`: a row of `AIAccounts` is one
  configured way of calling a model, and its connector code resolves through @DynamicCallReferences
  to the object that speaks to a provider, so changing provider is changing a value on a screen. Two
  connector kinds because they are two contracts (chat takes messages and returns text; transcription
  takes audio). Documents the connector `Parm` and why the tool-surface access token **enters as a
  parameter** — the platform owns it, the engine does not.
- **`pxtools/modules/oauthservice.md`** — new module document for `@PXTools/@OAuthService`: an
  authorization server implemented inside the KB, not a client of one. Core idea: the authorization is
  the grant and tokens are disposable, with every identity field on a token resolved through the
  foreign key — which is what makes revocation instant and what makes issuing a new authorization
  silently kill the previous grant. Includes a **Known gaps** section with defects verified in the
  code: the authorization code is never consumed on exchange (replayable for its full ten-minute
  window), the purge deletes authorizations by an expiration that is always creation + 10 minutes even
  for grants whose tokens live for weeks, the authorize endpoint alone does not check client status,
  refresh is impossible under a never-expiring policy, and the module's own domains carry values
  belonging to one installation.
- **`pxtools/modules/mcpserver.md`** — new module document for `@PXTools/@MCPServer`: a stateless
  JSON-RPC-over-POST engine where one application can publish several servers, each an endpoint plus a
  registry. Documents the tool contract and the two things about it that are easy to miss — a business
  error comes back as a tool *result* flagged as an error and not as a protocol error, and the second
  output exists so a chart re-runs the tool server-side, because figures that pass through the model
  can come back subtly wrong and nobody would notice. Known gaps include a built-in tool hard-coded in
  one natural language inside the generic engine, rate limiting that cannot emit its own
  `Retry-After`, six dead External Object methods (so the protocol version header is never validated),
  and an internal procedure link that is serialized into the JSON handed to the protocol builder —
  whether it reaches the client cannot be determined from the KB.

### Changed
- **`pxtools/20-pxtools-modules.md`** — the three tables at the foot of the index were still describing
  the product as it was before the four new modules: the instance summary listed none of them, and the
  dependency graph was missing **@SecurityProjects** as well, a gap that predates this change. All
  three were then verified row by row against the Knowledge Base — every count in the instance table
  now matches what is on disk, every module has a row in the dependency graph or a stated reason not
  to, and the two tables carry a note naming what is deliberately absent and why (@MCPServer publishes
  no screens; the base modules are not "brought in for a need"). A table that says what it omits can be
  audited; one that is merely incomplete cannot.

- **`pxtools/20-pxtools-modules.md`** — the four modules above were entirely absent from the index:
  added their catalogue sections, their rows in the inter-module dependency table, and their entries
  in "when to bring each module in". Until now a reader of the index had no way to learn that the
  product had a chat channel, an authorization server, an MCP surface or an AI abstraction at all.

- **`pxtools-start-here.md`** and **`pxtools/21-oauth-service.md`** — the entry point still said "25+
  modules" and named only four of them, so a reader arriving there could not learn that the product had
  a chat channel, an MCP surface or an AI abstraction; it now points at the catalogue as the way in and
  says that every module has its own document. And `21-oauth-service.md` — the one module promoted to a
  top-level document, which is why it was easy to write `modules/oauthservice.md` without noticing it —
  now declares itself the **integration guide** (endpoints, host hooks, configuration, import) and links
  to the module reference, which links back. Two documents about one module stay honest only while each
  says what the other is for.

## 2026-08-27

### Added
- **`pxtools/00-overview.md`** — new section *A `visibleCondition` over an editable control needs
  something to trigger the round trip*. The section gives the three `visibleConditionEvaluation` values
  with the kind of condition each fits — `Rules` (the default) and `Start` for values fixed before the
  form is drawn, `Refresh` for a control the user can change while it is open — and then makes the
  point the table alone does not: all three run **on the server**, so picking `Refresh` is only half
  the job and switching back to `Rules` does not rescue the other half. A checkbox ticked in the
  browser changes the variable on the page; if nothing goes back to the server the condition is never
  re-evaluated under any setting and the dependent control just stays hidden, with no error and
  nothing to search for. The missing piece is the **round trip**, and what causes it is a
  `<code type="ControlEvent">` on the control that changed whose body ends in `refresh`. Includes the
  event to use per control kind — `.Click` for `Check Box`, `Combo Box`, `Dynamic Combo Box` and
  `Radio Button`, `.IsValid` for `Edit` and prompt-backed fields — the `name` convention
  (`&MyVariable.Click` for a variable, `MyAttribute.Click` for an attribute), an example that
  normalizes a dependent value before refreshing, and a note on `invisibleProgrammingStyle="PXTools"`
  as the usual companion on the dependent control. It closes with the symptom worth recognising on
  sight: a field that never appears when its checkbox is ticked is almost always a missing refresh
  rather than a wrong expression — a condition that is correct and never re-evaluated looks exactly
  like a condition that is wrong
- **`pxtools/00-overview.md`** — new section *`<row>` puts controls side by side — it is not a
  wrapper*. Every tabular section already lays its children out one per line, so `<row>` has exactly
  one purpose: putting two or more controls on the same line. A row around a single control renders
  identically to the control declared on its own, which makes it a level of nesting that groups
  nothing — the same noise problem the *default values* section describes, in structural form: the
  markup announces a decision (*these belong together on one line*) where none was made, and whoever
  reads it has to open the row to find one thing inside. The section is deliberately placed in the
  overview rather than under a single pattern because the node is not a form feature: it is accepted
  by every tabular container in the UI patterns — attribute lists, tabs, columns, rectangles,
  fixed-data sections and filter areas — and the entry ships the one-liner over
  `Patterns/<Pattern>/<Pattern>Instance.xml` that lists which containers take it, so the claim can be
  checked per pattern instead of trusted. It also records what a row may contain, which is wider than
  input fields (`attribute`, `variable`, `variableReference`, `image`, `label`, `action`,
  `actionReference`, mixable in one row), and closes with the exception that keeps the rule from
  becoming dogma: a single-control row is a real decision when the row's own properties are the point
  — `responsiveSizes`, `firstElementAligned`, `columnsDependant`, `tableType`, or a
  `name`/`description` acting as a section title. What should never be written is the *bare* row that
  sets nothing

## 2026-08-21

### Added
- **`pxtools/00-overview.md`** — new section *Do not declare a property that already carries its
  default*. An instance should hold decisions and nothing else: a property written with the value it
  already has changes nothing either way, and the longer the instance grows the harder it is to see
  what was actually decided — when every filter carries `type="Equal" isRequired="False"
  allowNullValue="False"`, the one filter that is genuinely required disappears into the noise, and so
  does the real content of any diff. The section says where the defaults live — each pattern's own
  `Patterns/<Pattern>/<Pattern>Instance.xml`, where every property declares its `DefaultValue` — and
  gives a one-liner that lists them for an element before writing anything. The reason it is worth a
  section rather than a style note is the case that prompted it: `<orderAttribute ascending="True" />`,
  a line that says nothing because `true` is already the default, makes the PXWSQuery apply fail with
  an `InvalidCastException` on the order domain, while `ascending="False"` — the value that does change
  the behaviour — works and is used in production. It closes with the rule read the other way round:
  when an existing instance declares something, check the default before removing it, because a value
  that differs from the default is the author saying something
- **`pxtools/00-overview.md`** — new section *`&WindowSelf`: which kind of window the screen is running
  in*. Every generated screen receives the parameter and it is routinely treated as bookkeeping to pass
  along; it is not. It declares the kind of window the screen runs in, and two things are decided from
  it: the **`RecentLink` history**, which is kept separately per window kind so a modal browsing its own
  history does not disturb the main area behind it, and the **JavaScript PXTools injects so the window
  can size itself**. The section gives the four values with their meaning — empty for the main area,
  `MD`/`MD1`/`MD2`… for a modal opened with `Popup()`, `PU`… for a browser popup window (the old way,
  which does not hold focus and can end up lost behind the main window), `EM`… for an Embedded Page that
  becomes an `iFrame` — including the counting rule that trips people up: the first one is `MD`, never
  `MD0`, and a window that opens another of its kind increments. The reason this belongs in writing is
  the failure mode: passing the wrong value **fails silently**. Calling `SomeScreen.Popup()` with an
  empty `&WindowSelf` tells a modal it is the main area, the auto-sizing scripts are never injected, and
  the window simply comes out the wrong size — with no error, no warning, and a cause that looks nothing
  like the symptom

## 2026-08-20

### Added
- **`pxtools/modules/menus.md`** — new subsection *Pointing at the screen: `InstanceReference`, not
  the object name*, plus two warnings at the head of *Declaring and seeding*. Between them they cover
  the three ways a menu entry gets added wrong. The first is treating the menu as data: `TMnuWeb` has
  a WorkWith and can be edited by hand, which makes it look like a table to load, but the tree is
  **declared in code** and seeded from there — an option typed into the screen is missing from its
  module's `RetMenus<X>`, so it never travels to another installation and the next seeding does not
  reproduce it. The second is where the DataProvider lives: `RetMenus<X>` belongs to the
  `Personalized/` **of the module that contributes the options** — `RetMenusSecurity` under
  `@Security/`, `RetMenusOAuthService` under `@OAuthService/` — and only the sections without a module
  of their own stay in `@Menus/Personalized/`, several of them empty shells. Looking in
  `@Menus/Personalized/` alone and concluding a module has no menu leads to writing a **second**
  DataProvider with the same name in another module, which compiles and seeds the tree twice;
  `AddDefaultMenus` is the reliable catalogue of what actually gets seeded. The third is how a leaf
  names its target: `InstanceReference` with the **entity** and the node type, letting the framework
  resolve the generated object per platform, rather than `Program = RetObjectName.Udp(<Object>.Type)`,
  which ties the menu to one platform's object name and loses the responsive override. The subsection
  also records that PXWorkWith names the listing screen `Tr<Entity>` (`Ct<Entity>` is the query
  screen) and not `WW<Entity>` — searching for "WW" finds nothing and makes an existing menu
  declaration look absent

### Changed
- **The whole corpus is now written in English** — the 45 `.md` files (`README.md`,
  `pxtools-start-here.md`, the 21 pattern references under `pxtools/` and the 22 module documents
  under `pxtools/modules/`) were translated from Spanish, and so were the file and directory names
  that carried Spanish: `pxtools/modulos/` → `pxtools/modules/`,
  `12-acciones-patterns-ui.md` → `12-pattern-ui-actions.md`,
  `13-semantica-grids-webpanels.md` → `13-grid-webpanel-semantics.md`,
  `20-modulos-pxtools.md` → `20-pxtools-modules.md`,
  `30-guia-reconocimiento-patterns.md` → `30-pattern-recognition-guide.md`,
  `31-capacidades-dual-platform.md` → `31-dual-platform-capabilities.md`,
  `32-limitaciones-y-gaps.md` → `32-limitations-and-gaps.md`,
  `33-estrategia-migracion.md` → `33-migration-strategy.md`, and the module files
  (`seguridad.md` → `security.md`, `tareas-nube.md` → `cloudtasks.md`, and the rest). The
  cross-references between documents were rewritten to the new names in the same pass. What did
  **not** change is the content that is quoted rather than prose: GeneXus object, attribute, domain
  and pattern-node names stay as they are in the KB, and the Spanish literals inside code examples
  stay Spanish — translating either would turn a copyable example into one that does not compile.
  Rationale: the skills are read by AIs whose instruction-following and technical vocabulary are
  strongest in English, and the corpus is published under CC BY for an audience that is not only
  Spanish-speaking

## 2026-08-19

### Added
- **`pxtools/08-pxwstransaction.md`** — new section *El Save es un REEMPLAZO COMPLETO, no un patch*,
  under the generated `Save` operation. The generated code loads the Business Component and then
  assigns **every** attribute from the input SDT, so an attribute that does not travel in it is
  written empty rather than left alone; and in each subordinate level, after the insert-or-update of
  the items received, a `Delete <Level>` block removes the rows that did not come in the collection.
  The input SDT is the complete desired state, not a delta. The section states the consequence for
  every consumer — REST API, screen, batch task, assistant tool alike — which is that the only safe
  way to modify is Load, apply the changes over what was loaded, then Save: a `Save` assembled from
  scratch with the two or three fields somebody wanted to change empties the rest of the record and
  wipes its subordinate levels, in silence, with no error, no warning and `Succeed = True`. It closes
  with the way the data is lost without anyone asking for it — deciding which attributes to touch by
  asking whether the received value is empty confuses *"it was not sent to me"* with *"they want it
  empty"*, so absence of a field has to be distinguished from its empty value.

## 2026-08-16

### Added
- **`pxtools/06-pxwsquery.md`** — new section *How to declare the `<orders>`*. Each `<order>` becomes a
  literal `Order` clause of the generated DataProvider, so the performance rules of any `For Each`
  apply to it, and none of them were written down. Three of them, in the order they bite:
  every order must **lead with the equality-filtered attributes** — first the Layer's multi-tenant
  attribute, which the pattern filters on every query, then the instance's own `type="Equal"` filters
  (typically the parent key when the query runs over a subordinate level), and only then the attribute
  one actually wants to sort by. Second, the resulting attribute sequence must be a **prefix of an
  existing index**, verifiable in `#Tables/<Table>.Table.gxSource`; ordering by an attribute of the
  extended table — the descriptor of a foreign key — is never index-backed, so order by the foreign key
  instead, and when no index supports the order the choice is to drop it or to create a user index,
  which is a database reorganization and therefore the KB owner's call. Third, and this one only
  shows up as a failed apply: the generated enumerated domain uses **the list of attribute names as the
  `Description`** of each value, so two orders over the same attribute set — the same attribute
  ascending and descending, for instance — produce two values with the same description and the apply
  dies with `Failed processing Domain '<WSQuery…Order>' properties`.

## 2026-08-14

### Changed
- **`pxtools/01-pxworkwith.md`** — section *4.6 Where a ControlType is defined* now lists the **domain**
  as a fourth possible place, states the project convention (edit controls live in the instance, or in
  the form when the object has no instance — never on attributes or domains), and adds a subsection on
  the empty item. The rule it settles: an `(All)`, `(None)` or `(Select…)` is a need of **one screen** —
  a filter saying "do not filter" — and never a property of the data, so it belongs to the control:
  `<controlInfo controlType="Combo Box" emptyItem="True" emptyItemText="(All)" />`, in lower case,
  inside the instance. It also documents the false friend that costs the time: the domain *does* accept
  `EmptyItem` / `EmptyItemText` and the import takes it without complaint, but the combo is still
  generated with `AddEmptyItem="False"`, so nothing appears on screen and the symptom is "I set the
  property and nothing happened".
- **`pxtools/02-pxparameterrequest.md`** — new subsection on the `Subroutine` code hook. Unlike
  `Start`, `Refresh` and `Load`, which are single points in the life cycle, `Subroutine` is declared
  **once per subroutine**, the routine's name goes in the node's `name` attribute, and the CDATA
  carries only the body — the pattern writes the `Sub` and `EndSub` itself. The mistake this prevents
  is putting every routine in one node with hand-written `Sub … EndSub` inside: the pattern does not
  split them, the node ends up with an empty name (visible as an unnamed *Code Subroutine* in the
  visual editor) and none of the routines is generated.
- **`pxtools/02-pxparameterrequest.md`** — the behaviour section described a `<behaviour>` node with
  long type names (`PopupParameterRequest`, `FloatingParameterRequest`, …). Those belong to the
  pattern **definition**; an externalized instance writes the behaviour as the `type` attribute of
  `<level>` instead, and no instance in the reference knowledge base contains a `<behaviour>` node at
  all. The section now leads with the real form and the values actually observed (`Popup`,
  `Component`, `Web Panel`, `Prompt`, `Process`), because the consequence is easy to hit and hard to
  read: a level that omits `type="Popup"` still generates and still opens, it just renders without the
  frame, the title and the action bar — a form pasted onto the page rather than a dialog. Also states
  that the popup **size** is not declared there: `popupWidth`, `popupHeight` and `popupBehaviour`
  belong to the caller's action, so one form can open at different sizes from different places.

### Added
- **`pxtools/modulos/menus.md`** — section *5.1.2 The module has to be in the `SystemModules`
  catalog*. Writing the `RetMenus<X>` and adding its line to `AddDefaultMenus` is **not enough**: a
  new module must also be registered in `@System/Personalized/SaveSystemModules`, because
  `AddMenusRecursive` looks each item's `Module` up in the catalog and drops the node when it is not
  there. The consequence that makes this hard to diagnose is that `AddDefaultMenus` then issues a
  **`RollBack` of the whole run** — one undeclared module leaves *every* module of that execution
  without menus, not just its own, so the symptom is "no new menu appeared" rather than an error about
  the module. Documents that the string compared is the `Value` of the `PXToolsModules` domain (the
  qualified module name) and must match the argument of `AddSystemModule` character for character,
  plus the four-step checklist for adding a module with menus and the order the two seeds must run in.

### Changed
- **`pxtools/modulos/system.md`** — the `SaveSystemModules` entry now states that registering the
  module there is a **precondition for its menus to be seeded**, with a cross-reference to the section
  above; previously it only described the procedure as rebuilding the module catalog, which did not
  suggest that skipping it breaks something elsewhere.

## 2026-08-11

### Added
- **`pxtools/12-acciones-patterns-ui.md`** — section *5.bis Confirms*. The `confirm` **property** of
  an action only takes fixed text; naming the record in the question ("Delete client X?") requires
  the **`confirms` node**, which was undocumented. Covers `questionType="Variable"` —without it the
  expression is rendered literally— the standard `HPEXE_Confirm` dialog, and the fact that the
  confirm is invoked as a subroutine, so **two** actions are needed: the one the user sees and the
  one that does the work. Includes the recipe for replacing the built-in delete when referential
  integrity blocks it, whose three parts all have to be present or the change has no effect.

### Changed
- **`pxtools/01-pxworkwith.md`** — the `modes` subnode was described as *"special modes: Export
  Excel, Charts, Update Grid Rows"*, which is **incomplete**: it also governs Insert, Update, Delete
  and Display. It is configured with **attributes, not children**, and its full table is now
  documented. The consequence that was missing: **disabling a mode is what frees the action name**,
  so overriding `Delete` requires `Delete="false"` *and* declaring the action — with the mode enabled
  the pattern still generates its own action against the transaction. Also adds the **required order
  of the subnodes** of `selection`, which the pattern validates as a sequence, and the `confirms`
  node to the table.

## 2026-08-10

### Added
- **`pxtools/01-pxworkwith.md`** — sections *4.5 Transaction (edit form)* and *4.6 Where a
  ControlType is defined*. The `transaction/layouts/layout` node was undocumented: it defines the
  transaction form, and its `<attributes>` **replaces the whole form**, so an omitted attribute
  disappears from the screen. Section 4.6 settles where a `ControlType` belongs — pattern instance,
  WebForm, or the attribute — and why the `.gxAttribute` is the worst option: it propagates to
  **every** appearance of the attribute, and a Dynamic Combo Box in a grid column loads the entire
  foreign table **for each row**. Rule for grids: always `Edit`; to show the foreign value, define a
  **subtype of the description attribute**, leave the `Id` as `visible="False"` (still available for
  actions) and display the name. In short: combo in the edit form, name subtype in the grid.
- **`pxtools/modulos/wslayer.md`** — section *5.4 How a consumer is integrated*. The consumption
  pattern was missing: the category is **hardcoded from the domain** and the IP is obtained at the
  control point itself with `RetHTTPRemoteAddress.Udp()`, called as early as possible because it is a
  **network** control and must not depend on the request being parseable. Includes how to add a new
  category and the clarification that enabling the control requires no code change (a category with
  no rows allows everything). Adds the **`WSWhiteListId` foreign key antipattern**: a concept needs N
  rules (Accept and Deny coexisting) and a foreign key points to only one, plus the `Id` is
  autonumber and not hardcodable — the unit of the concept is the **category**, which is why the
  whole API takes it as a parameter.

### Changed
- **`pxtools/21-oauth-service.md`** — the endpoint section was **wrong** on three counts, all
  verified at runtime against a live server. (1) The real URLs were missing: a main proc with
  `CallProtocol='HTTP'` publishes as `<base>/<namespace>.<module>.a<object>` (the `a` prefix is added
  by the Java generator), while *Expose as Web Service* publishes as
  `<base>/rest/<Module>/<Object>` **respecting the module casing** — GeneXus does **not** lowercase
  REST paths, contrary to what the previous note claimed. (2) `Token` is no longer REST: it was
  migrated to main + `CallProtocol='HTTP'` to comply with RFC 6749. (3) The claim that the HTTP
  status cannot be set was false — `PXTools.APIs.SetHttpStatus` sets it via inline JAVA, and `Token`
  now returns real 400/401. Adds the exposure criterion: a contract defined by a third party (an RFC,
  a provider, a protocol) calls for main + HTTP; a contract you define yourself calls for an API
  object, the only one that provides `&RestCode`.

## 2026-08-01

### Added
- **`pxtools/modulos/menus.md`** — section *5.1.1 `Parent`: ONLY on the root node of each
  `RetMenus<X>`*. `Parent` hooks the portion of the tree contributed by the module underneath an
  existing node (typically `'Basic'`) and belongs only on the first-level items; the inner hierarchy
  comes from nesting in `Childs`. Includes the `AddMenusRecursive` fragment that proves it (`Parent`
  is read only when no parent arrives through the recursion) and the warning that `RetParentMenu`
  **creates** the menu when the name does not exist, so a misspelled `Parent` on the root node does
  not fail: it silently generates an orphan node.

## 2026-07-18

### Added
- `README.md`, `LICENSE` (CC BY 4.0) and `.gitignore`.

### Changed
- Documentation of modules, *root-legacy* domains, inter-module dependencies and the criteria for
  attributing a domain to its module.
- Genericized examples: customer object names were replaced with neutral ones.

## 2026-05-28

### Added
- Initial publication of the PXTools skills: framework overview, UI patterns (PXWorkWith,
  PXParameterRequest, PXComposer), flow (PXFlowController), API/WebServices (PXWSLayer, PXWSQuery,
  PXWSData, PXWSTransaction), data/configuration (PXOAV, PXEntityParameters, PXReportTemplate),
  per-module documentation of `@PXTools/*` and cross-cutting recognition and migration guides.

---

## How to write an entry

- Group by the date of publication to `master`, using whichever Keep a Changelog sections apply:
  **Added**, **Changed**, **Deprecated**, **Removed**, **Fixed**.
- Name the file that was touched and **what** was documented, not just that "something was
  documented".
- When an entry corrects previously incorrect documentation, say so explicitly: whoever read it
  before needs to know it changed.
- If the finding was verified against a real KB or against what the IDE emits, mention it — it
  separates what was verified from what was inferred.
