# FinTrack — Finance Dashboard

A clean, interactive finance dashboard built with vanilla JavaScript, HTML, and Chart.js.

---

## Setup

No build step needed. Just open `index.html` in any modern browser.

```
open index.html
```

Or use a local server:
```
npx serve .
# then visit http://localhost:3000
```

---

## Overview

FinTrack is a single-page finance dashboard that lets users track income, expenses, and spending patterns across months. It uses **localStorage** for data persistence, so transactions survive page refreshes.

### Tech Stack
- **Vanilla JS** — no framework overhead, clean DOM manipulation
- **Chart.js 4.4** — for all data visualizations
- **CSS custom properties** — for consistent dark theming
- **Google Fonts** — DM Serif Display + DM Sans
- **localStorage** — client-side data persistence

---

## Features

### 1. Dashboard Overview
- Summary cards: Total Balance, Monthly Income, Monthly Expenses, Savings Rate
- Balance Trend line chart (last 6 months, with gradient fill)
- Spending Breakdown donut chart (top categories with custom legend)
- Monthly Income vs Expenses grouped bar chart

### 2. Transactions Section
- Full transaction list with date, description, category, type, and amount
- **Search** by description or category
- **Filter** by type (income/expense) and category
- **Sort** by date (newest/oldest) or amount (highest/lowest)
- Color-coded category badges and amount indicators

### 3. Role-Based UI (RBAC Simulation)
- **Admin** role: can add, edit, and delete transactions; export CSV
- **Viewer** role: read-only access; all mutation controls are hidden
- Switch roles using the dropdown in the sidebar footer
- Role state is maintained across navigation

### 4. Insights Section
- Top spending category with total amount
- Month-over-month expense change (% comparison)
- Overall savings rate
- Average transaction value
- Category breakdown with progress bars
- Month-over-month bar chart highlighting current month

### 5. State Management
- Transactions array in memory, synced to localStorage
- Filter state tracked per render pass (no stale state)
- Role state drives UI visibility globally
- Charts destroyed and redrawn on navigation to avoid canvas conflicts

### 6. UX Details
- Animated page transitions (fade-up on card entry)
- Toast notifications for all user actions (add/edit/delete/export)
- Empty state handling for filtered results
- Responsive layout: sidebar collapses on mobile, grid reflows
- Confirm dialog before deleting transactions
- Modal for add/edit with form validation

### Optional Enhancements Included
- ✅ Dark mode (default, full dark theme)
- ✅ Data persistence (localStorage)
- ✅ Export functionality (CSV download)
- ✅ Animations and transitions
- ✅ Advanced filtering + sorting

---

## Assumptions

- Indian Rupee (₹) is used as the currency
- Mock data covers Jan–Mar 2026 to demonstrate multi-month charts
- "Current month" is computed dynamically from the system clock
- Roles are simulated on the frontend only — no backend auth

---

## File Structure

```
index.html    — entire app (single file, self-contained)
README.md     — this file
```

All styles, scripts, and markup live in `index.html` for simplicity and portability.
