<!--
SYNC IMPACT REPORT (temporary review aid: remove before committing)

Version change: none (unfilled template) → 1.0.0
Bump rationale: first ratified version.

Principles added:
- I. Training-First Simplicity
- II. Offline and Local by Default
- III. Infrastructure Behind Interfaces
- IV. Security at Every Layer (NON-NEGOTIABLE)
- V. Tested Service Rules

Sections added: Technology and Data Constraints; Development Workflow and Quality Gates; Governance
Sections removed: none

Known gaps in existing code (not changed by this amendment):
- II: Pages/_Host.cshtml and Pages/Login.cshtml load Bootstrap assets from a CDN.
- IV: CreateProjectAsync, CreateTaskAsync and AddTaskCommentAsync have no access checks.
- V: the repository has no test project.

Template resolution: resolve-template.ps1 fails (Resolve-TemplateContent is not defined in
common.ps1). The core template was used directly, with the user's approval. No overrides,
presets or extensions exist in this repository.

Deferred placeholders: none
-->

# ContosoDashboard Constitution

## Core Principles

### I. Training-First Simplicity

- Every change MUST use the simplest design that meets its specification. Speculative features
  and abstractions with no current requirement MUST NOT be added, except the infrastructure
  interfaces required by Principle III.
- Features MUST fit the existing Models, Services, Data and Pages structure. Major rewrites MUST
  NOT be bundled into feature work.
- Documentation MUST NOT describe the application as suitable for production use.
- Any security or functional shortcut taken for training purposes MUST be recorded in the
  README's Known Limitations section.

**Rationale**: The application exists to teach Spec-Driven Development. Learners need code they
can follow and limitations they can see.

### II. Offline and Local by Default

- After packages are restored, the application MUST build, start and run every feature without an
  internet connection, cloud subscription or external service.
- Runtime assets, including styles, scripts and fonts, MUST be served by the application. New
  references to external hosts MUST NOT be added.
- Cloud SDK packages used only by a future production implementation MUST NOT be added to the
  training application.

**Rationale**: Training must work in any environment, without cost or connectivity barriers.

### III. Infrastructure Behind Interfaces

- File storage and any other new infrastructure dependency MUST be accessed through an interface
  registered with dependency injection, such as `IFileStorageService`.
- Pages and business services MUST NOT depend on a concrete infrastructure implementation.
- Replacing a local implementation with a cloud one MUST NOT require changes to business logic,
  UI or database schema.
- Database access MUST go through EF Core. `ApplicationDbContext` is the accepted abstraction;
  an additional repository layer is not required.

**Rationale**: This keeps the documented Azure migration path open and teaches separation of
concerns without unnecessary layers.

### IV. Security at Every Layer (NON-NEGOTIABLE)

- Every page and endpoint that exposes application data MUST require authentication.
- Every service operation that reads or changes user-owned or project-owned data MUST take the
  requesting user's identity and verify access before returning or changing that data. Hiding a
  UI control does not count as authorization.
- The requesting user's identity MUST come from authenticated claims, never from user input.
- Specifications MUST state what each affected role (Employee, TeamLead, ProjectManager,
  Administrator) can do.
- Input MUST be validated on the server. File uploads MUST enforce a size limit and an extension
  allowlist, use generated GUID-based names, and be stored outside `wwwroot`.
- Uploaded files MUST be served only through an endpoint that performs an authorization check.
- Secrets MUST NOT be committed to the repository.

**Rationale**: Mock login is a deliberate training limitation; weak authorization is not. Layered
checks prevent insecure direct object references (IDOR).

### V. Tested Service Rules

- New or changed service business rules and authorization rules MUST have automated tests.
- Authorization tests MUST cover at least one permitted and one denied user.
- Bug fixes in service code MUST include a test that fails without the fix.
- Tests MUST run offline with `dotnet test` and MUST NOT depend on execution order.
- UI-only changes MAY be verified manually if the steps and results are recorded in the pull
  request.

**Rationale**: Service rules protect user data, so they need repeatable evidence. The first
feature that changes service rules is expected to introduce the test project.

## Technology and Data Constraints

- The application MUST remain an ASP.NET Core Blazor Server application written in C#. The target
  framework in `ContosoDashboard/ContosoDashboard.csproj` is authoritative.
- Nullable reference types MUST stay enabled.
- Database and file I/O MUST be asynchronous.
- Entity models and queries MUST work with every database provider configured in `Program.cs`.
- Primary keys MUST be integers, consistent with existing entities.
- Document categories MUST be stored as text values.
- File paths stored in the database MUST be relative and portable. Uploads MUST generate a unique
  path, save the file, then save the metadata, in that order. If saving metadata fails, the
  stored file MUST be removed.
- The database is created with `EnsureCreated()`, which does not update an existing schema. Any
  schema change MUST include database reset instructions or introduce migrations.
- Authentication MUST use the existing cookie-based mock system unless this constitution is
  amended.
- Performance targets MUST be stated as measurable values in the feature specification.

## Development Workflow and Quality Gates

1. Features MUST follow the Spec Kit order: specify, plan, tasks, implement. Ambiguities that
   affect scope, security or data MUST be resolved before planning.
2. Each plan MUST complete its Constitution Check before research and again after design.
   Violations MUST be justified in the plan's Complexity Tracking table; Principle IV violations
   MUST NOT be accepted.
3. Before merge, `dotnet build` MUST succeed without new warnings and all automated tests MUST
   pass.
4. Changes that affect setup, features, security or limitations MUST update the README in the
   same pull request.

## Governance

- This constitution takes precedence over other development practices in this repository. If
  another document conflicts with it, this constitution applies until one of them is amended.
- **Amendments**: Changes MUST be proposed in a pull request that explains the reason, the impact
  on existing work and any migration steps. The repository owner MUST approve them.
- **Versioning**: Versions follow MAJOR.MINOR.PATCH. MAJOR covers incompatible removals or
  redefinitions of principles or governance; MINOR covers new or materially expanded guidance;
  PATCH covers clarifications that do not change meaning.
- **Compliance**: Every pull request review MUST check compliance. Existing code that predates
  version 1.0.0 may remain until it is modified; modified code MUST comply, and new code MUST NOT
  copy a non-compliant pattern.
- `README.md` provides runtime development guidance.

**Version**: 1.0.0 | **Ratified**: 2026-12-23 | **Last Amended**: 2026-12-23
