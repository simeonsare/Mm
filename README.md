# MM Technical Prototype

A private-first, browser-local prototype of the buyer marketplace, trader workspace and internal operations console. Fictional merchants and stock only.

## Run
```sh
npm test
npm run dev
```
Open http://localhost:8000. Use Shop to discover a product and send a sample enquiry, Trader to accept it, and Owner demo to simulate campaign and moderation workflows.

## Architecture
- `src/domain.js`: independent business rules and sample state
- `src/main.js`: demo experience orchestration
- `styles.css`: responsive presentation
- `tests/`: domain behavior tests

The buyer consent gate and stock checks are simulated, not regulatory compliance. There is no real authentication, backend, payment, AI inference, WhatsApp, marketing integration, or production-grade security. Demo data persists locally. Do not collect real customer data. Authenticate and authorize each role server-side before production; the owner console must not be accessible to buyers/traders. Do not publish proprietary business logic into a public repo.
