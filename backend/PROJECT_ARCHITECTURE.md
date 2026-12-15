# Rotaract Website Project Architecture

Last reviewed: 2026-12-12

## Status and labels

- **EXISTING** means verified in the cloned repository.
- **PROPOSED** means not implemented and subject to review.
- **IN PROGRESS** means currently being worked on.
- **COMPLETED** means implemented and verified.
- **POSTPONED** means intentionally deferred.

Current status: **Firebase foundation and the first local admin/content implementation are in place; live Firebase operations remain off.** The approved scope is projects, board members, news, events, multi-role administration, and privacy-aware forms. Firebase setup is limited to the separate Spark development project. No production settings or deployment have been changed.

## 1. Project overview

The project is the existing Rotaract Club of University of Ruhuna public website. The repository brief identifies the live site as `https://rotaract-uor-website.vercel.app/` and the source repository as `https://github.com/matheeshaSankalpa/rotaract-uor-website`.

The goal is to preserve the existing public website and, after requirements and service eligibility are reviewed, consider a backend and administrator dashboard for approved content. The initial budget is **LKR 0 / USD 0**. No paid plan, billing account, or production change is permitted.

## 2. Existing stack

Verified from `package.json` and `package-lock.json`:

| Technology | Locked version | Purpose |
|---|---:|---|
| React / React DOM | 19.3.1 | UI |
| Vite | 7.3.8 | Development server and build |
| Tailwind CSS / `@tailwindcss/vite` | 4.3.5 | Styling |
| React Router DOM | 7.18.7 | Client-side routes |
| JavaScript | ES modules | Application language |
| Motion | 12.23.24 | Animation |
| React Hook Form | 7.66.0 | Form state |
| Zod | 4.1.12 | Form validation |

Other dependencies include Lucide React, Three.js, `threejs-components`, Playwright, ESLint, Prettier, and browser/accessibility test tooling. The Firebase JavaScript SDK was added for the separate development project.

## 3. Existing repository structure

- `src/App.jsx`, `src/main.jsx`: app entry, lazy-loaded routes, error boundary.
- `src/pages/`: public page components.
- `src/components/`: shared layout, UI, project cards, gallery, forms, and cursor effect.
- `src/data/`: local JavaScript records for avenues, projects, gallery, board, news, and club details.
- `src/services/api.js`: optional REST API boundary controlled by `VITE_API_BASE_URL`; defaults to local records and demo-only form behavior.
- `src/services/firebase.js`: Firebase app, email/password Auth, and Firestore initialization for the separate development project; not yet used by public pages or forms.
- `src/hooks/`: collection loading and page metadata.
- `public/assets/`, `public/documents/`: bundled public images and PDFs.
- `scripts/`, `tests/`: asset/content utilities and automated checks.

The repository root also contains Vite, Tailwind, ESLint, Vercel, and npm configuration. `package-lock.json` is present. `PROJECT_ARCHITECTURE.md` did not exist before this Phase 1 work.

The README mentions `BACKEND_INTEGRATION.md`, `QA_REPORT.md`, and `CONTENT_GAPS.md`, but those files are not present in the cloned repository. It also mentions original source directories (`Reference/`, `logo/`, and `avenues/`) that are not in the current tracked-file inventory.

## 4. Existing pages and feature requirements

| Page / feature | Existing implementation | Data currently used | Dynamic need / possible admin function |
|---|---|---|---|
| Home (`/`) | Editorial landing page, project and news previews | Static copy/images; avenues, projects, news through `useCollection` | Projects/news/avenues could become dynamic if approved; edit approved content |
| About (`/about`) | Club story and values | Static component text and `data/club.js` | Mostly static; only make club profile editable if there is a clear need |
| Avenues (`/avenues`, `/avenues/:slug`) | Directory, detail, leaders, project grouping | `data/avenues.js`, `data/projects.js` | Candidate avenue/project management |
| Projects (`/projects`, `/projects/:slug`) | Search, filters, project detail, image gallery and documents | `data/projects.js`, `data/avenues.js` | Candidate project management and draft/published state |
| Board (`/board`) | Roster page with empty state | `data/board.js` is empty | Candidate board-member management after approved roster is provided |
| News (`/news`, `/news/:slug`) | Listing, categories, detail and empty state | `data/news.js` is empty | Candidate announcement management |
| Gallery (`/gallery`) | Project/avenue/year filters and lightbox | `data/gallery.js` and bundled images | Candidate album/photo metadata management; upload storage not selected |
| Contact (`/contact`) | Club contact details and validated enquiry form | Static `data/club.js`; email and phone are `null` | Form currently does not transmit or persist. A private-submission workflow needs design |
| Membership (`/join`) | Membership expression-of-interest preview | Static avenue options and validated form | Form currently does not transmit or persist. Application workflow and policy need approval |
| Events | No event route or event dataset found | None | User approved a new public events page and editable events content; event fields and approved event data remain to be defined |
| Admin dashboard | No admin routes or UI; Firebase email/password provider is enabled | None | User approved multiple admins with roles; role permissions and secure provisioning remain to be defined |

Most project and avenue content is local data. Gallery images are bundled static assets. Home, About, and other page copy is largely static. The existing project data includes descriptive source notes and unconfirmed dates/statuses; those should not be silently promoted into authoritative live content.

## 5. Existing integration and deployment configuration

- **EXISTING:** The frontend is a Vite-built React single-page app with a `vercel.json` Vite build configuration and an SPA rewrite to `/index.html`.
- **EXISTING:** `src/services/api.js` can use a REST service when `VITE_API_BASE_URL` is set. No API server or endpoint is included in this repository; without that variable it reads imported local arrays.
- **EXISTING:** Contact and membership forms validate with React Hook Form/Zod. Without an API URL, they explicitly report that nothing was sent or saved. No POST request is made in that mode.
- **EXISTING:** `.env.example` contains `VITE_API_BASE_URL` and `VITE_SITE_URL`. `.gitignore` excludes `.env` files while keeping `.env.example`.
- **EXISTING:** Firebase initialization/configuration, Firebase SDK, separate Spark development project, Firestore created with production-mode rules, and email/password provider enabled. No custom rules/indexes, user accounts, server code, or admin dashboard yet.
- **NOT VERIFIED:** Whether this local repository is connected to the existing Vercel project or whether its current deployment matches the brief.

The README describes the current forms as a preview and mentions “future MERN,” but there is no MongoDB/Express implementation in the repository. That future note conflicts with the handover’s proposed Firebase direction; the backend choice remains **PROPOSED**, not implemented.

## 6. Proposed backend architecture

Subject to user review and zero-cost verification:

- GitHub remains the source repository; development is isolated on `backend-development`.
- Vercel remains the intended frontend host; no deployment or production configuration changes are authorized.
- A separate Firebase test project, **Rotaract UOR Development** (`rotaract-uor-development`), is on the Spark plan. Its web app is registered; a Standard Firestore database was created in `asia-south1` (Mumbai) in production mode, and the email/password Authentication provider is enabled. No Firebase Hosting, Storage, Analytics, Cloud Functions, billing, users, or project data were added.
- The frontend may use the modular Firebase SDK through small service modules, adapted to the repository’s existing `src/services/api.js` boundary rather than duplicating it.
- Do not add an Express server for ordinary content reads/writes unless an approved requirement demonstrates the need.
- **POSTPONED:** Cloud Functions and other paid/billing-dependent services until a genuinely zero-cost, secure option is verified and approved.

The Firestore database was initialized with production-mode rules; an unauthenticated read probe was denied. Custom rules, schema, and indexes remain unconfigured. Do not enable billing, attach a payment method, or create production resources.

Phase 2 official-documentation findings are recorded in [Section 12](#12-zero-cost-constraints-and-verified-service-limits). Firestore and base email/password Authentication are viable candidates on Spark within their limits. Cloud Storage and Cloud Functions are not available under the no-billing requirement.

## 7. Proposed data design

The user approved making projects, board members, and news editable, adding a new events page, and designing live contact/membership submissions with privacy and abuse controls. The following schemas remain proposals until fields, roles, retention, and abuse safeguards are approved.

| Candidate collection | Candidate fields / ID | Access and query considerations |
|---|---|---|
| `avenues` | Stable slug ID; name, tagline, summary, description, focus, image path, display order, status | Public reads only for approved/published records; administrators write |
| `projects` | Stable slug ID; title, avenue IDs, summary, description, status, dates, images/paths, documents, featured, timestamps | Public reads published records; admin list/detail queries need limits and indexes only as required |
| `boardMembers` | Stable ID; name, role, term, photo path, bio, display order, status | Public reads active/published members; restrict all writes |
| `news` | Stable slug ID; title, category, summary, content, publication date, image path, status, timestamps | Public reads published articles; order/limit for listing |
| `gallery` | Stable ID; project ID, avenue, year, image path/URL, alt text, order | Public reads approved gallery entries; do not put binary images in Firestore |
| `contactSubmissions` | Generated ID; name, email, optional phone, subject, message, createdAt, status, expiresAt | Private; never publicly readable; unauthenticated creates require enforced App Check and strict field validation; manual deletion after 30 days |
| `membershipApplications` | Generated ID; applicant fields needed by an approved form, createdAt, status, expiresAt | Private and access-limited; minimise personal data; manual deletion after 30 days |
| `events` | Stable slug ID; title, summary, description, start/end time, location, status, image path, timestamps | User-approved scope; public reads only for approved/published events; administrators write |
| `admins` | Auth UID as ID; assigned role IDs, active | Private. Roles are manually provisioned by a trusted project owner; no user can self-assign or edit roles |

The existing public collections are backed by local arrays through `src/services/api.js`; adapt that service seam rather than introducing a duplicate data path. Reconcile collection names with existing `board` resource naming before implementation. No event route or source records exist, so the new page must not invent event content. Use Firestore timestamps for time values where appropriate, stable document IDs for content routes, and bounded queries/pagination as collections grow. Add indexes only for actual queries.

## 8. Authentication, roles, and dashboard

**PROPOSED:** email/password admin sign-in, auth-state tracking, protected routes, logout, and a simple dashboard integrated into the existing React app. The user selected multiple admins with roles.

Possible routes and modules (not existing): `/admin/login`, `/admin/dashboard`, then approved content-management screens. Approved initial roles: `owner` (all access), `contentEditor` (projects, board members, news, and events), and `submissionManager` (contact and membership submissions). A user may be assigned more than one role. Role grants/revokes are made only by a trusted project owner in Firebase Console; no self-service signup or role editing is planned.

The UI must not be the security boundary. Firestore rules or a trusted server mechanism must enforce access. In particular, ordinary users cannot write their own privileged role. If secure role assignment or public-form abuse prevention needs a trusted service that conflicts with the zero-cost rule, explain the trade-offs and wait for approval rather than weakening security.

## 9. Images and storage

**EXISTING:** Public images and PDFs are static files under `public/`; gallery entries refer to those files.

**EXISTING:** Public images and PDFs are static files under `public/`; gallery entries refer to those files.

**VERIFIED:** Firebase Cloud Storage requires the Blaze pay-as-you-go plan as of February 3, 2026, including for new default buckets. It is therefore excluded while the project must not enable billing.

**CANDIDATES, NOT SELECTED:**

- **Vercel Blob Hobby:** Current documentation lists 1 GB-month storage, 10,000 simple operations, 2,000 advanced operations, and 10 GB data transfer included. Exceeding Hobby limits makes Blob unavailable until the usage window resets (30 days). Browser uploads require a server route that authenticates and authorizes users before issuing upload tokens. Vercel Hobby terms restrict use to personal or non-commercial purposes; the Vercel account owner must confirm that the club site qualifies and that the existing project can use Blob. Vercel's Hobby terms also permit use of submitted content for model training; review account opt-out and privacy implications before uploading anything non-public.
- **Cloudinary Free:** Current pricing lists no-cost/no-card sign-up and 25 monthly credits shared across transformations, managed storage, and image bandwidth (one credit is 1,000 transformations or 1 GB of storage or image bandwidth). Cloudinary's terms permit use for websites/apps owned or operated by the account holder, for business purposes and not for resale; the club/account owner should review the terms and privacy policy. Its upload documentation recommends signed uploads from a backend; exposing the API secret in the browser is not safe. Unsigned preset uploads have limited parameters but still need abuse controls.
- **Keep images as repository assets:** No extra storage service, but administrators cannot upload/manage them through the dashboard; changes require a code/repository update and deployment.

Do not choose or provision an alternative until the user reviews these trade-offs. Add file type/size restrictions and safe replacement/deletion behavior only after a provider is approved.

## 10. Frontend services and configuration

The current service boundary is `src/services/api.js`; current hooks use it to load local arrays or an optional REST API. `src/services/firebase.js` now initializes the Firebase app, Auth, and Firestore for the development project, but public content and forms still use the existing local/REST behavior. Adapt/reuse this boundary and existing loading/error patterns when implementation is approved.

Keep actual `.env` files out of Git. Frontend `VITE_*` values are public build-time configuration, not secrets. Never include service-account credentials or private keys in browser code or GitHub. Authentication, Firestore/Storage rules, and trusted validation—not obscurity of web config—provide security.

## 11. Security and privacy

- Start Firestore rules deny-by-default; allow public reads only for approved published public content.
- Public visitors must not edit public content or read submissions/admin records.
- Admin writes require authentication and correct authorization; validate fields and allowed transitions.
- Public form submissions need restrictive Firestore validation and an abuse-control design; client-side validation alone is insufficient. App Check can reduce some abuse but does not provide hard rate limiting or guarantee safety. Live writes remain disabled until safeguards and data-handling details are approved.
- Restrict uploads by type, size, and authorized user; keep private files private.
- Use dummy data in development. Minimise personal data and decide retention and permitted reviewers for submissions.
- Do not deploy rules, configure production Firebase, or alter live data during development.

## 12. Zero-cost constraints and unresolved service limits

The initial budget is zero. Do not enable Firebase Blaze, link a billing account, or attach a payment method. Firebase’s official Spark plan requires no payment method; if a Spark product exceeds its applicable no-cost quota, Firebase says that product is shut off for the remainder of the calendar month. Some quota counters reset daily, so monitor both daily and monthly usage.

| Service | Current no-cost status and limits | Phase 2 decision |
|---|---|---|
| Firestore | Spark provides one free database per project: 1 GiB stored data, 50,000 document reads/day, 20,000 writes/day, 20,000 deletes/day, and 10 GiB outbound transfer/month. | **Candidate for approved content and metadata**; design bounded reads and expect service interruption if quotas are exceeded. |
| Firebase Authentication | Most base Authentication methods, including email/password, are no-cost; phone/SMS authentication is paid. Spark email limits include 150 password-reset emails/day. Identity Platform is an optional upgrade with different limits and is not required for the proposed basic login. | **Candidate for admin sign-in**; use base email/password only unless separately reviewed. |
| Firebase Storage | Not accessible on Spark. Cloud Storage for Firebase requires Blaze, even though some usage quotas may be no-cost after billing is linked. | **Excluded** under the no-billing rule. |
| Cloud Functions | Not available on Spark; deployment requires Blaze. A no-cost invocation allowance on Blaze does not make it compatible with the no-billing requirement. | **Postponed/excluded** unless the user later changes the budget rule. |
| App Check | The product is no-cost, but current web attestation uses reCAPTCHA Enterprise, with 10,000 assessments/month no-cost and charges beyond that. App Check reduces some abuse but does not guarantee its elimination. | **Possible later control**, not a substitute for authorization or trusted form handling; monitor assessment usage. |
| Firestore TTL | TTL deletes are not included in the free quota and require billing. | **Unavailable under the current no-billing requirement**; use an approved manual retention/deletion process unless the budget decision changes. |
| Vercel Hobby | $0 plan with published usage caps; usage exhaustion may pause access until the limit resets. The Terms of Service restrict Hobby use to personal or non-commercial use. | **Eligibility unresolved** for this organization’s public website; confirm with the existing project/account owner before relying on it. |
| Vercel Blob Hobby | Included on Hobby within its quotas, but upload signing requires a server route and authenticated authorization; Blob and Vercel usage limits are shared/plan-bound. | **Candidate only**, conditional on Hobby eligibility, project access, secure upload design, and user approval. |
| Cloudinary Free | $0, no card required, 25 monthly credits shared among image storage, image bandwidth, and transformations. Upload credentials and signing must remain server-side. | **Candidate only**; not selected pending user review of quotas, privacy/terms, and server-side upload needs. |

Phase 2 establishes that a limited Firestore + base email/password Auth backend can fit Spark, but it does **not** establish that the full feature set can be delivered securely for zero cost. The user approved App Check within its no-cost quota and accepts that it does not rate-limit public writes; keep billing disabled and monitor usage. TTL-based automatic deletion requires billing, so both form types will have a 30-day retention target with manual deletion by a submission manager. Live writes remain disabled until App Check is configured and the official privacy-contact email is confirmed. Do not weaken rules to avoid that design work.

Official documentation reviewed on 2026-12-12:

- [Firebase pricing](https://firebase.google.com/pricing)
- [Firebase Spark and Blaze plans, quota behavior, and billing](https://firebase.google.com/docs/projects/billing/firebase-pricing-plans)
- [Firestore pricing](https://firebase.google.com/docs/firestore/pricing) and [Firestore quotas](https://firebase.google.com/docs/firestore/quotas)
- [Firebase Authentication](https://firebase.google.com/docs/auth) and [Authentication limits](https://firebase.google.com/docs/auth/limits)
- [Firebase Storage billing-change FAQ](https://firebase.google.com/docs/storage/faqs-storage-changes-announced-sept-2024)
- [Firebase App Check](https://firebase.google.com/docs/app-check)
- [Cloud Functions](https://firebase.google.com/docs/functions)
- [Vercel Hobby plan](https://vercel.com/docs/plans/hobby), [Vercel Terms of Service](https://vercel.com/legal/terms), [Vercel Blob pricing](https://vercel.com/docs/vercel-blob/usage-and-pricing), and [Vercel Blob client uploads](https://vercel.com/docs/vercel-blob/client-upload)
- [Cloudinary pricing](https://cloudinary.com/pricing), [Cloudinary upload documentation](https://cloudinary.com/documentation/upload_images), and [Cloudinary Terms of Use](https://cloudinary.com/tou)

## 13. Local development and Git workflow

Repository path: `C:\Users\imtha\OneDrive\Desktop\xyz`.

The README requires Node.js 22.12+ and documents:

```powershell
npm.cmd install
npm.cmd run dev -- --port 5174
npm.cmd run lint
npm.cmd test
npm.cmd run build
```

Node.js 26.15.0 and npm 11.21.3 are installed. On Windows ARM64, standard `npm ci` fails because `ffmpeg-static` has no ARM64 binary; dependencies were restored with `npm ci --ignore-scripts` for the checks recorded in Section 15.

**COMPLETED:** Repository cloned to the requested folder. A local `backend-development` branch was created from the clean `main` branch. No push, pull request, merge, or deployment has occurred. Continue work on `backend-development`; review changes and obtain explicit approval before any production merge/deployment.

## 14. Vercel and Firebase workflows

- **PROPOSED:** Local frontend changes are tested on the development branch; approved merges may trigger the existing Vercel deployment if its connection and production branch are confirmed.
- **COMPLETED:** Firebase test resources are separate from Vercel and production; the development database remains in production mode with no custom rules or records.
- Never run deployment commands or change live project settings during this development phase.
- **VERIFIED:** Vercel Hobby is free but restricted to personal/non-commercial use. Confirm the organization’s eligibility with the account owner. Vercel Blob is a quota-limited Hobby candidate, not an approved service.
- Content edits through a future admin UI should not require a Git commit or frontend deployment.

## 15. Testing and release

Using Node.js 26.15.0 and npm 11.21.3, `npm test` passed (4/4), and `npm run lint` and `npm run build` passed. Playwright browser/cursor tests remain unrun. A normal `npm ci` fails because `ffmpeg-static` has no Windows ARM64 binary; dependencies were restored with `npm ci --ignore-scripts` for these checks. The FFmpeg-dependent `scripts/audit.mjs` remains unavailable on this setup. npm reported two high-severity audit findings; they have not been changed or assessed.

**VERIFIED 2026-12-12:** `npm run lint`, `npm test`, `npm run build`, and quick Playwright browser QA pass. The quick browser run checked project filters/navigation, gallery controls, public PDF delivery, contact/join validation, mobile navigation, cursor cleanup, and axe-core accessibility; it reported no console or accessibility violations and no form POST requests.

**VERIFIED 2026-12-15:** Full `npm run test:browser` passed for all 17 public routes and viewport widths 1920, 1440, 1280, 1024, 768, 390, and 360 px. Interaction checks passed, with zero browser console errors and zero axe-core violations. `npm run lint`, `npm test` (4/4), and `npm run build` also passed.

Before any release, test existing routes and responsive behavior, backend authorization/rules, private submissions, form abuse controls, uploads (if selected), production build, dummy-data exclusion, and rollback steps. Use a separate Firebase test project and dummy records. No production release is authorized without explicit approval.

## 16. Requirements and implementation roadmap

| Phase | Scope | Status |
|---|---|---|
| 1. Inspection and documentation | Inspect actual code, record routes/data/integrations, baseline checks, architecture doc, report findings | **COMPLETED**; inspection/documentation done; unit tests, lint, and production build pass; browser/cursor tests remain |
| 2. Backend/free-tier validation | Verify current official pricing, billing requirements, quotas, form/security needs; decide Firebase suitability | **COMPLETED**; Spark test project created; images remain static; Storage/Functions excluded; Vercel eligibility remains unresolved |
| 3. Firebase foundation | Test project, SDK/config, environment example, connection test | **COMPLETED** — web app registered, SDK/config added, Firestore and email/password Auth enabled; read-only Firestore probe confirmed locked rules |
| 4. Database/security | Final schemas, restrictive rules, indexes, access tests | **DEPLOYED** — `firestore.rules` passed 6 emulator unit tests and was deployed to the development project |
| 5. Authentication/roles | Admin login, secure role bootstrap and enforcement | **VERIFIED IN DEVELOPMENT** — owner login and owner role document verified; other role types tested in emulator |
| 6. Dashboard foundation | Approved routes/layout, validation and UI states | **IMPLEMENTED AND OWNER-VERIFIED** — admin login, role-gated dashboard, content editor, and private inbox are connected to the development project |
| 7. Content management | Approved existing content modules and public dynamic reads | **IN DEVELOPMENT USE** — owner project import safely skipped existing records; local public Firebase reads are enabled; board/news/events still need approved content |
| 8. Image storage | Verify provider, quotas, upload rules and cleanup | **POSTPONED** — images remain static in the repository per user decision |
| 9. Public forms | Contact/membership secure submission and abuse prevention | **IMPLEMENTED BUT DISABLED** — preview mode remains; rules deny public creates; App Check and the official privacy-contact email are not configured |
| 10. Testing/demo | Test project, dummy data, permissions, team review | **PARTIAL** — lint, unit tests, build, browser QA, emulator rules tests, and live owner login verified; finish full browser and role-based CRUD QA |
| 11. Production preparation | Production config/rules review, regression, rollback | **POSTPONED** |
| 12. Approved release | Reviewed PR, explicit merge/deploy approval, live verification | **POSTPONED** |

## 17. Open questions and blockers

1. Resolve the Windows ARM64 `ffmpeg-static` install limitation before using the FFmpeg-dependent audit script or doing a full standard dependency install.
2. Confirm approved board/news/event fields and records; no board roster, news articles, or events have been added.
3. Provision the first owner manually in Firebase Console: create an Auth user, then `admins/{uid}` with `active: true` and `roles: ['owner']`. No accounts/documents exist yet; never share passwords in chat.
4. Review and test `firestore.rules` in an emulator or the Firebase Rules simulator before deploying it to the development project. Verified 2026-12-12: Firebase CLI and Microsoft OpenJDK 21 are installed locally, and 6 Firestore rules unit tests pass against the local emulator. Live deployment remains pending explicit approval.
5. Register and enforce App Check with reCAPTCHA Enterprise (10,000 assessments/month at no cost); monitor the quota and keep billing disabled. It does not hard-rate-limit writes.
6. Confirm the official privacy-contact email and approve the privacy/consent notice before collecting personal data; no official email has been supplied yet.
7. 30-day retention is a manual policy; Firestore TTL deletion requires billing. The admin inbox includes manual cleanup, but this is not automated.
8. Confirm the existing Vercel account owner considers the club website eligible for Hobby’s personal/non-commercial terms.
9. Images remain in the repository for the initial scope; revisit remote image storage only if separately approved.
10. Confirm access to the existing Vercel project if Vercel Blob is considered later.

## 18. Current implementation status

- **EXISTING:** Public React/Vite website, routes, static content, local asset library, responsive styling, metadata, form validation, and automated test scripts.
- **EXISTING:** REST integration seam; Firebase content support is implemented behind environment flags and is disabled by default.
- **COMPLETED:** Repository inspection baseline, Phase 2 official plan review, and this architecture document.
- **COMPLETED:** Created **Rotaract UOR Development** (`rotaract-uor-development`) on Spark; Firebase Console displays “No-cost ($0/month).” The user approved the required Firebase Terms. Gemini and Analytics remain disabled.
- **COMPLETED:** Registered the development web app, added the Firebase SDK/config module and `.env.example`, created ignored local `.env.local`, enabled email/password Auth, and created Standard Firestore in Mumbai with production-mode rules. No user accounts or Firestore records exist.
- **IMPLEMENTED / VERIFIED:** `firestore.rules` passed 6 local emulator tests and was deployed to the development project. Admin login, `owner`/`contentEditor`/`submissionManager` gates, content CRUD, owner-only project import, private inbox, 30-day manual cleanup, Firestore service adapter, events page, and optional App Check initialization are in code. Owner login and the owner role were verified live.
- **SAFETY FLAGS:** Local development now has `VITE_FIREBASE_CONTENT_ENABLED=true` for public Firestore content testing. `VITE_FIREBASE_PUBLIC_FORMS_ENABLED=false` remains unchanged. Public submission creates are explicitly denied in the deployed rules. The App Check site key and official privacy-contact email are not configured.
- **DATA MIGRATION:** User approved importing existing public projects; import reported 0 imported and 11 skipped because those records already existed. Existing records were not overwritten.
- **VERIFIED:** Node.js 26.15.0/npm 11.21.3; `npm run lint`, `npm test` (4/4), and `npm run build` pass. Local dev server returned HTTP 200; browser snapshot confirmed `/events` renders its empty state. Quick Playwright browser QA passed for checked routes/interactions, 390 px mobile checks, cursor cleanup, and axe-core; contact and membership forms made zero POST requests. Standard `npm ci` remains blocked by missing Windows ARM64 `ffmpeg-static`; dependencies were restored with `--ignore-scripts`. Build emits non-fatal Zod comment warnings.
- **VERIFIED LOCALLY:** Firestore rules with 6 emulator unit tests covering published/draft reads, anonymous denial, owner project creation, editor/submission-manager boundaries, submission status updates, and admin-document access. No live Firebase rules or data were changed.
- **DEPLOYED 2026-12-12:** `firestore.rules` was deployed only to the Spark development project `rotaract-uor-development`. The owner Auth user `imthaadh3377@gmail.com` was created, and `admins/qIENu19KaCWgskhN1T0GWgn6Co52` exists with `active: true` and `roles: ['owner']`. Public submission creates remain denied.
- **VERIFIED LIVE 2026-12-12:** Owner email/password sign-in succeeded, `/admin` loaded with the `owner` role, and the approved project import completed with `0 imported; 11 skipped`. No records were overwritten.
- **NOT VERIFIED:** Full owner/editor/submission-manager CRUD in the live project, App Check enforcement, Vercel project linkage/eligibility, full browser/cursor QA on latest content, and actual quotas. npm reported two high-severity audit findings; not assessed.
- **NEXT:** Complete full browser QA and owner CRUD testing without adding or publishing placeholder content. Obtain approved board/news/events and privacy notice/contact. Keep public intake disabled until App Check is configured/enforced and privacy requirements are approved. No production deployment or billing is authorized.
