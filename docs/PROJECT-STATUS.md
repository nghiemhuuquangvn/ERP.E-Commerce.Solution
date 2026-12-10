# Project Status & Handoff

> Read this right after `CLAUDE.md` when picking the work up on another machine.
> Keep it current: update it at the end of every work session (what changed, what's next).
> Last updated: **2026-10-23** (ROADMAP P0-1 first Docker run on `fix/docker-first-run`; new P0-9 schema drift; system inventory + roadmap: `docs/ROADMAP.md`).

> **2026-11-05 (branch `feat/mobile-admin-notifications`, not merged):** ROADMAP M5 - approver notifications (PO / sales order / leave submitted), record links, read-all, device tokens, FCM v1 push **off by default**; Admin app opens the record and alerts on the phone while open. Deploy prerequisites: migration `Notification/015`, the NotificationService `ServiceAuth__*` / `Identity__BaseUrl` settings and Identity's `ServiceAuth__TrustedCallers__notification` (compose done, **k8s not**, R140); real push needs the owner's Firebase files (R141). Details: `docs/business/Notification/module-21-notification.md` §11, `docs/business/Mobile/AdminApp.md` §18.

> **2026-11-06 (branch `feat/streaming-import`, not merged):** ROADMAP M6 - streaming CSV import of products and employees (HTTP streaming upload, NDJSON result, SSE progress). Deploy prerequisites: Gateway rebuilt (`StreamingProxy` in appsettings), nginx regex locations (edge `deployment/nginx/nginx.conf` bind mount -> reload; the SPA image `erp-admin` must be rebuilt), productservice, masterdataservice, notificationservice (welcome-mail skip). **k8s manifests / ingress were not updated** for the nginx streaming settings (R147). Details: `docs/architecture/streaming-import-pattern.md`.

> Business documentation (BA level) per domain: start with `docs/business/Accounting/BA-Accounting.md`; every task must update it (rule 10 in `Claude.md`).
> Open problems that were deliberately left unfixed: **docs/DEFERRED-ISSUES.md** (read it before picking the next task).

## 0. Start here (new machine / new developer)

1. `git fetch && git switch master && git pull` — all finished work is on `master` (§1).
   Branches not merged yet are listed in §1; never start from them unless told to.
2. Read, in order: `CLAUDE.md` (rules — especially "Multi-Tenant Isolation", "API
   Authorization", "Outbox rules"), this file (§7 decisions, §8 next step), then the service
   README / `docs/business/...` of whatever you touch.
3. Verify the baseline (§5). If anything is red before you change code, stop and report it.
4. Work the agreed way (§6): plan → owner approval → implement + tests + docs, one branch per
   plan, one commit per step, never push/merge without being asked. Update this file at the
   end of the session.
5. Before changing a DbContext, a consumer, a background job or an event: re-read CLAUDE.md
   "Multi-Tenant Isolation" — `tests/unit/ERP.Architecture.Tests` fails the build if a
   tenant-owned entity is not filtered, and two-tenant tests exist for every service.

## 1. Where things stand

| Branch | State | Content |
|---|---|---|
| `master` (origin) | includes PR #1–#9 | Outbox/EventId fixes + Identity hardening (`73970b5`); CRM tenant isolation (PR #1); user/role/permission isolation + tenant = request host (PR #2); service authorization phase 1 (PR #3); tenant isolation phase 2 for all services (PR #4 Shared+Sales/Payment/Accounting, PR #5 supply chain, PR #6 cross-cutting); handoff docs (PR #7); token revocation, phase 3 (PR #8); RS256/JWKS, phase 4 release 1 (PR #9) |
| `feature/service-tokens` | **not merged yet** (push/PR when the owner asks) | Service-to-service tokens (each service its own key), `/internal` endpoints, shared `Jwt:Key` removed everywhere, SaleOrder URL fix, docs (see §2) |
| `docs/system-inventory-roadmap` | **not merged yet**, branched from `feature/service-tokens` (merge after it) | Docs only: `docs/ROADMAP.md`, this file, a pointer in `ERP-Business-Analysis.md` |
| `fix/roadmap-p0` | **not merged yet**, branched from `docs/system-inventory-roadmap` (merge after it) | ROADMAP P0-2…P0-6 (see §2 2026-10-22), migration Identity `024` |

All feature branches above are merged; start new work from `origin/master`.
Verify the baseline first (§5) — everything below was green on 2026-10-20.

## 2. Completed work (newest first)

### 2026-11-18 - Security wave S4a: revocation outbox, Redis password, CORS, browser headers (`fix/security-s4a`, from master)
- **What (owner: S4 split into S4a / S4b, CSP Report-Only first):**
  - **Revocation outbox (SEC-M8):** token revocations are written to `RevocationOutbox` in the same commit as the change, published right after it and retried every 5 s by `RevocationOutboxPublisher` until Redis has them. Markers carry the change time and are never lowered. Outside Development no service starts without the shared store.
  - **Redis (SEC-M9, Redis part):** Redis requires a password (`REDIS_PASSWORD` in `.env`; k8s secret `redis-password` / `redis-connection`, moved out of the config map).
  - **CORS:** one shared policy `AddErpCors` (`Cors:AllowedOrigins`, none by default) replaces "allow any origin" in 14 services.
  - **Headers (SEC-M14):** both SPAs send nosniff / DENY / Referrer / Permissions / COOP and a Report-Only CSP; HSTS is documented for the TLS ingress.
  - **Data:** migration Identity 040. Docs: `docs/business/Identity/TokenRevocation.md`, `docs/architecture/browser-security.md`.
- **Build repair:** master did not build. Dependabot had raised the Shared packages and the .NET images to 11.0 while the services kept older pins / net10.0. S4a aligned every Microsoft.* / System.* package to 10.0.15, Confluent.Kafka to 2.16.0, OpenApi to 2.13.0, IdentityModel to 8.23.0 and Newtonsoft to 13.0.4; it put CsvHelper back to 33.0.1 and the images back to 10.0. Dependabot now ignores .NET major images (R331).
- **Proof:**
  - **Unit suites:** all 19 projects green (Architecture 96, Identity 346, Shared 156).
  - **Live check 2026-11-18** (compose plus host SQL, tenant glcheck, all backend images rebuilt):
    - `redis-cli` without a password answers `NOAUTH`, and all 19 services start without Redis or configuration errors.
    - UAT-REV-01: after sign-out, the old token gets 401 from Sales once the 5 s local cache expires (BR-REV-08). The outbox row was published 87 ms after the commit.
    - UAT-REV-02: Redis was stopped and the user changed their password. The request succeeded and the row stayed pending (attempts 3, error logged). About 12 s after Redis returned, the row was published and the old token got 401.
    - CORS: a preflight from `https://evil.example` to Sales, Product and Accounting gets no `Access-Control-Allow-Origin`.
    - Headers: Admin and Storefront send every header and `Server: nginx` without a version. This was checked by loading the snippet into the running containers, because the SPA images cannot be rebuilt (R335).
- **Open:** frontend npm majors break the SPA image build (R335, owner decision); local parallel image build breaks BuildKit (R336).
- **Deploy:**
  1. Set `REDIS_PASSWORD` (compose) / the two Redis secret keys (k8s) **before** starting the new images: services refuse to start without Redis outside Development.
  2. `db-migrate` (Identity 040).
  3. All backend images (Shared changed), admin and storefront.
- **Risks:** R331-R334. **Next:** S4b (Kafka SASL, Elasticsearch security, per-service SQL logins, NetworkPolicy).

### 2026-11-17 - CI/CD: GitHub Actions per service + web + mobile, GHCR, K8s staging / production (`ci/github-actions`, from master after S3 merged)
- **What:** one pipeline per backend service (19 `svc-*.yml` calling `_dotnet-service.yml`: build, unit tests, image with the root `Dockerfile`, Trivy, SBOM / provenance, push `ghcr.io/<owner>/erp-<svc>:sha-<commit>`, staging rollout by digest with automatic `rollout undo`), web (`web-admin` / `web-storefront` via `_frontend-web.yml`: tokens, Vitest + axe, build, image), `mobile.yml` (tokens + Jest; EAS build by hand per tenant), `ci-platform.yml` (actionlint, service-table check, Architecture + Shared tests, schema drift SQL Server and PostgreSQL on real containers), `db-migrations.yml` (migration images + K8s Jobs) and `release.yml` (tag `v*`: one approval, then migrations -> backend -> Warehouse -> Manufacturing -> web, images promoted by digest). The broken `docker-cicd.yml` is gone.
- **Script fixes:** `run-migrations.sh` no longer runs the PostgreSQL `Manufacturing` folder against SQL Server and skips `*SeedDemo*` files when `SKIP_DEMO_SEED=true` (CI and the migration image; the local compose stack is unchanged). Manifests got `imagePullSecrets: ghcr-pull`; `secrets.yaml.example` got `sql-host` / `sql-sa-password`.
- **Verified locally:** actionlint clean, kubeconform 49/49, migration image on an empty SQL Server = 16 DB with 0 SQL errors, both drift tests Passed, Architecture 93, Shared 151, Gateway 44, Identity 342, admin 479 / storefront 51 / mobile 248+76+68 tests and builds. **Not yet run on GitHub or against a real cluster.**
- **Owner set-up before deploys happen:** environments `staging`, `production`, `release-approval`, variable `K8S_DEPLOY_ENABLED=true`, `ghcr-pull` + `sql-host` / `sql-sa-password` in the cluster, a least-privilege CI ServiceAccount, branch protection (docs/deployment/ci-cd.md §10). Risks R325-R330 (admin has no ESLint config, SuperAdmin default password from Identity/001, ChatBot / Logging without tests, no integration tests in CI, Dockerfile restore cache, `apply-all.ps1` resets images).
- **Docs:** `docs/deployment/ci-cd.md` (process, rules, BA requirements CICD-01..12, UAT, runbook).

### 2026-11-17 - Security wave S3: brute force, per-tenant lockout, refresh race, user 2FA kept (`fix/security-s3`, from `fix/security-s2`)
- **What (owner decisions):**
  - **Lockout:**
    - 5 failures / 15 min from one IP refuse only that IP for that account;
    - 20 failures / 60 min from all IPs lock the account for 60 min (temporary, sessions kept, audited);
    - wrong 2FA codes count as wrong passwords; a pending-2FA sign-in no longer resets the counts;
    - the OIDC form never locks.
  - **Two-factor codes:** at most 5 per account per hour; a resend only for the newest challenge.
  - **Parallel refresh:** refresh rotation and 2FA attempts are atomic UPDATEs. A twin refresh within 10 s gets a sibling pair of the same session; later = theft.
  - **User 2FA kept:** a shop cannot switch off a user's own 2FA; saving auth settings re-asks the password (Admin dialog).
  - **Data:** migration Identity 039. Rules BR-BF-01..10 in `docs/business/Identity/BruteForceProtection.md`.
- **Proof:** Identity 342 tests (+21), Architecture 93, Admin 479 tests, tsc clean.
- **Live check (compose stack, client IPs simulated with X-Forwarded-For):**
  - 5 failures from one IP refuse that IP even with the right password, while another IP signs in;
  - 20 failures from 5 IPs lock the account ("Account is locked");
  - two parallel refreshes both 200, a replay within 10 s is 200, after the window 401 and the siblings die;
  - saving tenant auth settings without a password is 400 `ReauthenticationRequired`, with the password 200;
  - the 2FA code cap was tested by unit tests only (no 2FA test mailbox).
  - The live run found that `RefreshTokens.RevokedReason` already existed as NVARCHAR(200) since 001: it is now mapped as the enum name.
  - Test accounts `s3-check-*@example.com` (customers, SYSTEM tenant) were left behind, one locked.
- **Deploy:** `db-migrate` (Identity 039), identityservice, admin.
- **Risks:** R321-R324. **Next:** wave S4 (infrastructure: Redis / Elasticsearch / Kafka auth, per-service SQL logins, nginx headers).

### 2026-11-17 - Security wave S2: sessions (`fix/security-s2`, from `fix/security-s1`)
- **What** (owner: a back-office session ends after 15 minutes without activity; values per tenant):
  - **Session policy:** `SessionPolicy`: idle timeout + absolute limit, back office 15 min / 12 h, customer 7 d / 30 d. Tenant ≤ platform, in Admin → Settings → Authentication. The access token lives idle / 3 (5 min).
  - **Session-bound tokens:** refresh tokens carry the session start and the device session through rotation (SEC-M3); revoking a device ends it (SEC-M4).
  - **Web apps:** the refresh token is the HttpOnly cookie `erp_rt` (SEC-H3), the access token lives in memory. Idle in the Admin = no input, so background polling cannot keep a session alive; the login page explains an ended session.
  - **Mobile staff / customer apps:** expo-secure-store and refresh on 401 (SEC-M15).
  - Migration Identity 038. Rules BR-SES-01..12 in `docs/business/Identity/Sessions.md`.
- **Proof:**
  - Identity 321 tests, Architecture 93;
  - Admin 478 tests (+6), tsc clean;
  - Storefront 51 tests, vue-tsc clean;
  - Staff 68 tests, Customer 76 tests.
  - Live check (compose stack):
    - cookie set HttpOnly / SameSite=Strict, body token null, refresh window 15 min, access 300 s;
    - refresh without the header refused (CSRF), rotation and reuse detection OK, mobile body mode unchanged;
    - device revoke ends the device. It found that the revoke was never saved before (`RevokeSessionAsync` now commits, test `DeviceSessionRevokeTests`).
- **Deploy order:**
  1. `db-migrate` (Identity 038);
  2. identityservice (compose adds `Auth__RefreshCookie__AllowInsecure` for the local http stack only);
  3. admin, storefront and mobile builds together: old SPA builds expect a refresh token in the body.
- **Risks:** R317-R320. **Next:** wave S3 (brute force: M1, M2, M5, M6).

### 2026-11-17 - Security wave S1 (SEC-H1, SEC-H2, Storefront sign-out of SEC-H3; uncommitted, on `feat/manufacturing-p4-4`)
- **What:**
  - **H1:** an external sign-in no longer links to an account whose e-mail was never confirmed (401 + audit `ExternalLoginLinkRefused`), and a password reset confirms the e-mail (BR-EXT-01..06 in `docs/business/Identity/ExternalAuthAndTwoFactor.md`).
  - **H2:** IdentityService refuses to start outside Development with `Tenancy:FallbackTenantCode` unless `Tenancy:AllowFallbackTenantOutsideDevelopment=true` (`TenancyConfigurationGuard`; docker-compose sets the opt-in).
  - **H3 (part):** Storefront sign-out calls `/auth/logout`.
- **Proof:** Identity unit tests 298 green (new guard + linking + reset tests), Architecture 93 (new `NoTenantFallbackInDeploymentTests`), Storefront Vitest 49 + `vue-tsc` clean; IdentityService started in Production with a fallback and no opt-in stops with the message.
- **Behaviour change:** a customer who registered with a password, never confirmed the e-mail, and now signs in with Google must reset the password once.
- **Deploy:** rebuild `identityservice` (compose file changed: new env line) and the storefront image. **Next:** wave S2 (sessions), after the owner's decisions on the absolute session lifetime.

### 2026-11-17 - Security architecture review 2026-11 (docs only, on `feat/manufacturing-p4-4`)
- **What:** a fresh review of authentication, authorization, roles / permissions, tenant isolation, service-to-service calls, the web SPAs and the mobile apps, per tenant and per user: `docs/business/Identity/SecurityReview-2026-11.md` (actors, architecture, findings SEC-H1..H3 / M1..M16 / L1..L16 with evidence and acceptance criteria, risk matrix, UAT-SEC-01..14, reconciliation with the 2026-10 review). No Critical finding. **High:** H1 account pre-hijack through Google linking, H2 unknown host = SYSTEM in the compose stack, H3 tokens in `localStorage` + Storefront logout without server call.
- **Risk register:** R297-R316 in DEFERRED-ISSUES §6.
- **Next (owner approves each wave):** S1 (H2, H1, Storefront logout) -> S2 sessions (cookie refresh token, absolute lifetime, session-bound tokens) -> S3 brute force -> S4 infrastructure (Redis / ES / Kafka auth, per-service SQL logins, nginx headers, mobile SecureStore) -> S5 structure (allowlist, ticket-only hubs, API keys, custom domains, token size). Owner decisions open: absolute session lifetime, mandatory e-mail confirmation, may a tenant lower the password policy.

### 2026-11-17 - Manufacturing Phase 4 P4-4: non-conformance reports, dispositions and rework orders (`feat/manufacturing-p4-4`, from master)
- **What:** BR-NCR-01..04, BR-RW-01..03 (T4.10, T4.11, TC-NCR-001..007, TC-RW-001..004, closes R279): a failed inspection creates its NCR in the same save; the quality manager splits the quantity into Rework / Scrap / Use as is lines (sum = the lot, use as is needs `qc:approve-deviation`) and executes them (Scrap = scrap of the held lot, Use as is = a part moves to finished goods as a sub-lot and is released, Rework = a **rework order** with no BOM whose one material is the held lot, received as `<lot>-R<n>` on hold with a new FQC); the NCR closes with its last line and settles the lot; in-process failures offer Scrap / Use as is; a manual NCR from a report is a record; a re-inspection cancels an untouched NCR. Admin S23, Quality tab, *Raise NCR*, the fixed lot in the issue dialog. Identity 037, SQL 014.
- **Owner answers:** FQC full, IPQC only Scrap + Use as is, a manual NCR is record only.
- **Proof:** Manufacturing tests 760 -> 793, Architecture 92 (PostgreSQL drift clean), Admin 459 -> 472; `mfg-p44.js` ALL OK on glcheck and SYSTEM; contract check extended.
- **Docs:** `NonConformanceAndRework.md` (new), ADR Phase 4 section 7, mapping, event-catalog, database-map, `Quality.md`, `Reversals.md`, `FinishedGoodsAndClosing.md`, DEFERRED-ISSUES (R279 closed, R287-R296). **Deploy order:** `pg-migrate` (014), `db-migrate` (Identity 037), ManufacturingService, Admin (no Warehouse change). **Next:** P4-5 (genealogy) after the owner's OK.

### 2026-11-11 - Manufacturing Phase 4 P4-3: inspection plans and IPQC / FQC inspections (`feat/manufacturing-p4-3`, from the unmerged P4-2; two commits)
- **What:** BR-QC-01..06 (T4.8, T4.9, TC-QC-001..015, closes R244 for items with a plan): versioned plan series with pointers on the item profile and the routing operation; an FQC for every received lot on hold and an IPQC for every Good report of an operation with a plan, created in the save that applies their source; per-sample-unit values, sample size and verdict in `QualityRules`; FQC Pass releases the lot in the Warehouse before the result is saved, Fail keeps it on hold (`NcrRequired`); IPQC holds the Good quantity so the next operation takes only what passed; re-inspection of a Failed inspection; reversal rules (`MFG_FG_004`, `MFG_REV_003`); the interim release is refused for an inspected line (`MFG_QC_004`). Admin S21 / S22, a Quality tab, plan pickers. Identity 036, SQL 012 / 013.
- **Owner answers:** only a Failed inspection is re-inspected; a lot with a Failed FQC stays on hold until P4-4.
- **Proof:** Manufacturing tests 690 -> 760, Architecture 91 (PostgreSQL drift clean), Admin 438 -> 459; `mfg-p43.js` ALL OK on glcheck and SYSTEM (plans, FQC pass / fail / re-inspect / minor defects, reversal rules, Warehouse outage, IPQC TC-QC-014 / 015); contract check extended.
- **Docs:** `Quality.md` (new), ADR Phase 4 section 6, mapping, event-catalog, database-map, DEFERRED-ISSUES (R244 closed for plan items, R279-R286). **Deploy order:** `pg-migrate` (012, 013), `db-migrate` (Identity 036), ManufacturingService, Admin (no Warehouse change). **Next:** P4-4 (NCR and rework) after the owner's OK.

### 2026-11-11 - Manufacturing Phase 4 P4-2: reversal of operation reports and finished-goods receipts (`feat/manufacturing-p4-2`, from the unmerged P4-1)
- **What:** BR-OP-07 / BR-FG-07 (T4.2, TC-REV-001..007, closes R246) as counter-documents: a Reversal stock document (`RV`, lines Return / Scrap / Issue) on the pending-document engine; a report reversal is also a second `OperationReport`; effects (operation back to Ready, next operation back to Pending, completed order reopened) are pure aggregate methods; checks before anything is stored; one reversal in flight per order (`MFG_REV_002`). The lots the Warehouse used for a line are now kept (`MaterialTransactionLineLots`, SQL 011). Permissions `operation:reverse` / `receipt:reverse` (Identity 035). Admin: *Reverse report* / *Reverse receipt* with reason dialogs.
- **Owner answers:** a receipt whose lot was released by the interim quality release is not reversible (`MFG_FG_004`); a report on a Completed order needs the order reopened first.
- **Proof:** Manufacturing tests 654 -> 690, Architecture 89 (PostgreSQL drift clean: 32 tables), Admin 424 -> 438; `mfg-p42.js` ALL OK on glcheck and SYSTEM (TC-REV-001..007, exactly-once after a Warehouse outage, 403, reconciliation); contract check extended; regression subset (p33, p34, p35, contract, p37, wh-w5, wh-w7, p42): see the closing report.
- **Docs:** `Reversals.md` (new), ADR Phase 4 section 5, mapping, event-catalog, database-map, DEFERRED-ISSUES (R246 closed, R273-R278). **Deploy order:** `pg-migrate`, `db-migrate` (Identity 035), ManufacturingService, Admin (no Warehouse change). **Next:** P4-3 (inspection plans, IPQC / FQC) after the owner's OK.

### 2026-11-11 - Manufacturing Phase 4 P4-1: Warehouse W7 - lot split, per-lot movement breakdown, held-lot issue (`feat/manufacturing-p4-1`, from master after P3-7 merged)
- **Phase 4 plan** approved (`docs/architecture/adr-manufacturing-phase4.md`; subcontracting out, terminal = Admin page, 9 milestones). **P4-1 is the Warehouse prerequisite** of genealogy, NCR dispositions and rework.
- **Lot split:** a partial `SubcontractTransfer` of a lot creates a sub-lot `<root>-S<n>` (`InventoryLot.ParentLotId`; cost, expiry, status, received date copied; the parent's remaining and received quantity fall; only the unreserved part may leave, `WH_LOT_RESERVED`; whole-lot move unchanged). **Per-lot breakdown:** `StockMovementLots` (with a position) and `lots[]` in the movement answer, history and replay (`lotId` stays the lot named in the request). **Held lot:** `ProductionIssue` + `allowHeldLot` + named QcHold lot + reason - internal API only; the public `POST movements` resets the flag (`HeldLotIssueRulesTests`). SQL `Warehouse/014`. Manufacturing client reads the new fields; dev-only `seed/lot-cycle`.
- **Proof:** Warehouse tests 134 -> 159, Manufacturing 648 -> 654, Architecture 87 -> 89, Shared 151; `LiveSchemaDriftTests` clean; `scripts/manufacturing-live/wh-w7.js` ALL OK on glcheck and SYSTEM (split, replay, release of the sub-lot alone, user endpoint refused with the flag, rework issue with the flag, multi-lot breakdown, reconciliation clean); regression `wh-w3`, `wh-w5`, `wh-w6`, `mfg-p35`, `mfg-p37-e2e` ALL OK on both tenants. Found live: the replayed rows came back in another order (fixed with a `Position`).
- **Deploy order:** SQL 014, Warehouse, ManufacturingService. **Docs:** `ProductionIntegration.md` (PI-13..15, PI-R11..14, UC-6..8, UAT 10), `StockByWarehouseAndLot.md`, `ProductionMovements.md`, ADR W7, `adr-manufacturing-phase4.md` (new), database-map, mapping, README, CLAUDE.md. **Risks:** R266-R272. **Next:** P4-2 (reversal of operation reports and receipts) after the owner's OK.

### 2026-11-10 - Manufacturing Phase 3 P3-7: end-to-end proof, owner decisions, PostgreSQL drift test, wrap-up (`feat/manufacturing-p3-7`, from master after P3-6) - **PHASE 3 COMPLETE**
- **E2E:** `scripts/manufacturing-live/mfg-p37-e2e.js` plays TC-E2E-001 (MO-A 100: release with the CHAN shortage, manual child order, issues with first-expiry-first paint, op10 Good 98 Scrap 2 -> screws **1 600**, cartons **98**, foam **196**, receipt 98 on quality hold, quality release **+98**, Complete at 98, return on the Completed order, close with carry-over) and TC-E2E-005 (hold, resume, change to 120, **Completed at 120**), 50 parallel order numbers (TC-GEN-006), TC-GEN-002 / 005, TC-ITM-001, TC-SEC-002 / 003: ALL OK on glcheck and SYSTEM, Warehouse side asserted, reconciliation clean.
- **Owner decisions in code:** R219 (`MFG_PLT_001`: a plant with unfinished orders cannot be deactivated), R234 (`MFG_MAT_013`: no manual issue of a Backflush material; Admin hides those lines), R245 (return on Completed accepted). ZZ-* data kept.
- **Proof tooling:** `PostgreSqlSchemaDriftTests` (opt-in `ERP_DRIFT_PG`: scripts applied twice, 31 tables / 599 columns, no drift - R161 closed); `scripts/manufacturing-live/` (all live checks in the repo, `run-all.js`, `tc-trace.js`); all 101 P1 cases of the M1 groups cited by a test (`Phase3-Acceptance.md`).
- **Tests:** Manufacturing 648, Warehouse 134, Architecture 87, Shared 151, Admin 424. Regression `run-all.js`: see `Phase3-Acceptance.md` section 6.
- **Docs:** `Phase3-Acceptance.md` (new: delivery, proof, M1 check, deviations, defects, deployment, matrix, UAT, data left behind), ADR "Phase 3 as built", database-map (ManufacturingDB), mapping, BA addenda, consolidated open list, R261-R265. **Next:** Phase 4 (execution and quality) needs its own master plan after the owner's OK.

### 2026-11-10 - Manufacturing Phase 3 P3-6: Admin screens for production orders (`feat/manufacturing-p3-6`, from the unmerged P3-5)
- **Screens:** `/manufacturing/orders` (S15 list with filters, late flag, progress, bulk release), `/manufacturing/orders/:id` (S16 tabs: overview, materials with availability panel, operations with time logs and report dialog, finished goods with receipts and interim quality release, stock documents with Send now / Abandon, history), dialogs S18 issue / return (lot typed or scanned, suggest lots, over-issue reason on demand), S19 receipt, close checklist, reason-code dialogs, and `/manufacturing/stock-documents` (Pending + Failed by default). Buttons follow status x permission through the pure `orderActions` (TC-UI-001); a 202 is shown as "saved and waiting" with a 5 s refresh while pending; one Idempotency-Key per request body. Backend: only `ManufactureDate` added to the stock-document line DTO. No SQL, no new endpoint. No printing, Gantt, material requests or terminal (owner decision).
- **Tests:** Admin Vitest 423 (52 new: `orderActions` table test, list / detail / dialogs / documents / operations pages with axe), `tsc -b`, `check:tokens`; Manufacturing 637, Architecture 84. **Live (glcheck and SYSTEM, `mfg-p36.js`, fresh DS-01 set):** ALL OK - the contract script checks every key of the 77 TypeScript interfaces and the enum unions of `mfg.api.ts` against the real answers of every call the screens make (create / list / availability / release / suggest-lots / issue + idempotency / return / time logs / report / receipt / qc-release / close-checklist / close / hold / resume / change quantity / unrelease / cancel / short close / reopen), the **Warehouse-stopped path** (issue refused 400 MFG_INT_001, receipt 202 Pending, order counts it, abandon, job posts the other once) and 403 for 14 calls. Admin and Manufacturing images rebuilt and deployed; bundle grep finds the routes and keys. **Not done:** a browser run (R251), ESLint (not configured, R259).
- **Docs:** `ProductionOrderScreens.md` (new), `manufacturing-admin-guide.md`, cross references in the four Phase 3 BA documents, mapping, CLAUDE.md. **Risks:** R251-R260. **Next:** P3-7 (E2E + wrap-up) after the owner's OK.

### 2026-11-10 - Manufacturing Phase 3 P3-5: finished goods, complete / short-close / reopen / close (`feat/manufacturing-p3-5`, from the unmerged P3-4)
- **Receipt:** one stock document of type Receipt (`FR`) with receipt lines (main product, co- / by-products, lot by number or generated, quality-hold lot in the quarantine warehouse for final-inspection items, expiry from shelf life) and the backflush of materials no operation owns; limits `MFG_FG_001`; auto-complete; reversal of a refused line (scrap of the created lot). **Complete / short-close / reopen / close** with the close checklist and `SettledIssueQty`; returns allowed on a Completed order; interim quality release (`stock-documents/{id}/qc-release`). SQL `Manufacturing/010`. **Warehouse:** new read `GET internal/v1/stock/{productId}/lots`; the first `ProductionReceipt` of a never-held item creates its inventory record (name / SKU in the movement) - **deploy the Warehouse first**.
- **Tests:** Manufacturing 637 (48 new: lot formatter, limits, receipts, unbound backflush, engine outage / refusal / reversal, quality release, complete / short-close / reopen / close, persistence), Warehouse 134 (2 new), Architecture 84, Shared 151. **Live (glcheck and SYSTEM, `mfg-p35.js`, fresh DS-01 set):** ALL OK - TC-FG-001/002/005/006/010/011, TC-PO-029/031/032/034/036/037/038/039, lots on hold and released, short-close and reopen, close with confirmation, **Warehouse stopped: a plain receipt answers 202 and is posted once, the order cannot be completed meanwhile, a lot receipt is refused MFG_INT_001**, 403 without permission. Regression ALL OK: `mfg-p34` (SYSTEM), `mfg-p33` (glcheck), `mfg-p32` (SYSTEM), `mfg-p31`, `mfg-m4/m5/m6`, `wh-w3`, `wh-w5`, `wh-w6` (glcheck); logs show only expected 400s and the deliberate Warehouse stop.
- **Docs:** `FinishedGoodsAndClosing.md`, ADR addendum, mapping, event-catalog, service / dependency maps, ProductionIntegration, CLAUDE.md. **Risks:** R241-R250. **Next:** P3-6 (Admin screens S15 / S16 / S18 / S19) after the owner's OK.

### 2026-11-10 - Manufacturing Phase 3 P3-4: operations + backflush (`feat/manufacturing-p3-4`, from the unmerged P3-3)
- **Operations:** `LaborTimeLog` (start / pause / resume / stop / manual entry, overlap per employee, the operation status follows its logs), `OperationReport` (good / scrap / rework with reasons, input limit counting pending reports, next operation Ready, completion walking down the route and closing open logs, manual complete / reopen), Hold pauses running work. **Backflush:** a stock document of type Backflush (`BF`) on the P3-3 engine; the stock is checked before anything is stored (`MFG_MAT_008`); `BackflushCalculator` on the cumulative output; the report counts only when its document is Posted (201; outage after the check = 202 Pending for the retry job; a refusal fails document and report); `AllowNegativeStockOnBackflush` books a flagged line. `OperationsController` (`orders/{id}/operations/...`). SQL `Manufacturing/009` (applied twice).
- **Tests:** Manufacturing 589 (66 new: backflush calculator, input rules, time logs, execution, backflush posting incl. shortage / negative / FEFO / outage / refusal / abandon, persistence + outbox), Architecture 84, Shared 151. **Live (glcheck and SYSTEM, `mfg-p34.js`, fresh DS-01 set):** ALL OK - TC-OP-001/002/003/004/005/006/008/010/012/014/016/017, TC-BF-001/002/003/005/006, idempotency, hold pauses logs, phantom kit on operation 30, **Warehouse stopped: a report with backflush is refused MFG_INT_001 and nothing is stored; a report without backflush and the time logs work**, 403 without permission. Regression ALL OK: `mfg-p33` (SYSTEM + glcheck), `mfg-p32` (SYSTEM), `mfg-p31`, `mfg-m4/m5/m6`, `wh-w5` (glcheck); service log has only the expected 400 refusals and the connection errors of the deliberate Warehouse stop.
- **Docs:** `OperationsAndBackflush.md`, ADR addendum, mapping, event-catalog, service / dependency maps, ProductionIntegration, CLAUDE.md. **Risks:** R233-R240. **Next:** P3-5 (finished goods + complete / close, receipt trigger of backflush) after the owner's OK.

### 2026-11-10 - Manufacturing Phase 3 P3-3: stock-document engine + material issue / return (`feat/manufacturing-p3-3`, unmerged)
- **Engine:** `MaterialTransaction` / lines (one Warehouse movement per line, keys `<DocNo>#<n>`, free part `F`, reversal `R`), `StockPostingService` (forward, refusal -> reversal, transient -> Pending; effect on the order only when all lines are Posted, in one save with the event and a reservation-sync flag), `StockPostingRetryJob` (10 s, cross-tenant, claim by row version), retry / abandon, `Idempotency-Key`, guard (a Pending document blocks unrelease / cancel). **Issue / return:** validate first (state, tolerance + over-issue permission and reason, stock incl. the order's reservation, lots, return limits and cost), split into reserved / free lines, first issue starts the order; endpoints under `orders/{id}/material-issues|material-returns|stock-documents` and `stock-documents` (201 Posted / 202 Pending). SQL `Manufacturing/008` (applied twice). New codes `MFG_MAT_012`, `MFG_GEN_007`.
- **Tests:** Manufacturing 523 (55 new: limits, mapper, issue, posting incl. outage / refusal / reversal / abandon, return, persistence, job), Architecture 84, Shared 151. **Live (glcheck and SYSTEM, `mfg-p33.js`, fresh DS-01 set with lots):** ALL OK - TC-MAT-001/004/005/006/007/008/009/014/015/016, tolerance + over-issue, lots (reserved A 30 + B 22.5 taken by the Warehouse, expired X refused), idempotency (same key, 6 parallel), hold, **Warehouse stopped: issue refused MFG_INT_001; return answers 202 Pending, order cannot be cancelled, retry still pending, after restart the job posts it exactly once; abandon of a pending document**, 403 without permission.
- **Docs:** `MaterialIssueReturn.md`, ADR addendum, mapping, event-catalog, service / dependency maps, ProductionIntegration. **Risks:** R225-R232. **Next:** P3-4 (operations + backflush) after the owner's OK.

### 2026-11-10 - Manufacturing Phase 3 P3-2: release, reservation, unrelease, cancel, hold / resume, change of quantity (`feat/manufacturing-p3-2`, unmerged)
- **Release & reservation:** `GET orders/{id}/availability`, `POST release | unrelease | cancel | hold | resume | change-quantity` (permissions `order:view|release|cancel|hold|change-qty`). Release checks plant / item / components / work centers active, no serial items, `BlockReleaseOnShortage`, reserves min(need, allocatable) per material in the Warehouse; first operation Ready. **Reconciler design:** the order is saved with `ReservationSyncPending`, `IOrderReservationSync` makes the Warehouse reservation match (adopt / release + reserve; idempotent), failures keep the flag with back-off and the hosted `ReservationSyncJob` (15 s, cross-tenant) completes it. Change of quantity recomputes required / minutes / schedule from the stored BOM (`RecomputeForQuantityAsync`). Events `ProductionOrderReleased` / `QuantityChanged`. SQL `Manufacturing/007` (applied twice).
- **Tests:** Manufacturing 468 (40 new: planner, release, transitions, change quantity, persistence/job), Architecture 84. **Live (glcheck and SYSTEM, `mfg-p32.js`, fresh DS-01 set):** ALL OK - availability (only CHAN short 100), release with real Warehouse reservation (CHAN 300, VIT 1 600, SON 52.5), hold/resume, change to 120 (SON 63, reservation follows), MFG_SET_001 / MFG_WC_003 guards, unrelease, cancel, BlockReleaseOnShortage on/off, sequential off, **Warehouse stopped: release fails closed MFG_INT_001, cancel succeeds with reservationPending, job clears it after restart**, 403 without permission, reserved figures back after cleanup. Found live: deactivating a plant with open orders is not blocked (R219).
- **Docs:** `ProductionOrders.md` part 2, ADR addendum, mapping, event-catalog, service / dependency maps, ProductionIntegration. **Risks:** R218-R224. **Next:** P3-3 (stock-document engine + issue / return) after the owner's OK.

### 2026-11-10 - Manufacturing Phase 3 P3-1: production order core (`feat/manufacturing-p3-1`, unmerged)
- **Order core:** `ProductionOrder` aggregate (header, materials, operations, outputs, status history), state machines of order and operation (every pair tested), create with BOM / routing choice and one-level snapshot, regenerate / reschedule of a Draft, scheduling backward / forward / late / no-routing (`OrderScheduleCalculator`, `RoutingForwardScheduler`, plant-time `PlantClock`), list / get / history API, **outbox + Kafka producer + `OutboxProcessor`** (first events `ProductionOrderCreated` / `StatusChanged` on `manufacturing-topic`), real `OrderBackedOpenOrderGuard`, permissions `manufacturing:order:*` + the other Phase 3 codes (Identity 034). SQL `Manufacturing/006` (applied twice), Identity 034 applied.
- **Tests:** Manufacturing 428 (new: state machines 82, create 27, scheduler 11, persistence 22, query 6), Architecture 84, Shared 151. **Live (glcheck and SYSTEM, fresh DS-01 set per run, `mfg-p31.js`):** MO-A with the book numbers (7 materials, 3 operations, SON 63 / CHAN 480 / op10 1 215 min after the change to 120), schedule relative to the due Friday, refusals with their codes, list / filter / history, 20 parallel creates = 20 numbers, outbox rows published, 403 without permission, serial component refused. Found live: order numbers collided between two plants of one tenant - numbers are now per tenant (ADR).
- **Docs:** ADR `adr-manufacturing-phase3.md`, BA `ProductionOrders.md`, mapping doc, event-catalog, service / dependency maps. **Risks:** R213-R217. **Next:** P3-2 (release and reservation) after the owner's OK.

### 2026-11-10 - Warehouse upgrade W6: DS-01 opening stock, wrap-up, full regression (`feat/warehouse-w6`, unmerged) - **epic W0-W6 complete**
- **DS-01 opening stock** (spec 1.7): `scripts/seed-ds01-products.js --stock` sets the lot flag of the three lot items, finds / creates warehouses `<prefix>WH-RM/FG/QC`, receives the 12 stock rows (paint lots A / B / **X expired**, wood lot, old finished lot) and passes the warehouse ids to the Manufacturing seeder; second run changes nothing. Assumed opening costs (A-1). **Expired-lot rule** (TC-MAT-009): issuing from an expired lot is refused `WH_LOT_EXPIRED`. BOM import resolves a unit code that exists twice to the unit the component uses (found by the seed: a platform unit and the tenant's own).
- **Full regression:** 2425 .NET tests in 19 projects all passed, `LiveSchemaDriftTests` passed (read-only against the live databases built from src/Database); Admin 371, storefront 46, mobile 72 / 64 / 248 passed; live scripts `wh-w2..w6` on SYSTEM and glcheck, `wh-w1 post`, `mfg-m4/m5/m6` ALL OK (details and per-run table in docs/business/Warehouse/UpgradeEpic.md). Note: the Gateway rate-limits sign-in to a fixed window per minute, so back-to-back scripts need pauses.
- **Docs:** `docs/business/Warehouse/UpgradeEpic.md` (overview, traceability, acceptance, regression), DemoData-DS01 section 7, ProductionIntegration PI-R10, database-map (WarehouseDB after W1-W4), event-catalog (decimal definitions), ADR "W6 as built", CLAUDE.md Warehouse paragraph rewritten. **Risks:** R209-R212. **Next:** Manufacturing Phase 3 (production orders) - plan after the owner's OK.

### 2026-11-10 - Warehouse upgrade W5: internal stock API for Manufacturing (`feat/warehouse-w5`, unmerged)
- **`internal/v1/stock/*`** (caller `manufacturing`): availability, suggest-lots, production reservation (make / read / release, release idempotent), production movements with the **idempotency key `<doc>#<line>`** (same payload = replay, other payload = 409 `WH_IDEMPOTENCY_CONFLICT`), lot status (QcHold / Blocked). **Lot / serial flags** passed by Manufacturing: serial-controlled items refused (`WH_SERIAL_NOT_SUPPORTED`), lot-controlled items must be moved by lot (`WH_LOT_REQUIRED`). Manufacturing side: `IWarehouseStockClient` and the dev-only `seed/stock-cycle` runner. Shared: `ConcurrencyException.ErrorCode`. No SQL.
- **Tests:** Warehouse 129 (18 new), Manufacturing 279 (13 new: client with stub handler, cycle with a fake warehouse), Shared 151, Architecture 84 (refusal baseline 641). **Live (SYSTEM tenant admin.erp.local, then glcheck):** `wh-w5.js` ALL OK on both - MO-A cycle through the real service token (reserve + replay, issue 3 + replay + conflict, issue rest -> Fulfilled, return, scrap, receipt in QcHold at 6.40, not allocatable, release, block, release, reverse, three refusal probes), serial component stops with `WH_SERIAL_NOT_SUPPORTED`, parallel identical key = one movement, reconciliation clean, Accounting books nothing, no token = 401, Gateway does not route `/internal`. Regressions `wh-w4`, `wh-w3`, `wh-w2`, `wh-w1 post`, `mfg-m4/m5/m6` ALL OK.
- **Docs:** `docs/business/Warehouse/ProductionIntegration.md`, module-07 section 18, ADR "W5 as built". **Risks:** R205-R208. **Next:** W6 (DS-01 stock seed, documents, regression) after the owner's OK.

### 2026-11-10 - Warehouse upgrade W4: reservations by source, partial consume, lot suggestion (`feat/warehouse-w4`, unmerged)
- **Reservations by source** (sales / production order): a production order holds its components in one warehouse (lots first-expiry-first, then lot-less), one open reservation per order, no expiry; **partial consume** through `ProductionIssue` with `reservationId` (Fulfilled with the last piece, release frees only the rest); **`GET inventory/{id}/suggest-lots`** (shared `LotPicker`); expired lots no longer allocated; **R193 cause fixed** (a manual sale / production issue no longer lowers reservations; needs available stock).
- **SQL** `Warehouse/013` (rehearsed twice on a restored copy). **Tests:** Warehouse 101 (14 new, real EF context, parity incl. reserved sums), Architecture 84 (refusal baseline shrank by one), `LiveSchemaDriftTests` no drift. **Live (glcheck):** `wh-w4.js` all OK (suggest, reserve in A, replay, refusal holds nothing, partial consume 3 + 5 -> Fulfilled, over-consume 400, release of the remainder, manual sale refused / accepted without touching the reservation, reconciliation clean for the new items); `wh-w3`, `wh-w2`, `wh-w1 post`, `mfg-m4/m5/m6` still OK (one `wh-w1 post` run hit the known 409 race with the order saga, the two reruns passed). Defect found live: the ledger's pool issue still lowered pool reservations (fixed, unit test added).
- **Docs:** `docs/business/Warehouse/ReservationsBySource.md`, module-07 section 17, ADR "W4 as built". **Risks:** R201-R204. **Next:** W5 (internal write API for Manufacturing) after the owner's OK.

### 2026-11-10 - Warehouse upgrade W3: production movements, cost on the movement, idempotency (`feat/warehouse-w3`, unmerged)
- **Six production movement types** (7-12) through `ProductionMovementService` on the ledger; `StockMovement` stores warehouse, lot, unit cost, value and signed delta (also for the 9 older write sites); production reference `DocNo#line` is unique per (tenant, product, type) - replay returns the first result, a race answers 409; QcRelease; subcontract transfer; Accounting logs and skips production movements.
- **SQL** `Warehouse/012` (rehearsed on a restored copy twice; report: 750 repeated groups among the older types, so the unique index covers production types only).
- **Tests:** Warehouse 86 (12 new, real EF context, parity after each), Accounting 602 (+7), Architecture 84 (refusal baseline regenerated), `LiveSchemaDriftTests` no drift. **Live (glcheck):** `wh-w3.js` all OK (issue/replay/parallel 201+409/receipt on QcHold/release/return/scrap/subcontract/history/reconciliation; Accounting books no production movement while a manual sale is booked); `wh-w2.js`, `wh-w1.js post`, `mfg-m4/m5/m6` still OK. Defect found by the tests: updating a lot created in the same save tripped the tenant guard (fixed). Admin: no movement-history screen exists (API type only).
- **Docs:** `docs/business/Warehouse/ProductionMovements.md`, module-07 section 16, ADR "W3 as built", event-catalog. **Risks:** R197-R200. **Next:** W4 (reservations by source, partial consume, FEFO suggest) after the owner's OK.

### 2026-11-10 - Warehouse upgrade W2: stock per warehouse and lot (`feat/warehouse-w2`, unmerged)
- **`StockBalance`** per (item, warehouse, lot) beside `Inventories`; **`StockLedger`** is the single stock writer (9 write sites + Reserve / Release / expiry moved; architecture test forbids bypassing it); lot status / warehouse / manufacture date / source; RowVersion on Inventory, lots and balances (409 on a race); tenant **default warehouse** setting; `GET inventory/{id}/balances` and `inventory/reconciliation`; Product **lot / serial flags** (`PUT products/{id}/tracking`, lookup, Admin form); Admin tab *By warehouse / lot*, lot status column, default-warehouse select.
- **SQL** `Warehouse/011` (rehearsed on a restored copy, twice; 1 045 balances backfilled, parity checked) and `Product/020`.
- **Tests:** Warehouse 74 (13 ledger tests on a real EF context with a parity assertion after each), Product 68, Manufacturing 263, Sales 142, Purchasing 107, Architecture 84 (+ `NoStockMutationOutsideTheLedgerTests`, StockBalance tenant isolation), `LiveSchemaDriftTests` on the live databases: no drift; Admin 371.
- **Live (glcheck):** `wh-w2.js` all OK (per warehouse / lot balances, default warehouse, unknown default refused, QcHold lot skipped, release, reconciliation clean, race 409 + 201, flags); `wh-w1.js` post, M4-M6 still OK. Defect found live and fixed: the first reconciliation query did not translate to SQL (InMemory accepted it).
- **Docs:** `docs/business/Warehouse/StockByWarehouseAndLot.md`, module-07 section 15, ADR "W2 as built". **Risks:** R192-R196. **Next:** W3 (production movement types, persisted cost, unique idempotency index) after the owner's OK.

### 2026-11-09 - Warehouse upgrade W1: decimal quantities end to end (`feat/warehouse-w1`, unmerged)
- **Every Warehouse quantity is decimal(18,6)** (SQL `Warehouse/010`, idempotent, defaults and nullability kept, computed `AvailableQuantity` and two indexes recreated); events carry decimals. **Consumers first:** Product (`Product/019`), Purchasing (`Purchasing/014`), Sales client, Reporting (`Reporting/010`, `GetDecimal`) widened and deployed before the Warehouse; the two `(int)` casts of the PO / vendor-return consumer removed. Admin inputs `step="any"`, staff app decimal keyboard, storefront / customer app `<= 0`.
- **Tests:** Warehouse 61 (14 new fractional), PO 107, Sales 142, Product 68, Reporting 22, POS 27, Shared 151, Shipping 176, Accounting 595, Architecture 82; Admin 370, staff 64, customer 72, storefront 46. `LiveSchemaDriftTests` against the live databases: no drift.
- **Live (glcheck = SYSTEM host standard):** `wh-w1.js` pre (old Warehouse + widened consumers) and post: whole-number order / reserve / release / manual sale OK; fractions 2.5 kg receive, reserve 1.25, lot 2.5, sold 0.5, adjustment -0.25, Product shows 1.75, Purchasing request current 1.75 suggests 10.75; M4-M6 Manufacturing scripts still OK.
- **Docs:** `docs/business/Warehouse/DecimalQuantities.md`, module-07 section 14, Replenishment, event-catalog, ADR (accepted + tenant-scope note). **Risks:** R187-R191. **Next:** W2 (StockBalance per warehouse / lot, StockLedger, Product lot flags) after the owner's OK.

### 2026-11-09 - Warehouse upgrade epic started (W0: ADR, no code; `feat/warehouse-upgrade`)
- ADR `docs/architecture/adr-warehouse-upgrade.md` (StockBalance next to Inventory, all quantities decimal, production movements, reservations by source, FEFO suggestion, idempotent internal write API). Milestones W1-W6 follow, each waiting for the owner. Needed before Manufacturing Phase 3.

### 2026-11-07 - Manufacturing M6: demo data, full live check, wrap-up (`feat/manufacturing-m6`, unmerged)
- **DS-01 seeder** (`POST mfg/.../seed/ds01`, off unless `Manufacturing:EnableDemoSeed`, compose `MFG_DEMO_SEED`) builds plant, settings, shifts, calendar, work centers, machines, profiles and approved BOMs / routings through the real commands and the CSV import; idempotent; `scripts/seed-ds01-products.js` creates the 12 products. Stock, QC plan and orders are not seedable yet.
- **Defect found and fixed by the live check:** two parallel approvals of one item answered 500 for the loser; now 409 (MFG_GEN_001) for concurrency and unique-key races.
- **Live (glcheck):** `mfg-m6.js` all OK (DS-01 numbers, idempotent second run, 403 for a user without approve, 3 parallel approvals = 1 winner); M4 and M5 scripts re-run OK. MFG 263 tests, Architecture 82.
- **Docs:** `docs/business/Manufacturing/README.md` (index + Phase 0-2 acceptance), `DemoData-DS01.md`. **Risks:** R182-R186. **Open:** browser click-through (R179/R185), second tenant (R186). **Next:** Warehouse upgrade epic (plan first), then Phase 3.

### 2026-11-07 - Manufacturing M5: Admin screens (`feat/manufacturing-service`, unmerged)
- **Admin SPA:** sidebar group Manufacturing and 11 routes: plants (+ who may work there), production settings (+ change history), item profiles, shifts and calendars (weekly pattern, exceptions, month view, working-time calculator), work centers (+ capacity chart), catalogs (machines, standard operations, reason codes, crews), BOM list and editor (lines, tree, requirements, versions + compare, approve / obsolete / copy with warnings), where-used, routing list and editor (native drag-and-drop re-sequencing with Up / Down buttons, lead time, versions + compare), shared CSV import dialog (check, then import). Frontend only; no backend change.
- **Tests:** Admin 31 files / 370 tests (40 new + sidebar), `tsc -b` and `npm run check:tokens` clean; admin image rebuilt and redeployed; requests of the screens checked through the SPA container (16 checks OK). Not clicked in a browser (R179).
- **Docs:** `docs/frontend/manufacturing-admin-guide.md`, "Screens" sections in the four Manufacturing BA documents. **Risks:** R179-R181. **Next:** M6 (wrap-up: DS-01 seeder, CLAUDE.md, memory), then the Warehouse upgrade epic.

### 2026-11-07 - Manufacturing M4: routings, operation times, lead time, BOM / routing check, CSV import (`feat/manufacturing-service`, unmerged; PR #88 holds only M0-M1, so M2-M4 need a new PR)
- **ManufacturingService:** routing with versions (same rules as BOM, now one generic `DocumentVersioning`), operations (free entry or copied from a standard operation, renumber 10, 20, 30), work center checks (active, same plant, subcontract), pure `OperationTimeCalculator` (standard / calendar minutes) and `RoutingLeadTimeCalculator` (backwards over the calendars of the work centers, queue and move as working minutes), `BomRoutingCheck` (BOM approval and routing approval return warnings), CSV import of a BOM and of a routing (all-or-nothing, line errors, dry run, template); SQL `Manufacturing/005`.
- **ProductService / MasterData:** `internal/v1/product-lookup/by-sku`, `internal/v1/units-of-measure/by-code` (caller `manufacturing`). The branch merged `origin/master` (streaming import) to reuse the CSV reader.
- **Tests:** MFG 260 (56 new; DS-01: 630 / 788, 2003 minutes, start 2026-11-11, warning for operation 40, import line errors), Product 65, MasterData 33, Architecture 82 (all green). **Live (glcheck, throw-away plants `ZZ-MFG-M447FA` (first run, stopped by a test-script error) and `ZZ-MFG-M481Z5`, products `ZZ-M4-*`):** all checks of the second run; two real bugs found and fixed first (renumber hit the unique key; a removed operation held its number). Left behind: the two deactivated plants, 10 products, shifts / calendar / work centers / standard operation, BOMs and routings.
- **Docs:** `docs/business/Manufacturing/Routing.md`, `Bom.md` §14. **Risks:** R173-R178. **Next:** M5 (Admin screens), M6 (wrap-up).

### 2026-11-06 - Manufacturing M3: bills of materials (`feat/manufacturing-service`, unmerged)
- **ManufacturingService:** BOM with versions (Draft -> Approved -> Obsolete, copy as next version), lines (components, by-products, co-products, phantom, alternatives, fixed quantity, scrap, yield, issue method, operation), approval that closes the open earlier version, refuses overlaps, cycles (with path) and too deep trees and rewrites the low-level codes in one save; explosion (single level with phantoms, indented multi-level), where-used, compare, low-level-codes; units convert through the product's own conversion or MasterData; SQL `Manufacturing/004`.
- **ProductService:** `POST internal/v1/product-uom-conversions/lookup` (caller `manufacturing`).
- **Tests:** MFG 204 (62 new, DS-01 numbers asserted: 7 lines / paint 52.50, 3.68 rounding, phantom, alternatives, 1.100 m3 + 25 kg sawdust, 0.022, low-level codes, versions, cycle path), Product 38, Architecture 81 (all green). **Live (glcheck, throw-away plant `ZZ-MFG-M3ND79` and products `ZZ-M3-*-ND79`):** 46 of 46 checks. Left behind: the deactivated plant, 12 products, their BOMs and profiles.
- **Docs:** `docs/business/Manufacturing/Bom.md`. **Risks:** R167-R172. **Next:** M4 (routing, lead time, BOM / routing check, CSV import).

### 2026-11-06 - Manufacturing M2: calendars, work centers, machines, standard operations, reason codes, crews (`feat/manufacturing-service`, unmerged)
- **ManufacturingService:** shifts and work calendars (weekly pattern + exceptions) with the working-time calculator (add / subtract working minutes and days, month view), work centers with capacity and rates, machines (Active / UnderMaintenance / Retired), standard operations, reason codes (11 defaults per tenant on first use), crews with members and own labor rate, delete-vs-deactivate rule (BR-GEN-02); SQL `Manufacturing/003`; the plant's default calendar now has a key.
- **MasterData:** `POST internal/v1/employees/lookup` (caller `manufacturing`).
- **Tests:** MFG 142, MST 10, Architecture 80 (all green); DS-01 numbers asserted (450 / 900 / 1620 / 720 / Saturday minute 350). **Live (glcheck, throw-away plant `ZZ-MFG-M21G0X`):** 49 of 49 checks after a small fix (crew member response shows names). Left behind: deactivated plants `ZZ-MFG-M21G0X` (+ earlier `ZZ-MFG-NJQDP`, `ZZ-MFG-NP5TX`), their shifts / calendar / work centers / machine / crews.
- **Docs:** `docs/business/Manufacturing/CalendarsWorkCenters.md`. **Risks:** R162-R166. **Next:** M3 (BOM: versions, approval, explosion, cycle detection).

### 2026-11-06 - Manufacturing M1: plants, production parameters, item profiles + internal endpoints (`feat/manufacturing-service`, unmerged)
- **ManufacturingService** (MFG, PostgreSQL on the host): `Plant` (+ default `ProductionSetting` in the same save, audit of every changed field, 60 s cache), `ItemManufacturingProfile`, plant access (BR-GEN-09); API `api/v1/manufacturing/plants|settings|access|item-profiles`; SQL `Manufacturing/002`. Spec codes are `MFG_*`; answers carry `errorCode`.
- **Other services:** Product `internal/v1/product-lookup`, MasterData `internal/v1/units-of-measure/lookup|convert` + `UnitsOfMeasure.DecimalPlaces` (migration 009, Admin unit screen), Warehouse `internal/v1/warehouses/lookup` - all `[AuthorizeInternalService("manufacturing")]`.
- **Tests:** MFG 69, Shared 125, PRD 36, WH 47, MST 8, Architecture 78 (all green). **Live (glcheck, throw-away `ZZ-MFG-*`):** 19 of 19 checks (create / duplicate / warehouse refusal, defaults, audit, costing change, item profile, MFG_ITM_002, 401). Left behind: 2 deactivated plants `ZZ-MFG-NJQDP`, `ZZ-MFG-NP5TX`, product `ZZ-MFG-ITEM-NP5TX`, 3 warehouses `ZZ-MFG-WH0..2`.
- **Docs:** `docs/business/Manufacturing/PlantSettingsItemProfile.md`. **Risks:** R154-R161. **Next:** M2 (calendars, work centers, machines, reasons, crews).

### 2026-11-06 — NOT DONE / OPEN (recorded at the start of the Manufacturing work)
- **Streaming import (M6, branch `feat/streaming-import`, commits e1298546…47bb998c, not pushed / merged):**
  - **Throw-away data still on glcheck** (owner decides what to delete; never delete by "first row of the list"): ~6 800 products `ZZ-IMP-*` / `ZZ-CASE-*`, 151 employees `ZZ*` (no delete API), department `ZZ-DEPT`. A cleanup script (`DELETE /prd/api/v1/products/{id}`) got non-2xx on every call (cause not diagnosed - route / permission / state); a further delete probe was blocked by the permission classifier.
  - Not verified: the Admin import dialog clicked in a real browser; a 20 000-row file; a user without `products:manage` / `masterdata:employees:manage`.
  - Open risks: R146 (progress registry is in memory = one replica), R147 (k8s / ingress streaming settings not written), R150 (old `products/bulk-import` still there), R151 (product import ~10-18 ms per row).
- **Manufacturing (this branch `feat/manufacturing-service`):** the three spec files `docs/business/M/` (BA spec, dev tasks, test cases) were analysed and planned: own service `MFG` (port 5018, PostgreSQL `ManufacturingDB`), Phase 0-2 first; Phase 3+ waits for the Warehouse upgrade (decimal quantities, production movements, internal write API). See `docs/architecture/adr-manufacturing-service.md` once written.

### 2026-11-02 — ROADMAP P2-9 U3 batch 10: Journal entries, Bills, Invoices, e-invoice, missing entries and FX revaluation on the component library (`refactor/ui-accounting-journals-bills-invoices`, on top of `refactor/ui-identity-crm-followups`, unmerged)
- **Pages:** `JournalEntriesPage` (labelled line grid, live balance status that says why Post is refused, server refusal inside the dialog, toasts), `BillsPage` (create; **Approve** dialog with the optional VAT-rate field replaces `window.prompt`; **Mark paid** dialog replaces one-click / prompt and asks the payment rate of a foreign bill), `InvoicesPage` (same Mark paid; Adjust VAT blocked until the lines add up; `EInvoiceDialog` with a confirmation for Issue / Replace / Adjust and the reason dialog for Cancel), `DocTabs` (tabs kept in the URL, arrow keys), shared `PayDialog`, `PostingGapsBar` (confirm + toast), `FxRevaluationPanel` (R96: confirm naming period, net difference and the next-day reversal; scoped table headers), `ForeignCurrencyFields`, `VatLinesEditor`. No API or payload change.
- **BA spec:** `docs/business/Accounting/AdminPostings.md` (traceability row in BA-Accounting); user guide `docs/user-guides/accounting-postings.md`.
- **Tests:** 227 pass (15 new in `postings.pages.test.tsx`: nothing sent before each confirm, exact payloads incl. `taxRatePercent` only when changed and `paymentRate`, unbalanced entry refused, adjust-VAT guard, axe, translations); tsc, build, check:tokens clean.
- **Live (Docker, headless Chrome, glcheck):** 23 of 23 checks (the first run found the line-account error not linked to its message - fixed). Executed: one throw-away journal entry `U13CHECK-1` posted, then voided in the UI, then deleted by SQL (entry, 2 lines, outbox row; no Reporting consumer for it). Opened and escaped: Mark paid, Adjust VAT, Issue e-invoice (confirm names the VAT lock). glcheck had no pending bill and nothing to revalue, so Approve and the revaluation confirm are covered by unit tests only (R103).
- **Risks:** R103 (account list offers parent / off-balance accounts, money steps not run live end to end, no draft entries). R71 closed for dialogs, R96(a) fixed.

### 2026-11-02 — Admin follow-ups: Activate user, other tenant read-only (R90), lead needs a contact (R83 UI) (`refactor/ui-identity-crm-followups`, on top of `fix/refusals-not-500`, unmerged)
- **Activate:** inactive rows offer Activate (`identity:users:manage`, not on your own row), confirm first, toast on refusal. **R90:** with the tenant picker on another tenant, Users and Roles are read-only (information notice, no action buttons); changing the tenant returns Users to page 1. **R83 UI:** the lead form requires a contact (linked error, hint, warning when no contacts exist); a contact-less lead shows "No contact - cannot qualify" instead of Qualify.
- **Tests:** 212 pass (8 new in identity and CRM); tsc, build, check:tokens clean. **Live (Docker, headless Chrome):** platform admin - own tenant shows actions, another tenant shows the notice and none, back to My Tenant they return; a throw-away account was deactivated (confirm), showed Inactive + Activate, Esc kept it, confirm made it Active; Roles read-only on another tenant; glcheck - contact-less lead shows the badge and no Qualify, the create dialog refuses an empty form with linked errors. Throw-away rows deleted by SQL. New R102.
- **Docs:** Identity and CRM AdminBackOffice (ID-11, ID-12, CRM-10, UAT 13), user guides identity.md and crm.md, DEFERRED (R90 fixed, R102).

### 2026-11-04 — R113: the server prices order lines and POS sale lines (`fix/r113-server-pricing`, unmerged)
- **Backend:** Product `POST internal/v1/product-prices` (`GetProductRetailPricesQuery`, service token `salesorder`); Sales `IProductPriceClient` / `ProductPriceClient` (fail closed) + `LinePricer` (one rule for orders and quotation creation; quotation conversion keeps the quoted prices); new permission `sales_order:price_override` (`PermissionConstants`, Identity migration 032, `RunAllScripts.ps1`); the controllers pass `AllowPriceOverride` from the token; manual prices are noted on the order; POS `AddTransactionItemCommandHandler` prices from `PosProductCache` (`GetByIdAsync` added), offline sync returns `PriceWarnings`. Config: compose + k8s (`Services__ProductServiceBaseUrl`, Product `ServiceAuth` incl. the previously missing k8s block).
- **UI:** Storefront (`PriceChangeNotice`, `cart.refreshPrices`, `serverMessage`, "Price not available"), customer app (cart notice, refusal message, product screen), staff POS (changed price stops the sale for the cashier's confirmation, `linesSynced` so a retry never re-adds lines, server sentence), Admin order / quotation forms (price locked without the permission; `usePriceOverride` reads the permission, never the role).
- **Verified:** Sales 102, POS 27, Product 30, Architecture 76, Admin 306, Storefront 46, customer app 72, staff app 64; live on glcheck (price 0.01 / higher / unknown product / admin without permission all 400 with nothing written; one order without a price created at 626.99; POS line sent at 1 came back 12,500); Storefront cart and Admin walks (0 page errors).
- **Emulator:** customer app cart notice verified ($626.99 -> $650.00); the staff POS "Prices changed" stop was NOT driven on the emulator (the assistant does not press Complete Transaction): Jest only, the owner can try it (see ServerPricing.md section 14).
- **New risks:** R118 (no variant id on lines), R119 (quotation keeps its price), R120 (offline warnings have no screen), R121 (orphan open POS transactions), R122 (POS discount / tax). Docs: `docs/business/Sales/ServerPricing.md`, user guides (storefront, mobile-customer, mobile-staff, products section 8), dependency map, CLAUDE.md.

### 2026-11-05 — Admin app: details, server paging, credit limits (`feat/mobile-admin-details-credit`, on top of `feat/mobile-admin-sections-filters`)
- **Backend (deployed to Docker):** PO `rfqs` / `supplier-invoices` / `vendor-returns` / `suppliers` and Sales `commissions` paged (`{items,totalCount,pageNumber,pageSize}`, `PagedList`); Sales `GET customer-sales-profiles` list (+ name and `availableCredit` on the single GET); HRM migration 009 (`PaySlips.PaymentDate` NOT NULL, 15 rows backfilled) fixes the pay slip 500 (R131). Web Admin API clients read the first 100 rows.
- **App:** detail screens (supplier, RFQ, supplier invoice, vendor return, quotation, pay slip, credit limit) with confirmed actions through `ApprovalBar` (now with fields); Credit limits section (list, detail, change limit); lists use server paging. **Tests:** app 234 Jest, tsc + check:tokens clean; PO 100, Sales 134, Architecture 76, web Admin 306.
- **Not verified / open:** invoices and returns on a device (no data), no action pressed, R135-R137, notifications still parked. Docs: AdminApp.md section 17.

### 2026-11-04 — Admin app: sections bar, list filters, new screens (`feat/mobile-admin-sections-filters`, uncommitted, on top of `feat/mobile-admin-navigation`)
- **Backend (tests first, deployed to Docker):** PO `GET purchase-orders` filters + counts + pages in SQL (`PurchaseOrderFilter`, `IPurchaseOrderSearch`) and answers `{items,totalCount}`; Sales `orders` and `quotations` (`OrderListFilter`, `QuotationListFilter`, quotation customer filter fixed); HRM `leave-requests` (`LeaveRequestFilter`); procurement lists `rfqs` / `supplier-invoices` / `vendor-returns` (`ListWindow`) and `suppliers` search. Unknown status / inverted range = 400.
- **App:** custom bottom bar (`ModuleTabBar`, `barFor`) built from module sections; `useListFilters` + `ListFilters` + `DateField` + `lib/periods`; 8 new read-only screens; HR split into one screen per function. **Tests:** app 193 Jest, tsc + check:tokens clean; PO 93, Sales 129, HRM 47, Architecture 76.
- **Not built / found:** credit limits (no list endpoint, R132), payslips 500 without a period (R131), detail screens and invoice approval (R133). Notifications still parked. Docs: AdminApp.md section 16.

### 2026-11-04 — Admin app: side menu + notification bell (`feat/mobile-admin-app`, uncommitted)
- **What:** `components/SideMenu` (own panel, no new native dependency), `MenuButton`, `NotificationBell`, `features/notifications` (inbox, unread polling 60 s, mark read), tab bar 4 -> 3 modules, `more.tsx` removed (its content moved into the menu). No backend change (NotificationService `/ntf/api/v1/notifications`, `notifications:view`).
- **Tests:** app 121 Jest (22 new in `navigation.test.tsx`), tsc and check:tokens clean. **Live (emulator, SYSTEM build, read-only):** menu, HR from the menu, 3 tabs, inbox with 7 rows; the badge with unread and mark-read are covered by Jest only (no unread rows exist). Risks R128-R130. Docs: AdminApp.md section 15, mobile-admin-app.md, ui-elements, user guide.

### 2026-11-04 — ERP Admin mobile app (`feat/mobile-admin-app`, from master, unmerged)
- **What:** `src/frontend/mobile/admin` - Home (sales figures + "needs your action"), Purchasing, Sales, HR (employees, leave, attendance); view + approve / reject / cancel (confirm sheet, reason for reject / cancel); module registry (`modules/index.ts`, add a module = folder + one line + route + i18n); **one APK per tenant** (`build-apk-local.ps1 -App admin -Tenant <code> -ApiUrl http://<code>.erp.local/api`, default SYSTEM, package `com.erp.admin[.<code>]`); 2FA + refresh token in the keystore, access token in memory, one shared refresh on 401.
- **Backend fix with it:** Sales `GET /orders` applied the status / customer filter after paging and returned no order number (`ListOrdersTests`). Deployed `salesorderservice` from this branch before R113 was merged (it replaced the R113 image); R113 is now merged into this branch (2026-11-04), so redeploying `salesorderservice` from here carries both.
- **Tests:** app 99 Jest (11 suites), tsc and check:tokens clean, Sales 88; **live:** contract script on both tenants, emulator walk (read-only), see AdminApp.md section 13.
- **Risks:** R123 (PO list has no total / search), R124 (quotation list filter), R125 (2FA / TalkBack not run), R126 (per-tenant release pipeline), R127 (no undo / offline queue).
- **Docs:** `docs/business/Mobile/AdminApp.md`, `docs/frontend/mobile-admin-app.md`, `docs/frontend/mobile-admin-ui-elements.md`, `docs/user-guides/mobile-admin.md`, CLAUDE.md, ROADMAP M1.

### 2026-11-03 — R111: the retail selling price reaches every client (`feat/r111-retail-price`, unmerged)
- **Model (owner: price lists, clients only):** `RetailPriceRules` / `IProductPriceResolver` read the price lists (active + effective + not expired; Retail, else Ecommerce, never Wholesale; newest list, lowest quantity tier, discounted price wins; a product = its cheapest priced variant). `ProductDto.Price` carries it (two queries per page), the Elasticsearch indexer uses the same rule, `GET pricing/products/{id}` adds `retailPrice` beside `cost`.
- **Writes:** `POST pricing/variants` upserts the shop's "Default retail" list (never `Cost`); `PriceChangeTracker` raises `ProductPriceChanged` on the `Product` (product-level old / new) in the same transaction after set price, create list and channel change; `POST pricing/republish` re-sends the current prices (old = new); Sales ignores old = new (`FlagPriceChanged`). No migration, no Gateway change.
- **Admin:** Variants tab shows **Retail price** and a **Set price** dialog (`variantPrice.test.tsx`, 7 tests); product list shows the real price.
- **Verified:** new `tests/unit/ERP.PRD.UnitTests` (28), Sales 86 (2 new), Architecture 76, Admin 298, tsc, check:tokens. Live on glcheck: seeded prices showed, R68 item 0 -> 12,500 after the Admin call, POS cache 10,000 -> 12,500 through the event, `republish` 31 events, POS lookup 12,500; Admin / Storefront walks (0 page errors), customer app on the emulator ($12,500.00 / $626.99), staff POS search shows $12,500.00.
- **New risks:** R113 (server re-pricing, high), R114 (date-only changes), R115 (one POS price per product), R116 (currency, list precedence), R117 (R68 item has no stock, POS search blocks it). Docs: `docs/business/Product/Pricing.md`, user guide `products.md` section 7, event catalog, dependency map, CLAUDE.md.

### 2026-11-03 — R68 (part 2): both apps built as APK on this PC and run on an Android emulator (`feat/mobile-apk-emulator`, unmerged)
- **Done:** portable JDK 17 + Android SDK on D: (`setup-android-sdk.ps1`), `build-apk-local.ps1` (copy on a short path, `npm install`, `expo prebuild`, Gradle release), `start-emulator.ps1` (AVD `erp-pixel`, hosts line `10.0.2.2 shop.glcheck.lan`); `staff-preview.apk` (82 MB) and `customer-preview.apk` (63 MB) in `src/frontend/mobile/apk/` (git-ignored). `blockedPermissions` removes RECORD_AUDIO / storage / overlay from the merged manifest (found with `aapt`; the earlier "CAMERA only" was the source manifest).
- **Verified on the emulator:** install, launch, staff sign-in (nginx `POST /api/v1/auth/login 200`), POS camera permission dialog and preview. **Not verified:** real scan, a sale, TalkBack, real phone, EAS.
- Guide: `docs/user-guides/mobile-apk-emulator.md` (connection table, installing on any emulator, scripts).
- **Open tasks recorded:** R68 phone run + glcheck test-data cleanup on the owner's word; R111 (no retail price); R112; R109; shift open / close on the phone; U6 formatting + tax per product; P2-2 storefront features; store release (logo, HTTPS, signing, package names); R104 + R101(b), R103, R105, R102, R98.


### 2026-11-03 — R68: both mobile apps prepared for a real Android phone (`feat/mobile-device-readiness`, on master after R110, unmerged) - device run PENDING the owner
- **Apps:** `app.json` identity (`com.erp.shop`, `com.erp.staff`), icons / adaptive icon / splash from `make-app-icons.js` (Lucide glyph on the brand colour, Chrome over DevTools), `userInterfaceStyle`, `expo-system-ui`, `expo-build-properties`; `app.config.js` allows cleartext HTTP outside `APP_VARIANT=production`; `eas.json` (`preview` APK with `http://shop.glcheck.lan/api`, `production` bundle); `build:android:preview` script; native folders git-ignored. **Verified:** `expo config` (preview has the cleartext plugin, production none), `expo prebuild` for both apps (staff: CAMERA only, no audio, `applicationId com.erp.staff`; customer: INTERNET only), Jest 61 + 57, `tsc`, `check:tokens`, parity.
- **Staff POS:** a product with no price (catalogue says 0) takes the price from the POS cache when it knows one, else is refused with "has no price set" (a sale of 0 cannot be completed); 2 new tests.
- **Network kit** `deployment/docker/lan-test/`: `allow-lan-http.ps1` (owner, elevated), `check-from-lan.js` (compares the data with the reference host: **the local compose serves an unknown host as the platform tenant**, R112), `make-barcode-page.js` (Code 128 + QR of the SKU), `db-snapshot.js` (row counts of 691 tables, save / diff), README. Tenant host `shop.glcheck.lan` registered through the API (`POST id/api/v1/tenants/{id}/domains`, platform admin).
- **Test data (glcheck, throw-away):** product `R68 test item` (`R68-TEST-001`, variant price 10000, published, in the POS cache), terminal `Phone test till`; ids kept in the session scratchpad for the cleanup; the "before" snapshot of every table was saved after creating them.
- **Found:** **R111** no retail price reaches any client (`ProductDto.Price` hard-coded 0, price events never reach POS, no Gateway route for pricing) - the test price was written into `PosProductCache` by SQL; **R112** fallback tenant in the local compose.
- **Not done / pending:** the EAS builds (need the owner's Expo login), the phone run (permission dialog, scan, one real sale, TalkBack), router DNS + firewall (owner); afterwards the assistant diffs the databases and cleans up **only on the owner's command**. Runbook: `docs/user-guides/mobile-device-test.md`.


### 2026-11-03 — R110: staff POS on the phone can sell - choose the terminal, find a product by search or barcode scan (`feat/staff-pos-terminal-scan`, on master after R107, unmerged)
- **Backend:** `GET pos/terminals` and `GET pos/terminals/{id}` accept `pos:transactions` or `pos:terminals:manage` (a cashier must see the tills; every change stays `manage`); 4 new tests in `ERP.POS.UnitTests` (it now references `ERP.POS.API`); POS service redeployed.
- **Staff app:** `terminal.store` (remembered, cleared at sign-out); POS screen = terminal card + sheet, shift note (`GET pos/shifts/active/{terminalId}`, no shift is allowed - owner decision), product search (ProductService, 2+ chars, debounce), **Scan a barcode** sheet (`expo-camera`, plugin + permission text in `app.json`; POS lookup then catalogue by exact SKU; same code ignored for 2 s), steppers per line, completion with Guids and `cashShiftId` when open, 403 message; free-text id / name / price entry removed; toasts of the staff app now sit under the header (`ToastHost top`, both library copies identical).
- **Tests:** staff 55 Jest (new `pos.test.tsx`: terminal states, search, scan incl. denied camera, lines, completion with / without shift, 403), customer 61, POS 19, Architecture 76 (guard now sees the POS routes), Gateway 44.
- **Live (POS service redeployed; web export, 375 px, glcheck, read-only on money / stock):** a throw-away terminal `walk-term-r110` created through the API, then walk **19 of 19**: terminal sheet lists it, choice survives a reload, shift note, search "Cozy" lists real products, tap adds the line + toast, stepper, the scan sheet opens (permission state; headless has no camera), no overflow, contrast, 44 pt targets. **No sale completed.** The terminal was deleted by SQL (0 transactions, 0 shifts, counts 0).
- **Open:** device run for the camera (R68), tax per product, shift open / close, offline queue, receipt; R109. Docs: BA `POS/StaffAppScreens.md`, guide `mobile-staff.md`, `POS/AdminBackOffice.md`, DEFERRED R110 closed.


### 2026-11-03 — R107: staff app on the stock-adjustment request flow, Gateway routes, contract guard for the staff app and the Gateway (`fix/staff-app-contracts`, on master after R108, unmerged)
- **Gateway** `ocelot.json`: `/api/v1/shipments` (GET, POST), `/api/v1/stock-adjustments` and `/{everything}` (GET, POST), Bearer auth like `inventory`. **Live after redeploying the Gateway:** `GET shipments?pageSize=50` 200 (was 404), `GET stock-adjustments` 200, anonymous 401, `/internal/...` 404, `GET pos/transactions` 200.
- **Staff app:** Adjust sheet is now "Request a stock adjustment" (reason radio group Damaged / Lost / Correction / Other sent as 0-3, note, same quantity refused, 403 toast, "a manager must approve" toast); POS opens `POST pos/transactions` and uses the id it just received; radio groups also expose `aria-checked` (both apps). en / vi keys added, dead keys removed.
- **Guard:** `ClientApiContractTests` scans the staff app and has a new test that every client call is routed by `ocelot.json` (found the POS `/open` route too). 76 Architecture tests, 44 Gateway tests, Jest staff 41 and customer 61 pass.
- **Live (web export, read-only):** staff walk 25 of 25 - Deliveries now shows its empty state, the request sheet shows reasons and the "Nothing to change" refusal; **no adjustment request was submitted** and no sale or shipment touched.
- **Open:** R110 (POS needs Guid terminal / product pickers), R68 (device run), R109. Docs: BA `POS/StaffAppScreens.md`, guide `mobile-staff.md`, `mobile-apps.md`, DEFERRED R107 closed.


### 2026-11-03 — R108: product screen with Add to cart in the customer mobile app (`feat/mobile-product-screen`, on master after U5, unmerged)
- `app/product/[id].tsx` (root stack): loading skeleton / error + retry / not found; picture or placeholder, category, name, price, stock note, description; bottom bar with a stepper (1..stock) and Add to cart (disabled when stock is 0), toast "Added to your cart"; Back button; texts in the app language (`languageCode` sent). `ProductDetail` type, `product.*` keys in en / vi. Cart, checkout and API unchanged.
- **Tests:** customer 61 Jest tests (7 new: request with languageCode, cart line field by field, quantity 1..stock, out of stock, error + retry, not found, back); `tsc`, `check:tokens` clean. Staff library copy untouched (parity test green).
- **Live (web export, 375 px, glcheck shop):** 16 of 16 - register through the UI, tile opens the product, named stepper, 44 pt targets, contrast 4.70, Add to cart toast, cart store holds the line x2, Cart tab shows it with the payment radio group and the amount on the order button, Vietnamese product screen, no console error. **No order placed.** Throw-away customer `u17check@glcheck.test` deleted by SQL (counts 0). Demo products have price 0 and no images.
- **Docs:** BA `Sales/MobileScreens.md`, guide `user-guides/mobile-customer.md`, DEFERRED R108 closed.

### 2026-11-03 — ROADMAP P2-9 U5 Mobile: component library in both Expo apps, role colours, labels / touch targets, staff text through i18n, numeric aliases gone, styles finally compile (`feat/ui-u5-mobile`, on master, unmerged)
- **Library** `components/ui` in `mobile/customer` and `mobile/staff` (identical copies, parity test): Button (48 / 52 pt), TextField, Alert, Badge, Card, EmptyState, Skeleton, Spinner, QuantityStepper, Toast (+ `useToast`), BottomSheet, Screen (safe area, keyboard, scroll). **Screens:** customer Sign in, Register, Home, Search, Cart (named steppers, radio group, amount on the order button), Orders (cards, translated status), Order detail, Profile; staff Sign in, Dashboard, POS, Inventory (adjust in a bottom sheet), Deliveries - each with loading / empty / error + retry, labelled fields, named tabs, toasts instead of modal alerts. **Staff text is now i18n** (it was English in code). Business logic, requests and stores unchanged (asserted).
- **Colours:** every raw class / numeric alias / hex removed from `app/`, `components/`, `lib/`; `aliases: {}` for both apps in `build-tokens.js`; guard test in each app; `Screen` uses the white surface (brand text on the grey page was 4.49:1).
- **Found and fixed (pre-existing):** the apps had **no `metro.config.js` / `global.css`**, so NativeWind never styled anything; the lock pinned `nativewind` 4.2.6 (needs `react-native-worklets`; `expo export` failed, R68) → 4.1.23; staff lacked `react-native-reanimated` and the hoisted `@react-native/js-polyfills`; zustand's `import.meta` (Babel plugin); the sign-in guard navigated before the navigator mounted; the staff inventory list read wrong field names.
- **Tests:** customer 54 + staff 38 Jest tests (components, screens with the request payloads field by field, translations, colour guard, parity); `tsc`, `check:tokens` clean.
- **Live:** `expo export --platform web` served locally with `/api` proxied to the glcheck shop, headless Chrome at 375 px: **customer 29 of 29** (throw-away customer `u16check@glcheck.test` registered through the UI and deleted by SQL, counts 0; the cart was seeded in browser storage, no order placed) and **staff 23 of 23, read-only** (signed in as the test admin; adjust sheet opened and cancelled; POS line local only). **Not verified: a native build or a device** (no Android SDK).
- **Open (DEFERRED):** R68 (native / device), R107 (staff: Adjust endpoint gone, shipments list 404 via the Gateway), R108 (customer app has no product screen or add to cart), R109 (smaller).
- **Docs:** BA `Sales/MobileScreens.md`, `POS/StaffAppScreens.md`; guides `user-guides/mobile-customer.md`, `mobile-staff.md`; components-guide "Mobile (React Native)", adoption roadmap, tokens guide, mobile-apps.md, CLAUDE.md.

### 2026-11-02 — ROADMAP P2-9 U4 Storefront: Vue component library, shop shell and journeys on the standard, `brand-*` aliases gone (`feat/ui-u4-storefront`, on top of `refactor/ui-u3-part2-colours-settings`, unmerged)
- **Library** `storefront/src/components/ui`: Button, FormField + Input / Select / Textarea / Checkbox, Alert, Badge, EmptyState, Skeleton, Spinner, Toast (+ `useToast`), Drawer, Pagination, QuantityStepper, Stepper, PriceText, and `useMoney()` (today's USD / VND rule in one place). **Shell:** skip link, header with labelled language select and cart count, mobile drawer menu, footer with payment methods; **pages:** Home, list (labelled search / sort, skeleton, empty with clear, pagination), detail (stock note, stepper, sticky mobile bar, toast), cart (named steppers / remove), checkout on a `Stepper` with per-field errors, radio group and the amount on the pay button, payment result (icons, no emoji), confirmation, account layout with menu, order cards with translated status badge, profile, centred auth card - all text through i18n (Login / Register / Profile were hard-coded English). Business logic untouched.
- **Colours:** codemod over 14 files (159 raw classes + `brand-500/600`), `aliases: {}` for the Storefront in `build-tokens.js`, guard test; `.btn-brand / .btn-outline / .input` deleted from `style.css`. The guard regex now also covers purple / violet / pink / teal / cyan (both apps).
- **Tests (first in the Storefront):** Vitest + @vue/test-utils + vitest-axe set up; 35 pass (11 component tests, 22 page / shell / translation tests incl. the create-order payload field by field and the three checkout steps, 2 colour guards); vue-tsc, build, check:tokens clean.
- **Live (Docker, headless Chrome, 1280 and 375 px, shop glcheck):** 29 of 29 checks - skip link first Tab, labelled search, empty-result clear, add-to-cart toast and header count, register through the UI, checkout up to the review (**no order placed**) with linked errors, drawer opened by Enter and closed by Esc with the focus back, no horizontal scroll at 375 px, sticky add-to-cart bar, wrong then right password, worst contrast 4.70, no console error; before / after screenshots compared. The throw-away customer `u15check@glcheck.test` was deleted by SQL (AuthDB user, tokens, sessions, audit, outbox; CRM contact and outbox; Notification rows - counts 0). The first run found the Enter key check needed a real key event (test artefact, not a page bug).
- **Docs:** BA `docs/business/Sales/StorefrontScreens.md`, guide `docs/user-guides/storefront.md`, components-guide "Storefront (Vue)", adoption roadmap, tokens guide, DEFERRED (R69 Storefront fixed, R106 new), CLAUDE.md.

### 2026-11-02 — ROADMAP P2-9 U3 part 2: role colours everywhere, Settings (25) and sign-in (3) on the component library, Admin colour aliases dropped (`refactor/ui-u3-part2-colours-settings`, on top of `fix/misconfiguration-and-request-logs`, unmerged)
- **Colours:** a codemod (dry run listed nothing unmapped) moved 56 files from raw palette classes (1,007 occurrences) and the numeric aliases to the role tokens; `noRawColours.test.ts` keeps them out; the `primary-*` aliases are removed from the Admin preset (`build-tokens.js`, Admin `aliases: {}`). `ink-muted` darkened to #616876 and two contrast rules added (on surface-muted, on brand-soft) after the live contrast walk measured 4.39:1.
- **Settings and sign-in:** every Settings form is `FormField` / `Input` / `Checkbox` / `Button` / `Alert` with a "Saved." toast and the server's text on refusal; tabs through the new shared `TabList` / `PageTabs` (`DocTabs` renamed); platform feature-flag toggles ask first; Licence on the library; Login / Two-factor / Twitter callback with labelled fields, alerts and a status. `Checkbox` is now a block. No API, payload or permission change.
- **Tests:** 291 pass (64 new: `settings.forms.test.tsx` table-driven over 26 pages - loads, axe, every tab, Save = one write + "Saved.", refusal text, read-only -, `auth.pages.test.tsx`, `noRawColours.test.ts`, translations); tsc, build, check:tokens clean.
- **Live (Docker, headless Chrome):** 43 of 43 (shop admin) and 51 of 51 (platform operator) checks: all 27 Settings routes load without a console error, no legacy class left, arrow keys move the tabs, worst text contrast >= 4.5; the sign-in page used by the walk itself; one real write - General › Tenant › Site name changed, "Saved.", kept after reload, restored to its original (empty). Two defects found and fixed in the walk (muted text 4.39:1; stacked checkboxes running together).
- **Docs:** BA `docs/business/Identity/AdminSettingsScreens.md`, Vietnamese guide `docs/user-guides/settings-and-sign-in.md`, components-guide (Settings / sign-in rows, U3 part 2 notes), tokens guide, design-system foundations / accessibility (ink-muted), DEFERRED (R69 Admin, R92 fixed, R105 new), CLAUDE.md.

### 2026-11-02 — R101: configuration faults stay 500, every service writes a request log (`fix/misconfiguration-and-request-logs`, on top of `refactor/ui-accounting-journals-bills-invoices`, unmerged)
- **Fix:** `ServiceMisconfiguredException` (Shared exceptions; `GlobalExceptionMiddleware` maps it to 500 with the generic text, the key name stays in the log) replaces the plain `InvalidOperationException` for missing configuration in Identity (Facebook, Twitter, TokenService, AuthDbContext), ChatBot (Anthropic, OpenAI) and Shared (JWT options, service auth, token issuer, AES protector, certificate loader, tenant-keyed cache). `LoggingExtensions.UseErpRequestLogging()` (5xx Error, /health not logged) is called before the exception handler in Identity, Product, Payment, Shipping, POS, Promotion, Notification, ChatBot, Reporting, Sales and Purchasing; nine of them also got `AddSerilogLogging` (Kafka shipping). ChatBot compose gained `KafkaSettings__BootstrapServers`.
- **Tests:** Shared 123 (5 new: 500 hides the key, plain refusal still 400, never a refusal, log levels), Architecture 75 (2 new: every service logs requests before the handler, no configuration throw as a plain InvalidOperationException; baseline lowered to 645), Identity 279, Payment 99, Sales 84, Purchasing 61; the 11 APIs build.
- **Live (Docker):** the 11 services redeployed; request lines seen for Payment, Product, POS, Identity, Notification, Reporting, Shipping and Sales (404 and 200 logged with their real status), no /health lines; Identity's Twitter authorize-url answered 500 with the generic text and logged the key at Error; LoggingService now holds entries for PaymentService, ShippingService, ReportingService, NotificationService. Found and fixed: ChatBot could not reach Kafka (no setting). No data created.
- **Docs:** coding-standard (refusal table + logging rule), CLAUDE.md, SecurityReview note, LogsBackOffice section 0, DEFERRED (R101 a, c fixed; R104 new).

### 2026-11-02 — "A refusal is never a 500" (R99) and honest request logs (R100) (`fix/refusals-not-500`, on top of `fix/crm-activity-and-lead-qualify`, unmerged)
- **Finding:** ~658 places in the services throw `InvalidOperationException` / `ArgumentException` for expected refusals (wrong state, duplicates, not found); the middleware answered them 500, and the request log said `responded 500` even for handled 400s.
- **Fix:** `GlobalExceptionMiddleware` answers such an exception thrown by our own `ERP.*` assembly as 400 with its message (framework faults stay 500; origin read from `TargetSite`); duplicate role / tenant / permission codes are `DuplicateException` (409); `UseSerilogRequestLogging` now precedes the exception handler in the 6 services that have both. Not done (deviation from the plan): the scripted rewrite of "already exists" / "not found" messages - the existing exception types fix their message format, so a bulk rewrite would have changed texts; the central rule covers them (R101).
- **Guards:** `RefusalExceptionTests` (per-file ratchet `RefusalBaseline.txt`, 210 files / 658 throws; request-logging order), `ExceptionMappingTests` (5).
- **Tests:** Shared 116, Identity 279, CRM 17, Architecture 73, and the Accounting, Purchasing, Sales, Warehouse, Payment, Shipping, POS, Promotion, HRM, Notification suites all green. **Live (Docker):** duplicate role 201 then 409 (log: Warning "Request rejected (409 Conflict)"), opportunity advance past Negotiation 400, request log line `responded 400` at Information; throw-away rows deleted. Framework-fault 500 covered by the unit test only.
- **Docs:** conventions/coding-standard.md (exception table), SecurityReview, CRM AdminBackOffice, common-screen-behaviour.md, DEFERRED (R99, R100 fixed; R101), CLAUDE.md.

### 2026-11-02 — CRM backend: activities can be saved (R82) and lead qualification refuses clearly (R83) (`fix/crm-activity-and-lead-qualify`, from master, unmerged)
- **R82:** `Activities.CreatedBy` is NOT NULL but nothing set it, so `POST crm/activities` answered 500 and the `SalesOrderCreated` consumer failed on every order and requeued for ever (71 messages stuck). Fix: `Activity.Create` takes the author (token user in the API - a body value is overwritten - `SalesOrderService` for the consumer, else `system`), `CrmDbContext` fills a missing author on every new row, the consumer retries 5 times then drops (Warehouse pattern).
- **R83:** qualify without a contact (it built the opportunity with an empty contact id), an already qualified / lost lead, complete twice and cancel-a-completed-activity are now business-rule 400s with a message; nothing is added or saved on refusal.
- **Tests:** CRM 17 (11 new: author, command, consumer note, DbContext safety net, qualify refusals and success, activity state refusals), Architecture 70. **Live:** before: activity 500, qualify 500, queue 71 stuck; after: activity 201, qualify without contact 400, with contact 200, again 400, complete twice 400; the backlog drained into 71 "Sales order placed" notes authored `SalesOrderService` (real contacts now have their order notes - intended). Throw-away rows deleted by SQL.
- **Found:** R100 - the request-log line of a business-rule refusal reads `responded 500` (exception handler registered before the Serilog request logging), a logging accuracy issue across services.
- **Docs:** CRM/AdminBackOffice.md (author rule, qualification rules, CRM-8, CRM-9, UAT), user guide crm.md, DEFERRED, CLAUDE.md.

### 2026-11-02 — Identity backend: invite works (R89) and server-side lock-out guards (R91) (`fix/identity-invite-and-guards`, from master, unmerged)
- **R89:** `POST users/invite` answered 500 for every account not yet in the tenant (detached graph saved with `Update`, new membership treated as modified). Reproduced live (500), fixed with a tracked load (`GetForInviteAsync`) and no `Update`; 200 after the deploy.
- **R91:** `AdministratorGuard` (administrator = active, unlocked member with `identity:users:manage`): refuses lock / deactivate of yourself or the last administrator, taking the last admin's role, deleting or stripping the role that makes the only administrators, deleting CUSTOMER / STAFF / USER, deactivating the platform tenant (business-rule 400, en + vi). New `POST users/{id}/activate`.
- **Tests:** Identity 279 (16 guard tests on the real EF model, 4 invite tests that were red first), Architecture 70. **Live:** invite 200 / again 200, self lock 400, default role 400, platform tenant 400, activate 200 (messages also in Vietnamese); throw-away account and role deleted by SQL. New R99.
- **Docs:** Identity/AdminBackOffice.md (section 4.6, ID-9, ID-10, UAT 10-12), user guide identity.md, SecurityReview, DEFERRED, CLAUDE.md.

### 2026-11-02 — Backend security: cache keys without a tenant (R84 CRM, R86 Warehouse, R97 Sales) (`fix/cache-tenant-keys`, from master, unmerged)
- **Finding (reproduced live first):** the platform super admin was served glcheck's first page of CRM contacts; the same barcode in two shops resolved to the first shop's product. Cause: `ICacheService` keys without the tenant.
- **Fix:** CRM contact list / contact by id and Sales customer-order list lose their caches; Warehouse caches go through the new `TenantKeyedCacheService` (`AddTenantKeyedCache()` in the Warehouse API; keys `t:{tenant}:{key}`, no tenant = no caching, `settings:` untouched). Guard `CacheKeyTenantTests` in the Architecture tests.
- **Tests:** Shared 111 (8 new), WH 45, CRM 6, SO 84, Architecture 70 (2 new) - all pass. **Live:** after deploying crmservice, warehouseservice, salesorderservice each shop sees only its own contacts and its own barcode product, also on a cache hit; Redis holds `wh:t:{tenant}:...` keys only. The stock receipts made for the check (two shops) booked 4 journal entries that were deleted by SQL together with the throw-away inventory (R98).
- **Docs:** SecurityReview-2026-10.md (new section), CRM and Warehouse AdminBackOffice (caching notes), DEFERRED (R84, R86 fixed; R97, R98), CLAUDE.md.

### 2026-11-02 — ROADMAP P2-9 U3 batch 9: Accounting set-up (Tax rates, Fiscal periods, Chart of accounts, Bank accounts + reconciliation, 5 files) on the component library (`refactor/ui-u3-accounting-setup`, on top of batch 8, unmerged)
- **Pages:** tax rate dialog and deactivate, fiscal period dialog (end-before-start check, close / reopen with server reasons), chart of accounts (account dialog with locked fields, **Apply template** and **Deactivate** now confirm first), bank accounts (create, statements dialog, add statement) and `BankReconciliationModal` (**Post as fee / interest**, **Delete line** and **Reconcile** now confirm first; difference written in words). **Shared fix:** `Modal` gives the focus to the dialog still open when its opener is gone, so Esc works in stacked dialogs.
- **BA spec:** `docs/business/Accounting/AdminSetup.md` (linked in the BA-Accounting traceability); user guide `docs/user-guides/accounting-setup.md`.
- **Tests:** 204 pass (10 new in `accounting.pages.test.tsx` - validation, immutable fields, nothing sent before each confirm, server refusals as toasts, difference in words, Esc closes only the top dialog, translations; 1 new in `Modal.nested.test.tsx`); `tsc -b`, build, `check:tokens` clean.
- **Live (Docker, headless Chrome, glcheck):** 43 of 43 checks passed after the Modal fix (the first run found the focus problem). Throw-away tax rate, account, bank account, statement and a one-line CSV were created and deleted by SQL. **Not run:** Close / Reopen period, Apply template, Post as fee / interest, Reconcile (confirmations opened, then Esc). New risk R96.

### 2026-11-02 — ROADMAP P2-9 U3 batch 8: Commission plans, Payments, Shipments and System logs (4 files) on the component library (`refactor/ui-u3-payments-shipping`, on top of batch 7, unmerged)
- **Pages:** commission plan dialog and deactivate, Payments list with the Refund dialog, Shipments list with the detail dialog and the stacked Split dialog, System logs with the detail as a dialog (it was a drawer). **Plan-approved behaviour changes:** **Refund**, **Re-book**, **Cancel at the carrier** and **Split** ask for confirmation stating the consequence (nothing is sent before); the split grid states its problem in words; failed actions toast the server's reason; the logs drawer is a centred wide dialog opened by a View button.
- **BA specs:** `docs/business/Payment/AdminBackOffice.md`, `Shipping/ShipmentsBackOffice.md`, `Sales/CommissionPlansBackOffice.md`, `Reporting/LogsBackOffice.md`; user guide `docs/user-guides/payments-shipping-sales-logs.md`.
- **Tests:** 193 pass (18 new in four files: refund validation + confirm text + COD wording + server refusal, cancel / re-book / split confirms with no request before, split-grid states, commission rate bounds and fraction, logs permission redirect, dialog, URL filters, translations); `tsc -b`, build, `check:tokens` clean.
- **Live (Docker, headless Chrome):** 27 checks passed, 1 walk-script miss: glcheck (12/12: Payments and commission plans load; a plan created, a rate above 100 refused, deactivate Esc then confirmed; the throw-away row deleted by SQL) and the platform super admin (15 of 16: a shipment detail, the split grid with its written reason and disabled button, Esc closing only the top dialog, the cancel-at-carrier confirmation dismissed, a log opened as a dialog; the miss was the walk's own "Clear" lookup excluding table buttons, covered by the logs test). **Not run:** any refund (the tenant had no refundable payment), re-book, cancel at carrier, split. New risk R95.

### 2026-11-02 — ROADMAP P2-9 U3 batch 7: Purchasing + purchase order pages (5 files) on the component library (`refactor/ui-u3-purchasing`, rebased on batch 6, unmerged)
- **Pages:** RFQ list / detail / quotation, supplier invoice list / record / detail (three-way match) / Match settings, returns to vendor, purchase order list (reject dialog) and detail (receive goods): Modal, FormField, Button, Alert, toasts, EmptyState / no-results, Badge for verdicts and the lowest price. **Owner-approved behaviour changes (plan):** nine steps now ask for confirmation stating the consequence - RFQ Send / Cancel / Award (and Decline), invoice Approve / Approve with variance / Reject, return Ship / Cancel, order Approve / Finance approve, Receive goods ("cannot be undone"); every failure shows the server's reason (toast or alert); required fields and quantity limits are validated with linked errors; **R79 closed** (`common.error` translated).
- **BA spec:** `docs/business/Purchasing/AdminBackOffice.md` (state models, rules, PU-1..8, use cases, UAT); user guide `docs/user-guides/purchasing.md`.
- **Tests:** 175 pass on top of batch 6 (22 new: `purchasing.pages.test.tsx`, `orders.pages.test.tsx`: dialogs, no request before any confirm, reason rules, receive / return limits, fallback text, translations); `tsc -b`, build, `check:tokens` clean.
- **Live (Docker, headless Chrome):** 26 checks passed - 5 pages load without console errors, three dialogs validate and close with Esc, settings refuse a tolerance above 100, an RFQ walked end to end as the platform super admin (create → Send confirm dismissed then confirmed → quotation validated and saved → comparison → Award confirm opened and dismissed → Cancel confirmed), and the server's refusal on a supplier-less RFQ shown as a toast on glcheck. Throw-away rows deleted by SQL. **Not run:** order approve / receive (no submitted or receivable order existed), invoice approve / reject, return ship / credit, award (creates a PO) - they move stock or book bills. New risks R93, R94.

### 2026-11-01 — ROADMAP P2-9 U3 batch 6: the Settings + Identity dialogs (6 files) on the component library (`refactor/ui-u3-settings-identity`, from master, unmerged)
- **Pages:** Users (invite, edit profile, manage roles, lock / unlock, deactivate), Roles & permissions (role dialog, per-tick permission dialog with filter and counters, delete), Tenants, Carrier selection rules and Delivery fee rows (rule forms with range checks, delete confirm, "try a parcel" testers) and the Sent notifications detail dialog: Modal, FormField, Button, Alert, toasts, EmptyState / no-results. **Owner-approved behaviour changes:** deleting a carrier rule / fee row now asks first (it deleted at once); delete-role / lock / deactivate texts state the consequence; **Lock and Deactivate are hidden on your own row**; every action that failed silently now toasts the server's reason (lock, deactivate, delete role, tenant switch, permission tick, rule delete).
- **Not touched by design:** the 25 other Settings pages and 3 sign-in pages (R92).
- **BA spec:** `docs/business/Identity/AdminBackOffice.md` (users, roles, tenants, carrier / fee rules, notification history: actors, state models, rules, ID-1..8, use cases, UAT); user guides `docs/user-guides/identity.md`, `shipping-settings.md`, `notification-history.md`.
- **Tests:** 155 pass (22 new: `identity.pages.test.tsx`, `settings.dialogs.test.tsx`: dialogs, own-row guard, lock / deactivate / delete / rule-delete confirms with no request before confirming, invite hint and server reason, rule range validation, permission-tick refusal toast, translations); `tsc -b`, build, `check:tokens` clean.
- **Live (Docker, headless Chrome):** 68 checks passed - 43 on Identity as the platform super admin (3 pages and dialogs, own row, edit profile, lock / unlock with Esc and confirm, assign / remove a role, unknown e-mail and already-a-member invites, deactivate, a role created / ticked / filtered / renamed / deleted, a tenant created / deactivated / activated, the cross-tenant refusal shown) and 25 on Settings as the glcheck admin (notification detail and search, carrier rule and fee row added / refused range / edited / delete confirm / deleted). All throw-away rows deleted by SQL (security audit rows kept). Not run: the Try buttons (real carrier quotes), actions on real users or tenants. New risks: **R89 (invite of an existing account answers HTTP 500)**, R90, R91, R92.

### 2026-11-01 — ROADMAP P2-9 U3 batch 5: the Inventory / Warehouse pages (12 files) on the component library (`refactor/ui-u3-inventory`, from master, unmerged)
- **Pages:** Stock list, product stock detail (KPIs, policy card, lots / serials / cost tabs, adjustment request), Warehouses, Locations (warehouse filter, occupancy bar), Stock adjustments (pressed-state filter, reject dialog), Stocktakes (list + detail), Transfers (list + form), Barcode, Valuation snapshots: every `fixed inset-0` is a `Modal`, linked "Bắt buộc" errors, server reasons in the UI, toasts, no-results with Clear. **Owner-approved behaviour changes:** Complete / Approve / Cancel stocktake, Ship / Complete / Cancel transfer and Close period each ask for confirmation stating the consequence; failed row actions show a toast (they were silent); the transfers list shows location codes.
- **Fixed on the way:** the adjustment request never worked from the Admin (reason sent as a name, API wants the number, HTTP 400); `serverMessage` reads a validation `errors` map; the location dialog's warehouse field had the plural page title as label.
- **BA spec:** `docs/business/Warehouse/AdminBackOffice.md` (shipped vs the aspirational `module-07`, state models, rules, acceptance criteria WH-1..8, use cases, UAT); user guide `docs/user-guides/inventory.md`.
- **Tests:** 133 pass (`inventory.pages.test.tsx`: dialogs, reject reason, stocktake and transfer confirms with no POST before confirming, new-transfer validation, valuation close confirm, translations; `serverMessage` errors map); `tsc -b`, build, `check:tokens` clean.
- **Live (Docker, headless Chrome, glcheck admin):** 45 checks passed: 9 pages; warehouse + 2 locations created; a transfer saved, its Ship confirm opened and dismissed, then cancelled after the confirm; an adjustment requested ("waiting for approval") and rejected with a reason; a stocktake started, its Complete confirm dismissed, then cancelled; the Close-period confirm dismissed. All test rows deleted by SQL. Not run: approve adjustment, complete / approve stocktake, ship / complete transfer, close period (R87). New risks: **R86 (cache keys without tenant, security)**, R87, R88.

### 2026-11-01 — ROADMAP P2-9 U3 batch 4: the CRM screen (5 tabs, 11 dialogs) on the component library (`refactor/ui-u3-crm`, from master, unmerged)
- **Screen:** Contacts (+ Tags dialog), Leads, Opportunities, Cases, Activities: every `fixed inset-0` is a `Modal`, fields `FormField` with linked "Bắt buộc" errors, refusals an `Alert` with the server reason, saves a toast, filtered lists a no-results state with Clear; tab shell with the tab in the URL and arrow-key navigation. **Small behaviour changes (owner-approved):** Qualify explains the opportunity it creates and asks first; Close case and Cancel activity ask first; a new opportunity proposes a close date 30 days ahead (the old default, today, was always refused by the server); the stage counters filter the list; priority is a coloured badge; a "Reassign" title when a case already has an assignee.
- **BA spec:** `docs/business/CRM/AdminBackOffice.md` (actors, state models, rules, acceptance criteria, use cases, UAT); user guide `docs/user-guides/crm.md`.
- **Tests:** 115 pass (`crm.pages.test.tsx`: 5 tabs x empty state, dialog, linked errors, axe, Esc; tab URL + arrows; Qualify / Close / Cancel confirm before any POST; future default date; stage chip; tags; translations); `tsc -b`, build, `check:tokens` clean.
- **Live (Docker, headless Chrome, glcheck admin):** 31 checks passed: 5 tabs from the URL, a real contact -> lead -> contacted -> qualified (opportunity created) -> opportunity with the default date saved -> advanced -> lost with reason -> case opened -> resolved -> closed after the confirm -> activity cancelled after the confirm (seeded by SQL); every test row deleted. **Found in the backend:** R82 (creating an activity returns 500, also breaks the SalesOrder consumer), R83 (qualify without contact -> 500), **R84 (contact list cached without tenant in the key, security)**, R85. Not walked: tags, assign, Win, Complete.

### 2026-11-01 — ROADMAP P2-9 U3 batch 3: the 6 HRM pages on the component library (`refactor/ui-u3-hrm`, from master, unmerged)
- **Pages (13 dialogs):** Attendance (check-in, check-out, mark absent), Leave requests (submit, reject; approve / cancel confirm), Payroll (process with its result step, generate, pay slip detail with the cancel-reason flow), Salary profiles (salary terms, dependents), Payroll settings (rate set), Work shifts: every `fixed inset-0` is a `Modal`, fields `FormField` + `Input` / `Select` / `Textarea` / `Checkbox` with linked "Bắt buộc" errors, refusals an `Alert` with the server reason, saves a toast, filtered lists a no-results state with Clear. One shared `useEmployeePicker`. Codemod for the regular dialogs, Payroll / Salary profiles / Payroll settings by hand; no payload, query key, permission or calculation changed.
- **Tests:** 98 pass (`hrm.pages.test.tsx`: 5 pages x empty state, first dialog, linked errors, axe, Esc; salary profiles; Clear; pay slip detail opened from a mocked slip, reason before cancel, no POST / PUT on open; translations test); `tsc -b`, build, `check:tokens` clean. Found while testing: HRM APIs use `gatewayClient`, so the mock must export it too.
- **Live (Docker, headless Chrome, glcheck admin):** 12 checks passed (5 pages: load, no old modal, first dialog focused, empty Save errors linked, Esc, no console error; salary profiles no console error; a real work shift saved with the success toast, then removed by SQL). Not walked: money flows and saves listed in R81. Docs: `docs/user-guides/hrm.md`, components-guide.

### 2026-11-01 — ROADMAP P2-9 U3 batch 2: the Products pages on the component library (`refactor/ui-u3-products`, from master, unmerged)
- **Pages (11 files):** Brands, Categories, Product attributes, Price lists (create dialog with item rows, channel / currency form), Variants tab, UoM conversions tab (their 6 dialogs are `Modal`), the product form (per-field errors, toasts, status actions as `Button`), the product list (no-results state with Clear), the images tab (DataTable, keyboard-reachable drop zone) and the attribute tab / `DynamicAttributeField` (every dynamic input labelled). Scripted for the 4 regular dialogs, the rest by hand.
- **Found and fixed:** Brands, Categories and Price lists had no en / vi translations at all (raw keys on screen); `DataTable`'s empty actions header had no accessible name; the drop zone nested a control. New test checks every key used by the folder.
- **Tests:** 89 pass (`products.pages.test.tsx`: dialogs, linked errors, empty / no-results, axe, translations); `tsc -b`, build, `check:tokens` clean.
- **Live (Docker, headless Chrome, glcheck admin):** 18 checks passed (list, 4 dialog pages, new product errors, product detail with 4 tabs and the variant dialog, a real brand save with toast and a duplicate code refused). Not walked: image upload, variant / price-list item saves. New risks R79, R80; R76 also seen on Brands. Docs: `docs/user-guides/products.md`, components-guide.

### 2026-11-01 — ROADMAP P2-9 U3 batch 1: the 17 Master data pages on the component library (`refactor/ui-u3-masterdata`, from master, unmerged)
- **Pages:** Departments, Positions, Employees (4 dialogs), Units of measure, Geography (4), Languages, Companies, Branches, Divisions, Teams, Business units, Cost / Profit centers, Calendars (2), Team assignments (2), Currencies (2), Payment terms: every `fixed inset-0` dialog is a `Modal` (focus trap, Esc, scroll lock), fields are `FormField` + `Input` / `Select` / `Textarea` / `Checkbox` with a visible, linked "Bắt buộc" error (18 required fields had none), refusals are an `Alert` with the server reason, saves show a toast, buttons are `Button`. Mostly scripted (codemod) then reviewed. `lib/serverMessage.ts` replaces the copies (R73).
- **Tests:** 74 pass (`masterdata.pages.test.tsx`: 17 pages x empty state, add dialog, linked errors, axe, Esc; `serverMessage.test.ts`); `tsc -b`, build, `check:tokens` clean.
- **Live (Docker, headless Chrome):** 17 pages x 2 checks = 34 passed as the platform super admin (the `glcheck` admin lacks the manage permissions on 11 pages, R77); a real Payment-term save showed the success toast; a duplicate code returned a generic 500 text (R76). Test row removed. Not walked: Employees profile / transfer / terminate saves, calendar days, exchange-rate tab. New risks R75-R78. Docs: `docs/user-guides/masterdata.md`, masterdata-admin-guide, components-guide (migration status).

### 2026-10-31 — ROADMAP P2-9 U2: Admin component library + test framework + 10 pilot pages (`feat/ui-u2-core-components`, stacked on U1, unmerged)
- **Library** (`admin/src/components/ui/`): Button, Spinner / Skeleton, FormField + Input / Textarea / Select / Checkbox / Switch, Modal (portal, focus trap, Esc, scroll lock, nested), Toast (`ToastProvider` in App.tsx), Alert, EmptyState, Badge + one status → role map. `ConfirmDialog`, `ReasonDialog`, `ProductPickerModal`, `StatusBadge` and `DataTable` (new optional props: skeleton loading, `emptyState`, sticky header, right-aligned columns, sortable headers) rebuilt on them with their old props, so the 42 pages using the dialogs gained Esc / focus trap with no edit.
- **Tests:** Vitest + Testing Library + axe in Admin (`npm test`): 54 tests, all green; `tsc -b` clean; Admin JS +5.8 kB gzip over U1.
- **Pilot pages:** Promotions, Flash sales, Loyalty, POS Transactions / Shifts / Z report / Terminals, Returns, Webhooks, Message templates (no `fixed inset-0` left in them; success = toast, refusal = Alert, empty / no-results states).
- **Browser walk-through** (headless Chrome, `glcheck`): 14 checks passed after the redeploy (dialog focus / Esc / scroll lock, linked field error, server-refusal Alert, success toast, no-results state, read-only template); it found one real defect (a control with `w-52` also got `w-full`), fixed and covered by a test. Webhook delete traced separately (DELETE 204, row gone). Test rows removed. Not walked: R72. New risks R71-R74; DS-2 closed. Docs: `docs/frontend/components-guide.md`, `docs/user-guides/common-screen-behaviour.md`.

### 2026-10-31 — ROADMAP P2-9 U1: design tokens + Lucide icons in the four apps (`feat/ui-u1-tokens-icons`, unmerged; branched from master)
- **Tokens:** `docs/frontend/design-system/tokens/tokens.json` is the source; `tools/build-tokens.js` generates Admin / Storefront (`tokens.css`, `tokens.ts`, `tokens.preset.cjs`) and Customer / Staff apps (`theme/theme.ts`, `tailwind.tokens.js`); `npm run check:tokens` in each app fails on drift, on a failing contrast pair and on a hex literal in app code. Base classes (`.btn*`, `.input`, `.card`, body, `.btn-brand`) read role tokens; Admin action colour is now `#0369a1` (white text 5.93:1, was 4.10:1), control border and placeholder meet AA / 3:1. Old numeric names (`primary-600`, `brand-500`) are aliases until U3.
- **Icons:** Lucide replaces emoji in the Admin sidebar (114 items, collapsed items have a title), header, bell, saga marks, warnings; Storefront header / placeholders / checkout / payment result / chat; both mobile tab bars and the Customer cart / profile / search / home screens. Chart colours come from tokens.
- **Checks:** `tsc -b`, `vue-tsc -b`, `tsc --noEmit` (both mobile apps) clean; Admin and Storefront deployed to Docker and viewed in headless Chrome as `glcheck` (login, Returns, Webhooks, Reports, Storefront home) — the first browser look at the P2-1b screens too. **Not verified:** the mobile bundle / device (R68), pages other than the five seen. New risks R67-R70; DS-1 and DS-3 closed. Guide: `docs/frontend/tokens-and-icons-guide.md`. Next in the owner's order: U2 (core components) or the backend list.

### 2026-10-31 — User guides for the P2-1b screens (`docs/user-guide-p2-1b`, docs only, unmerged)
- New folder `docs/user-guides/` (Vietnamese, for shop staff): Returns, Webhooks, Message templates, with an index. Written from the code, the Vietnamese labels and the BA documents; no screenshots yet (the screens have not been walked through in a browser).

### 2026-10-31 — ROADMAP P2-1b: Shipping returns screen, Notification webhooks and template editing (`feat/p2-1b-returns-webhooks-templates`, stacked on R43, unmerged)
- **Shipping** (migration **011**): `GET shipments/returns` (paged; status, search, needs attention), `POST returns/{id}/rebook`, `POST returns/{id}/cancel` (at the carrier first). **Notification** (migration **014**): `WebhookUrlRules` moved to `ERP.Shared.Security` (Identity uses it too); webhooks keep a sealed secret that an edit keeps, validate address and events, have an event catalog, `POST test`, a delivery log (`WebhookDelivery`, 30 days) and fire `notification.failed`; templates: update, activate / deactivate, delete, override, preview; a switched-off template skips the message; both controllers moved to attribute authorization (allowlist −2).
- **Admin**: Returns page, Webhooks page, Templates editor (placeholder chips, live preview), menu, en / vi. Guide: `docs/frontend/shipping-notification-admin-guide.md`.
- Tests: SHP 176, NTF 57, Identity 259, Shared 103, Architecture 68; `tsc -b` clean. Live on `glcheck` (fake GHTK, example.com as a webhook target): UAT S1…S7, W1…W7, T1…T6 in the two BA docs. Not done: a browser walk-through; a webhook answering 2xx. Next in the owner's order: **U1** (UI tokens + Lucide icons, branch `docs/ui-design-standard`).

### 2026-10-28 — ROADMAP R43: cash on delivery captured per parcel (`feat/r43-per-parcel-cod`, unmerged)
- **Payment** (migration **009**): `PaymentCapture` per shipment (unique key = idempotency), `Payments.CapturedAmount`, status `PartiallyCaptured`, `Payment.CapturePart`; `PaymentProcessed` per parcel with `CaptureId` / `CapturedTotal`; refunds capped at `Collected`; the delivery consumer no longer waits for the last parcel. **Accounting** keys the entry and the invoice credit by capture; **Reporting** (migration **009**, `FactPaymentCaptures`) adds each part once; **Notification** sends one receipt per part; **Admin** shows "Partly collected".
- Fixes found by the live check: Reporting dropped payment events with a numeric method and counted split payments twice (`PaymentAuthorized` created the fact).
- Tests: PAY 99, ACC 595, RPT 18, NTF 19, SHP 169, SO 84, Architecture 68, Shared 103; `tsc -b` / `vue-tsc` clean. Live on `glcheck` (fake GHTK): UAT C1…C6 in `OnlinePayments.md` §13. Next in the owner's order: P2-1b, then U1.

### 2026-10-28 — ROADMAP P2-9: UI design standard for Web + Mobile (`docs/ui-design-standard`, document only, unmerged; branched from the P2-1a branch)
- **Written** in `docs/frontend/design-system/`: README (decisions, principles), foundations (colour roles for two themes, type, space, radius, motion, breakpoints, density, Lucide icons with the emoji → icon map for every nav / tab icon), components (spec + mapping to today's code), patterns-web (page-state matrix, Admin shell / list / form / detail / dashboard / settings, Storefront journeys), patterns-mobile (Customer + Staff screens, offline, scan), content-and-i18n, accessibility (computed contrast table), adoption-roadmap (U1–U7), `preview.html` (both themes, buttons, inputs, badges, tables, states, phone mock-up) and `tools/contrast.js`.
- **Findings that change today's values:** white on Admin button `#0284c7` is 4.10:1 (fails AA) → Back-office action becomes `#0369a1` (5.93); placeholder `#9ca3af` is 2.54 and control borders `#d1d5db` 1.47 → `#6b7280` (4.83).
- No code under `src/` changed. Not done: dark mode, accessibility audit of existing pages, shared money / date helpers (rules written). Next: owner chooses U1 or continues the backend.

### 2026-10-28 — ROADMAP P2-1a: Promotion + POS back office in the Admin app (`feat/p2-1a-admin-promotion-pos`, unmerged)
- **Backend** (no migration, no event): Promotion `PUT promotions/{id}` (draft only, `Promotion.Update`; other status = HTTP 400) and `GET promotions/{id}/coupons`; POS `GET pos/transactions` and `GET pos/shifts` (paged, filtered, newest first, last day inclusive, unknown status = 400) and `GET pos/terminals/{id}`.
- **Admin**: groups *Promotions* (promotions with coupons dialog, flash sales, loyalty) and *Point of sale* (transactions with void, shifts with cash difference, Z report, terminals); `api/promotion/promotion.api.ts`, `api/pos/pos.api.ts`; `promotion.*` / `pos.*` / `nav.*` in en + vi. Guide: `docs/frontend/promotion-pos-admin-guide.md`.
- Tests: PRM 17, POS 15, Architecture 68; `tsc -b` clean. Live on `glcheck` (API level, data removed): UAT S1…S6 / S1…S9 in the two `AdminBackOffice.md` docs. Not done: a browser walk-through of the screens. Left in P2-1: P2-1b (Shipping returns page, Notification webhooks / template edit), P2-1c (`/settings` index, permission constants).

### 2026-10-28 — ROADMAP P1-11d (2/3): several parcels + returns through the carrier (`feat/p1-11d-returns-and-parcels`, unmerged)
- **Shipping** (migration **010**): `Shipments.ParcelNo/ParcelCount`; `POST shipments/{id}/split` (`SplitShipmentCommandHandler`, `ParcelSplitPlanner`: books the new parcels first, cancels the original, undoes everything on a refusal); `ReturnBookingService` books the way back as the forward booking with the addresses swapped (`internal/v1/returns`); `ReturnShipment` carries the carrier booking and goes through the same webhook / polling path; `DeliveryConfirmed(OtherParcelsPending…)`, `ReturnReceived(OtherReturnsPending)`.
- **Sales** (migration **017**): `return/approve` (asks Shipping; unreachable = refused, answered-but-nothing-booked = approved by hand), `CompleteReturn` waits for the goods when a pickup is booked, the order is Delivered with the last parcel; the order read is no longer cached. **Payment**: the COD is captured with the last parcel (one payment per order).
- **Admin**: split dialog + parcel badge, return panel (approve / book again / goods received / refund waits).
- Tests: SHP 169, SO 84, PAY 84, Architecture 68, Shared 103; `tsc -b` clean. Live on `glcheck` (fake GHTK): UAT S12…S17 in `ParcelsAndReturns.md`. Not done: browser walk-through, a carrier refusal live, Viettel Post / GHN reverse orders. Next: `feat/p1-11e-jnt-vtp`.

### 2026-10-28 — ROADMAP P1-11c (1/3): delivery fee table (`feat/p1-11c-fee-table`, unmerged)
- **Shipping** (migration **009**): `ShippingFeeRules` price list (province × weight band), `ShippingFeePolicy` picks the first matching row by priority else the flat fee, the free threshold on top; `POST api/v1/shipping/fee` + `POST internal/v1/shipping-fee` take the province and the cart (weights from ProductService); `api/v1/shipping/fee-rules` CRUD.
- **Sales** (migration **016**): the fee request carries province + lines; `CompleteReturn(amount, refundShippingFee)` refunds the goods and the delivery fee only when ticked (the admin used to send the order total, i.e. refund the fee by default).
- **Accounting** (migration **027**): posting key `ShippingRevenue` (5113 Vas99, 4000 simple, falls back to sales revenue), `Invoice.ShippingNetAmount`, the entry splits goods and delivery.
- **Admin**: Delivery fees tab with a try-a-parcel box, return dialog with the tick, delivery column on invoices. **Storefront**: preview with province + cart.
- Tests: SHP 153, SO 78, ACC 593, Architecture 68; `tsc -b` / `vue-tsc` clean. Live on `glcheck`: UAT S7…S11 in `ShippingFee.md` §13.6. Next: `feat/p1-11d-returns-and-parcels`, `feat/p1-11e-jnt-vtp`.

### 2026-10-28 — R38: variants and service-token keys (`fix/r38-variants-and-service-token-keys`, merged as PR #45)
- **Product**: `IProductVariantRepository.AddAsync`; `CreateProductVariantHandler` adds the variant explicitly (it was tracked as Modified and refused, HTTP 500); a duplicate SKU is now a 400 `BusinessRuleException`.
- **Shared**: `TrustedCallerKeys` is its own throttled key cache (min 2 s between fetches per caller): a token with an unknown key id triggers a fetch before it is judged, so the first call after a caller restarts is accepted. Receivers redeployed: product, warehouse, promotion, shipping, masterdata, identity.
- Tests: Architecture 68 (variant creation on the real context, fails on the old handler), Shared 103 (rotation, throttle, caller down while restarting). Live on `glcheck`: variant 0.8 kg created via API (201, stored for the tenant); Sales redeployed and orders placed immediately: all 201. Next: P1-11c fee table (`feat/p1-11c-fee-table`).

### 2026-10-28 — ROADMAP P1-11b: delivery fee (`feat/p1-11b-shipping-fee`, merged as PR #44)
- **Shipping**: `ShippingFeePolicy` + `ShippingFeeService`; `GET api/v1/shipping/fee` (preview, any signed-in user, Gateway route) and `internal/v1/shipping-fee` (service token `salesorder`); `IProductWeightClient` (service token `product`) fills the parcel weight; Shipping now publishes service JWKS and trusts `salesorder`.
- **Product**: `internal/v1/product-weights` (grams, kg/g/lb/oz converted; trusts `shipping`).
- **Sales** (migration **015**): `ShippingFee`, `Address.Ward`; `IShippingServiceClient` (fail closed); created event carries the final total, fee and discount; saga command carries the ward. **Promotion**: points on goods only.
- **Storefront**: ward field, fee at review, fee in the confirmation. **Admin**: ward on the order form, fee line on the order, fee settings explained.
- Tests: SHP 125, SO 70, PRM 11, Architecture 66; storefront `vue-tsc` and admin `tsc -b` clean. Live on `glcheck`: UAT S1…S6 in `ShippingFee.md`. Not done: P1-11c; risk register R34…R38; DEFERRED 4w.

### 2026-10-27 — ROADMAP P1-11: carriers (`feat/p1-11-carriers`, merged as PR #43)
- **Shipping** (migration **008**; 008 + Sales 014 added to the runner): `ICarrierProvider` (GHTK, GHN, Viettel Post, J&T placeholder) replaces the global `ICarrierClient`; `CarrierProviderResolver` (platform switch → shop switch → complete account; `TenantCarrierCredentials` encrypted); `CarrierBookingService` + `CarrierSelector` (rules, then cheapest quote, failover; failure never swallowed); `CarrierWebhookService` (anonymous, shared secret, idempotent) + `CarrierTrackingService` + `CarrierTrackingSyncJob`; cancel at the carrier (also on `SalesOrderCancelled`); `Shipment.ApplyCarrierStatus` (forward-only state machine); API: shipments list, cancel-at-carrier, rebook, carrier rules CRUD, parcel quote, carrier accounts under settings; the toy per-kg quote removed. Registration lives in `AddCarrierIntegration` (a DI test resolves it).
- **Sales** (migration **014**): the order records the recipient's phone; the saga's shipment command carries phone, payment method, order total, COD amount and line prices.
- **Gateway**: anonymous routes `shipping-webhooks/{carrier}`. **Admin**: Settings → Shipping gets Tenant (pickup address) / Carriers / Carrier rules tabs and a system switch per carrier; new Shipments page. **Storefront**: phone at checkout.
- Tests: SHP 112 (was 9), SO 61 (was 52); Architecture 59/59; admin `tsc -b` and storefront `vue-tsc` clean. Live on `glcheck` against a **fake carrier server** (the real carriers cannot reach this stack): UAT-S1…S10 in the BA doc. Bugs found by the live check: carrier registrations missing from Program (fixed + DI test).
- Not done (P1-11b): DEFERRED §4v; risk register R26…R32.

### 2026-10-27 — Risk clean-up before P1-11 (`chore/risk-cleanup-p1-6-10`, on top of the unmerged P1-10 branch)
- **Identity** (migrations **030**, **031**): `DefaultTenantRoles` seeds CUSTOMER / STAFF / USER for every new tenant (030 repairs existing ones); registration needs no tenant code, uses the e-mail as account name (display name separate), user name unique per tenant (031); `HubTokenResolver` reads the SignalR ticket from the Authorization header as well as the query (the admin bell / chat hub negotiate was 401 everywhere).
- **Payment**: consumes `SalesOrderCancelled` (pending payment closed; captured never refunded); list filters `provider`, `needsReview`. **Accounting**: `PaymentProcessed` idempotent without a ledger entry. **Sales**: a customer reads their own orders without a permission (404 for others).
- **Clients**: mobile search / user name / order list, storefront order list, coupon and product types fixed; storefront `uuid()` for plain-http hosts; admin Payments filters; `.env.example` + docs for the mobile tenant host.
- **Guards**: `ClientApiContractTests`, `DatabaseRunnerTests` (29 unlisted migrations added to the runner). All 16 unit projects green (Architecture 59/59 after removing the obsolete key from the local k8s secrets file).
- **Browser walk-through** (Playwright + Chrome, 102 admin routes, storefront sign-up / orders): findings R19, open items R20…R25 in DEFERRED §6. Deployed: identity, payment, accounting, salesorder, notification, chatbot, admin, storefront; Identity 030 and 031 applied live.

### 2026-10-27 — ROADMAP P1-10: online payments (`feat/p1-10-online-payments`, unmerged)
- **Payment** (migration **008**; Payment 006–008 added to the runner): `IPaymentProvider` (VNPay, **MoMo**, **ZaloPay**) replaces `IPaymentGateway`; `PaymentProviderResolver` picks the provider and the CURRENT shop's keys (`TenantGatewayCredentials`, encrypted; platform switches `MoMoAvailable` / `ZaloPayAvailable`; `CodEnabled`); `GatewayNotificationService` is the one path for browser returns and server notifications (shop from the reference → verify with its keys → amount check → idempotent apply); endpoints `payment-gateway/methods`, `orders/{id}/checkout`, `orders/{id}/status`, `callback/{provider}`, `ipn/{provider}` (old VNPay routes kept); `ShippingDeliveryConsumer` captures COD on `DeliveryConfirmed`; refunds go to the payment's own gateway; a cancelled payment that receives money is flagged for refund.
- **Sales** (migration **013**): `SalesOrder.PaymentMethod`; the saga sends method / currency / customer / order number and skips the payment wait for COD; compensation always asks Payment to close the pending payment.
- **Gateway**: anonymous routes for `payment-gateway/callback|ipn/{provider}`; the rest authenticated. PaymentService in Docker now has `Security__SettingsEncryptionKey`.
- **Admin / Storefront / Mobile**: gateway cards + COD switch + refund button; real payment step, redirect, result page; picker, order screen. The storefront and mobile order calls now use the shapes the backend really reads and returns (`lineItems`, `orderId`, `orderNo`).
- Tests: PAY 81 (was 12), SO 50, WH 44, PO 61 unchanged; Architecture 53/54 (only the known `NoSharedTokenKeyTests`; one stale allowlist entry removed); `LiveSchemaDriftTests` green; `tsc -b` (admin), `vue-tsc` (storefront), `tsc` (mobile) clean. Live on `glcheck`: UAT-O1…O16 (see `OnlinePayments.md`); real sandbox calls to MoMo and ZaloPay (create, refund), notifications simulated. Bugs found live and fixed: unknown method was a 500, same-second references collided, a ZaloPay key remembered wrongly (only a test-setup issue), late money for a cancelled order. Test data removed.
- Not done (P1-10b): DEFERRED §4u; risk register R11…R18.

### 2026-10-26 — ROADMAP P1-9: warehouse replenishment (`feat/p1-9-replenishment`, unmerged)
- **Warehouse** (migration **009**, added with 007–008 to the runner): `Inventory` MinStock / MaxStock / SafetyStock / LowStockAlertedAt; low stock = available ≤ minimum; `EvaluateLowStockAlert` (one alert per time below the minimum, a closing message when stock recovers, repeat after 24 h for the scan); `PUT inventory/{id}/stock-policy`, `POST inventory/replenishment/scan`, `ReplenishmentScanJob` (`Replenishment:ScanHour`, UTC, default 2); `StockAlertEvent` carries SKU, available, min / max / safety.
- **Purchasing** (migration **013**): `PurchaseRequest` becomes a proposal (code, available, on order, min / max / safety, preferred supplier, price, lead time, links; statuses Ordered / Quoting); need = `max − (available + on order)`, refreshed not duplicated, closed when covered; `SupplierItem.IsPreferred` (`PUT suppliers/{id}/items/{itemId}/preferred`); `POST purchase-requests/create-orders` (draft PO per preferred supplier, one RFQ for the rest, idempotent); the alert consumer retries 5 times. No new permission (`purchase_request:manage`, `supplier:update`).
- **Admin**: Stock policy card, Min / Max columns, Purchase requests page (columns, selection, Create orders, Scan stock now, links), Preferred tick on supplier items.
- Tests: WH 44 (was 26), PO 61 (was 43), ACC 579 unchanged; Architecture 53/54 (only the known `NoSharedTokenKeyTests`); `LiveSchemaDriftTests` green; `tsc -b` clean. Live on `glcheck`: policy validation, one request per product with the preferred supplier's price, no duplicate alert on a second receipt, scan inside 24 h sends 0, create orders → 1 draft PO (14,700) + 1 RFQ, second run skipped, goods on order stop a new request, stock recovery dismisses the open request. Test data removed.
- Not done (P1-9b): DEFERRED §4t; risk register DEFERRED §6.

### 2026-10-26 — ROADMAP P1-8: purchasing RFQ, supplier invoices, returns to vendor (`feat/p1-8-purchasing-rfq-match-returns`, unmerged)
- **Purchasing**: RFQ + quotations + comparison + award (→ draft PO); `SupplierInvoice` with a stored three-way match (tolerances per tenant, default 0 % / 2 %), approve / approve-with-variance / reject / match again; `VendorReturn` (create, ship, credit). Migration **Purchasing 012** (11 tables; 009–012 added to the runner), **Identity 029** (nine permissions: rfq, supplier_invoice, vendor_return, purchasing_settings).
- **Accounting** (migration **026**): no bill from the order approval any more; the bill comes from `SupplierInvoiceApproved` (VAT, due date and received value as invoiced); price variance key `PurchasePriceVariance`; debit note and `Bills.CreditedAmount` from `VendorReturnCredited`; movement `ReturnedToVendor` → Dr GRNI / Cr Inventory.
- **Warehouse**: `MovementType.ReturnedToVendor = 6`, `IssueVendorReturnCommand` (all or nothing, idempotent, 5 attempts).
- **Admin**: Purchasing → RFQs, Supplier invoices, Returns to vendor, Match settings; *Receive goods* on the purchase order.
- Tests: PO 43 (was 9), ACC 579, WH 26; `LiveSchemaDriftTests` green; `tsc -b` clean. Live on `glcheck`: RFQ award at the cheaper quote, no bill at order approval, partial receipts, an invoice matched and booked as a bill, an invoice 5 % over held and approved with a reason (variance 45 on 632), an over-invoice held and rejected, a return that took stock 21 → 19 with its entries, a credit note that lowered the bill by 180, tolerances changed and re-matched. A bug found live (settings row inserted twice in one request) fixed in the last commit. Test data removed.
- Not done (P1-8b): DEFERRED §4s.

### 2026-10-26 — ROADMAP P1-6: customer notifications and unconsumed events (`feat/p1-6-event-consumers`, unmerged)
- **Notification**: `SalesOrderCreated` now carries the customer e-mail and order number; `OrderRecipients` / `UserContacts` projections; messages for order created / paid / shipment prepared / shipped / delivered / cancelled / returned, payment failed / refunded, loyalty points, coupon use, case resolved (platform templates, migration **Notification 013**); `DedupKey` = one message per fact; templates render case-insensitively incl. the subject; consumers retry 5 times; opted-out customers skipped quietly.
- **Promotion**: points earned once per order, reversed on `SalesOrderCancelled` / `Returned`. **CRM**: `OpportunityWon` and `CaseResolved` carry the contact (and e-mail).
- **Reporting** (migration **Reporting 008**): dead `sales-order-*` Kafka consumer removed; `FactCrmOpportunities`, `FactPaymentRefunds` (PartiallyRefunded vs Refunded), pay slip fact with net pay and breakdown, returned orders (G13, AH7, G14 closed).
- **Admin**: Settings → *Sent notifications*, *Message templates* (read-only).
- Tests: NTF 19, PRM 8, RPT 7, CRM 4 (new projects), SO 33; Architecture 53/54 (known `NoSharedTokenKeyTests`); `LiveSchemaDriftTests` green; `tsc -b` clean. Live on `glcheck`: full order → delivery → return produced 7 messages to the customer, points earned and reversed, partial then full refund in Reporting, won deal and resolved case. Local stack has no SMTP: messages end Failed ("Failure sending mail.") after retries.
- Not done (P1-6b): DEFERRED §4r.

### 2026-10-26 — ROADMAP P1-7: real payroll (`feat/p1-7-real-payroll`, unmerged)
- **HRM**: `PayrollCalculator` (pure; insurance with caps, progressive PIT with personal / dependent deductions, proration, overtime); tables `EmployeeCompensations`, `Dependents`, `PayrollRateSets` + `PitBrackets` (date-effective, seeded DRAFT defaults per tenant on first use), `LeaveBalances` revived; pay slip breakdown columns. Migration **HRM 008** (add to the runner: done in `RunAllScripts.ps1`). API: `salary-profiles`, `employees/{id}/compensations|dependents`, `payroll-settings/rate-sets`, `leave-requests/balances`; `payroll/process` now returns `{created, skipped}`.
- **Leave**: working days (Mon–Fri), annual balance checked at submit and approve.
- **Accounting**: keys `SocialInsurancePayable` 3383, `HealthInsurancePayable` 3384, `UnemploymentInsurancePayable` 3389, `PitPayable` 3335, `EmployerInsuranceExpense` 6421 (no SQL migration: keys resolve from the chart template); `ForPaySlip` posts the split.
- **Admin**: Salary profiles, Payroll settings (new pages), pay slip detail with pay / cancel and the skipped list, leave balance in the leave form.
- Tests: HRM 42 (was 8), ACC 569 (was 564); `LiveSchemaDriftTests` green; `tsc -b` clean. Live on `glcheck`: hand-calculated slips (net 27,215,000 and 52,748,600) equal the system's, balanced entries with the split, pay / cancel / reversal, a rate set picked by date, leave refused over the balance. Test data removed.
- Not done (P1-7b): DEFERRED §4q. **Rates are DRAFT: an accountant must confirm them.**

### 2026-10-26 — ROADMAP P1-5: saga completion (`feat/p1-5-saga-completion`, unmerged)
- **Saga**: `Saga:*` options (Payment 15, Stock 10, Shipment 15 min; 3 retries; 60 s check); `SagaRecoveryHostedService` pushes a stuck step and then compensates (refund + cancel + release); approval never retried. `GET` / `POST orders/{id}/saga[/retry]`. No schema change.
- **Shipping**: `ShipmentCreationFailed` instead of dropping the command; one shipment per order; consumer retries 5 times. **Sales** consumes `ShipmentCreationFailed`, `ShipmentFailed` (recorded), `DeliveryConfirmed` (→ Delivered, reason "Delivered (carrier confirmation)").
- **Returns**: `SalesOrderReturned` lists the shipped lines; **Warehouse** restocks at the issue cost (movement `Returned` = 5, lot `RET-…`), **Accounting** books Dr Inventory / Cr COGS, **Payment** refunds once per return. Warehouse / Payment consumers use the 5-attempt model.
- **Found and fixed in the live check**: Warehouse never read Sales' cancelled / shipped events (required `CorrelationId` Sales does not send): reservations of cancelled orders were never released and shipped stock never issued.
- **Admin**: *Order processing* card on the order page (steps, waiting time, retries, error, retry button).
- Tests: SO 33, SHP 9, WH 22, PAY 12, ACC 564; Architecture 53/54 (known `NoSharedTokenKeyTests`); `tsc -b` clean. Live on `glcheck`: no carrier → saga Failed, order Cancelled, payment Refunded, reservation released; with a carrier → saga Completed, ship, carrier confirms → Delivered, return → stock 8 → 10 at cost 50, refund 200,000, Dr 1561 / Cr 632 100; unpaid order → retried, manual retry, timed out → Cancelled; approval not retried. Test data removed, October closed again, saga test timeouts removed (service rebuilt with defaults).
- Not done (P1-5b): DEFERRED §4p.

### 2026-10-26 — ROADMAP P1-4: foreign currency and line-level bank reconciliation (`feat/p1-4-fx-bank-reconciliation`, unmerged)
- **Foreign currency**: invoices / bills carry currency, rate and foreign gross (base currency per tenant, default VND, in *Settings → Tax*); the rate is typed and can be suggested from MasterData (new `internal/v1/exchange-rates/effective` route, service token Accounting → MasterData; compose and k8s `ServiceAuth` settings added). *Mark as paid* takes the payment rate and posts the realized gain / loss (keys FxGain / FxLoss).
- **Period-end revaluation** (`accounting/fx/revaluation`, preview + post, panel on *Fiscal periods*): unrealized difference of open foreign receivables / payables at the closing rates, dated the last day and reversed the next day.
- **Bank reconciliation by line**: `BankStatementLines`, CSV import, automatic / manual match to the bank's ledger lines, difference to the closing balance, fee / interest posted from a line (keys BankFee / BankInterestIncome), reconcile only at difference 0. `BankAccountsController` moved to attribute authorization (allowlist shrank by one).
- Migration Accounting 025; drift test passes; ACC 563 tests, Architecture 53/54 (known `NoSharedTokenKeyTests`), admin `tsc -b` clean. Verified live on `glcheck` (rates by SQL: the tenant admin lacks the currency permission): 1,000 USD invoice → 24,000,000; received at 24,500 → Cr 515 500,000; bill 500 USD paid at 23,500 → Cr 515 250,000; revaluation +840,000 posted 31 Oct and reversed 1 Nov (found and fixed a tenant error when reversing an unsaved entry); CSV of 4 lines → 2 auto-matched, fee Dr 6427 75,000, interest Cr 515 12,500, difference 0, reconciled. Test data removed, October closed again.
- Not done (P1-4b): DEFERRED §4o.

### 2026-10-26 — ROADMAP P1-3b: VAT lines, settlement, e-invoice kinds, posting gaps, XML (`feat/p1-3b-vat-lines-settlement`, unmerged)
- **VAT lines** on invoices and bills (rates 0 / 5 / 8 / 10 %, goods not subject to VAT; table `VatLines`, migration 024), *Adjust VAT* by lines, bill approval with the supplier's rate, return by the invoice's VAT share, listing rows per line, return row 26.
- **VAT settlement** (`accounting/vat/settlement`, `settle`): Dr VAT output / Cr VAT input for the smaller balance, once per period (reverse to redo).
- **E-invoice**: replacement (original → Replaced, optional new rate applied first), adjustment (signed amounts, any number), **auto-issue** switch for invoices from orders.
- **Unposted documents**: `postedToLedger` / warning on invoices and bills, `posting-gaps` list and repost, bar + ⚠ in the admin. **XML** of the return (HTKK-style draft).
- Verified live on `glcheck` (October 2026 closed → warning, gaps, repost after opening; mixed-lines invoice 1,940,000 / VAT 140,000 and bill; listing and return incl. row 26; settlement Dr 3331 / Cr 1331 140,000, second settle 400; e-invoice issue → replace at 8 % (invoice VAT 143,703.70) → adjust −100,000 / −8,000; XML head). October 2026 was reopened for the check and closed again, settings restored, test data removed. Tests: ACC 495 (+40), drift test passes (migration 024), Architecture 53/54 (known failure), admin `tsc -b` clean. Migration 024 applied to the host DB; accountingservice and admin rebuilt from the branch.
- Not done (P1-3c): see ROADMAP; the return/pro-rata and auto-issue event paths are unit-tested only, admin screens type-checked not clicked.

### 2026-10-25 — ROADMAP P1-3: VAT, VAT listing / return, e-invoice adapter (`feat/p1-3-vat-einvoice`, unmerged)
- **VAT** on invoices (net / VAT / gross from the tenant's rate and price convention, override, *Adjust VAT*), returns (VAT inside the refund) and bills (new key `VatInput`, rate fixed at approval). Rate 0 (default) = behaviour as before. Migration 023 (`Invoices` / `Bills`.`TaxRatePercent`; `SubTotal` / `TaxAmount` already existed).
- **Reports → VAT**: sales / purchase listing with the check against the VAT account; simplified return 01/GTGT (csv / xlsx / pdf).
- **E-invoice**: `IEInvoiceProvider` adapter, `EInvoices` table, issue / cancel / lookup, sandbox provider; provider and series in Settings → Tax; VAT locked while issued.
- Verified live on `glcheck` (invoice 1,100,000 → Dr 131 / Cr 5111 1,000,000 / Cr 3331 100,000; bill → Dr 3388 2,000,000 / Dr 1331 200,000 / Cr 331; listings reconciled; return csv / xlsx / pdf; adjust to 8 % = 18,518.52; e-invoice issue → repeat 400 → adjust 400 → cancel → re-issue); the fiscal period October 2026 was reopened for the check and closed again; tenant tax settings restored; test data removed. Tests: ACC 455 (+48), drift test passes, Architecture 53/54 (known failure), admin `tsc -b` clean. Migration 023 applied to the host DB; accountingservice and admin rebuilt from the branch.
- Not done (P1-3b): see ROADMAP; the live check did not cover a return (unit-tested), and the admin screens were type-checked, not clicked.

### 2026-10-25 — ROADMAP P1-2l: day count, month-end accrual job, note-text history, notes in ja / zh / fr (`feat/p1-2l-accrual-job-daycount-history-languages`, unmerged)
- **Day count per loan** (schedule / actual-365 / actual-360): interest from the outstanding principal per day; default interest paid = interest of the days to the repayment; `interestDueToday` per installment. Migration 022.
- **Month-end job** `LoanInterestAccrualJob`: opt-in per tenant (closing policy switch, default off), accrues to the end of the previous month, skips a closed period, idempotent.
- **History of note texts** (`NoteTextRevisions`, `GET reports/notes/text/history`, History link in the editor).
- **Notes in Japanese, Chinese, French** (wording, section titles / hints, texts per language); PDF for fr, 400 for ja / zh (no CJK font). Translations are drafts.
- Verified live on `glcheck`: actual/360 accrual 5,000 + 0 + 5,000 and repayment Dr 341 1,000,000 / Dr 335 10,000 / Cr bank 1,010,000; job off → nothing, on → Dr 635 / Cr 335 5,800 dated 30 Sep; 3 text revisions; fr / ja / zh notes, PDF fr 200, ja 400, xlsx ja 200; test data removed, policy switched back off. Tests: ACC 407 (+36), drift test passes, Architecture 53/54 (known failure), admin `tsc -b` clean. Migration 022 applied to the host DB; `RunAllScripts.ps1` now also lists 021. accountingservice and admin rebuilt from the branch.
- Not done (P1-2m): rate changes, PDF for ja / zh, reviewed translations, browser click-through of the new admin pieces.

### 2026-10-25 — ROADMAP P1-2k: loan interest and receiving account, B03 / notes mapping, versioned note texts (`feat/p1-2k-loan-interest-mapping-versions`, unmerged)
- **Loans**: optional receiving account per loan (drawdown and repayments use it, else the Bank key); **accrued interest** (`accrue-interest` by calendar days of each installment's period, Dr 635 / Cr 335; the repayment clears it and books the rest, with the interest actually paid); cancel refused after accrual; interest check in the reconciliation. Migration 020, key InterestPayable.
- **Mapping** of a tenant's own chart now also feeds B03 direct, B03 indirect and the B09 tables (screen: statement select; side hidden where it does not apply).
- **Note texts per fiscal year** (migration 021): the report reads the text of its year, else the latest earlier year, else year 0; the editor has a year field and marks inherited texts.
- Verified live on `glcheck` (loan on account 1112, accrual 45 + 18, repayment Dr 341 1,000 / Dr 335 63 / Dr 635 37 / Cr 1112 1,100, cancel refused; own accounts in B03 and VI.2; 2026 → 2027 text inheritance); test data removed. Tests: ACC 371 (+32), drift test passes, admin `tsc -b` clean. Migrations 020 – 021 applied to the host DB.
- Not done (P1-2l): automatic monthly accrual, actual/360, history of text edits, other languages, browser click-through of the new admin screens.

### 2026-10-25 — ROADMAP P1-2j: loan posting, payment history, own-chart mapping, notes in English (`feat/p1-2j-loans-history-mapping-english`, unmerged)
- **Loans** post the drawdown (Dr bank / Cr 341, 2100 on the 14-account chart) and each repayment (principal + scheduled interest, Cr bank); option "already booked by hand" keeps older loans out; *Post drawdown* for an older loan without repayments; cancel reverses; `reports/loans-reconciliation` and a card on the Loans screen. Migration 016, keys LoanPayable / InterestExpense.
- **Payment history**: `PaymentApplications` (+ `Bills.ApprovedOn`, `Invoices.CancelledOn`, backfilled and flagged estimated) make the B01 / B09 split of trade receivables / payables exact for past dates; the "approximate" note only appears for estimated or missing dates. Migration 017.
- **Account mapping** for a tenant's own chart on B01 / B02 (`accounting/statement-mappings`, Reports → Account mapping). Migration 018.
- **Notes B09**: `lang=vi|en` with texts per language (migration 019), non-cash table from the journal, prior-period column; admin selectors.
- Verified live on `glcheck` (drawdown / repayment entries, reconciliation, past-date split, mapping 9001 → row 111 balances 270 = 440, English notes pdf / xlsx / csv); test data removed. Tests: ACC 339 (+38), Architecture drift test passes, admin `tsc -b` clean. Migrations 016 – 019 applied to the host DB.
- Not done (P1-2k): accrued interest, receiving account per loan, mapping for B03 / notes, versioned texts, other languages, browser click-through of the new admin screens.

### 2026-10-25 — ROADMAP P1-2i: 14-account layouts, off-balance accounts, loan ledger, B09 notes (`feat/notes-loans-offbalance`, unmerged)
- B01 / B02 / B03 (direct, indirect) and the notes choose their layout from the tenant's accounts (`ChartTemplates.Detect`): Simple14 layouts added. Found and fixed on the demo tenant: 421b took account 3100 twice.
- Off-balance: account type 6, accounts 001 – 008 in the Vietnamese template, register `OffBalanceEntries` (migration 013), `accounting/off-balance`, report `reports/off-balance`; journal and posting refuse class 0.
- Loan ledger: `Loans` / `LoanInstallments` (014), `accounting/loans`; B01 rows 320 / 338 split borrowings by the schedule, exact for past dates, capped by 341. `MaturityLedger` shared by B01 and the notes.
- B09: `NoteTexts` (015), `statements/notes` (28 sections, tables from the books, loans, off-balance), `notes/text`, PDF / Excel / CSV. Admin: Loans page, Off-balance page, report tabs Off-balance and B09 (with the text editor).
- Verified live on `glcheck` and SYSTEM; throw-away loan / off-balance / invoice data removed (the 001 test account is inactive, the profile is back to VND, note texts saved for the check remain). Tests: ACC 301 (+47), Architecture 53/54 (known), admin `tsc -b` clean. Migrations 013 – 015 applied to the host DB.
- Not done (P1-2j): posting link for loans, payment history, own-chart layouts, notes in English.

### 2026-10-25 — BA documentation for the other domains (`docs/ba-other-domains`, unmerged)
- Five BA-level documents written afterwards for work done before rule 10, same structure as BA-Accounting (objectives, actors, glossary, processes, FR with acceptance criteria, BR, use cases, data and states, integrations, permissions, UAT with real results, assumptions, open issues, traceability): `Warehouse/BA-Warehouse.md` (P1-1b), `POS/BA-POS.md` (P1-1c), `HRM/BA-Payslip-Lifecycle.md` (P1-1d), `Payment/BA-Refunds-and-Returns.md` (P1-1e, Payment + Sales), `Identity/BA-Authentication-Hardening.md` (P0-7, P0-8). UAT results are copied from the verified runs of those tasks; items covered by unit tests only say so. No code change.

### 2026-10-25 — ROADMAP P1-2h: B01 maturity split (`feat/b01-maturity`, unmerged)
- B01 splits trade receivables (131 → rows 131 / 211, new group 210) and payables (331 → rows 311 / 331) by the due date of open invoices and approved bills (`MaturitySplit`, 12-month rule, capped by the ledger, totals unchanged); note on past dates. `StatementEngine` got a `StatementMaturity` input; the B01 handler reads the open documents. No schema change.
- Verified live on `glcheck` with throw-away invoices / bills / a payables entry: 131 1,500 → 600 + 211 900; 311 1,000 + 331 400 (as of 30 Nov); 270 = 440; pdf / xlsx / csv 200; test data removed. Tests: ACC 255 (12 new), Architecture 53/54 (known), no frontend change.
- Not done (P1-2i): B09, off-balance accounts, loan ledger, other charts.

### 2026-10-25 — ROADMAP P1-2g: B03 by the indirect method (`feat/cashflow-indirect`, merged)
- `statements/cash-flow?method=indirect` (`IndirectCashFlowLayouts` / `IndirectCashFlowEngine`, layout B03-DN-GT): profit before tax, non-cash add-backs, working-capital changes from balance changes, interest / tax paid and investing / financing from the direct cash rows; indirect 20 reconciled with direct 20 (difference reported, never forced). Admin: Method selector on the B03 tab. No schema change.
- Verified live on `glcheck`: indirect 01 = 1,300, 09 = −1,500, 20 = −200 = direct; 70 = 300; `method=foo` → 400; pdf / xlsx 200. Tests: ACC 243 (16 new, incl. a consistent-ledger reconciliation), Architecture 53/54 (known), admin `tsc -b` clean.
- Not done (P1-2h): B09, off-balance accounts, maturity split, other charts.

### 2026-10-25 — ROADMAP P1-2f: PDF export of B01 / B02 / B03 (`feat/pdf-export`, merged)
- `format=pdf` on `statements/balance-sheet|income-statement|cash-flow` (`PdfWriter`, PDFsharp-MigraDoc 6 MIT; Noto Sans embedded via `PdfFonts`, OFL licence in `Reports/Fonts`); other reports → 400. Admin: "Export PDF" on the B01 / B02 / B03 tabs. No schema change.
- Master (with P1-2e) was deployed first: all 18 services rebuilt one at a time (parallel builds made Docker Desktop drop the connection); then accounting + admin rebuilt for this branch.
- Verified live on `glcheck`: three PDFs (76 / 62 / 65 KB) with correct Vietnamese, B01 on 2 pages, fonts embedded, signatories printed; 400 on trial-balance / flat cash-flow. Tests: ACC 227, Architecture 53/54 (known `NoSharedTokenKeyTests`), admin `tsc -b` clean.
- Not done (P1-2g): indirect method, B09, off-balance accounts, maturity split, other charts.

### 2026-10-24 — ROADMAP P1-2e: amount unit and company header (`feat/report-profile`, merged)
- Table `ReportProfiles` (migration `012_ReportProfile.sql`, applied to the local DB), `GET/PUT accounting/reports/profile` (write needs `accounting:accounts:manage`): company name, tax code, address, three signatories, default unit.
- B01 / B02 / B03 take `unit=vnd|thousand|million` (else the profile's unit, else VND): rows rounded half away from zero, totals added from the rounded rows, integrity checks on the exact amounts with a rounding-difference note; DTO has `unit`, `unitDivisor`, `header`.
  CSV / Excel print the company block above and the signatories below. Admin: unit selector, report-profile panel, header on screen.
- Verified live on `glcheck`: profile saved with Vietnamese text; B01 in thousand shows assets 4 vs sources 3 with `isBalanced` true and the note; `unit=vnd` exact; `unit=foo` → 400; CSV starts with the company block and ends with the signatories; xlsx 200.
  Tests: ACC 216, Architecture 53/54 (known `NoSharedTokenKeyTests`), admin `tsc -b` clean. BA: `BA-Accounting.md` (UAT-40 … 45).
- Not done (P1-2f): indirect method, B09, off-balance accounts, maturity split, PDF, other charts.

### 2026-10-24 — ROADMAP P1-2d: B03, closing policy, Excel (`feat/b03-yearend-xlsx`, merged)
- `statements/cash-flow` (B03-DN, direct method, rows by mã số via `CashFlowLayouts` / `CashFlowStatementEngine`, movement placed by counter-account prefix + direction, `unmapped` + closing-cash check, prior column). Draft layout.
- Closing policy: table `ClosingPolicies` (migration `011_ClosingPolicy.sql`, applied to the local DB), `GET/PUT fiscal-periods/closing-policy`; YearEnd = months only lock, the last period of the fiscal year writes one entry
  from the remaining cumulative balances. Switching allowed only between years.
- `format=xlsx` on every report (ClosedXML; `ReportTables` shared with CSV). Admin: B03 tab, "Export Excel", closing-policy panel on Fiscal Periods.
- Verified live on `glcheck`: B03 October 70 = 300 = cash-flow net change; YearEnd Oct + Nov lock without entry, December writes one entry (Dr 5111 2,400 / Cr expenses 600 / Cr 4212 1,800); January 2027 opens P&L accounts at 0; xlsx downloads.
  Tests: ACC 190, Architecture 53/54 (only the known `NoSharedTokenKeyTests`), admin `tsc -b` clean. BA document: `docs/business/Accounting/BA-Accounting.md` (UAT-25 … 39).
- Not done (P1-2e): indirect method, B09, off-balance accounts, maturity split, PDF, other charts, rounding.

### 2026-10-24 — ROADMAP P1-2c: B01 / B02 by indicator code (`feat/vas-statements`, unmerged)
- `statements/balance-sheet` (B01-DN) and `statements/income-statement` (B02-DN): rows by mã số built from account-prefix groups and formulas (`StatementLayouts`, `StatementEngine`), contra accounts
  signed by their natural side, 131 / 331 split by balance side, not-yet-closed result in row 421b, prior-period column, `unmapped` accounts + `isBalanced`. **Draft layout (Vas99 only) — accountant review needed.**
  The Vas99 template gained 2291–2294 and 2147. No schema change, no migration.
- `format=csv` on trial-balance/full, account-ledger (all rows), cash-flow and both statements (UTF-8 BOM, RFC 4180, formula-injection safe). Admin: tabs B01 / B02 with comparison, "Export CSV" buttons.
- Verified live (glcheck): B02 October 1900 / 1300 = the flat profit-and-loss; B01 270 = 440 = 3300 after closing (421b = 1300), prior column filled; CSV starts with the BOM; SYSTEM (14 accounts) shows everything unmapped.
- Not done (P1-2d, listed in DEFERRED-ISSUES): B03 by code / indirect method, B09, off-balance accounts, year-end closing, maturity split, Excel / PDF. Tests: ACC 164, admin `tsc -b` clean.

### 2026-10-24 — ROADMAP P1-2b: ledger, trial balance, cash flow (`feat/reports-ledger-cashflow`, unmerged)
- New reports (docs/business/Accounting/Reports.md): `account-ledger` (opening, lines with counter-accounts and running balance, sub-accounts rolled in, paged), `trial-balance/full` (opening / period /
  closing columns, roll-up to parents, totals + balanced check; the old list route keeps working), `cash-flow` (direct method by counter-account: operating / investing / financing, opening and closing
  cash, reconciliation check; cash↔bank transfers ignored, closing and voided entries excluded). Accounts get `IsCash` and `CashFlowCategory` (editable; defaults in the templates).
- **Needs Accounting migration `010_CashFlowAndLedger.sql`** (two columns + back-fill of the standard cash / investing / financing numbers). Drift test clean.
- Admin: Reports page tabs Ledger and Cash Flow, six-column trial balance, account modal fields. en / vi.
- Verified live (tenant glcheck, Vas99): loan, equipment, rent, customer payment, bank→cash transfer, sale on credit → cash flow operating / investing / financing, reconciled; trial balance totals balanced
  and parent 111 / 112 rolled up; ledger of the parent and of 131; closing October left the cash flow unchanged and showed the closing entry in the ledger of 5111.
- **New file docs/DEFERRED-ISSUES.md**: every problem left unfixed on purpose so far (security / ops, GL posting, verification gaps, chart) — read it before picking the next task.
- Tests: ACC 137, admin `tsc -b` clean.

### 2026-10-24 — ROADMAP P1-2: chart of accounts, void / reverse, period-end closing (`feat/vas-chart`, unmerged)
- Accounts: parent / sub-account tree (`GET accounts/tree`, `PUT accounts/{id}`, activate / deactivate with safety checks); a parent takes no postings (manual entries, posting-profile PUT and the
  engine refuse it). **Found and fixed:** the account list / get used a cache key without a tenant (`acc:accounts:all`), so one tenant could be served another's chart for 5 minutes — the
  account queries are no longer cached. Other services may use tenant-less cache keys too (not audited).
- Templates: `Simple14` (default, unchanged) and `Vas99` (~110 accounts, Circular 99/2025/TT-BTC which replaced Circular 200 from 2026-01-01; **suggested chart, accountant review required**);
  `POST accounting/chart/apply-template` only for a tenant without journal entries; new posting keys IncomeSummary / RetainedEarnings (added lazily, no migration);
  `Accounting:DefaultChartTemplate` for new tenants. SYSTEM / demo stay on the 14 accounts.
- Void (hand-written entry, open period) and reverse (optional date, no longer tied to the auto-posting switch); closing: checks + one `PeriodClosing` entry (revenue / expenses → 911 → 421) and
  reopen (voids it); P&L leaves out closing entries; the balance sheet adds the unclosed result so it balances before closing. Admin UI: accounts tree, reopen period, reverse / void buttons.
- Verified live in Docker (tenant glcheck, reset to a clean state): apply Vas99 refused while entries exist, then 109 accounts + 17 keys; 111 refused as a posting target, 1111 accepted; void, reverse
  at a date; BS balanced before closing via the unclosed result; close → 5111 / 6421 cleared into 911 and 4212 (700); P&L still 1000 / 300; reopen voids the entry; close again posts a new one.
- Not done (P1-2b): cash-flow statement, general ledger report, B01–B03 layouts, off-balance accounts. Tests: ACC 117, admin `tsc -b` clean (no eslint config in the repo).

### 2026-10-24 — ROADMAP P1-1e: refunds and returns → GL (`feat/gl-refunds`, unmerged) — closes P1-1
- Payment: `PaymentRefundedEvent` is raised by `Payment.CompleteRefund` only after the gateway confirmed (it used to be raised when the refund was requested, so declined
  refunds were published too); it carries `RefundId`, `Currency`, `Method`, `ProcessedAt`, `GatewayRefundId`. Payment events are Kafka-keyed by payment id. Over-refund → 409 (was 500).
  New `tests/unit/ERP.PAY.UnitTests`.
- Sales: `CompleteReturn` refuses a refund ≤ 0 or above the order total.
- Accounting: refund → Dr 1100 / Cr 1000|bank and the invoice's `AmountPaid` goes down; `SalesOrderReturned` → Dr 4000 (key `SalesReturns`) / Cr 1100; cancelling a paid order now
  cancels the invoice and reverses the revenue (cash stays as a receivable credit until the refund is booked). No migration.
- Not done: restock + COGS reversal of returned goods, refund triggered by a return, return lines (all P1-5); refund idempotency key / gateway timeout reconciliation.
- Verified live in Docker (SYSTEM tenant): invoice 1000 + captured payment; refund 400 → entry Dr 1100 / Cr 1000 and invoice `AmountPaid` 600, status reopened; over-refund refused;
  `SalesOrderReturned` published to RabbitMQ → Dr 4000 / Cr 1100 1000; refund of the remaining 600 → AR of the order nets to 0. Cancel-after-payment is covered by unit tests only.
- Tests: PAY 7 (new project), SO 6, ACC 88.

### 2026-10-24 — ROADMAP P1-1d: payroll → GL (`feat/gl-payroll`, unmerged)
- HRM: a pay slip can now be paid (`POST hrm/payslips/{id}/pay`) or cancelled while pending (`…/cancel`); `PaySlipPaidEvent` / `PaySlipVoidedEvent` are new,
  `PaySlipGeneratedEvent` carries gross, overtime, deductions and the period end. A cancelled slip no longer blocks its month (HRM migration `007`, filtered
  unique index; HRM 005–007 were also missing from `RunAllScripts.ps1`). Pay slip events are Kafka-keyed by pay slip id.
- Accounting consumes `hrm-topic`: Dr 5200 / Cr 2100 (net) + Cr 2100 (deductions) dated the end of the pay period (at most today); payment Dr 2100 / Cr bank;
  cancellation reverses. Keys `SalaryExpense`, `SalariesPayable`, `PayrollWithholdingsPayable` are added lazily. The consumer refreshes topic metadata every
  30 s (a not-yet-created `hrm-topic` otherwise left the subscription idle for 5 minutes).
- Still stubbed: payroll figures (5000 gross, 30 % lump deduction) — ROADMAP P1-7 brings insurance, PIT, employer cost.
- Verified live in Docker (SYSTEM tenant): 3 slips 2025-04 → 3 salary entries; pay → Dr 2100 / Cr 1000 3600; second pay and cancel-after-pay → 400; cancel + regenerate →
  entry Reversed + reversal + new entry. A first run showed the cancel overtaking its generation with random Kafka keys — fixed by keying on the pay slip.
- Tests: HRM 8 (new project), ACC 81. Needs HRM migration `007`.

### 2026-10-24 — ROADMAP P1-1c: POS sale → GL (`feat/gl-pos`, on top of `feat/gl-stock-cogs`, unmerged)
- POS events now carry the money: `TransactionCreated/Voided` → `Amounts` (subtotal, discount, tax, tenders), shift id, external payment id;
  `CashShiftClosed` → opening, counted, expected cash and variance. Accounting consumes `pos-topic` and posts Dr Cash / Bank, Cr Revenue
  (net of discount) + Cr VAT; a void reverses it; a cash difference goes to the new `CashOverShort` key (5100). COGS stays with Warehouse.
- Fixed in POS: the shift's `TotalSales`/`TransactionCount` ignored voids; `ExpectedCashBalance`/`CashVariance` were never used (now computed at
  close from the shift's completed sales); `pos-topic` keys were random (now the transaction / shift id so a void cannot overtake its sale).
- Known, not fixed: POS tax ignores the discount (POS pricing rule); voids / offline sync after a shift is closed are not in the shift figures.
- Verified live in Docker (SYSTEM tenant): split cash 100 + card 100 sale with 20 discount and 20 tax → Dr 1000 100 + 100 / Cr 4000 180 / Cr 2200 20;
  a voided cash sale → entry Reversed + reversal entry; shift counted 195 vs expected 200 → Dr 5100 / Cr 1000 5; shift totals 200 / 1 sale.
- Tests: POS 10, ACC 73. No migration.

### 2026-10-24 — ROADMAP P1-1b: stock receipt / issue and COGS → GL (`feat/gl-stock-cogs`, unmerged)
- Warehouse's `StockMovementRecordedEvent` now carries `UnitCost` and a signed `ValueDelta` (receipt, ship COGS, POS sale / void,
  approved adjustment, stocktake variance). Accounting consumes it from RabbitMQ `warehouse_exchange` and posts: receipt Dr Inventory /
  Cr GRNI (2100), issue Dr COGS (5000) / Cr Inventory, gain / loss against the new `InventoryAdjustment` key; the bill now debits GRNI.
- Fixed on the way: PO receipts were booked at cost 0 (the PO event had no price) and a second partial receipt of the same product on
  the same PO was dropped as a "redelivery" (movement keyed on `PO-<id>`; now on the goods receipt). `PurchaseOrderReceivedDomainEvent`
  lines carry `UnitPrice`, `CurrencyCode`, `GoodsReceiptId`.
- No migration: the three new posting keys are added to a tenant's mapping on first use from the default accounts. Stock before
  the release is not back-posted (1200 starts below the Warehouse valuation until an opening entry is booked).
- Also fixed: receiving a product for the first time (`POST inventory/receive` for a new product) failed with "belongs to a different tenant" (Update() on a just-added row); this also blocked the PO-driven receipt, which needs an Inventory row per SKU.
- Tests: PO 9, WH 13, ACC 60. Verified live in Docker (SYSTEM tenant): manual receipt 10 x 40 -> Dr 1200 / Cr 2100 400; PO 20 x 50 received 12 then 8 -> both stocked at cost 50, entries 600 and 400; Sold 3 -> Dr 5000 / Cr 1200 150; Damaged 2 -> loss 100; Adjusted +4 -> gain 200; bill approval -> Dr 2100 / Cr 2000 1000. Not run live: ship-time COGS through a sales order, POS sale, redelivery (unit-tested only).

### 2026-10-23 — ROADMAP P1-1 (phase 1): automatic GL posting (`feat/gl-auto-posting`, merged as PR #15)
- Accounting never wrote journal entries by itself. Now `IJournalPostingService` posts invoice (Dr AR / Cr Revenue), payment
  (Dr Cash|Bank / Cr AR, applied to the invoice), cancelled order (invoice cancelled + entry reversed), bill approval (Dr Inventory /
  Cr AP) and bill payment, through a per-tenant **posting profile**. Idempotent per document (`JournalEntries.SourceKey` unique
  index); period by document date; default 14-account chart + profile created for a tenant with no accounts. Rules, keys, limits:
  `docs/business/Accounting/AutoPosting.md`.
- Found on the way: the seeded chart used 0-based `AccountType`/`NormalBalance`, the code and UI 1-based (P&L and trial balance misread
  the seed — fixed by migration Accounting 009); `JournalEntry` did not map status / date / reference (all entries stayed Draft);
  the Kafka consumer swallowed failures and auto-committed, the RabbitMQ one requeued for ever (both fixed); a redelivered
  `SalesOrderCreated` looped on the invoice number's unique index (fixed); the manual journal API accepted unknown accounts and
  one-sided lines (fixed); the `warehouse-topic` consumer never received anything (removed).
- Also found, not fixed here: `POST license/tenant/{id}/issue` returns 500 (`IssueLicenseRequestValidator` has async rules but is
  used by the synchronous ASP.NET validation); the ADMIN role created by tenant signup holds no accounting / sales / payment
  permissions (51 permissions only), so a new tenant cannot use those modules until roles are granted.
- Verified in Docker: new tenant → 14 accounts + 7 mappings + open month + `JE-2026-000001` on its first invoice; manual payment,
  bill approve / pay entries; sales order → invoice + entry over RabbitMQ; order cancel → invoice cancelled + reversal; payment
  capture → Dr 1000 / Cr 1100 and invoice paid; a duplicate `SalesOrderCreated` → one invoice; inactive mapped account and closed
  period → document saved, error logged, no entry; trial balance balanced, P&L revenue correct.
- Needs: Accounting migration `009`. Split off: P1-1b stock + COGS, P1-1c POS, P1-1d payroll, P1-1e refunds / returns.

### 2026-10-23 — ROADMAP P0-8: security hygiene (`fix/security-hygiene`, unmerged)
- NuGet advisory fixed (Pkcs/Xml 10.0.13 pinned in every Infrastructure csproj).
- Identity: resend supersedes the earlier 2FA challenge; 2FA enable/disable re-asks the current password (external-only
  accounts: token ≤ 5 min old); the code and reset / confirmation links are encrypted in `OutboxMessages` (`enc:v1:`) and
  overwritten with `[redacted]` after the publish; webhook secrets encrypted at rest. Details and key handling:
  SecurityReview "Phase 2 hardening". **Needs `SETTINGS_ENCRYPTION_KEY` (same value for Identity and Notification) and
  Identity migrations 027, 028.**
- Swagger / OpenAPI only in Development in 17 services (`SwaggerOnlyInDevelopmentTests`).
- Gateway: per-IP rate limit (30/min) on sign-in, token and chat endpoints.
- Found on the way: Identity recorded the first nginx (not the client) as the caller's IP behind the two nginx hops, so the
  per-IP limits and the failed-login window were shared by all users. `ForwardedHeaders:TrustedHops` fixes it
  (compose: 2; **set it for the real ingress chain on Kubernetes**).
- Verified in Docker: password re-ask on 2FA enable/disable, old code rejected after a resend, delivered outbox rows
  redacted while Notification still got the real code, webhook secret stored as `enc:v1:` and kept on a secret-less
  update, Identity Swagger 404, 429 from the 31st request even with rotating `X-Forwarded-For`.
- Split off as ROADMAP P0-10: per-service SQL logins + `Encrypt=True`, Notification webhook secrets, SMS number verification.

### 2026-10-23 — ROADMAP P0-7: Identity external login and 2FA OTP (`fix/identity-external-login`, unmerged)
- External login: `GetByExternalProviderAsync` returned an exception instead of null, so no new Google/Microsoft/
  Facebook/Twitter user could ever be provisioned; `User.Create` rejected the empty password hash; the stored link had
  no TenantId (the next login would not find it). Now a new Customer is provisioned (random unusable password, provider
  name, email confirmed only if the provider verified it); a *verified* email of an existing tenant user links to it
  (decision 2026-10-23), an unverified one is refused; Facebook and Microsoft report `EmailVerified = false`
  (Microsoft's `preferred_username` is a mutable UPN, "nOAuth"); `ExternalLoginRepository` implemented.
- 2FA: `TwoFactorChallenge` keeps the masked destination, the event carries the real recipient; SMS without a phone
  number fails with `TwoFactorNoDestination`.
- **Identity events never reached Notification**: `KafkaMessageBus` serialized the (already JSON) Outbox content again,
  so consumers got a JSON string. Fixed; Notification `012` moves the default templates stranded on the empty tenant to
  SYSTEM ("Template 'TWO_FACTOR_CODE' not found"). Run migration 012.
- Verified in Docker: email 2FA login -> stored `ad***@…`, event and Notification record use the real address
  (status Failed because no SMTP server is configured locally). Real Google/Microsoft tokens were not available, so the
  external-login paths are covered by unit tests (AuthService + InMemory repository), not by a live call.
- Still open (P0-8): invalidate the previous 2FA challenge on resend, keep the OTP out of `OutboxMessages`;
  new users created by external login get no email-confirmation message.

### 2026-10-23 — ROADMAP P0-9: SQL schema aligned with the EF models (`fix/schema-alignment`, unmerged)
Full write-up: `docs/architecture/schema-drift-2026-10-23.md` (oracle, clean-room recipe, every fix).
- `LiveSchemaDriftTests` (opt-in `ERP_DRIFT_SQL`) now compares names, nullability blockers, column types, computed
  columns. Zero drift on the host databases and on a database built from `src/Database` alone (pass 1: 0 SQL errors).
- New migrations (run them on every database): Identity `026`, Accounting `008`, CRM `006`, HRM `006` (+ `003` reordered),
  MasterData `008`, Notification `010`/`011`, Payment `007`, POS `007`/`008`, Product `018`, PromotionService `004`/`005`
  (seed moved to `002a`), Purchasing `010`/`011`, Reporting `007` (ETL seeds skip until the source DBs exist), Sales `012`,
  Shipping `006`/`007`, Warehouse `008`. `AllServices/004_*.ps1` and Identity `015_test_wrapped.sql` removed.
  On a NEW database run `db-migrate` twice (Reporting ETL backfill).
- Code: all `Value<Guid>` / `as JArray` event reads use `EventJson` (14 consumers; guard tests); EF mappings for
  GoodsReceipt, Shipment, ShipmentItem, Settlement, SalesQuotationItems; SaleOrder: `/internal/jwks.json` open,
  `OrderNumberGenerator`, tracked `GetByIdAsync`.
- Verified in Docker: POS sale/void ↔ stock, order → approve → payment → reservation → shipment (real address/lines),
  PO → bill. Tests: Shared 92, Identity 211, Gateway 10, PO 8, ACC 2, SO 2, SHP 2, WH 8, POS 3, Architecture 52/53 —
  the one failure is a local git-ignored `deployment/k8s/secrets.yaml` with an obsolete `jwt-signing-key`.

### 2026-10-23 — ROADMAP P0-1: first Docker run (`fix/docker-first-run`, unmerged)
Full write-up: `docs/architecture/schema-drift-2026-10-23.md`. PR #10–#12 were already merged into `master`
(§1 below is stale on that point). Ran the whole stack against the SQL Server installed on the host
(`docker-compose.localsql.yml`, `SQL_HOST` in `.env`; the container SQL stays the default).
- **Verified:** build of all images; Identity generates the RS256 signing/encryption certificates; token header
  `RS256` with the `kid` listed in JWKS; `/internal/...` → 401 with no token and with a user token; logout → 401;
  `logs:view` → tenant admin 403, platform admin 200; PO two-level approval → one Accounting bill with the PO total.
- **Bugs found and fixed:** token tables without `UpdatedAt`/`IsDeleted` (register / tenant-signup 500);
  `Bills.SupplierName` / `Invoices.CustomerName` NOT NULL; POS `TransactionItems.TenantId`; five legacy Product
  tables; `JObject.Value<Guid?>` throwing on GUID strings (Accounting consumer fixed, 40 calls left);
  `run-migrations.sh` hiding SQL errors; CRLF shell scripts crash-looping admin/storefront; WSL 4 GB hanging Docker.
- POS sale/void ↔ stock and storefront order → shipment were verified afterwards under P0-9 (next entry).
- New: migrations Identity `025`, Accounting `007`, POS `006`, Product `016`/`017`; `EventJson`;
  `LiveSchemaDriftTests` (opt-in, `ERP_DRIFT_SQL`).
- Deployment: run the new migrations; the host databases were backed up (`*_pre-p0-1_20261023.bak` in the
  instance's default backup folder) before the migrations ran.

### 2026-10-22 — ROADMAP P0-2…P0-6 (`fix/roadmap-p0`)
Owner decisions: bill on final PO approval; POS sale never refused for stock (may go negative +
alert); logs only for platform admins. Event changes: `docs/architecture/event-catalog.md`
"Flow fixes 2026-10-22".
- **P0-3** Purchasing supplier list / get / deactivate handlers were stubs → implemented.
- **P0-4** Accounting books the supplier bill from `PurchaseOrderApprovedDomainEvent` (now carries
  `TotalAmount`/`CurrencyCode`), once per PO; PO lines frozen after Draft. Was: bill from
  PurchaseOrderCreated → always 0.
- **P0-5** Saga `CreateShipmentCommand` carries recipient, address and lines; Shipping maps City →
  district, State → province and drops commands without an address. Limitation: orders have no
  ward/phone yet (ROADMAP P2-2).
- **P0-6** POS `TransactionCreatedEvent` carries lines, new `TransactionVoidedEvent` (completed sales
  only); Warehouse `PosTransactionConsumer` (`pos-topic`, group `warehouse-service-pos-consumer`)
  takes stock out / puts it back, idempotent (`POS-{tx}` / `POS-VOID-{tx}`). No terminal → bin
  mapping: only the product's total stock moves (no location stock / lot depletion for POS yet).
- **P0-2** Root cause of the broken admin build: `.gitignore` `[Ll]ogs/` kept `pages/logs` and
  `api/logs` out of git (now exempted). Logs page committed; `logs:view` is a platform permission
  (logs have no tenant) — `PermissionScopes`, migration Identity `024`, `[AuthorizePermission]`.
- New unit test projects: `tests/unit/ERP.{PO,ACC,SO,SHP,WH,POS}.UnitTests` (not in the root .sln).

### 2026-10-21 — Service-to-service tokens; no shared token key (`feature/service-tokens`)
Owner request: public keys between backend and frontend, a private key per API service for calls
between services. Details and runbook: `docs/business/Identity/SigningKeys.md`.
- **Service-to-service** (`ERP.Shared.Authorization.ServiceAuth`): a caller signs a 60 s RS256
  token with its OWN key (`ServiceAuth:SigningKeys` — Key Vault in k8s, `Ephemeral` in compose)
  and publishes `/internal/jwks.json`; receivers trust only `ServiceAuth:TrustedCallers`, each
  caller's key validating only its own tokens. Endpoints: `internal/...` +
  `[AuthorizeInternalService]` — SaleOrder → Warehouse availability / Promotion validate-coupon,
  Gateway & ChatBot → Identity `tenants/resolve` (the old anonymous `api/v1/tenants/resolve` is
  gone; Warehouse's public availability stays for the ChatBot tool). The token carries the tenant,
  which fixed the stock pre-check (404 since phase 2).
- **`Jwt:Key` removed everywhere** (phase 4 "release 2" done in the same branch — release 1 had
  only run locally): RS256 only; OpenIddict encryption uses an RSA-OAEP certificate
  (`EncryptionKeys`); `JwtKeyGuard` deleted; compose, k8s, `.env`, appsettings, export templates
  cleaned; `NoSharedTokenKeyTests` keeps it out.
- Certificate sources moved to `ERP.Shared.Security.Certificates` (Identity + services).
- Fixed on the way: SaleOrder had no Warehouse/Promotion base URLs in compose (called localhost →
  every order refused); the Gateway now serves its JWKS without a tenant lookup (would loop).

### 2026-10-20 — Service authorization phase 4, release 1: RS256 / JWKS (PR #9)
Only IdentityService can sign access tokens now: RS256 with a certificate from Azure Key Vault
(production) or a PFX on a persistent volume (local/Compose) — `SigningKeys:Source`; the
X509Store dev certificate (new key on every container re-creation) is gone. Every service and the
Gateway validate through `ERP.Shared.Authorization.ErpJwtBearerOptions` with the public keys from
Identity's `/.well-known/jwks.json` (`Jwt:Authority`), only `RS256` (+ `HS256` while `Jwt:Key` is
still configured), exact issuer/audience (the Gateway skipped both before). Outside Identity only
login tokens (issuer `ERP.Identity`) are accepted — OpenIddict `urn:` tokens stay Identity-only.
Identity `Jwt:AccessTokenSigning` (`Hmac`/`Rsa`) makes a rolling k8s cutover 401-free. Also fixed:
LoggingService had no Jwt settings in docker-compose (would not start outside Development).
Runbook (cutover, rotation, emergency): `docs/business/Identity/SigningKeys.md`.

### 2026-10-20 — Service authorization phase 3: token revocation (PR #8)
Logout, account lock/deactivation, password change/reset, role assign/remove, role permission
edits, tenant deactivation and license changes now take effect in EVERY service at once (was:
only in IdentityService; elsewhere the old JWT worked for up to 60 min). Shared
`ERP.Shared.Authorization.TokenRevocation` (Redis, prefix `erp:authz:`): revoked `jti` + "user /
tenant changed at" markers; `AddErpJwtAuthentication` rejects a revoked jti or a token whose `iat`
is older than the marker (5 s local cache, fail-open when Redis is down); Gateway checks too;
hubs re-check on every call (`RevocationHubFilter`). Identity: tokens carry `iat`;
`IUnitOfWork.Revocations` publishes after commit; admin lock now ends sessions and blocks refresh
(failed-login lockout does not). Clients get new permissions via their normal refresh-on-401.

### 2026-10-20 — Tenant isolation, phase 2 (PR #4–#6)
Every service DbContext is tenant-scoped (CLAUDE.md "Multi-Tenant Isolation" — read it before
touching any DbContext, consumer or background job). Shared: `ITenantOwned`,
`IPlatformWideEntity`, `ISharedReferenceData`, `AddRequestTenantProvider` (JWT → Gateway host
tenant for anonymous calls), `ITenantEvent` + `EventTenant`, `TenantHostResolver` (moved from
the Gateway). Every cross-service event carries `TenantId`; consumers skip events without one.
Cross-tenant jobs run per tenant. Business codes are unique per tenant. Product search filters
Elasticsearch by tenant; ChatBot guests get the storefront host's tenant (`HostTenantHubFilter`);
MasterData reference data and Notification templates are shared SYSTEM defaults + tenant rows.
Defects found on the way (hard-coded SYSTEM tenant in stock movements and shipping carrier,
globally unique codes, Reporting summing all tenants, …): SecurityReview "Tenant isolation
phase 2". Tests: `tests/unit/ERP.Architecture.Tests` (architecture, EF filter coverage,
two-tenant behaviour per service).

### 2026-10-20 — Service authorization, phase 1 (`feature/service-authz-phase1`)
Review of all 16 services: `docs/business/Identity/SecurityReview-2026-10.md` ("Service
authorization review"). Done: ProductService permissions (`products:*`, migration
`Identity/023`); `AddErpAuthorization()` FallbackPolicy in every service; explicit
`[AuthorizeAnyAuthenticatedUser]`/`[AllowAnonymous]`; `tests/unit/ERP.Architecture.Tests`
(fails on any action without explicit authorization; 57 legacy in-action-check controllers
allowlisted); coupon/review take the user from the token; templates need a permission; guest
chat history needs its session id; license enforcement in Accounting + SaleOrder; nginx /
ingress host conventions (`<tenant>.erp.local` admin, `<tenant>.shop.erp.local` storefront,
custom domains → storefront) with `/api` and `/hubs/*` same-origin; no published service
ports (`docker-compose.debug.yml`), infra on 127.0.0.1; broker UIs no longer public;
`Tenancy:StorefrontBaseDomain`.

### 2026-10-20 — Identity authorization & tenant-from-host (`feature/identity-authorization-tenant-host`)
Full write-up: `docs/business/Identity/SecurityReview-2026-10.md` ("Follow-up review").
- **Platform vs tenant permissions**: `src/Shared/Authorization/PermissionScopes.cs`
  (`PermissionScopes`, `PlatformTenant`, `PlatformRoles`). Platform permissions only effective
  in the SYSTEM tenant; stripped from every other token.
- **Token permissions** computed only by `Identity.Infrastructure/Security/EffectivePermissions.cs`
  (also `WhyNotGrantableAsync` = anti-escalation for role grants + API key scopes).
- `AuthorizePermissionAttribute`: **role-name "SuperAdmin" bypass removed** (all services).
- Cross-tenant endpoints: `[TenantRouteAccess(...)]` (`Identity.Api/Authorization`) backed by
  `ITenantAccessPolicy` — replaced 13 copy-pasted `CallerCanAccessTenantAsync`.
- **Tenant = host**: `TenantDomain` entity + `ITenantDomainService` (resolve endpoint
  `GET /api/v1/tenants/resolve?host=`, domain CRUD for platform admins); Gateway
  `GatewayAuthorizationMiddleware` + `TenantHostResolver` (404 unknown host, strips client
  `X-Tenant-*`/`X-User-*`, 401 if JWT tenant ≠ host tenant). Auth endpoints read the tenant
  only from the Gateway header; refresh bound to host tenant; `tenant-signup` only on the
  platform host; OIDC tenant = host. Storefront no longer sends a tenant (`VITE_TENANT_CODE` gone).
- Migrations: `src/Database/Identity/021_EnforcePlatformPermissionScope.sql`, `022_AddTenantDomains.sql`.
- Tests: `tests/unit/ERP.Identity.UnitTests/Security/AuthorizationScopeTests.cs`,
  new project `tests/unit/ERP.Gateway.UnitTests`.

### 2026-10-20 — Multi-tenant isolation (PR #1, merged)
- `src/Shared/Infrastructure/Data/{TenantScope.cs,TenantFilterConfiguration.cs}`: per-request
  query filter + `EnforceTenantOnSave`; old constant filter throws.
- CRMService isolated (`Database/CRM/005_BackfillTenantId.sql` → empty TenantId rows to SYSTEM);
  PurchaseOrderService query filter fixed. Pattern documented in CLAUDE.md "Multi-Tenant Isolation".

### 2026-10-19 — IdentityService security review + Outbox (commit `73970b5`)
- Register/external-login always Customer, forgot-password never returns the token (email via
  `PasswordResetRequestedDomainEvent`), token-based email confirmation, IsActive checks,
  trusted-proxy client IP, webhook SSRF policy, `JwtKeyGuard`, secrets removed from appsettings.
- Outbox: `OutboxEventDeserializer`, stable `EventId`, batching, dead-lettering (CLAUDE.md "Outbox rules").

## 3. Deployment prerequisites (don't skip — behaviour depends on them)
1. Run migrations in order: CRM `005`, Identity `021`, `022`, `023`, Notification `008`
   (`deployment/docker/run-migrations.sh` runs every `*.sql` in filename order).
2. `.env`: fresh `JWT_SIGNING_KEY` (`openssl rand -base64 48`) — containers run as Production and
   refuse placeholder/leaked keys (`JwtKeyGuard`). **Rotate** the SA password and JWT key that
   leaked in git history (see SecurityReview §"Required operator action") — not yet confirmed done.
3. Tenancy config: IdentityService `Tenancy:BaseDomain`, `Tenancy:PlatformHost`; Gateway
   `Tenancy:IdentityUrl`. `Tenancy:FallbackTenantCode` is `SYSTEM` only in Development /
   docker-compose (so `http://localhost` works) — **must be empty in real multi-tenant prod**.
4. Only nginx may be publicly reachable (services trust Gateway-set `X-Tenant-*`); docker-compose
   no longer publishes service ports. Hosts: `<tenant>.erp.local` (admin, platform =
   `admin.erp.local`), `<tenant>.shop.erp.local` (storefront), custom domains (storefront);
   locally add them to /etc/hosts or use `localhost` (falls back to SYSTEM).
   Tenants on plans without ACC/SO modules now get 403 from Accounting/SaleOrder.
5. Review the API keys listed by migration 021 and revoke them.
6. **Tenant isolation migrations (phase 2)** — run BEFORE deploying the new services:
   Sales `011`, Payment `006`, Accounting `006`, Product `015`, Warehouse `007`, Purchasing
   `009`, Shipping `005`, PromotionService `003`, POS `005`, HRM `005`, MasterData `007`,
   Notification `009`, ChatBot `002`, Reporting `006` (all `*_TenantIsolation*.sql`). They add
   missing TenantId columns, make codes unique per tenant and assign empty-tenant rows to SYSTEM.
7. **Deploy publishers and consumers together.** Consumers now skip events without `TenantId`;
   events already sitting in an Outbox from before the release have none — let Outboxes drain
   before upgrading, or accept that those events are skipped (logged as warnings).
8. **Elasticsearch re-index:** Product `015` queues every product; product search returns
   nothing for a tenant until `SearchIndexProcessor` has re-indexed its products (documents now
   carry `TenantId`; the filter uses `tenantId.keyword` from dynamic mapping).
9. ChatBot needs `Tenancy:IdentityUrl` (default `http://identityservice:5001`, same as the
   Gateway) to resolve guest/hub tenants from the host. The storefront no longer sends
   `VITE_TENANT_ID`.
10. Notification templates in the SYSTEM tenant are shared defaults: tenants can't edit them,
    they create their own template with the same code to override. ReportingDB: direct BI-tool
    queries must filter on `TenantId`.
11. **Redis is now part of authorization**: every service, the Gateway and Identity need
    `ConnectionStrings:Redis` (shared store `erp:authz:*`). Without it revocation only works inside
    one process (warning at startup); if Redis is down tokens are accepted (fail-open, logged).
    Tokens issued before this release have no `iat`: until they expire (≤ 60 min) only their `jti`
    is checked.
12. **Token keys (phase 4 + 2026-10-21)** — follow `docs/business/Identity/SigningKeys.md`:
    - every service + Gateway: `Jwt:Authority` (internal Identity URL) and, for in-cluster http,
      `Jwt:RequireHttpsMetadata=false` (configmap / compose) — otherwise no JWKS, every call 401;
    - Identity: `SigningKeys:Source` **and** `EncryptionKeys:Source` are required (start-up fails
      without them). k8s: Key Vault certificates `identity-token-signing` and
      `identity-token-encryption`; compose: PFX files auto-created on the `identity_signing` volume;
    - service-to-service: callers (SaleOrder, Gateway, ChatBot) need `ServiceAuth:Name` +
      `ServiceAuth:SigningKeys` (k8s: Key Vault `svc-<name>-signing` through their own
      ServiceAccount — several replicas must share the key, never `Ephemeral`); receivers
      (Warehouse, Promotion, Identity) need `ServiceAuth:Name` + `ServiceAuth:TrustedCallers`.
      Replace the `<your-key-vault>` / `<managed-identity-client-id>` placeholders in
      `deployment/k8s/deployments/*.yaml`;
    - delete `JWT_SIGNING_KEY` / the `jwt-signing-key` secret from every environment — nothing reads
      it any more. OpenIddict refresh tokens issued before this release can't be decrypted
      (dev-seeded OIDC clients must re-authorize).

13. **2026-10-22 (`fix/roadmap-p0`)**: run Identity `024_LogsViewPlatformOnly.sql` (tenant admins
    lose `logs:view`; tokens already issued keep it until they expire ≤ 60 min; revoke the API keys
    it lists). Deploy POSService and WarehouseService together (POS events published before have no
    lines → Warehouse logs and skips them); deploy SaleOrderService and ShippingService together
    (Shipping drops saga commands without an address); deploy PurchaseOrder and Accounting together
    (Accounting no longer books bills from PurchaseOrderCreated). Bills already created with amount 0
    are not corrected automatically.

## 4. Backlog (prioritised — from the 2026-10-20 system inventory)

> **2026-10-22:** the full, re-prioritised backlog (with IDs, evidence and the new ERP modules) is
> `docs/ROADMAP.md` — it supersedes the list below where they differ. New P0 items found then:
> admin build broken (`LogsPage` missing), Purchasing supplier handlers are stubs, bills from POs
> have amount 0, saga-created shipments have a placeholder address, POS sales don't reduce stock.

**P0 — security / data integrity**
- Accept OpenIddict (`urn:`) tokens in services, after client_credentials permissions go through
  `EffectivePermissions`.
- Service authorization phase 5 (plan in SecurityReview "Service authorization review"):
  migrate the 57 allowlisted controllers to attributes, hub ticket-only (also closes guest chat
  within one tenant: hub methods don't check the guest session), `ValidAlgorithms`.
- (P0-8 closed 2026-10-23: NuGet advisory, Identity phase 2, Swagger, Gateway rate limiting.) Still open: per-service SQL logins +
  `Encrypt=True` (ROADMAP P0-10).

**P1 — broken / unfinished**
- External-login auto-provisioning always fails (`User.Create` rejects empty PasswordHash).
- 2FA email OTP is sent to the *masked* address.
- `ExternalLoginRepository`: 4 methods throw `NotImplementedException`.
- Event flows not wired: SaleOrder ← UserCreated/PromotionCreated; Warehouse ← PurchaseOrderApproved;
  ReceiptScheduled, QuantityRejected, SalesOrderReturned have no consumers; `crm-topic`,
  `notification-topic` unsubscribed; Accounting auto-posting needs COA mapping; Reporting has
  only 5 facts.
- ~25 Settings categories are storage+CRUD only (not applied at runtime) — see
  `docs/business/Settings/SettingsOverview.md`.
- Shipping has two fee mechanisms; Sales credit-limit check before approve; Redis `RemoveByPattern`.

**P2 — missing UI / modules**
- Admin SPA: Promotion, Shipping, POS, Notification templates pages (APIs exist); ~169 hardcoded
  permission strings.
- Storefront: reset-password / confirm-email pages (email links point to them), coupons,
  shipment tracking, account security.
- HRM: 7 of 11 BA sub-modules not built; Finance: closing/aging/COA mapping.

**P3 — quality**
- Tests exist only for Identity, Shared, Gateway, Architecture (incl. two-tenant tests for every
  service DbContext) and Product (integration, no .csproj) PurchaseOrder
  test folders have **no .csproj** (never compiled).

## 5. Working environment notes
- Verify a change: build each touched `src/services/<Svc>/*.sln` (+ `src/Gateway/Ocelot.API`,
  `src/Shared/ERP.Shared.csproj` for shared changes), then
  `dotnet test tests/unit/ERP.Identity.UnitTests tests/unit/ERP.Shared.UnitTests tests/unit/ERP.Gateway.UnitTests tests/unit/ERP.Architecture.Tests`.
  Last green run (2026-10-22, `fix/roadmap-p0`): touched APIs build with 0 errors, admin
  `npm run build` OK; Architecture 50, Shared 86, Identity 211, Gateway 10, PO 8, ACC 2, SO 2,
  SHP 2, WH 8, POS 3 passed (Docker not running — `/verify` not possible). Previous: 2026-10-21,
  service tokens + `Jwt:Key` removal: all APIs + Gateway build with
  0 errors; Shared 86, Identity 210, Gateway 10, Architecture 50 passed. Docker runtime not
  verified yet — first run must check: Identity logs "Generated a new self-signed Signing / Encryption
  certificate"; a login token header is `RS256` with a `kid` listed at `/.well-known/jwks.json`;
  storefront order creation succeeds (SaleOrder → `/internal` Warehouse + Promotion answer 200 in
  the right tenant); Gateway host resolution works (Identity fetches `http://gateway:5000/internal/jwks.json`);
  `/internal/...` without a token or with a user token answers 401; after logout 401. Key Vault
  sources and the PowerShell export scripts are untested (no Azure / pwsh here).
- Repo rule: run the `/verify` skill (Docker-based) before committing code; if Docker isn't
  running, say so and fall back to the build/test commands above.
- `dotnet build ERP.Identity.sln` can take >5 min on a cold machine — run it in the background.
- Shell is zsh on macOS: use `sed -i ''`; avoid `echo ====` (zsh `=` expansion).
- `dotnet test tests/unit/ERP.Architecture.Tests` builds every API project — 3–10 min; run it in
  the background. It is the safety net for authorization and tenant isolation.
- Docker was not running on the development machine during phases 1–2: migrations, consumers,
  nginx host routing and the Elasticsearch re-index were verified by build + unit/architecture
  tests only. The first Docker run should follow §3 and check service logs for
  `without TenantId ignored` warnings and `TenantIsolationViolationException`.
- New tenant-owned entity / service checklist = CLAUDE.md "Multi-Tenant Isolation" + add a
  two-tenant case to `TenantIsolationBehaviorTests`; new migration = next number in
  `src/Database/<Svc>/`, idempotent (`IF NOT EXISTS` / `COL_LENGTH`).

## 6. Conventions agreed with the project owner
- Communicate in **Vietnamese**; code, comments, commit messages and docs in English.
- One branch per plan; split commits by plan step; don't push or merge without being asked.
- Non-trivial work: plan first (findings + approach), get approval, then implement + tests + docs.
- Data-ownership decisions (e.g. which tenant orphaned rows belong to) are asked, not assumed.

## 7. Decision log (do not re-litigate without the owner)

| Date | Decision | Where it shows up |
|---|---|---|
| 2026-10-20 | Rows with an empty TenantId belong to the **SYSTEM** tenant (`…0001`) | Every `*_TenantIsolation*.sql` / CRM `005` |
| 2026-10-20 | **Tenant = request host**: subdomain `<code>.erp.local` / `<code>.shop.erp.local` **and** custom domains (`TenantDomains`); platform admin = SYSTEM tenant's own domain (`admin.erp.local`) | Identity `ITenantDomainService`, Gateway, nginx/ingress |
| 2026-10-20 | Platform permissions only in the SYSTEM tenant; no authority from role names | `PermissionScopes`, `EffectivePermissions` |
| 2026-10-20 | Two host families (admin vs storefront); API and hubs same-origin on the tenant host; no service ports published | nginx, ingress, docker-compose |
| 2026-10-20 | Service authz in phases; phase 1 = explicit authorization everywhere + infra; phases 2–5 one at a time | SecurityReview "Service authorization review" |
| 2026-10-20 | **Tenant travels in the event payload** (`ITenantEvent`), not in message headers | event-catalog "Tenant in every event" |
| 2026-10-20 | MasterData reference data = **shared SYSTEM rows + tenant additions** (only platform edits shared rows); same model reused for Notification templates | `ISharedReferenceData` |
| 2026-10-20 | Consumers **skip** events without a tenant (fail closed), never guess | all consumers |
| 2026-10-20 | Guest (anonymous) tenant = host's tenant; client-sent tenant ids are only cross-checked | ChatBot, Product catalog, POS customer display |
| 2026-10-20 | Business codes unique per tenant | migrations phase 2 |
| 2026-10-20 | Token revocation: Redis down → **fail-open** (accept + warn); role permission edit → only the role's holders refresh; **admin lock ends sessions** (failed-login lockout does not); hubs re-check on **every call** | `ERP.Shared.Authorization.TokenRevocation`, Identity `IUnitOfWork.Revocations` |
| 2026-10-20 | Token signing: certificate in **Azure Key Vault** with rotation (newest signs, previous versions stay in the JWKS); HS256 → RS256 in **two releases**; the **Gateway keeps validating** (same code as services); services accept **only login tokens** (issuer `ERP.Identity`), OpenIddict `urn:` tokens stay Identity-only for now | `docs/business/Identity/SigningKeys.md`, `ErpJwtBearerOptions` |
| 2026-10-21 | Service-to-service: **each service its own key pair** (short-lived RS256 tokens, tenant + user carried); **separate `internal/` endpoints** for service-only calls (never anonymous, never routed by the Gateway); release 2 folded in (release 1 ran only locally) and **`Jwt:Key` removed entirely**, OpenIddict encryption via its own certificate | `ServiceAuth`, `SigningKeys.md`, `NoSharedTokenKeyTests` |

| 2026-10-22 | Execution order: **P0 → P1 business flows → authorization phase 5 → CI/CD, tests, operations → missing UI → new modules** | `docs/ROADMAP.md` Part B |
| 2026-10-22 | In scope as new ERP modules: **fixed assets, shared workflow/approval engine, HRM extension (recruitment/training/performance), manufacturing (BOM/MRP)** — each needs an ADR first | `docs/ROADMAP.md` P2-5…P2-8 |

## 8. Next step: ROADMAP P0-9 (schema alignment), rest of P0, then P1 (needs a plan + approval)

Update 2026-10-23: P0-1, P0-9, P0-7, P0-8 and P1-1 phase 1 are closed, P1-1b (stock + COGS) is implemented on `feat/gl-stock-cogs`. Next: P1-1c POS, or P1-2 (VAS chart) — P0-10 (least-privilege SQL access) can be scheduled any time. The text below is from 2026-10-22.

Working checklist: `task.md` at the repo root (same IDs as `docs/ROADMAP.md`).

P0-2…P0-6 are done on `fix/roadmap-p0` (unmerged). Remaining P0: P0-1 (Docker run + merge the
branches in order), P0-7 (Identity external login / OTP), P0-8 (NuGet advisory, Identity phase 2).
Then P1 beginning with P1-1 automatic GL posting. Service authorization phase 5 (below) moved after P1 (owner decision
2026-10-22).

### Later: service authorization phase 5

- Migrate the allowlisted controllers (56 left) (`EndpointAuthorizationTests.InActionCheckAllowlist`) to
  `[AuthorizePermission]` attributes.
- Hubs: ticket-only (no raw JWT in the query string, SecurityReview S11); guest chat sessions
  checked within one tenant (hub methods don't verify the guest session today).
- Open items: OpenIddict `urn:` tokens in services (after client_credentials permissions go
  through `EffectivePermissions`); other synchronous service-to-service calls added later must use
  `/internal` + `AddServiceToken` (CLAUDE.md "API Authorization").
Plan + owner approval first, as usual.
