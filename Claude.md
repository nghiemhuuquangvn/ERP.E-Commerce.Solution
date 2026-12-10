# ERP E-Commerce Solution

## Project Overview

ERP E-Commerce Solution is a .NET microservices ERP platform.

Architecture:
- Microservices
- DDD
- CQRS
- Clean Architecture
- Event Driven Architecture
- Saga Partern
- Outbox Partern

Technology:
- .NET 10
- SQL Server
- RabbitMQ
- Kafka
- Elasticsearch (product search)
- Ocelot API Gateway
- Docker
- Kubernetes

## Repository Structure

src/
    services/
        IdentityService/               (5001)
        SaleOrderService/              (5002)
        PurchaseOrderService/          (5003)
        WareHouseService/              (5004)
        AccountingService/             (5005, Code: ACC)
        CRMService/                    (5006, Code: CRM)
        HRMService/                    (5007, Code: HRM)
        ProductService/                (5008, Code: PRD)
        PaymentService/                (5009, Code: PAY)
        ShippingService/               (5010, Code: SHP)
        POSService/                    (5011, Code: POS)
        PromotionService/              (5012, Code: PRM)
        NotificationService/           (5013, Code: NTF)
        ReportingService/              (5014, Code: RPT)
        SharedMasterDataService/       (5015, Code: MST)
        LoggingService/                (5016, Code: LOG)
        ChatBotService/                (5017, Code: CHB)

    Shared/                            (ERP.Shared.csproj is a zero-code umbrella; each folder
                                        below is its own ERP.Shared.* project)
        Core/                          (Domain base classes: BaseEntity, AggregateRoot, ValueObject, IDomainEvent)
        Contracts/                     (Integration event contracts: IntegrationEventBase,
                                        SettingsChanged, TenantLicenseChanged, ServiceLogEvent)
        Messaging/                     (IMessageBus, IEventHandler, OutboxMessage,
                                        OutboxEventDeserializer)
        Authorization/                 (Permissions, ModuleCodes, license middleware, user context)
        Infrastructure/                (Caching, Data (repository/tenant filter), Exceptions)
        Localization/, Middleware/, Observability/ (Kafka log sink), Extensions/,
        Security/ (AES secret protector), Versioning/
        Infrastructure/Data/           (ITenantProvider, TenantScope, ApplyTenantQueryFilters,
                                        EnforceTenantOnSave — multi-tenant isolation)

    Database/
        (Database migration scripts per service)

    Gateway/
        Ocelot.API/                    (API Gateway on port 5000)

    frontend/
        admin/                         (React 18 + TS admin back-office SPA)
        storefront/                    (Vue 3.5 + TS customer-facing web storefront)
        mobile/
            customer/                  (Expo/React Native customer app)
            staff/                     (Expo/React Native field/retail staff app)
            admin/                     (Expo/React Native ERP Admin app: Dashboard, PO, SO, HRM; module registry; one APK per tenant)

docs/
    frontend/                          (Frontend app guides: stacks, i18n, Master Data CRUD pattern)
    architecture/
        domain-map.md                  (Domain groupings: ERP Core, Supply Chain, E-Commerce, Retail, Cross-Cutting)
        port-map.md                    (Network topology & port assignments)
        service-map.md                 (Service dependency graph)
        event-catalog.md               (All 39+ integration events & their publishers/consumers)
        database-map.md                (14 database schemas & ERDs)
        dependency-map.md              (Service-to-service dependencies)
        integration-map.md             (Event flow matrix across all services)

    business/
        Identity/
        Sales/
        Purchasing/
        Warehouse/
        Accounting/
        CRM/
        HRM/
        Product/
        Payment/
        Shipping/
        POS/
        Promotion/
        Notification/
        Reporting/

deployment/
    docker/
        README.md                      (How to run the whole platform via Docker —
                                         no host-installed SQL Server needed)
        run-migrations.sh              (Applies every service's SQL migration against
                                         the "sqlserver" container; used by db-migrate; skips the
                                         PostgreSQL Manufacturing folder; SKIP_DEMO_SEED=true drops *SeedDemo*)
        Dockerfile.migrations          (CD migration images, targets sqlserver / postgres)

    (docker-compose.yml and the shared Dockerfile actually live at the repo root,
    not under deployment/docker/ — their build contexts are relative to repo root)

    k8s/
        configmap.yaml
        secrets.yaml
        deployments/                   (Deployment manifests: 17 services + gateway + frontend)
        jobs/                          (migration Jobs run by CI/CD: db-migrate, pg-migrate)

.github/                               (CI/CD, docs/deployment/ci-cd.md: svc-<service>.yml per backend
                                        service -> _dotnet-service.yml; web-admin / web-storefront ->
                                        _frontend-web.yml; mobile.yml; ci-platform.yml = architecture tests +
                                        schema drift SQL/PG on every PR; db-migrations.yml; release.yml = tag v*
                                        -> one approval -> migrations, backend, Warehouse, Manufacturing, web.
                                        Images ghcr.io/<owner>/erp-<svc>, deployed by digest. A new service needs
                                        its svc-*.yml AND a row in .github/services.json - check-services.js)
        services/                      (Kubernetes service definitions)
        statefulsets/                  (For stateful services)

tests/
    unit/                              (Unit tests per service)
    integration/                       (Integration tests per service)
    performance/                       (Load testing, stress testing)

## Service Boundaries

**Reference:** See `docs/architecture/domain-map.md` for complete domain groupings, `docs/architecture/port-map.md` for network topology, and `docs/architecture/service-map.md` for service dependency graph.

### ERP Core (Enterprise Back-Office)

#### Identity Service (Port 5001)

Responsibilities:
- Authentication (JWT-based)
- External login / SSO (Google, Microsoft, Facebook, Twitter/X) — Google/Microsoft/
  Facebook verify a client-obtained token via `IExternalAuthProvider`; Twitter/X uses
  a separate OAuth 2.0 Authorization Code + PKCE redirect flow (`TwitterOAuthService`)
  since it has no equivalent single-shot verifiable token
- Two-factor authentication (2FA) via SMS or Email, code delivered through
  NotificationService via Kafka (`identity-topic`) — never a direct/synchronous call
- Auth settings, two-tier: `SystemAuthSettings` (SuperAdmin-only master switch, all
  tenants) and `TenantAuthSettings` (per-tenant, requires the System switch to also be
  on) — each gates the external-login providers and 2FA availability/requirement
- Authorization & access control
- User management & lifecycle
- Role-based access control (RBAC)
- Permission management
- Multi-tenant support

Database: AuthDB

Published Events:
- UserCreated
- UserUpdated
- RoleAssigned
- PermissionGranted
- TwoFactorCodeGenerated (consumed only by NotificationService, to deliver the OTP)
- PasswordResetRequested, EmailConfirmationRequested (consumed only by
  NotificationService; carry single-use links — excluded from tenant webhooks)

Security invariants (2026-10-19 review — docs/business/Identity/SecurityReview-2026-10.md):
- Anonymous account creation (register, external-login auto-provisioning) is ALWAYS
  Customer — never trust a client-supplied UserType/role.
- An external login links to an existing account only when the provider verified the e-mail AND the account
  confirmed it; otherwise refuse (the owner resets the password, which confirms the e-mail) — SEC-H1, BR-EXT-05.
- `Tenancy:FallbackTenantCode` (unknown host = that tenant) is local only: Identity refuses to start with it outside
  Development unless `Tenancy:AllowFallbackTenantOutsideDevelopment=true`, and no `deployment/` manifest may set
  either (`NoTenantFallbackInDeploymentTests`) — SEC-H2.
- Sessions (S2, docs/business/Identity/Sessions.md): `SessionPolicy` decides idle timeout + absolute limit per tenant
  (back office 15 min / 12 h, customer 7 d / 30 d; tenant ≤ platform); every refresh token carries `SessionStartedAt`
  and `DeviceSessionId` through rotation (never restart a session on refresh); the access token lives idle / 3. Web apps
  get the refresh token only as the HttpOnly cookie `erp_rt` (`X-Auth-Transport: cookie`, `RefreshTokenCookie`) and
  never persist a token; mobile apps keep it in expo-secure-store, never AsyncStorage.
- Brute force (S3, docs/business/Identity/BruteForceProtection.md): a failed password or 2FA code of a known account is a
  `LoginAttempts` row with `UserId`; the per-device refusal (MaxLoginAttempts per IP) and the account threshold
  (`AccountLockThreshold` / window, temporary `User.LockFor`, never ends sessions) are computed from that history. A
  password-OK-2FA-pending sign-in is NOT a success row. At most 5 codes per account per hour. Refresh rotation and 2FA
  attempts are single atomic UPDATEs (`TryRotateAsync`, `TryConsumeAttemptAsync`) - never a tracked read-modify-write.
  A shop may require 2FA but never remove a user's own; saving auth settings re-asks the password (`ConfirmCallerAsync`).
- Revocations (S4a, docs/business/Identity/TokenRevocation.md): `IUnitOfWork.Revocations` is staged into `RevocationOutbox` in the
  SAME commit as the change and published after it; `RevocationOutboxPublisher` retries until the store has it (never dropped);
  markers carry the change time and are never lowered. Outside Development no service starts without `ConnectionStrings:Redis`
  (`TokenRevocation:AllowInMemory=true` only for a single process), and Redis always has a password (`InfrastructureSecurityTests`).
- Browser security (S4a, docs/architecture/browser-security.md): CORS only through `AddErpCors` (`Cors:AllowedOrigins`, none by
  default - never `AllowAnyOrigin` / `WithOrigins("*")`); both SPA nginx include `nginx.security-headers.conf` (CSP Report-Only
  until enforced; HSTS on the TLS ingress only).
- Secrets/tokens (reset, confirm, OTP) only leave the service via NotificationService
  events — never in an HTTP response (dev-only flag excepted, blocked outside Development).
- Every token-issuing path goes through `EnsureAccountCanAuthenticateAsync`
  (IsActive user + tenant, not administratively locked); credential/status changes call
  `ISessionService.RevokeAllForUserAsync`.
- Every change that affects what an issued token may do must reach the shared revocation
  store through `IUnitOfWork.Revocations` (published after commit): logout → `RevokeToken`;
  password, lock, deactivation, role assign/remove → `UsersChanged` (via
  `RevokeAllForUserAsync` where sessions end too); role permission edits/deletion → the role's
  holders; tenant status and license → `TenantChanged`. Every service, the Gateway and hubs
  reject revoked tokens (`ERP.Shared.Authorization.TokenRevocation`, fail-open if Redis is down).
- A shop cannot lock itself out (R91, `AdministratorGuard`): lock / deactivate of yourself or of the last administrator (active, unlocked member holding `identity:users:manage`), deleting a default role (CUSTOMER / STAFF / USER) or the last role that makes administrators, and deactivating the platform tenant are refused with a business-rule 400. Inviting an existing account (R89) loads it tracked and inserts the membership - never `Update` a detached graph with new child rows.
- Client IP comes from `RemoteIpAddress` (after `UseForwardedHeaders` with trusted
  networks and `ForwardedHeaders:TrustedHops` = the number of proxies in front, 2 in the local
  stack), never from the raw `X-Forwarded-For` header. The Gateway rate-limits sign-in / token /
  chat endpoints per client IP (`GatewayRateLimiter`).
- One-time secrets never rest in plaintext: the 2FA code and reset / confirmation links are
  encrypted in the Identity outbox (`OutboxPayloadProtector`, `SecretEnvelope` `enc:v1:`) and
  overwritten after delivery; webhook secrets are encrypted at rest. Identity and Notification
  share `Security:SettingsEncryptionKey`. 2FA enable/disable re-asks the current password.
- Swagger/OpenAPI only inside `IsDevelopment()` (`SwaggerOnlyInDevelopmentTests`).
- Outbound calls to tenant-configured URLs (webhooks) go through `WebhookUrlRules`.
- No secrets in tracked appsettings.
- **No shared token key exists** (`Jwt:Key` was removed 2026-10-21; `NoSharedTokenKeyTests`
  fails the build if it reappears). Access tokens are RS256: only IdentityService holds the
  private key (`SigningKeys:Source` — Key Vault in production, a PFX on a persistent volume
  locally); OpenIddict tokens are encrypted with a separate certificate (`EncryptionKeys`).
  Every service and the Gateway validate via `ErpJwtBearerOptions` (RS256 only) with the public
  keys from Identity's JWKS — never add a signing key or a second user-token issuer to another
  service. Only issuer `Jwt:Issuer` (login tokens) is accepted outside Identity.
  Keys, rotation: docs/business/Identity/SigningKeys.md.

Tenant & permission scope (2026-10-20):
- **Tenant = request host.** The Gateway resolves host → tenant via IdentityService
  (`ITenantDomainService`: `Tenancy:PlatformHost` → SYSTEM, `TenantDomains` row, or
  `<code>.<Tenancy:BaseDomain>`), strips client `X-Tenant-*`/`X-User-*` headers, and
  rejects a JWT whose `tenant_id` ≠ the host's tenant. Never read a tenant from a request
  body/query for authentication flows.
- **Platform vs tenant permissions** — `ERP.Shared.Authorization.PermissionScopes` is the
  single list of cross-tenant (platform) permissions. They are effective only in the
  platform tenant (`PlatformTenant.Id`), stripped from every other token
  (`EffectivePermissions.ResolveAsync` — the ONLY way to compute token permissions), and
  not grantable elsewhere (`EffectivePermissions.WhyNotGrantableAsync`: also "only grant
  what you hold" — used by role grants and API key scopes).
- No authority from role NAMES: `AuthorizePermission` checks permissions only; platform
  role codes (`PlatformRoles.IsReserved`) can't be created.
- Cross-tenant endpoints: put `[TenantRouteAccess(<platform permission>)]` on the
  controller (backed by `ITenantAccessPolicy`) — don't hand-write tenant checks.

Customer self-service (2026-10-27, docs/business/Identity/CustomerSignup.md): every tenant gets the roles CUSTOMER / STAFF / USER when it is created (`DefaultTenantRoles`; Identity 030 repaired old tenants); `POST /auth/register` takes no tenant code (the host decides), the account name is the e-mail (unique per tenant, Identity 031) and the given name is display only. The default roles hold **no permissions**: a customer-facing endpoint must use an own-resource check (`orders/my`, `orders/{id}` of their own order, payment status), never a permission. SignalR hubs read the single-use ticket from the `Authorization` header (negotiate) and `?access_token=` (transport) - `HubTokenResolver`.

Consumed Events: None

#### Accounting Service (Port 5005, Code: ACC)

Responsibilities:
- General ledger (GL) accounting
- Accounts receivable (AR)
- Accounts payable (AP)
- Journal entries & posting
- Fiscal periods & closing
- Financial reporting foundations

Database: AccountingDB

Published Events:
- InvoiceCreated
- BillApproved
- JournalEntryPosted
- FiscalPeriodClosed

Consumed Events (live, 2026-10-23): SalesOrderCreated and SalesOrderCancelled (RabbitMQ
`sales_order_events`), PurchaseOrderApproved (`purchasing-topic`), PaymentProcessed (`payment-topic`).
Warehouse `StockMovementRecordedEvent` (RabbitMQ `warehouse_exchange`, ROADMAP P1-1b) is consumed and posted from its `ValueDelta`;
POS `TransactionCreated/Voided/CashShiftClosed` (Kafka `pos-topic`, ROADMAP P1-1c) are consumed too; Payment `PaymentRefunded` (only gateway-confirmed refunds, P1-1e) and Sales `SalesOrderReturned` (RabbitMQ) too; HRM `PaySlipGenerated/Paid/Voided` (Kafka `hrm-topic`, P1-1d) too. New pay-slip event names must not contain the substring `PaySlipGenerated` (Reporting matches on it).

B01 splits trade receivables / payables into short- and long-term by the due date of the open invoices and approved bills (`MaturitySplit`, 12-month rule, capped by the ledger).
Layouts exist for two charts, chosen from the tenant's accounts (`ChartTemplates.Detect`: 111 → Vas99, 1000 + 4000 → Simple14); class 0 accounts (type OffBalance) live in the off-balance register, never in the journal; borrowings are split by the loan ledger (`MaturityLedger`) and, for a loan with `PostedToLedger`, the ledger posts the drawdown (on the loan's `ReceivingAccountId`, else the Bank key), the interest accrual (`accrue-interest`) and every repayment (keys `LoanPayable` / `InterestExpense` / `InterestPayable`; `reports/loans-reconciliation` compares it with the books); the maturity split of trade items uses the payment register (`PaymentApplications`: record every payment / refund applied to an invoice or bill with its day); a tenant's own chart is mapped to the rows of B01 / B02 / B03 and the B09 tables in `StatementAccountMappings` (`StatementMappingCatalog`, `*.WithMappings`); the notes B09 are `GetNotesQuery` (texts in `NoteTexts`, per language and fiscal year with carry-forward, every edit kept in `NoteTextRevisions`; fixed wording in `NoteStrings`, `lang=vi|en|ja|zh|fr`, PDF not for ja / zh); invoices and bills are split into net / VAT / gross in Accounting with the tenant's rate (`TenantTaxSettings`, `VatCalculator`; keys `VatOutput` / `VatInput`; `reports/vat/listing`, `reports/vat/return`) and an invoice's e-invoice goes through `IEInvoiceProvider` (sandbox provider today; VAT is locked while an e-invoice is issued, except through its replacement; adjustment e-invoices; opt-in auto-issue); invoices / bills can carry `VatLine`s (several rates, goods not subject to VAT), `SettleVatCommand` settles a period's VAT, `posting-gaps` finds documents saved without a journal entry; a loan counts its interest by schedule or actual/365 / actual/360 (`Loan.DayCountBasis`) and `LoanInterestAccrualJob` accrues to the previous month end for tenants that switched `ClosingPolicies.AutoAccrueLoanInterest` on; invoices / bills can be in a foreign currency (`ForeignCurrencyCode` / `ExchangeRate` / `ForeignAmount`, books in `TenantTaxSettings.BaseCurrencyCode`; the rate is typed and may be suggested by `IExchangeRateProvider` from MasterData's `internal/v1/exchange-rates/effective`; keys `FxGain` / `FxLoss`; `accounting/fx/revaluation` posts the unrealized difference and reverses it the next day); the order saga (`OrderFulfillmentSaga`, Sales) pushes a stuck step again after `Saga:*` timeouts and then compensates (refund + cancel + release); Shipping answers a create-shipment command with `ShipmentCreationFailed`; `DeliveryConfirmed` marks a Shipped order Delivered; a completed return (`SalesOrderReturned` with its shipped lines) is restocked by Warehouse at the order's issue cost (`MovementType.Returned`, Accounting Dr Inventory / Cr COGS) and refunded by Payment (consumers of Warehouse / Payment / Shipping retry 5 times, never requeue for ever); bank statements have lines (`BankStatementLine`, CSV import, `BankMatcher`, a statement is reconciled only at difference 0, `lines/{id}/post` books a fee / interest with `BankFee` / `BankInterestIncome`).
Statements B01 / B02 are layouts as data (`StatementLayouts`, Vas99 only, DRAFT until an accountant reviews them) evaluated by `StatementEngine`; a template test requires every Vas99 account to be on a
statement or in the documented exclusion list — extend the layout when you add accounts to the template. Reports export CSV with `format=csv`.

B03-DN (cash flow by indicator code) works the same way (`CashFlowLayouts` + `CashFlowStatementEngine`; `method=indirect` adds `IndirectCashFlowLayouts` + `IndirectCashFlowEngine`, whose operating total must reconcile with the direct one); reports export `format=csv|xlsx` from one `ReportTables` table, and B01 / B02 / B03 also `format=pdf` (`PdfWriter`, embedded Noto Sans — never rely on fonts installed in the container). Statements B01 / B02 / B03 are shown in the unit of the tenant's **report profile** (VND / thousand / million, `unit` overrides) with its company header and signatories; rounding is per row, checks use exact amounts.
The tenant's **closing policy** (`ClosingPolicies`, Monthly / YearEnd)
decides whether closing a period writes its entry or only the last period of the fiscal year does.

Reports (docs/business/Accounting/Reports.md): ledger, trial balance (opening / period / closing, roll-up) and a direct-method cash flow that classifies each cash movement by the counter-account's
`CashFlowCategory` (accounts carry `IsCash` / `CashFlowCategory`). Unresolved problems are tracked in docs/DEFERRED-ISSUES.md.

Chart of accounts and closing (docs/business/Accounting/ChartOfAccounts.md): accounts form a tree and a parent takes no postings; charts come from templates
(`ChartTemplates`: Simple14 default, Vas99 suggested — needs accountant review); a tenant with journal entries cannot switch charts (re-map the posting profile). Closing a fiscal
period writes one `PeriodClosing` entry (revenue / expenses → IncomeSummary → RetainedEarnings) and locks the period; P&L excludes those entries; reopen voids it. A hand-written
entry is voided, any posted entry is reversed. Do not cache tenant-owned data under a key without the tenant (ICacheService keys are global): a service that caches data registers `AddTenantKeyedCache()` (keys become `t:{tenant}:{key}`, no tenant = no caching; `CacheKeyTenantTests` enforces it), otherwise it does not cache (R84 / R86, 2026-11-02).

Automatic GL posting (docs/business/Accounting/AutoPosting.md):
- Business flows never name an account: they post **posting keys** (`PostingKeys`) through
  `IJournalPostingService` and the tenant's posting profile (`PostingAccountMappings`) resolves them. Add a flow by building a
  `PostingRequest` (see `PostingRules`), never by hard-coding account numbers.
- Posting is **idempotent per source document** (`JournalEntries.SourceKey` = "<SourceType>:<SourceId>", unique per tenant) and runs
  on the caller's unit of work, so document + entry + outbox commit together. A consumer handler for a posting event must stay
  idempotent too (check for the entry first, like `PaymentProcessedIntegrationEventHandler`).
- An incomplete posting profile (`PostingConfigurationException`) is logged and never blocks the document; use `TryPostAsync`.
- Journal status: 0 Draft, 1 Posted, 2 Voided (ignored by reports), 3 Reversed (counted, offset by its reversal entry). Reports
  filter on `EntryDate`. `AccountType` is 1-based (Asset 1 … Expense 5), `NormalBalance` Debit 1 / Credit 2.
- Refusals in every API are `BusinessRuleException` (HTTP 400), `DuplicateException` (409) or `EntityNotFoundException` (404). `GlobalExceptionMiddleware` also answers an `InvalidOperationException` / `ArgumentException` thrown by our own `ERP.*` code as 400 (framework ones stay 500); new code must not add such throws (`RefusalExceptionTests` ratchet, `RefusalBaseline.txt`); a missing configuration value is `ServiceMisconfiguredException` (500, the key name only in the log; R101, tested). Every service calls `app.UseErpRequestLogging()` (or `UseSerilogRequestLogging()`) before `UseGlobalExceptionHandling()` so logs show the real status (tested for all services; services without a Serilog host use `builder.AddSerilogLogging(name)`). See docs/conventions/coding-standard.md.

#### Human Resources Service (Port 5007, Code: HRM)

Responsibilities:
- Attendance tracking
- Leave request management
- Payroll processing
- Pay slip generation

Note: Employee and Department master data moved to SharedMasterDataService (Port 5015,
Code: MST) — HRM keeps a local, read-only EmployeeSnapshot projection (synced from MST's
Kafka events) so leave/payroll handlers can check employee status without a synchronous
cross-service call. Do not re-add Employee/Department entities here.

Database: HrmDB

Payroll (2026-10-26, P1-7, docs/business/HRM/Payroll.md): pay slips are calculated by `PayrollCalculator` from the employee's salary terms (`EmployeeCompensations`), dependents, worked days (attendance, unpaid leave) and the **date-effective rate set** (`PayrollRateSets` + `PitBrackets`: insurance rates and caps, deductions, tax brackets — seeded DRAFT defaults, never hard-code a rate); an employee without salary terms is skipped and listed, never given invented figures; `PaySlipGeneratedEvent` carries the insurance / income-tax split (Accounting posts 3383 / 3384 / 3389 / 3335 and the employer cost); annual leave has a per-year balance checked at submit and approve.

Published Events:
- PaySlipGenerated
- LeaveApproved
- LeaveRejected

Consumed Events:
- EmployeeHired, EmployeeTerminated, EmployeeTransferred (from SharedMasterDataService)

#### Shared Master Data Service (Port 5015, Code: MST)

Responsibilities:
- Department & position (job title) master data
- Employee master data (hire/terminate/transfer/profile — HR transactional records
  like leave/payroll stay in HRMService, referencing Employee only by Id)
- Unit of measure (UoM) reference data
- Geographic hierarchy: Country → Province → District → Ward
- Supported language reference list (admin-managed; each service's own
  Localization:SupportedCultures config is the runtime source of truth)
- Per-language translation rows (Name/Description) for its own reference entities

Database: MasterDataDB

Published Events:
- DepartmentCreated, DepartmentUpdated
- PositionCreated
- EmployeeHired, EmployeeTerminated, EmployeeTransferred
- UnitOfMeasureCreated
- CountryCreated

Consumed Events:
- UserCreated (from IdentityService — auto-creates an Employee record). The
  transport itself (Outbox → `identity-topic` → `IdentityEventConsumer`) had
  two independent serialization bugs fixed 2026-07-21 (missing
  `TypeNameHandling.All` on the publish side, wrong class-name substring
  check on the consume side) — before that fix this event silently never
  dispatched at all. Even with transport fixed, auto-creation still won't
  fire for a real user today: IdentityService's `UserRegisteredDomainEvent`/
  `UserRegisteredIntegrationEvent` never carries `IsEmployee`/
  `DefaultDepartmentId` (registration has no concept of "this new user is an
  employee, in department X" yet), and the consumer's own guard clause
  intentionally no-ops without them. Wiring that up is a product decision
  (how does a user get flagged as an employee at registration?), not
  implemented.
- LeaveApproved (from HRMService — sets the canonical Employee to OnLeave)

#### Purchase Order Service (Port 5003, Code: PO)

Responsibilities:
- Purchase order creation & management
- Supplier management
- Purchasing workflows
- PO approvals
- Receipt scheduling

Database: PurchasingDB

Procure-to-pay (2026-10-26, P1-8, docs/business/Purchasing/ProcureToPay.md): RFQs with supplier quotations (award creates a draft order); a **supplier invoice is stored and matched** against the order, the receipts, the returns and earlier invoices (`InvoiceMatcher`, per-tenant tolerances in `PurchasingSettings`, default 0 % quantity / 2 % price); only an approved invoice publishes `SupplierInvoiceApproved` and **Accounting books the bill from it** (the order approval no longer books one; price difference on `PurchasePriceVariance`); returns to vendor publish `VendorReturnShipped` (Warehouse issues the stock, movement `ReturnedToVendor`) and `VendorReturnCredited` (Accounting books the debit note and credits the order's bills). New permissions: rfq:*, supplier_invoice:* (approve_variance is separate), vendor_return:*, purchasing_settings:manage.

Published Events:
- PurchaseOrderCreated
- PurchaseOrderApproved
- ReceiptScheduled

Consumed Events:
- UserCreated

---

### Supply Chain & Product Management

#### Product Service (Port 5008, Code: PRD)

Responsibilities:
- Product catalog management
- Product variants (SKUs, colors, sizes)
- Product categories & hierarchy
- Product images & media
- Price lists & pricing strategies
- Product lifecycle (active, discontinued)

Database: ProductDB

Published Events:
- ProductCreated
- ProductUpdated
- ProductPriceChanged
- ProductDiscontinued

Consumed Events: None (upstream source)

Retail price (2026-11-03, R111, docs/business/Product/Pricing.md): a product's selling price is read from the **price lists** with one rule, `RetailPriceRules` / `IProductPriceResolver` (active + effective + not expired lists; Retail channel, else Ecommerce, never Wholesale; newest list, lowest quantity tier; discounted price wins; a product = its cheapest priced variant); `ProductDto.Price` carries it, `POST pricing/variants` writes the shop's "Default retail" list (never `Cost`), and `ProductPriceChanged` (product-level old / new price, raised on `Product` by `PriceChangeTracker`; `POST pricing/republish` re-sends it) refreshes the POS price cache. Sales and POS price every line themselves (R113, 2026-11-04, docs/business/Sales/ServerPricing.md): Sales asks `internal/v1/product-prices` (`IProductPriceClient`, fail closed) through `LinePricer` - a client price must equal the system price unless the caller holds `sales_order:price_override` (a manual price, noted on the order); POS ignores the price the till sends and uses `PosProductCache` (a product with no price is refused, never free; offline sales keep the price paid and return `PriceWarnings`). Never read an order / POS line price from a request.

#### Warehouse Service (Port 5004, Code: WH)

Responsibilities:
- Inventory management
- Stock movement tracking
- Inventory reservations
- Warehouse locations
- Stock adjustments
- Receiving & put-away

Database: WarehouseDB

Published Events:
- InventoryReserved
- StockMoved
- InventoryAdjusted
- ReceiptCompleted

Replenishment (2026-10-26, P1-9, docs/business/Warehouse/Replenishment.md): each `Inventory` has MinStock / MaxStock / SafetyStock; low stock = **available** ≤ minimum; `StockAlertEvent` (RabbitMQ) is sent once per time below the minimum, again when stock recovers (AvailableQuantity > MinStock = "no longer low"), on a policy change and by the daily `ReplenishmentScanJob`. Purchasing turns it into a proposal sized `max − (available + on order)` (on order is Purchasing's own data; order lines use the warehouse SKU as product code) and *Create orders* makes draft POs per preferred supplier (`SupplierItem.IsPreferred`) plus one RFQ for the rest. Latent risks go to DEFERRED-ISSUES §6 (risk register) in every task. Stock model after the Warehouse upgrade (W1-W6, 2026-11-09/10; ADR docs/architecture/adr-warehouse-upgrade.md, overview docs/business/Warehouse/UpgradeEpic.md): **quantities are decimal(18,6)** (events carry decimals - a new consumer reads decimal and accepts int, and consumers deploy before the Warehouse; DecimalQuantities.md); `Inventory` is the per-item total (what Sales / POS read) and `StockBalance` holds (item, warehouse, lot) - **every stock change goes through `IStockLedger`** (`NoStockMutationOutsideTheLedgerTests`), `RowVersion` conflicts answer HTTP 409 and the caller retries, the tenant default warehouse is `TenantInventorySettings.DefaultWarehouseId`, `GET inventory/{id}/balances` and `inventory/reconciliation` (StockByWarehouseAndLot.md); lots have a status (Available / QcHold / Blocked), a warehouse and a manufacture date; Product has `IsLotControlled` / `IsSerialControlled`; production movements (types 7-12: `ProductionIssue/Return/Receipt/Scrap`, `QcRelease`, `SubcontractTransfer`) go through `ProductionMovementService`, store warehouse, lot, unit cost, value and `StockDelta`, and are keyed by the reference `<doc>#<line>` (unique per tenant, product, type; replay returns the first result); Accounting books none of them until WIP posting (ProductionMovements.md); an expired lot cannot be issued (`WH_LOT_EXPIRED`); reservations have a source (`SourceType` SalesOrder / ProductionOrder, `OrderId` holds the source id): a production order holds components in ONE warehouse (`ReserveForSourceCommand`, never expires), stock leaves in pieces through `ProductionIssue` with `reservationId`, `LotPicker` is the single first-expiry-first rule (also `GET inventory/{id}/suggest-lots`), `Inventory.SellStock` needs available stock and never lowers reservations, shipments use `ConsumeReserved` (ReservationsBySource.md); **internal stock API** `internal/v1/stock/*` (`[AuthorizeInternalService("manufacturing")]`; ProductionIntegration.md): availability, suggest-lots, production reservation (release idempotent), production movements (same key + same payload = replay, other payload = 409 `WH_IDEMPOTENCY_CONFLICT` through `ConcurrencyException.ErrorCode`), lot status QcHold / Blocked; the caller passes `RequiresLot` / `RequiresSerial` (serial refused `WH_SERIAL_NOT_SUPPORTED`, lot-controlled needs a lot `WH_LOT_REQUIRED`); Manufacturing uses `IWarehouseStockClient`; DS-01 opening stock: `scripts/seed-ds01-products.js --stock` (dev / demo tenants only, books receipts); dev-only `seed/stock-cycle` plays one order (same `EnableDemoSeed` switch). Epic complete; Manufacturing Phase 3 builds on it. **W7 (2026-11-11, Manufacturing Phase 4 P4-1, SQL `Warehouse/014`; docs/business/Warehouse/ProductionIntegration.md PI-R11..PI-R14):** a lot still sits in one warehouse, but a **part** of it can move: `SubcontractTransfer` of less than the lot's remaining quantity splits off a **sub-lot** `<root>-S<n>` (`InventoryLot.ParentLotId`, same cost / expiry / status / received date, the parent's remaining and received quantity fall, only the unreserved part may leave `WH_LOT_RESERVED`; a whole-lot move is unchanged); a production movement answers `lots[]` (`StockMovementLots`, with a position: the lots a reservation issue really used, the created lot of a receipt, the new sub-lot of a split; `lotId` stays the lot named in the request) and a replay answers the same rows in the same order; `ProductionIssue` with `allowHeldLot` + the named lot + a reason may take a **QcHold** lot (rework; Blocked / expired stay refused) - **internal API only**: the user endpoint `POST movements` resets the flag (`HeldLotIssueRulesTests`); `IStockLedger.MoveBetweenWarehousesAsync` returns a `LotMove` and `SplitOff` is a ledger-only mutator. Manufacturing's `IWarehouseStockClient` reads the new fields (`AllowHeldLot`, `Lots`, `ParentLotId`); dev-only `seed/lot-cycle` and `scripts/manufacturing-live/wh-w7.js` prove them live.

Consumed Events:
- SalesOrderCreated
- PurchaseOrderCreated

#### Shipping Service (Port 5010, Code: SHP)

Responsibilities:
- Shipment creation & tracking
- Carrier integration & management
- Shipping rate calculation
- Tracking events & updates
- Manifest generation
- Delivery confirmation

Database: ShippingDB

Published Events:
- ShipmentCreated
- TrackingUpdated
- DeliveryConfirmed

Carriers (2026-10-27, P1-11, docs/business/Shipping/CarrierIntegration.md): GHTK, Viettel Post, GHN (and a J&T placeholder) sit behind `ICarrierProvider` (stateless; the shop's account is passed in); `CarrierProviderResolver` returns the provider and the CURRENT shop's account from `TenantCarrierCredentials` (encrypted with `ISecretProtector`, so ShippingService needs `Security:SettingsEncryptionKey`), refusing a carrier that is off on the platform or the shop or has an incomplete account. `CarrierBookingService` is the one place a parcel is booked: the shop's `CarrierSelectionRule`s (priority order), then every other usable carrier by cheapest quote; a refusal moves on, and when nobody accepts the saga is told with every reason (never swallowed). Carrier notifications (anonymous `POST /api/v1/shipping-webhooks/{carrier}?hash=<the shop's secret>`) go through `CarrierWebhookService`: find the shop from the tracking code → verify with that shop's secret → apply once (`CarrierWebhookLog`) through `CarrierTrackingService` (the polling `CarrierTrackingSyncJob` uses the same path). Never add a second path. A delivered parcel raises `DeliveryConfirmed`, which captures a cash-on-delivery payment. Carrier hosts come from configuration (`Carriers:*`), never from tenant input. The shop's pickup address (`TenantShippingSettings`) is required to book. The customer pays the shop's delivery fee (P1-11b, docs/business/Shipping/ShippingFee.md): Shipping owns the rule (`ShippingFeePolicy`: the first matching row of the shop's price list `ShippingFeeRules` - province × weight band, by priority - else the flat fee, then free from a threshold on the goods after the coupon), Sales asks `internal/v1/shipping-fee` when it creates the order (fail closed, the client's figure is ignored), `SalesOrder.ShippingFee` is inside the total / payment / COD cash / invoice; Accounting books the delivery part of an invoice on the posting key `ShippingRevenue` (`Invoice.ShippingNetAmount`); a return refunds the goods and the delivery fee only when the approver ticks it (`CompleteReturn(amount, refundShippingFee)`). The parcel weight comes from ProductService (`internal/v1/product-weights`), the ward from the address. Parcels and returns (P1-11d, docs/business/Shipping/ParcelsAndReturns.md): a person splits a parcel into several (`SplitShipmentCommandHandler`, all-or-nothing booking, `Shipment.ParcelNo/ParcelCount`); the order is Delivered and its COD captured with the LAST parcel (`DeliveryConfirmed.OtherParcelsPending`); approving a return (`return/approve`) makes `ReturnBookingService` book the way back at the carrier (the forward booking with the addresses swapped, `internal/v1/returns`), tracked on the same webhook / polling path, and the refund waits for `ReturnGoodsReceivedAt` when a pickup was booked. Admin Returns screen (P2-1b, docs/business/Shipping/ReturnsBackOffice.md): `GET shipments/returns`, `rebook` (the one booking path) and `cancel` (at the carrier first).

Consumed Events:
- SalesOrderApproved
- InventoryReserved
- SalesOrderCancelled (a parcel not yet collected is cancelled at the carrier)

---

### E-Commerce & Sales

#### Sales Order Service (Port 5002, Code: SO)

Responsibilities:
- Sales order creation & management
- Customer order processing
- Sales order workflows
- Order approvals
- Order status tracking
- Line item management

Database: SalesDB

Published Events:
- SalesOrderCreated
- SalesOrderApproved
- SalesOrderShipped

Consumed Events:
- UserCreated
- ProductCreated
- PromotionCreated

#### CRM Service (Port 5006, Code: CRM)

Responsibilities:
- Contact & customer management
- Lead tracking & qualification
- Sales opportunity management
- Customer support cases
- Activity logging
- Customer interaction history

Database: CrmDB

Activities (R82, 2026-11-02): `Activities.CreatedBy` is NOT NULL - `Activity.Create` sets it (the signed-in user from the controller, `SalesOrderService` for the order note, else `system`) and `CrmDbContext` fills a missing author on any new row. The `SalesOrderCreated` consumer retries a failing message 5 times (attempt header) and then drops it; it never requeues for ever. Qualifying a lead needs a linked contact and a New / Contacted lead (business-rule 400 otherwise).

Published Events:
- LeadCreated
- LeadQualified
- OpportunityWon
- CaseOpened
- CaseResolved

Consumed Events:
- UserCreated
- SalesOrderCreated
- PaymentReceived

#### Payment Service (Port 5009, Code: PAY)

Responsibilities:
- Payment transaction processing
- Payment method management
- Payment gateway integration
- Refund processing & management
- Settlement reconciliation
- Payment authorization & capture

Database: PaymentDB

Published Events:
- PaymentProcessed
- PaymentRefunded
- SettlementCreated
- PaymentFailed

Online payments (2026-10-27, P1-10, docs/business/Payment/OnlinePayments.md): VNPay, **MoMo** and **ZaloPay** sit behind `IPaymentProvider` (stateless; the shop's credentials are passed in); `PaymentProviderResolver` returns the provider and the CURRENT shop's keys from `TenantGatewayCredentials` (encrypted with `ISecretProtector`, so PaymentService needs `Security:SettingsEncryptionKey`), refusing a gateway that is off on the platform or the shop or has no keys. Every gateway message (browser return `callback/{provider}`, server `ipn/{provider}`, anonymous by design) goes through `GatewayNotificationService`: find the shop from the payment reference → verify with that shop's keys → the paid amount must equal the payment → apply idempotently. Never add a second path. **Cash on delivery**: the order saga does not wait; Payment captures the cash of each delivered parcel on `DeliveryConfirmed` (R43, docs/business/Payment/OnlinePayments.md §13: `PaymentCapture` per shipment, status `PartiallyCaptured`, `PaymentProcessed.CaptureId`; Accounting, Reporting and Notification key by the capture). The order carries `PaymentMethod`; an order cancelled before it was paid asks Payment (empty payment id + order id) to close the pending payment; money arriving for a cancelled payment is flagged, not captured. Gateways settle VND only. Payment also consumes `SalesOrderCancelled` (an order cancelled by hand closes its Pending / Authorized payment; a Captured one is never refunded by it).

Consumed Events:
- SalesOrderCreated
- InvoiceCreated

#### Promotion Service (Port 5012, Code: PRM)

Responsibilities:
- Promotion & campaign management
- Coupon creation & redemption
- Flash sale management
- Loyalty program management
- Discount rules & calculations
- Promotion eligibility

Database: PromotionDB

Published Events:
- PromotionCreated
- CouponRedeemed
- LoyaltyPointsEarned
- FlashSaleStarted

Admin back office (P2-1a, docs/business/Promotion/AdminBackOffice.md): `PUT promotions/{id}` edits a **Draft** promotion only (other status = HTTP 400), `GET promotions/{id}/coupons` lists a promotion's coupons; the Admin has Promotions, Flash sales and Loyalty pages (request enums are numeric, responses carry names).

Consumed Events:
- ProductCreated
- SalesOrderCreated

---

### Retail (Point-of-Sale)

#### POS Service (Port 5011, Code: POS)

Responsibilities:
- POS terminal management
- Retail transaction processing
- Line item management (cart)
- Cash shift management
- Register reconciliation
- Local inventory sync

Database: PosDB

Published Events:
- TransactionCreated
- CashShiftClosed
- RegisterBalanced

Admin back office (P2-1a, docs/business/POS/AdminBackOffice.md): `GET pos/transactions` and `GET pos/shifts` (paged, filtered, last day inclusive, `{items,total,page,pageSize}`), `GET pos/terminals/{id}`; the Admin has Transactions (with void), Shifts (cash difference), Z report and Terminals pages.

Consumed Events:
- ProductCreated
- PromotionCreated
- PaymentProcessed

---

### Cross-Cutting Concerns

#### Notification Service (Port 5013, Code: NTF)

Responsibilities:
- Multi-channel notification delivery (email, SMS, push)
- Notification template management
- Notification preference management
- Notification history tracking
- Channel coordination

Database: NotificationDB

Published Events: None (consumer-only service)

Consumed Events:
- UserCreated
- SalesOrderCreated
- PaymentProcessed
- EmployeeHired
- LeadQualified
- TwoFactorCodeGenerated (from IdentityService — sends the OTP via SMS or Email
  depending on the event's `Method`)
- (and all other significant domain events)

Live consumers today (verified 2026-10-20):
- `IdentityEventConsumer` — `identity-topic`: TwoFactorCodeGenerated,
  PasswordResetRequested, EmailConfirmationRequested, UserRegistered, RoleAssigned,
  PermissionGranted
- `NotificationKafkaConsumer` — `hrm-topic`, `mst-topic`, `payment-topic`,
  `purchasing-topic`, `shipping-topic`: EmployeeHired, LeaveApproved/Rejected,
  PaymentProcessed, PurchaseOrderApproved, PurchaseOrderPendingFinanceApproval,
  ShipmentCreated
- `SalesOrderRabbitMqConsumer` — RabbitMQ: SalesOrderCreated, Approved, Shipped, Delivered, Cancelled, Returned
- Since 2026-10-26 (P1-6, docs/business/Notification/CustomerNotifications.md): `NotificationKafkaConsumer` also reads `promotion-topic` (LoyaltyPointsEarned, CouponRedeemed), `crm-topic` (CaseResolved) and payment Failed / Refunded. Order, payment and shipment messages go to the e-mail kept per order (`OrderRecipients`, from `SalesOrderCreated.CustomerEmail`) - never read an e-mail from a payment or shipment event; every send uses a `DedupKey` (one message per fact); failing messages are retried 5 times then logged. Reporting reads `crm-topic` and no longer has the dead `sales-order-*` consumer; Promotion reverses points on cancel / return.

Webhooks and templates (2026-10-31, P2-1b, docs/business/Notification/WebhooksAndTemplates.md): a shop's webhook endpoints (`WebhookEndpoint`) are public-https only (`ERP.Shared.Security.WebhookUrlRules`, also checked at connect time), keep a sealed secret that an edit keeps (`clearSecret` removes it), are tested with `POST webhooks/{id}/test` and leave a 30-day delivery log (`WebhookDelivery`); `notification.sent` / `notification.failed` are the events. A shop never edits a platform template: it **overrides** it (own row, same code, wins) and deleting the copy brings the default back; a switched-off template makes the message "Skipped".

Approver notifications (2026-11-05, M5, docs/business/Notification/module-21-notification.md §11): `PurchaseOrderSubmitted` (Kafka `purchasing-topic`), `PurchaseOrderPendingFinanceApproval`, `SalesOrderSubmitted` (RabbitMQ) and `LeaveRequestSubmitted` (Kafka `hrm-topic`) tell the **holders of the deciding permission** through `ApproverNotifier` (one in-app message each, `DedupKey` per person, `EntityType/EntityId/RouteKey` link); the holders come from IdentityService `internal/v1/permissions/{code}/users` (`IApproverDirectory`, cached 60 s; `[AuthorizeInternalService("notification")]`). `PATCH notifications/read-all`; `PUT/DELETE device-tokens` (attribute-authorized, own account). Push is `FcmV1PushSender` (FCM HTTP v1), **off** unless `Fcm__ProjectId` + `Fcm__ServiceAccountPath` are set; the legacy `FcmPushSender` is gone. Add a new "waiting for you" event with `ApproverNotifier`, never a hard-coded address.

Streaming import (2026-11-06, M6, docs/architecture/streaming-import-pattern.md): products (`POST prd/.../products/import`) and employees (`POST mst/.../masterdata/employees/import`, owned by MST; the page sits in the HRM menu) take a raw `text/csv` body read row by row, answer **NDJSON** (one line per row) and publish progress on **SSE** (`GET .../import/{importId}/events`, opened first by the client). Building blocks in `src/Shared/Streaming`. **Ocelot buffers whole answers**, so the Gateway has `StreamingProxyMiddleware` (after authentication + the tenant check, before `UseOcelot`; routes in `StreamingProxy:Routes`) and nginx has regex locations without buffering: a new streaming route needs all three. `EmployeeHired.Source = "import"` means no welcome mail.

Manufacturing (2026-11-07, M0-M5, docs/business/Manufacturing/, docs/frontend/manufacturing-admin-guide.md): `ManufacturingService` (port 5018, code MFG, `src/services/ManufacturingService`) is the one service on **PostgreSQL** (`ManufacturingDB` on the host's server; schema = idempotent SQL `src/Database/Manufacturing/*.sql` applied by the compose job `pg-migrate`, EF never creates it; `xmin` is the concurrency token). Plants, production settings, item profiles, shifts / calendars with the pure `WorkingTimeCalculator`, work centers, BOMs (versions, approval, cycle check, low-level codes, explosion) and routings (operation times, lead time over the calendars, BOM / routing warnings, all-or-nothing CSV import). Refusals are `MfgRules.Fail(MfgErrors.X)` = `BusinessRuleException` with the `MFG_*` code (answered as `errorCode`); BOM and routing share `DocumentVersioning`. Other services' data (products, units, warehouses, employees) are read through fail-closed cached `internal/v1/...` clients, never a copy. Production orders, inventory movements, MRP and costing come in later phases (the Warehouse needs decimal quantities and production movements first). Admin screens: `/manufacturing/...`. Demo data DS-01: `POST .../seed/ds01` (404 unless `Manufacturing:EnableDemoSeed`, never on in production; `scripts/seed-ds01-products.js` creates the products; docs/business/Manufacturing/DemoData-DS01.md). Phase 0-2 is complete; the Warehouse upgrade epic (W0-W6) is done. **Phase 3 - production orders** (2026-11-10, docs/architecture/adr-manufacturing-phase3.md, docs/business/Manufacturing/ProductionOrders.md): P3-1 delivers `ProductionOrder` (snapshot of BOM / routing, state machine, history, scheduling backward / forward / late, `OrderNo` unique per tenant) with `api/v1/manufacturing/orders` (create, change a Draft, list, get, history; permissions `manufacturing:order:*` and the other Phase 3 codes seeded by Identity 034), an outbox -> Kafka `manufacturing-topic` and a real `IOpenOrderGuard`; stock documents follow the **pending-document pattern** (stored `Pending`, sent to the Warehouse under `<DocNo>#<line>`, `Posted` / compensated, retry job; P3-3), release / reservation **done (P3-2)** - `GET orders/{id}/availability`, `POST release|unrelease|cancel|hold|resume|change-quantity`; the order is saved with `ReservationSyncPending` and `IOrderReservationSync` (idempotent reconciler) then brings the Warehouse production reservation in line (min(need, allocatable) per material), a failure is a visible state (`reservationPending`) finished by the hosted `ReservationSyncJob`; availability for a release is read live (Warehouse unreachable = `MFG_INT_001`); unrelease/cancel only while untouched (`MFG_PO_008`), cancel/hold need a reason of the right type (`MFG_PO_009`); **P3-3 done**: stock documents (`MaterialTransaction`, one Warehouse movement per line, keys `<DocNo>#<n>` / `F` / `R`) are stored `Pending`, sent by `StockPostingService`, `Posted` only when every line is in the Warehouse (the order shows the effect then, in one save) or reversed and `Failed` on a refusal; `StockPostingRetryJob` finishes outages (claim by row version), retry / abandon by `stock-document:retry`; material issue/return = `POST orders/{id}/material-issues|material-returns` (+ `Idempotency-Key`; 201 Posted / 202 Pending; checks before storing: state, tolerance + over-issue permission and reason `MFG_MAT_002`, stock incl. own reservation `MFG_MAT_003`, lots `MFG_MAT_004/005`, return limits `MFG_MAT_006`; the reservation must be in line first `MFG_MAT_012`); a Pending document blocks unrelease/cancel; numbers MI/MR per tenant; **P3-4 done (2026-11-10, docs/business/Manufacturing/OperationsAndBackflush.md)**: time logs (`LaborTimeLog`: start / pause / resume / stop / manual entry, overlap per employee `MFG_OP_006`, operation status follows its logs) and the **operation report** (`OperationReport`, `OR` per plant: good / scrap / rework with reasons, input limit `MFG_OP_004` that counts pending reports, readiness of the next operation, completion walking down the route that closes open logs, manual complete / reopen by `operation:complete-manual`, Hold pauses running work); **backflush = a stock document of type Backflush (`BF`, per tenant) on the same engine**: the stock is checked BEFORE anything is stored (shortage = `MFG_MAT_008`, nothing stored), `BackflushCalculator` = `ROUNDUP(cumulative output x Required / OrderQty) - consumed incl. pending` (output = good + scrap, rework is not output), reserved part + free stock by first-expiry-first lots, `AllowNegativeStockOnBackflush` books a flagged line (not for lot-controlled items); the report counts only when its document is Posted (201) - an outage after the check leaves both Pending (202) for `StockPostingRetryJob`, a refusal fails document and report; `OperationsController` (`orders/{id}/operations/...`, `operation:execute`); **P3-5 done (2026-11-10, docs/business/Manufacturing/FinishedGoodsAndClosing.md)**: finished-goods **receipt** = one stock document of type Receipt (`FR`, per tenant) with *receipt* lines (`ProductionReceipt`: main product, co- / by-products, lot created by the Warehouse from the lot number, quality-hold lot in the plant's quarantine warehouse for `RequiresFqc` items, expiry from `ShelfLifeDays`) and the *material* lines of the backflush of materials no operation owns (BR-FG-05, shortage = `MFG_MAT_008` before anything is stored); limits `ReceiptLimits` (`MFG_FG_001`: min of the last operation's good output and the tolerance ceiling), lot numbers from `FgLotNumberFormat` (`LotNumberFormatter`) kept unique against the Warehouse lot list (`GET internal/v1/stock/{productId}/lots`, the Warehouse does NOT refuse duplicates) and the first receipt of an item the Warehouse never held creates its inventory record; the main product adds to `CompletedQty` and receiving all of it **auto-completes** the order (operations completed, logs closed, reservation released); `POST orders/{id}/receipts|complete|reopen|close`, `GET close-checklist`; Complete below the under-completion tolerance is a short-close (`order:short-close` + ShortClose reason, else `MFG_PO_012`; no Running operation / pending document, `MFG_PO_013`); Close needs the checklist (`CloseCondition`: logs, lots on hold, issued material settled via `SettledIssueQty` or `confirmConsumeRemaining`, pending documents) and makes the order read only (`MFG_PO_014`); a **return is accepted on a Completed order**; interim quality release `POST stock-documents/{id}/qc-release` (`qc:disposition`: transfer to the finished-goods warehouse + `QcRelease`); Warehouse deploys before Manufacturing; **P3-6 done (2026-11-10, docs/business/Manufacturing/ProductionOrderScreens.md)**: Admin screens `/manufacturing/orders` (S15: filters, late flag, progress, bulk release of up to 20 Drafts), `/manufacturing/orders/:id` (S16 tabs Overview / Materials / Operations / Finished goods / Stock documents / History; buttons by status x permission in the pure `orderActions`, reason-code dialogs, close checklist dialog), dialogs S18 issue / return (lot typed or scanned, *Suggest lots*) and S19 receipt, and `/manufacturing/stock-documents` (Pending + Failed by default, Send now / Abandon); a 202 is "saved and waiting" (banner, refresh every 5 s while pending), one `Idempotency-Key` per request body (`useIdempotencyKey`), TypeScript types checked against the real JSON by `scripts/manufacturing-live/mfg-p36-contract-check.js`; no printing / Gantt / terminal; MFG stock-document line DTO gained `ManufactureDate`. **P3-7 done - Phase 3 complete (2026-11-10, docs/business/Manufacturing/Phase3-Acceptance.md)**: TC-E2E-001 / 005 proven end to end on both tenants by `scripts/manufacturing-live/mfg-p37-e2e.js`; owner decisions in code: a plant with orders that are not Closed / Cancelled cannot be deactivated (`MFG_PLT_001`), a Backflush material cannot be issued by hand (`MFG_MAT_013`), a return on a Completed order is accepted; `PostgreSqlSchemaDriftTests` (opt-in `ERP_DRIFT_PG`) compares the Manufacturing scripts with the model; all live checks live in `scripts/manufacturing-live/` (`run-all.js --tenant glcheck|system`, about an hour per tenant; `tc-trace.js` for the test-case matrix); deploy order Warehouse, Identity script 034, `pg-migrate`, ManufacturingService, Admin. Serial-controlled items are refused (`MFG_MAT_011`). **Phase 4 - execution and quality (planned 2026-11-11, docs/architecture/adr-manufacturing-phase4.md; subcontracting is out of it, the shop-floor terminal is an Admin page):** P4-1 Warehouse W7 done (lot split, per-lot movement breakdown, held-lot issue for rework - see the Warehouse paragraph); **P4-2 done (2026-11-11, docs/business/Manufacturing/Reversals.md): reversal of operation reports and finished-goods receipts as counter-documents** - `POST orders/{id}/operation-reports/{rid}/reverse` (`operation:reverse`) and `POST orders/{id}/receipts/{docId}/reverse` (`receipt:reverse`, Identity 035); a reversal is a stock document of type Reversal (`RV`, `ReversalOfId`, lines with a `ReversalAction` Return / Scrap / Issue) on the pending-document engine, a report reversal also a second `OperationReport` row (`ReversalOfId`); checks before anything is stored (`MFG_OP_007` output used downstream, `MFG_FG_004` lot released from quality hold / not whole in the Warehouse, `MFG_REV_001` already reversed or not reversible, `MFG_REV_002` a reversal of the order waits for the Warehouse); a Completed order below its threshold is reopened by a receipt reversal, a report on a Completed order needs a reopen first; the lots the Warehouse used for a line are kept (`MaterialTransactionLineLots`, SQL 011); **P4-3 done (2026-11-11, docs/business/Manufacturing/Quality.md): inspection plans and IPQC / FQC inspections** - a plan is a **series** (plant + code) in Draft / Approved / Obsolete versions (`InspectionPlan`, `InspectionCharacteristic`; `api/v1/manufacturing/inspection-plans`; permissions `qc:plan-view|plan-manage|plan-approve|view|inspect|reinspect`, Identity 036; SQL 012 / 013); an item profile (`FqcInspectionPlanId`) and a routing / order operation (`IpqcInspectionPlanId`) point at the series and `IInspectionPlanResolver` returns the Approved version in force (none = no inspection); an FQC is created in the save that applies a Posted receipt line on hold, an IPQC with a Good report at an operation with a plan (`IQualityInspectionCreator`); values are kept per sample unit (`QualityRules`: sample size Fixed / Percent / Full, verdict = every critical passes and minor defects <= `AllowedMinorDefects`); a submit is final (`MFG_QC_002`); **FQC Pass releases the lot in the Warehouse first** (`IQuarantineRelease`, keys `Q1` / `Q2`, same as the interim release) then saves, Fail keeps it on hold with `NcrRequired`; IPQC holds the Good quantity (`IpqcHeldQty`, **net output** = Good - held is the input of the next operation); only a Failed inspection is re-inspected; a decided inspection blocks the reversal of its receipt (`MFG_FG_004`) / report (`MFG_REV_003`) and a Pending one is cancelled with it; the interim `qc-release` is refused for a line with an inspection (`MFG_QC_004`) and stays for items without a plan; a lot with a Failed FQC waits for its NCR; Admin S21 / S22 + a Quality tab; **P4-4 done (2026-11-17, docs/business/Manufacturing/NonConformanceAndRework.md): non-conformance reports and rework orders** - a failed inspection creates its NCR (`NonConformance` + `NcrDisposition`, `NCR-yymm-nnnnn` per **tenant** because it is a Warehouse key; `api/v1/manufacturing/ncrs`; permission `qc:approve-deviation`, Identity 037; SQL 014) for the whole lot in the same save; the quality manager saves Rework / Scrap / Use as is lines (sum = the quantity `MFG_NCR_001`, use as is needs the approval right `MFG_NCR_002`) and executes them one by one with Warehouse calls made before the line is marked (scrap of the held lot, a part moved as a sub-lot and released, `MFG_INT_001` = execute again); a Rework line makes a **rework order** (`OrderType Rework`, `SourceType Ncr`, no BOM - `BomId` is optional - one fixed-lot material `SourceLotId`, never reserved, issued with the Warehouse held-lot issue, received as `<root lot>-R<n>` on hold with a new FQC) and counts as executed when that order is Completed; the NCR then closes and settles the receipt line (`QcReleasedAt`); IPQC failures offer Scrap (`ApplyIpqcScrap`) and Use as is only (`MFG_NCR_003`), a manual NCR from a report is a record; a re-inspection cancels an untouched NCR (`MFG_NCR_004` once a line started); an open NCR keeps the order from closing; Admin S23, *Raise NCR*, rework badge; next P4-5 genealogy, P4-6 material requests / substitutes / unplanned material, P4-7 downtime and child orders, P4-8 terminal, P4-9 E2E-002 and acceptance.

Not subscribed yet: accounting, pos, product, warehouse topics. Don't
assume an `INotification` handler in `IntegrationEventHandlers.cs` is live until one of
the consumers above dispatches to it (pattern: parse `$type`, map to the local
integration event, `IMediator.Publish`).

#### Reporting Service (Port 5014, Code: RPT)

Responsibilities:
- Analytics & business intelligence
- Dashboard data population
- KPI calculations
- Data warehouse management
- Report generation foundations
- BI tool integration (Tableau, Power BI)

Database: ReportingDB (read-only data warehouse)

Published Events: None (consumer-only, analytics-only)

Consumed Events:
- All events from all services (denormalized into fact & dimension tables)

**Pattern:** Read-only Kafka consumer populating OLAP fact/dimension tables for BI queries.

Every fact/dimension row carries `TenantId` (written in the source event's tenant; `DimDate`
is global). The API filters per tenant automatically — **direct BI-tool queries against
ReportingDB do not**, so they must filter on `TenantId` themselves.

---

#### ChatBot Service (Port 5017, Code: CHB)

Responsibilities:
- AI chat assistant for Storefront customers (incl. anonymous guests) and Admin staff
- Answers via live tool-calling against other services' REST APIs through the Gateway,
  forwarding the caller's own JWT — never a local copy of order/product/inventory data
- Claude (paid) vs ChatGPT-free provider selection, driven entirely by the tenant's
  existing LicensePlan (see `docs/business/Identity/License.md` and
  `ERP.Shared.Authorization.ModuleCodes.ChatBotPremium`) — no new billing code
- Streams replies over its own SignalR hub (`/hubs/chat`, port 5017 directly — bypasses
  the Gateway, which doesn't reliably proxy SignalR's WebSocket upgrade). Because
  it bypasses the Gateway, `HostTenantHubFilter` resolves the tenant from the request host
  for every hub call (unknown host refused, token of another tenant refused)
- Anonymous Storefront guests belong to the tenant of the storefront host — never to a
  tenant id the client sends (`GuestTenantId` is only cross-checked)
- Escalation to a human via CRMService's existing Case API, using the caller's own JWT

Database: ChatBotDB

Published Events: None (no Outbox in this MVP — see README.md)

Consumed Events: None (answers via synchronous REST, not event consumption)

**Pattern:** The one cross-cutting service that is a synchronous REST *consumer* of its
siblings (Sales/Product/Warehouse/Shipping/Promotion/CRM) rather than an async event
consumer like Notification/Reporting.

---

#### Logging Service (Port 5016, Code: LOG)

Responsibilities:
- Centralized log management for all backend services and frontend apps
- Consumes `ServiceLogEvent` (Shared/Contracts) from Kafka `system-logs-topic` — produced
  by every service through the shared Serilog Kafka sink
  (`ERP.Shared.Extensions.LoggingExtensions` → `Observability/KafkaLogSink`)
- Client-side log ingestion: `POST /api/v1/logs/client` (anonymous, for frontend apps)
- Log search/query: `GET /api/v1/logs` (authenticated), exposed through the Gateway

Database: None (no SQL database) — logs are stored in Elasticsearch indices prefixed
`service-logs`; the originating `ServiceLogEvent.EventId` is the Elasticsearch document
`_id`, so a redelivered event overwrites rather than duplicates.

Published Events: None

Consumed Events:
- ServiceLogEvent (`system-logs-topic`, consumer group `logging-service-group`)

---

## Database Ownership

Each service owns its database exclusively. No cross-database queries allowed.

| Service | Database | Rule |
|---------|----------|------|
| IdentityService | AuthDB | Owned by Identity; others access via API only |
| SaleOrderService | SalesDB | Owned by Sales; others access via API only |
| PurchaseOrderService | PurchasingDB | Owned by Purchasing; others access via API only |
| WareHouseService | WarehouseDB | Owned by Warehouse; others access via API only |
| AccountingService | AccountingDB | Owned by Accounting; others access via API only |
| CRMService | CrmDB | Owned by CRM; others access via API only |
| HRMService | HrmDB | Owned by HRM; others access via API only |
| ProductService | ProductDB | Owned by Product; others access via API only |
| PaymentService | PaymentDB | Owned by Payment; others access via API only |
| ShippingService | ShippingDB | Owned by Shipping; others access via API only |
| POSService | PosDB | Owned by POS; others access via API only |
| PromotionService | PromotionDB | Owned by Promotion; others access via API only |
| NotificationService | NotificationDB | Owned by Notification; others access via API only |
| ReportingService | ReportingDB | Owned by Reporting; read-only via direct BI tool queries |
| SharedMasterDataService | MasterDataDB | Owned by MasterData; others access via API/events only |
| ChatBotService | ChatBotDB | Owned by ChatBot; others access via API only |
| LoggingService | Elasticsearch `service-logs*` (no SQL DB) | Owned by Logging; others write via Kafka/`/logs/client`, read via API only |

## Multi-Tenant Isolation

Every tenant-owned row belongs to exactly one tenant. Building blocks (all in `src/Shared`):
`ITenantOwned` (Core — `BaseEntity` implements it; plain POCOs opt in, e.g. Warehouse
aggregates, Reporting facts, cache tables), `ITenantScopedDbContext` /
`ApplyTenantQueryFilters` / `EnforceTenantOnSave` / `TenantScope` (Infrastructure/Data),
`AddRequestTenantProvider()` (Authorization), `ITenantEvent` + `EventTenant` (Core/Messaging).

A service's DbContext must:
- implement `ITenantScopedDbContext` (`CurrentTenantId` from an injected `ITenantProvider`)
  and the API must call `builder.Services.AddRequestTenantProvider()` — tenant comes from an
  explicit `TenantScope`, else the JWT `tenant_id`, else (anonymous requests only) the
  `X-Tenant-Id` header the Gateway sets from the request host;
- call `modelBuilder.ApplyTenantQueryFilters(this)` LAST in `OnModelCreating` — never a
  constant-valued filter (EF caches the model per process);
- call `ChangeTracker.EnforceTenantOnSave(CurrentTenantId)` in overrides of
  `SaveChanges(bool)` AND `SaveChangesAsync(bool, CancellationToken)` (every other overload
  ends there), and — in an Outbox-writing `SaveChangesAsync` — enforce and
  `EventTenant.StampFrom(entity)` BEFORE serializing events, so new rows are stamped first.

Marker interfaces:
- `IPlatformWideEntity` — `System*Settings` singletons (TenantId = empty): never filtered;
  only the platform tenant (or seed/jobs with no tenant) may modify them.
- `ISharedReferenceData` — a tenant reads the SYSTEM tenant's rows plus its own; only the
  platform tenant may change the SYSTEM rows. Used for MasterData geography, languages,
  currencies, units of measure (+ their translations) and Notification templates (a tenant
  template with the same code overrides the platform default).

Messaging and jobs (no user):
- Every event that leaves a service implements `ITenantEvent` (outbox writers stamp it).
  Consumers: `EventTenant.TryRead(json, out var tenantId)` then
  `using (TenantScope.Begin(tenantId))`; no tenant = log and skip (fail closed). When the
  event refers to the consumer's own data, that data is the authority on the tenant
  (e.g. SaleOrder's `OrderTenant`: an event naming another tenant is dropped).
- Cross-tenant jobs: find work with `IgnoreQueryFilters()` (tenant ids only), then process
  each tenant inside its own `TenantScope` and DI scope (see `ReservationExpiryProcessor`,
  `PromotionSchedulerJob`, `NotificationDispatchJob`, `SearchIndexProcessor`).
- `IgnoreQueryFilters()` only for these deliberate cross-tenant lookups (and signature-
  verified gateway callbacks resolving their payment's tenant).

Other rules:
- Business codes/numbers are unique per `(TenantId, …)` (order/quotation numbers, SKU,
  slug, warehouse/tax/coupon/carrier codes …) — never globally.
- Hubs that bypass the Gateway (`/hubs/chat`) resolve the tenant from the request host with
  `TenantHostResolver` (`AddTenantHostResolver`) — see ChatBot's `HostTenantHubFilter`; the
  SPA nginx strips client-sent `X-Tenant-*` headers on hub paths.
- Elasticsearch documents carry `TenantId`; every search filters on it.
- Never hard-code a tenant id (the SYSTEM tenant is `WellKnownTenants.Platform` /
  `PlatformTenant.Id` and only means "platform").

Rollout status (2026-10-20, PR #1, #4–#6): all 16 services are isolated. IdentityService
keeps its own explicit tenant predicates (`AuthDbContext` is the one deliberate exception).
Enforced by `tests/unit/ERP.Architecture.Tests`: `TenantIsolationArchitectureTests` (every
DbContext with tenant-owned rows is tenant-scoped), `TenantFilterCoverageTests` (every
tenant-owned entity of the real EF model is filtered), `TenantIsolationBehaviorTests`
(two-tenant read/write per service). Details: `docs/business/Identity/SecurityReview-2026-10.md`.

## API Authorization (all services)

- Every service: `AddErpJwtAuthentication` + `AddErpAuthorization()` (FallbackPolicy =
  authenticated user, so a forgotten attribute never means anonymous) and
  `MapHealthChecks("/health").AllowAnonymous()`.
- Every HTTP action declares its authorization explicitly, on the action or controller:
  `[AuthorizePermission(...)]` / `[AuthorizeAnyPermission(...)]` (a permission),
  `[AuthorizeAnyAuthenticatedUser]` (deliberately any signed-in user — e.g. own reviews,
  hub tickets; take the user id from the token, never from the body) or `[AllowAnonymous]`
  (public catalog, payment IPN/callback with signature check). A bare `[Authorize]` is not
  enough. Enforced by `tests/unit/ERP.Architecture.Tests` (`EndpointAuthorizationTests`).
- Legacy controllers that check `_userContext.HasPermission(...)` inside each action are
  listed in that test's `InActionCheckAllowlist`; migrate them to attributes (the list may
  only shrink). Never add a new controller to it.
- **Service-to-service calls** go to `internal/...` routes protected by
  `[AuthorizeInternalService("<caller>", …)]` (receiver: `AddErpServiceAuthentication`,
  `ServiceAuth:TrustedCallers`); the receiver fetches the callers' keys again before it judges a token with an unknown key id (`TrustedCallerKeys`, at most once per 2 s per caller - services restart with new ephemeral keys); the caller adds its own short-lived RS256 token with
  `AddHttpClient<…>().AddServiceToken("<target>")` and publishes `app.MapServiceJwks()`. Each
  service signs with its own key (`ServiceAuth:SigningKeys`), the token carries the request's
  tenant (no tenant → not sent). Never make an endpoint `[AllowAnonymous]` "because only another
  service calls it", never reuse a user token for a call the service makes on its own, and never
  route `/internal` in the Gateway (`InternalEndpointTests`). Acting *for* a user (ChatBot →
  Gateway) still forwards the user's JWT.
- Only nginx (and, locally, the Gateway/SPAs on 127.0.0.1) are reachable from outside;
  backend service ports are not published (`docker-compose.debug.yml` for local debugging).
  APIs and SignalR hubs are served on the tenant's own host (`/api`, `/hubs/*` proxied by
  the SPA containers) — never on a separate API host.

## Integration Rules

Services must not access another service database directly.

Allowed:
- REST API
- RabbitMQ
- Kafka
- Shared Contracts

Not Allowed:
- Cross Database Query
- Direct Table Access

## Coding Standards

Architecture:
- Clean Architecture
- TDD
- DDD
- CQRS

Application Layer:
- Use MediatR
- Use FluentValidation

Domain Layer:
- Contains business rules only

Infrastructure Layer:
- External systems
- Database access
- Message broker

API Layer:
- Controllers only

## Messaging

RabbitMQ:
- Commands
- Integration Events

Kafka:
- Event Streaming
- Analytics

Shared Contracts:
src/Shared/Contracts

### Outbox rules (every service's OutboxProcessor)

- **EventId must survive serialization.** `IntegrationEventBase.EventId`/`OccurredAt` are
  `init` properties so Newtonsoft/System.Text.Json restore the original values — never
  make them get-only again (a get-only property regenerated the Guid on every
  deserialize, which made EventId useless as a consumer dedup key). New event classes
  that don't derive from `IntegrationEventBase` must follow the same rule.
- **Resolve events with `ERP.Shared.Messaging.OutboxEventDeserializer.TryDeserialize`**,
  which uses the `$type` embedded in `Content` (writers serialize with
  `TypeNameHandling.All`). Don't resolve via `Type.GetType(message.Type)` — the `Type`
  column is inconsistent across services (bare `Name`, `FullName` or
  `AssemblyQualifiedName`); a bare name resolves to null, which used to silently drop
  every `SettingsChangedIntegrationEvent` in 9 services until 2026-10-19.
- **Poll in batches:** `.Take(OutboxEventDeserializer.DefaultBatchSize)`, and exclude
  dead-lettered rows (`Error` starting with `OutboxEventDeserializer.DeadLetterPrefix`).
- **Never set `ProcessedOnUtc` on a message that wasn't published.** Unrecoverable
  messages are dead-lettered (`MarkDeadLettered`, `LogError`) and stay in the table;
  clearing `Error` re-queues them. Publish failures keep `Error = ex.Message` and retry.
- Exception: IdentityService has its own `OutboxMessage` entity and publishes the raw
  `Content` string to `identity-topic` without deserializing (batch of 20).
- **Tenant before serialization.** Events that leave the service implement `ITenantEvent`;
  the writer calls `EnforceTenantOnSave` and `EventTenant.StampFrom(entity)` (or
  `EventTenant.Stamp(evt, CurrentTenantId)`) before `JsonConvert.SerializeObject`, so the
  payload carries `TenantId` — consumers drop events without one. See "Multi-Tenant Isolation".
- **Read event payloads with `ERP.Shared.Messaging.EventJson`**: `GuidValue` for ids (`JToken.Value<Guid>` throws
  on a GUID string and the whole message is lost) and `ArrayValue` for lists (writers use `TypeNameHandling.All`, so a
  list is `{"$type","$values":[…]}` and `as JArray` is null). `NoValueGuidConversionTests` fails the build otherwise.
- **SQL migrations must match the EF models**: after adding or changing an entity/column, run
  `LiveSchemaDriftTests` (`ERP_DRIFT_SQL`, see `docs/architecture/schema-drift-2026-10-23.md`) against a database built
  from `src/Database` — InMemory tests cannot see a missing column. New migrations are append-only and idempotent.
- Unit tests for these rules: `tests/unit/ERP.Shared.UnitTests`.

## Documentation

Architecture:
docs/architecture

Business:
docs/business

Events:
docs/architecture/event-catalog.md

Conventions:
docs/conventions

Frontend:
docs/frontend (app stacks, i18n pattern, Admin Master Data CRUD pattern, Admin HRM
CRUD pattern — read before adding a new frontend page/entity so existing
conventions are reused, not re-derived). UI colours come from role tokens generated from
docs/frontend/design-system/tokens/tokens.json (`npm run check:tokens`; no hex in app code), icons are Lucide
(docs/frontend/tokens-and-icons-guide.md). Admin pages use the component library in `admin/src/components/ui/` (Modal, FormField,
Toast, Alert, EmptyState, Button ...; docs/frontend/components-guide.md) - no inline `fixed inset-0` modal; tests: `npm test` (Vitest + axe). Migrated so far: pilot pages + all Master data pages (U3 batch 1) + all Products pages (batch 2) + all HRM pages (batch 3) + the CRM screen (batch 4) + all Inventory / Warehouse pages (batch 5) + the Settings / Identity dialogs (batch 6) + the Purchasing / purchase order pages (batch 7) + Commission plans / Payments / Shipments / System logs (batch 8) + Tax rates / Fiscal periods / Chart of accounts / Bank accounts and reconciliation (batch 9) + Journal entries / Bills / Invoices with e-invoice, missing entries and FX revaluation (batch 10: every booking step asks first) + all 25 Settings pages and the 3 sign-in pages (U3 part 2: no raw palette classes or numeric colour aliases anywhere in the Admin - `noRawColours.test.ts`); the rest
are tracked in docs/frontend/components-guide.md "Migration status". The Storefront (Vue) has its own library in `storefront/src/components/ui` (U4, Vitest + axe, same no-raw-colour rule); the three mobile apps (customer, staff, admin) have the same library in `mobile/*/components/ui` (U5, Jest + Testing Library, a parity test and the same no-raw-colour rule; verified on the web bundle, not on a device). Server messages: `lib/serverMessage.ts`.

ERP Admin mobile app (2026-11-04, docs/frontend/mobile-admin-app.md, docs/business/Mobile/AdminApp.md): `mobile/admin` is built **per tenant from one code base** (`TENANT_CODE`, default SYSTEM, + `EXPO_PUBLIC_API_URL`: the tenant is the request host; `tenant.config.js` -> package `com.erp.admin[.<code>]`); the bottom bar (Home: the modules; inside a module: its business functions, `ModuleSection`) and the side menu come from the **module registry**; lists filter by status, period (month / quarter / year / custom) and number through `useListFilters` / `ListFilters`, applied and paged by the server (`{items,totalCount}`); rows open detail screens whose actions go through `ApprovalBar` (confirm first, reason / fields, server refusal in the sheet); Sales has a credit limit list (`GET customer-sales-profiles`, checked at order approval) (`modules/index.ts`, an `ErpModule` per module, shown by the token's permissions + licensed modules, never by role name; a test fails when a module has no route or translation); sign-in is `userType 2` + two-step code, the access token stays in memory and only the refresh token is kept (expo-secure-store), one shared refresh on 401. Header = menu button + notification bell (`features/notifications`, `notifications:view`, 60 s polling) + tenant chip. Header = menu button + notification bell (`features/notifications`, `notifications:view`, 60 s polling) + tenant chip. Actions (approve / reject / cancel) always go through `ApprovalBar` (confirm first, reason required for reject / cancel). `components/ui` must stay identical to the staff app's (`test/uiParity.test.ts`).

## Claude Working Rules

When reviewing code:

1. Stay within the current service boundary.

2. Do not move business logic into Infrastructure.

3. Do not introduce cross-service database access.

4. Prefer existing Shared Contracts before creating new DTOs.

5. Reuse existing events before creating new integration events.

6. Follow repository structure.

7. Review business documentation before changing business logic.

8. Review `docs/architecture/event-catalog.md` before modifying messaging flows.

9. Before adding a new frontend page, entity, or translation, review
   `docs/frontend/` — reuse the existing i18n/Master Data CRUD patterns instead of
   creating a parallel mechanism.

10. **After every task, update the business documentation in detail, like a real business
    analyst** (owner's rule, 2026-10-24): actors, process, requirements with acceptance criteria,
    business rules, use cases (main / alternative / exception flows), data and state models,
    integrations, permissions, reports, assumptions, open issues and UAT scenarios — in the
    matching `docs/business/<Domain>/` document (baseline for Accounting:
    `docs/business/Accounting/BA-Accounting.md`, with its traceability table; other domains: `Warehouse/BA-Warehouse.md`, `POS/BA-POS.md`, `HRM/BA-Payslip-Lifecycle.md`, `Payment/BA-Refunds-and-Returns.md` (with Sales returns), `Identity/BA-Authentication-Hardening.md`). Technical notes
    (ROADMAP, PROJECT-STATUS, task.md, DEFERRED-ISSUES) come on top of it, not instead. Put this
    as the last step of every plan.

## Priority Reading Order

1. **CLAUDE.md** (This file — service boundaries, database ownership, coding standards)
   → then **docs/PROJECT-STATUS.md** (current branch state, unfinished work, deployment
   prerequisites, prioritised backlog — read before starting any task; update it at the
   end of every session)
2. **docs/architecture/domain-map.md** (Domain groupings, service clusters, event flows by domain)
3. **docs/architecture/port-map.md** (Port assignments, network topology, service discovery)
4. **docs/architecture/service-map.md** (Visual service dependency graph, communication patterns)
5. **docs/architecture/event-catalog.md** (All 39+ integration events, publishers, consumers, C# definitions)
6. **docs/architecture/database-map.md** (14 database schemas, entities per database)
7. **docs/architecture/dependency-map.md** (Complete service-to-service dependency matrix)
8. **Service README.md** (e.g., ProductService/README.md — business logic, entities, events, endpoints)
9. **docs/business/{Domain}/*.md** (Domain business documentation — workflows, rules, examples)
10. **docs/frontend/*.md** (Frontend app stacks, i18n pattern, Admin Master Data CRUD pattern, Admin HRM CRUD pattern — read before touching `src/frontend/`)
11. **Source Code** (After understanding architecture and business domain)

