# Changelog

All notable changes to the Our Abacus trial are documented here.

## v1.1.1 (2026-07-19)

### Improvements
- **Onboarding UX** — reworked client setup flow with guided steps, bank account detection, and NZ company search
- **Bank detection** — automatic bank identification from statement format (ANZ, ASB, BNZ, Kiwibank)
- **Branding** — refreshed UI with updated logos and color scheme
- **i18n** — full English translation of all frontend labels (previously mixed Chinese/English)

### Fixes
- Fixed PDF content extraction crash during onboarding
- Fixed purchase date calculation for fixed assets
- Fixed transaction mapping merge across multiple years
- Fixed fixed-asset book value sync and year switching
- Hardened release smoke test (Unicode/traceback false positives on Chinese Windows)

## v1.0.0 — Free Trial (2026)

First public trial release.

- AI-powered transaction categorization (learns from your corrections)
- Localized Chart of Accounts for New Zealand & Australia, with IR10 field mapping
- Bank statement import & reconciliation (CSV, PDF, OCR)
- General Ledger, Fixed Assets & depreciation, Period End
- Reports and multi-client support
- Built-in AI assistant
- Local-first: data stored in your own PostgreSQL database; encrypted backups
- One-click start (`run.bat`) with system-tray control and clean shutdown
- Machine-locked trial licensing (`get_id.exe` → `license.key`)

> AI features use **your own** free Google Gemini API key — no key ships with the product.
