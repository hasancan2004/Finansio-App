<div align="center">

<img src="images/app_icon.png" alt="Finansio Logo" width="110" />

# Finansio

**Offline-first personal finance, portfolio, and budget tracker built with Flutter.**

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.8+-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![Riverpod](https://img.shields.io/badge/State-Riverpod-00A8E8)](https://riverpod.dev)
[![Drift](https://img.shields.io/badge/Database-Drift%20%2F%20SQLite-003B57?logo=sqlite&logoColor=white)](https://drift.simonbinder.eu)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

## Overview

**Finansio** is a privacy-focused, offline-first personal finance application built with Flutter. It brings income/expense tracking, multi-account wallets, budget alerts, saving goals, debt tracking, investment portfolio analytics, subscription management, and financial risk forecasting together in a clean Material 3 interface.

All financial data stays **100% local on the device** in SQLite — no account registration, no ads, and no third-party tracking SDKs.

---

## Features

- **Income & Expense Tracking** — Fast transaction entry with custom categories, notes, search, date-range filters, and period summaries (*This Month*, *Last Month*, *All Time*).
- **Multi-Account & Wallet Management** — Track cash, bank accounts, credit cards, card limits, and inter-account transfers.
- **Interactive Financial Reports** — Category distribution donut charts, category comparison bar charts, and multi-month income vs. expense trend graphs.
- **Risk Score & Smart Insights** — Automated financial risk scoring (`0–100`), end-of-month cashflow projection, category spike detection, and actionable spending summaries.
- **Investment Portfolio Tracking** — Monitor assets such as gold and currencies with cost basis, current valuation, allocation chart, and profit/loss calculation.
- **Saving Goals (Kumbaralarım)** — Create financial goals with progress bars, remaining amounts, and estimated completion forecasts based on your saving pace.
- **Debt & Receivable Ledger** — Track money you owe or are owed with due dates and one-tap *Paid* / *Collected* actions.
- **Subscriptions & Recurring Payments** — Manage recurring bills and popular subscriptions (Netflix, Spotify, YouTube Premium, Amazon Prime, etc.) on daily, weekly, or monthly schedules.
- **Automatic Transaction Capture (Android)** — Optional notification listener that detects banking/spending notifications and converts them into transactions.
- **Budgets & Local Notifications** — Category budget limits with 80% warning and limit-exceeded alerts, daily reminders, and weekly financial summaries.
- **Export & Backup** — Generate and share monthly PDF reports, export/import CSV files, and back up or restore your local database.
- **Theme Customization** — System, Light, and Dark modes with selectable accent color palettes.

---

## Screenshots

### Dashboard & Transactions
<table>
  <tr>
    <td align="center"><img src="screenshots/01_home_dashboard.png" width="230" alt="Home Dashboard" /><br /><sub><b>Home Dashboard</b></sub></td>
    <td align="center"><img src="screenshots/02_transactions_list.png" width="230" alt="Transaction History" /><br /><sub><b>Transaction History</b></sub></td>
    <td align="center"><img src="screenshots/03_add_transaction.png" width="230" alt="Add Transaction" /><br /><sub><b>Add Transaction</b></sub></td>
  </tr>
</table>

### Reports, Risk Score & Trends
<table>
  <tr>
    <td align="center"><img src="screenshots/04_reports_overview.png" width="230" alt="Reports and Risk Score" /><br /><sub><b>Reports & Risk Score</b></sub></td>
    <td align="center"><img src="screenshots/05_reports_categories.png" width="230" alt="Category Distribution" /><br /><sub><b>Category Breakdown</b></sub></td>
    <td align="center"><img src="screenshots/06_reports_trends.png" width="230" alt="Monthly Trends" /><br /><sub><b>Monthly Trend & Insights</b></sub></td>
  </tr>
</table>

### Portfolio, Saving Goals & Debts
<table>
  <tr>
    <td align="center"><img src="screenshots/07_portfolio_overview.png" width="230" alt="Portfolio Overview" /><br /><sub><b>Portfolio & P/L</b></sub></td>
    <td align="center"><img src="screenshots/08_saving_goals.png" width="230" alt="Saving Goals" /><br /><sub><b>Saving Goals</b></sub></td>
    <td align="center"><img src="screenshots/09_debts_receivables.png" width="230" alt="Debts and Receivables" /><br /><sub><b>Debts & Receivables</b></sub></td>
  </tr>
</table>

### Subscriptions, Notifications & Appearance
<table>
  <tr>
    <td align="center"><img src="screenshots/10_subscriptions.png" width="230" alt="New Subscription" /><br /><sub><b>Subscriptions</b></sub></td>
    <td align="center"><img src="screenshots/11_settings_notifications.png" width="230" alt="Auto Capture and Notifications" /><br /><sub><b>Auto-Capture & Alerts</b></sub></td>
    <td align="center"><img src="screenshots/12_settings_appearance.png" width="230" alt="Theme and About" /><br /><sub><b>Theme & Accent Colors</b></sub></td>
  </tr>
</table>

---

## Tech Stack

- **Framework:** Flutter & Dart (Material 3)
- **State Management:** `flutter_riverpod` & `rxdart`
- **Local Database:** `drift`, `drift_sqflite`, `sqlite3_flutter_libs`
- **Charts & Visualization:** `fl_chart`
- **Notifications & Scheduling:** `flutter_local_notifications`, `timezone`, `flutter_timezone`
- **Reports & Data Portability:** `pdf`, `printing`, `file_picker`, `share_plus`, `open_filex`
- **Preferences & Utilities:** `shared_preferences`, `intl`, `package_info_plus`

---

## Architecture

The codebase follows a layered, Clean Architecture-inspired structure separating UI, state management, domain engines, and local persistence:

```text
lib/
├── core/
│   └── utils/                 # Shared formatting and text helpers
├── data/
│   ├── database/              # Drift SQLite schema, DAOs, and migrations
│   └── services/              # PDF/CSV export, backup, notifications, price & SMS/notification capture
├── domain/
│   ├── engine/                # Risk score, cashflow forecast, spending analyzer, category predictor, recurring & goal engines
│   └── models/                # Domain models (account, summary, filters)
└── presentation/
    ├── accounts/              # Wallets, bank accounts, credit cards & transfers
    ├── budgets/               # Monthly category budgets
    ├── debts/                 # Debt and receivable tracking
    ├── onboarding/            # First-launch introduction flow
    ├── portfolio/             # Asset & profit/loss tracking
    ├── recurring/             # Recurring transaction rules
    ├── reports/               # Charts, risk details, AI insights, weekly summary & category spikes
    ├── saving_goals/          # Saving goals (Kumbaralarım)
    ├── settings/              # Theme, notifications, categories, backup & privacy policy
    ├── shared/                # Reusable theme surfaces and widgets
    ├── subscriptions/         # Subscription management
    └── transactions/          # Home dashboard, transaction list, search & filters
```

---

## Privacy & Offline-First Storage

- All records are stored locally on the device using **SQLite (Drift)**.
- No ads, no analytics, and no third-party tracking SDKs.
- See [PRIVACY_POLICY.md](PRIVACY_POLICY.md) for full details.

---

## Getting Started

```bash
# Clone the repository
git clone https://github.com/hasancan2004/Finansio-App.git
cd Finansio-App

# Install dependencies
flutter pub get

# Generate Drift database code (if modified)
dart run build_runner build --delete-conflicting-outputs

# Run the app
flutter run
```

---

## Author

**Hasan Can Kula**  
GitHub: [@hasancan2004](https://github.com/hasancan2004)

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
