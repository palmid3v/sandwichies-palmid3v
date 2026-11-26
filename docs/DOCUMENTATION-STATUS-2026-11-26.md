# 📚 Documentation status — 2026-11-26

## 🎯 Product ownership
Sandwichies owns the commercial storefront, product catalog, prices, customer orders, payments and sales operations. Cupboard owns physical stock balances and movement history.

## ✨ Documented scope
- Mobile-first customer catalog, product customization and cart.
- Customer profile, saved addresses and order history/tracking.
- Administrative order, payment, purchase, delivery-zone and operational workflows.
- Cloudflare Worker API with Firebase token validation and Firestore access.
- Authorized/idempotent integration requests to Cupboard for inventory movements.

## 🧱 Documented stack
React 19 · Vite 8 · Firebase Authentication · Cloud Firestore · Cloudflare Workers · Leaflet/React-Leaflet · Node.js tooling.

## 📍 Operational status and boundaries
The README explicitly separates frontend availability from Worker health, credentials, cross-project permissions and order-intake configuration. Order intake must remain disabled unless a separate release decision authorizes it. A deployment URL is not proof of a functioning commercial backend.

## 🧪 Validation
No new lint, tests, Worker tests, emulator runs, browser/mobile QA, integration reconciliation or deployment was executed for this update.

## 🔐 Operational guardrails
Do not enable order intake, process real orders, modify production configuration or execute real inventory operations as part of documentation work. Keep service credentials out of client code and repository files.

## 📂 Documentation inventory
- `ROADMAP.md`, `CONTEXT.md`, `AGENT.md`
- `app/README.md`, `app/worker/README.md`
- `app/docs/FINALIZATION-AUDIT.md`
- `app/docs/INTEGRATION-MATRIX.md`
- `app/docs/RELEASE-CHECKLIST.md`
- `app/docs/architecture/`, `app/docs/development/`, `app/docs/product/`, `app/docs/deployment/`
- `QUALITY-CHECKPOINT-2026-11-12.md`

## 🔭 Next documentation gate
Reconcile the release checklist with current Worker health, order-intake flags, authentication, Cupboard idempotency/reversal behavior, payment state transitions and mobile checkout QA. Keep every production enablement decision explicit.

---
*PALMI-D3V · 🥪 Build · Create · Improve · Validate.*