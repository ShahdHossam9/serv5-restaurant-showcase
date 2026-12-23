<div align="center">

# Serv5 Restaurant / Pizza Plaza — Full-Stack Platform (Case Study & Architecture)

[![QA Reports](https://img.shields.io/badge/QA%20Reports-Portfolio-6366F1?style=for-the-badge)](https://github.com/ShahdHossam9/qa-manual-testing-portfolio/tree/main/pizza-plaza)
[![Source Status](https://img.shields.io/badge/Source%20Code-Private%20Client%20IP-DC2626?style=for-the-badge)](#privacy--intellectual-property-notice)

**Role:** Full-Stack Bug Fixing, Security Hardening & QA Engineering  
**Stack:** `Laravel 12 (PHP 8.2+)` · `Inertia.js v2` · `Vue 3` · `Pinia` · `Tailwind CSS` · `Laravel Sanctum` · `PestPHP`

</div>

---

## Privacy & Intellectual Property Notice

> **Note:** The production source repository (`Serv5-Resturant`) is kept **private** to protect company/client intellectual property. This public showcase summarizes the **platform architecture, technology stack, and engineering/QA contributions** without exposing private source code, credentials, or internal data.

---

## Platform Overview

**Serv5 Restaurant (Pizza Plaza)** is a multi-tenant restaurant storefront, Point-of-Sale (POS), Kitchen Display System (KDS), and management web platform built with a **Laravel 12** backend, **Inertia.js v2 + Vue 3** frontend, **Pinia** state management, and **Laravel Sanctum** REST APIs.

---

## High-Level Architecture

```mermaid
flowchart LR
    Guest["Customer Storefront (Menu / Cart / Loyalty)"] --> Inertia["Inertia.js v2 + Vue 3 + Pinia"]
    Staff["POS / KDS / Admin Dashboard"] --> Inertia
    Mobile["External & API Clients"] --> API["REST API (Laravel Sanctum)"]
    Inertia --> Core["Laravel 12 Core (Auth / OTP / Orders / POS / Reports)"]
    API --> Core
    Core --> Tenant["Multi-Tenant Routing & Data Layer"]
    Core --> Services["Domain Services (LoyaltyService / OtpService)"]
```

---

## Tech Stack

- **Backend:** PHP `^8.2`, Laravel `^12.0`, Laravel Sanctum `^4.0`, Laravel Breeze, Ziggy `^2.0`, PestPHP `^3.8`
- **Frontend:** Vue `^3.4`, Inertia.js (`@inertiajs/vue3 ^2.0`), Pinia `^3.0`, Tailwind CSS, Vite `^7.0`, ApexCharts / Chart.js, QR Code tools (`html5-qrcode`, `qrcode.vue`)

---

## Key Engineering & QA Contributions

### 1. Security, Auth & Order Flow Hardening
- Refactored customer authentication and verification flows (`CustomerAuthController`, `OtpService`) and strengthened multi-tenant routing boundaries (`routes/tenant.php`, `routes/api.php`).
- Fixed order processing, cart state synchronization (`stores/cart.js`), loyalty calculation (`LoyaltyService`), and Point-of-Sale (`POSController`, `OrderApiController`) edge cases.

### 2. Frontend Inertia / Vue Pages & Operational Reporting
- Implemented missing Inertia/Vue 3 pages across storefront, onboarding, register closure, blog categories, and operational inventory variance reporting (`Blog/Category.vue`, `Onboarding/Register.vue`, `Register/Closed.vue`, `Reports/InventoryVariance.vue`).

### 3. Manual & Technical QA Audits
- Conducted comprehensive storefront and management dashboard QA testing covering localization/RTL, POS workflows, API behavior, and UI/UX defects.
- Sanitized defect reports published in: [qa-manual-testing-portfolio/pizza-plaza](https://github.com/ShahdHossam9/qa-manual-testing-portfolio/tree/main/pizza-plaza).

---

## Links

- **GitHub Profile:** [ShahdHossam9](https://github.com/ShahdHossam9)
- **QA Bug Reports:** [Pizza Plaza QA Portfolio](https://github.com/ShahdHossam9/qa-manual-testing-portfolio/tree/main/pizza-plaza)
