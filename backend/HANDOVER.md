# Rotaract Website Handover

Last reviewed: 2026-12-12

## Working state

- Continue on `backend-development`.
- Repository root: `C:\Users\imtha\OneDrive\Desktop\xyz`.
- Preserve the existing public React/Vite frontend.
- The Firebase scope remains separate, development-only, and Spark/no-cost.
- Never change billing, deploy production, change Firebase Console settings, deploy rules, or enable public form submissions without explicit approval.

## Verified this session

- Firebase CLI and Microsoft OpenJDK 21 were installed locally.
- Local Firestore and Auth emulators started successfully on ports 8080 and 9099.
- Firestore rules unit tests passed 6/6 against the local emulator.
- `npm.cmd run lint`, `npm.cmd test`, and `npm.cmd run build` pass.
- `firestore.rules` was deployed to the development project `rotaract-uor-development`.
- Owner Authentication user `imthaadh3377@gmail.com` was created.
- Owner role document exists at `admins/qIENu19KaCWgskhN1T0GWgn6Co52` with `active: true` and `roles: ['owner']`.
- Live owner sign-in succeeded at `/admin/login`; `/admin` loaded with the `owner` role.
- The approved project import completed with `0 imported; 11 skipped` because the existing development records were already present.
- Public Firebase content reads are enabled locally (`VITE_FIREBASE_CONTENT_ENABLED=true`).
- Public `/projects` now loads 12 published Firestore project records, including the newly added project.
- Public `/board` currently has no records because the admin Board member list contains no records.
- Public forms remain disabled (`VITE_FIREBASE_PUBLIC_FORMS_ENABLED=false`).
- Full Playwright browser QA passed on 2026-12-15: all 17 public routes, responsive widths 1920–360 px, expected interactions, and accessibility checks; zero console errors and zero axe violations.
- `npm.cmd run lint`, `npm.cmd test` (4/4), and `npm.cmd run build` passed on 2026-12-15.
- `npm.cmd run lint` passed.
- `npm.cmd test` passed (4/4).
- `npm.cmd run build` passed.
- The local dev server returned HTTP 200 for `/events`.
- Quick Playwright browser QA passed:
  - no console errors;
  - no axe-core violations across the checked desktop and 390 px pages;
  - project filters/navigation, PDF response, gallery controls, contact/join validation, mobile navigation, and cursor cleanup passed;
  - contact and membership tests made no POST requests.

## Safety constraints

- `VITE_FIREBASE_CONTENT_ENABLED=true` locally for public content verification
- `VITE_FIREBASE_PUBLIC_FORMS_ENABLED=false`
- Public submission `create` operations remain denied by deployed `firestore.rules`.
- No `.env.local` values or credentials are to be shared or committed.
- Development rules deployment, owner provisioning, live owner sign-in, and existing project records are verified.
- No App Check enforcement or production deployment has occurred.

## Remaining work / blockers

1. Finish full responsive/browser and live admin CRUD verification; do not create or publish test content without approval.
2. Obtain the club's approved privacy-contact email and consent/privacy notice.
3. Configure and enforce App Check only after explaining the exact Console action and receiving approval.
4. Keep public submissions disabled until privacy and App Check requirements are approved and tested.
5. Board/news/events still need approved records; no official content should be invented.
6. Production release, billing, and remote image storage remain out of scope without separate approval.
