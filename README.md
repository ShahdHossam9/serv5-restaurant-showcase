<div align="center">

# Serv5 Restaurant / Pizza Plaza — End-to-End QA & Platform Testing Showcase

[![QA Reports](https://img.shields.io/badge/QA%20Reports-Portfolio-6366F1?style=for-the-badge)](https://github.com/ShahdHossam9/qa-manual-testing-portfolio/tree/main/pizza-plaza)
[![Source Status](https://img.shields.io/badge/Source%20Code-Private%20Client%20IP-DC2626?style=for-the-badge)](#privacy--intellectual-property-notice)

**Role:** Software QA & End-to-End Platform Testing (Frontend, Backend, Multi-Tenant, POS & API Workflows)  
**Target Stack Tested:** `Laravel 12 (PHP)` · `Inertia.js v2` · `Vue 3` · `Pinia` · `Laravel Sanctum` · `Multi-Tenant Web & POS/KDS`

</div>

---

## Privacy & Intellectual Property Notice

> **Note:** The application source repository (`Serv5-Resturant`) is kept **private** to protect company and client intellectual property. This public repository serves strictly as a **QA scope and platform testing showcase** documenting the system modules tested and linking to sanitized QA reports — without exposing private source code, credentials, or internal data.

---

## Platform Under Test

**Serv5 Restaurant (Pizza Plaza)** is a multi-tenant restaurant storefront, Point-of-Sale (POS), Kitchen Display System (KDS), and operational management web application powered by a Laravel backend, Inertia.js / Vue 3 frontend, and REST APIs.

---

## QA Coverage Scope

```mermaid
flowchart LR
    Guest["Customer Storefront (Menu / Cart / Loyalty)"] --> QA["End-to-End QA & Defect Tracking"]
    Staff["POS / KDS / Admin Dashboard"] --> QA
    API["REST APIs (Auth / OTP / Orders / Tenant Routes)"] --> QA
    QA --> Reports["Sanitized Bug Reports & Regression Verification"]
```

---

## Key QA & Testing Contributions

### 1. End-to-End Functional, Backend & Frontend Workflow Testing
- Executed manual, exploratory, negative/boundary, and regression testing across both customer storefront journeys and internal management/POS dashboards.
- Validated customer authentication and **OTP verification flows**, multi-tenant routing boundaries across tenant stores, and error-handling behavior.

### 2. Order, Cart, POS & Loyalty Verification
- Tested shopping cart state synchronization, checkout and order lifecycle calculations, discount/loyalty point rules, and Point-of-Sale / operational reporting screens (including onboarding, register closure, and inventory variance views).

### 3. API & Cross-Browser Localization Audits
- Verified REST API responses, status codes, validation constraints, Arabic/English UI/UX consistency, RTL alignment, and defect resolution cycles with the development team.
- Published sanitized defect reports in: [qa-manual-testing-portfolio/pizza-plaza](https://github.com/ShahdHossam9/qa-manual-testing-portfolio/tree/main/pizza-plaza).

---

## Links

- **GitHub Profile:** [ShahdHossam9](https://github.com/ShahdHossam9)
- **Sanitized QA Bug Reports:** [Pizza Plaza QA Portfolio](https://github.com/ShahdHossam9/qa-manual-testing-portfolio/tree/main/pizza-plaza)
