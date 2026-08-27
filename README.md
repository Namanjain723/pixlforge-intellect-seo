<div align="center">

<img src="assets/hero.png" alt="Intellect SEO Estimator" width="100%">

# ðŸ§  Intellect SEO Estimator

### AI-powered schema.org generator for WordPress â€” budget-capped & white-label

*Set-and-forget structured data, on a budget you control.*

[![WordPress](https://img.shields.io/badge/WordPress-6.0+-21759B?logo=wordpress&logoColor=white)](https://wordpress.org/)
[![PHP](https://img.shields.io/badge/PHP-8.0+-777BB4?logo=php&logoColor=white)](https://www.php.net/)
[![Claude](https://img.shields.io/badge/AI-Claude-7c3aed)](https://www.anthropic.com/)
[![Schema.org](https://img.shields.io/badge/Output-JSON--LD-a855f7)](https://schema.org/)
[![License](https://img.shields.io/badge/License-GPL--2.0-1f2937)](#-license)

</div>

---

## ðŸŽ¬ ~52-second demo

> **â–¶ [Watch the narrated walkthrough â†’](assets/intellect-seo-teaser.mp4)** *(AI-narrated + subtitled)*

<div align="center">

[<img src="assets/screenshots/01-dashboard.png" alt="Watch the demo" width="80%">](assets/intellect-seo-teaser.mp4)

</div>

<video src="https://github.com/Namanjain723/pixlforge-intellect-seo/raw/main/assets/intellect-seo-teaser.mp4" controls width="100%"></video>

---

## ðŸ’¡ What it does

Search engines reward pages that ship structured data (schema.org JSON-LD) â€” they become eligible for rich results: FAQ snippets, knowledge panels, local-business cards. But writing valid schema for every page by hand is tedious, and naive "AI plugins" can rack up surprise API bills or break your markup when something goes wrong.

**Intellect SEO Estimator reads each page's real content, asks Claude to generate precise schema.org JSON-LD, and injects it â€” under a hard monthly budget cap, with an always-on safe fallback so your schema never breaks.**

---

## âœ¨ Features

| Feature | Description |
|---|---|
| ðŸ§  **AI schema generation** | Sends a page's title, URL and content to Claude â†’ precise schema.org **JSON-LD** (LegalService, Article, FAQPage, Person, LocalBusiness, BreadcrumbListâ€¦). |
| ðŸ’° **Hard monthly budget cap** | Set a USD ceiling; audits pause automatically when reached. Never a surprise bill. |
| ðŸ›¡ï¸ **Always-on safe fallback** | If the budget is hit or the API is unreachable, valid **baseline JSON-LD is still emitted** â€” your schema never disappears. |
| ðŸ“„ **White-label PDF reports** | Branded monthly report (your agency name + logo) emailed to your client automatically. |
| ðŸ“š **Bulk auditing** | Audit your entire site in one background pass on WP-Cron, fully budget-aware. |
| ðŸ‘¥ **Operator / Client View** | A simplified, branded screen for clients; full controls for you, the operator. |
| ðŸ” **Ed25519 licensing** | Domain-locked keys; only the **public** verification key ships with the plugin â€” the signing key never leaves PixlForge. |
| ðŸ”’ **Privacy-first** | Only already-public editorial content is sent to the API â€” never visitor data, accounts, comments or form submissions. |

---

## ðŸ“¸ Inside the plugin

### ðŸ§  Operator dashboard â€” coverage + budget at a glance
Live schema coverage, your monthly AI budget, safe-fallback count, and every page enhanced.

![Dashboard](assets/screenshots/01-dashboard.png)

### âš™ï¸ Settings â€” your key, your model, your brand
Encrypted API key, model choice, a hard monthly cap, and full white-label (agency name, logo, report recipients).

![Settings](assets/screenshots/02-settings.png)

### ðŸ“š Bulk Audit â€” your whole site, always inside budget
Background WP-Cron pass writes rich schema page by page, with a live log and budget meter.

![Bulk Audit](assets/screenshots/03-bulk-audit.png)

### ðŸ“„ White-label monthly report
A branded PDF your client receives every month, showing exactly how coverage and rich-result eligibility improved.

![PDF report](assets/screenshots/04-pdf-report.png)

---

## ðŸ—ï¸ Architecture

A singleton boot class loads focused modules on `plugins_loaded` â€” no business logic in the root:

```
intellect-seo-estimator.php   # singleton boot, lifecycle, cron routing
includes/
  class-claude-api.php        # Claude request/response + cost accounting
  class-schema-guard.php      # validation + always-on safe fallback
  class-admin-settings.php    # operator/client UI, encrypted key storage
  class-pdf-export.php        # white-label PDF audit report
  class-email-reports.php     # scheduled monthly report delivery
  class-license.php           # Ed25519 license verification (public key only)
  class-updater.php           # private update channel (manifest-driven)
templates/                    # frontend JSON-LD injection
```

- **Requires:** WordPress 6.0+, PHP 8.0+.
- **Security:** direct-access hard stop, nonce-protected settings, API key encrypted with the site's secret salts, capability checks on every action.

---

## ðŸ”’ Privacy & compliance

The plugin sends only the **title, URL and published text** of posts/pages to Anthropic's Claude API to generate structured data â€” content that is already publicly visible. No visitor data, user accounts, comments, or form submissions are ever transmitted.

---

## ðŸ‘¤ Author

**Naman Jain** â€” PixlForge Studio
ðŸ“§ [info@pixlforgestudio.in](mailto:info@pixlforgestudio.in)
📬 [namancric18@gmail.com](mailto:namancric18@gmail.com)
ðŸ”— [github.com/Namanjain723](https://github.com/Namanjain723)

## ðŸ“„ License

Plugin code: **GPL-2.0-or-later**. This public repository is a **showcase** â€” it contains documentation, screenshots and the demo video only; the full source is private. The "Intellect SEO Estimator" brand, license-signing key, and white-label report assets are proprietary to PixlForge Automation.

---

<div align="center"><sub>Intellect SEO Estimator â€” set-and-forget structured data, fully white-label.</sub></div>
