# Equa Health

> **Blood testing. AI-powered insights. Your health, decoded.**

Equa Health is a US-based health testing platform — order a comprehensive blood panel, visit a nearby lab or have a phlebotomist come to you, and get results in the app with 114 biomarkers explained and scored.

---

## 📚 Documentation

Full platform documentation is available at:

### **[balance-backend.pages.dev/overview](https://balance-backend.pages.dev/overview/)**

The docs cover:

| Section | Contents |
|---|---|
| [Product Overview](https://balance-backend.pages.dev/product) | What Equa Health is, the user journey, platform map |
| [Architecture](https://balance-backend.pages.dev/architecture/system-overview) | Auth flow, lab flow, database schema, health scoring, FHIR guide |
| [Developer Guide](https://balance-backend.pages.dev/developer-guide/setup) | iOS, Android, backend, web, testing, deployment |
| [Platform Setup](https://balance-backend.pages.dev/platform-setup) | Firebase, Stripe, Junction, App Store, Play Store, Cloudflare |
| [API Reference](https://balance-backend.pages.dev/api-reference) | REST endpoint reference |
| [Features](https://balance-backend.pages.dev/features/health-dashboard) | Health dashboard, lab ordering, AI assistant, payments |
| [Operations](https://balance-backend.pages.dev/operations/grafana) | Monitoring, database, runbooks |
| [How-To Guides](https://balance-backend.pages.dev/howto) | Add biomarkers, rotate secrets, deploy, debug lab results |

---

## 🗂 Repositories

| Repo | Description |
|---|---|
| [Balance-backend](https://github.com/BalanceHealth/Balance-backend) | Node.js / Express API + PostgreSQL + platform docs |
| [Balance-iOS](https://github.com/BalanceHealth/Balance-iOS) | iOS app (Swift / SwiftUI) |
| [Balance-Android](https://github.com/BalanceHealth/Balance-Android) | Android app (Kotlin / Jetpack Compose) |
| [balance-web](https://github.com/BalanceHealth/balance-web) | Marketing website — Equa Health (Next.js 15) |

---

## 🛠 Tech Stack

**Apps:** Swift (iOS) · Kotlin (Android) · Next.js 15 (Web)  
**Backend:** Node.js · Express · PostgreSQL · Redis  
**Auth:** Firebase Authentication  
**Payments:** Stripe (credit/debit/FSA/HSA · MCC 8099)  
**Labs:** Junction (Vital Health API) → Quest Diagnostics · LabCorp  
**AI:** OpenAI · **Email:** Resend · **Docs:** Cloudflare Pages

---

*US market · FHIR R4 · FSA/HSA eligible*
