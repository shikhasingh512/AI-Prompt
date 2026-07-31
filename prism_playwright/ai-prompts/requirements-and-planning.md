# Practice website QA analysis
_Exported on 31/07/2026 at 9:58:03 GMT+5:30 from Cursor (3.13.25)_

---

**User**

You are a Senior QA Lead.

Analyze the website

https://practicesoftwaretesting.com/

Read the two acceptance criteria below.

AC1
User Registration & Login

AC2
End-to-End Purchase Flow

Identify

• Functional modules
• User journeys
• Risks
• Dependencies
• Assumptions
• Out of Scope

Output in markdown.

---

**Cursor**

> Auto routed to grok-4.5



I'll analyze the site against those two ACs and map modules, journeys, risks, and scope. Exploring the site structure first.

Pulling docs and key journey pages for a fuller module and flow map.

# QA Analysis — Practice Software Testing (Toolshop)

**Application:** [https://practicesoftwaretesting.com/](https://practicesoftwaretesting.com/)  
**Type:** E-commerce Toolshop (Sprint 5) for practice testing  
**Scope:** AC1 — User Registration & Login | AC2 — End-to-End Purchase Flow  
**Stack (reference):** Angular FE · Laravel API · MariaDB  

---

## 1. Functional Modules

| Module | AC | Key capabilities |
|--------|----|------------------|
| **Registration** | AC1 | New customer account creation (name, email, password, address/contact fields); field validation; duplicate-email handling |
| **Authentication / Login** | AC1 | Sign-in with email/password; session/token establishment; logout; invalid-credential handling |
| **Account / Session** | AC1, AC2 | Authenticated user context; session persistence; post-login greeting/identity |
| **Product Catalog** | AC2 | Home listing, categories/brands, product detail (name, price, stock, image) |
| **Search & Filter** | AC2 | Keyword search; category/brand filters (supporting discovery before purchase) |
| **Shopping Cart** | AC2 | Add/update/remove items; quantity; price/subtotal; cart icon badge |
| **Checkout** | AC2 | Cart review → shipping/billing address → payment method → confirm |
| **Payment** | AC2 | Simulated payment (e.g. credit card); success/failure messaging |
| **Order Confirmation** | AC2 | Success message; invoice/order number |

---

## 2. User Journeys

### AC1 — User Registration & Login

```mermaid
flowchart LR
  A[Home] --> B[Sign in]
  B --> C{Has account?}
  C -->|No| D[Register]
  D --> E[Submit registration]
  E --> F[Account created]
  F --> G[Login]
  C -->|Yes| G
  G --> H{Credentials valid?}
  H -->|Yes| I[Authenticated session]
  H -->|No| J[Error message]
```

| Journey | Steps (high level) | Expected outcome |
|---------|-------------------|------------------|
| **J1 — Happy path register** | Open Register → fill valid unique data → submit | Account created; user can log in |
| **J2 — Happy path login** | Sign in → valid email/password → submit | Session established; user identity shown |
| **J3 — Register then login** | Register → navigate to Login → authenticate | Full AC1 chain verified |
| **J4 — Negative login** | Invalid password / empty fields / bad email format | Clear validation or auth error; no session |
| **J5 — Negative register** | Duplicate email / missing required fields / weak password (if rules exist) | Blocked with field/API errors |

**Primary test personas (seeded):**  
`customer@practicesoftwaretesting.com` / `welcome01` · `customer2@...` / `welcome01`

---

### AC2 — End-to-End Purchase Flow

```mermaid
flowchart TD
  A[Login] --> B[Browse / Search product]
  B --> C[Open product detail]
  C --> D[Add to cart]
  D --> E[Open cart]
  E --> F[Proceed to checkout]
  F --> G[Confirm / enter address]
  G --> H[Select payment + enter details]
  H --> I[Confirm payment]
  I --> J[Order confirmation + invoice #]
```

| Journey | Steps (high level) | Expected outcome |
|---------|-------------------|------------------|
| **J6 — Happy path purchase** | Login → search/select product → add to cart → checkout → address → pay → confirm | Payment success + order/invoice confirmation |
| **J7 — Multi-item purchase** | Add multiple products/qty → checkout | Correct line items and totals |
| **J8 — Cart adjust then buy** | Change qty / remove item → proceed | Totals update; order matches cart |
| **J9 — Out-of-stock / invalid cart** | Attempt add when unavailable or invalid product | Action blocked or clear error |
| **J10 — Checkout validation** | Empty/invalid address or payment fields | Field errors; order not placed |

**Canonical happy-path example (known on this site):** Login → search “Thor Hammer” → add to cart → proceed → address → credit card → confirm → invoice message.

---

## 3. Risks

| Area | Risk | Impact | Likelihood | Notes |
|------|------|--------|------------|-------|
| **Auth security** | Weak validation / injection in login-register fields | High | Medium | Credential exposure, XSS/SQLi practice surface |
| **Auth UX** | Over-specific error messages (“wrong password” vs “email not found”) | Medium | Medium | Aids enumeration |
| **Session** | Session not created, not cleared on logout, or lost mid-checkout | High | Medium | Breaks AC1→AC2 handoff |
| **Registration data** | Duplicate emails accepted / unique constraint fails | High | Medium | Corrupt identity for purchase |
| **Catalog accuracy** | Wrong price, stock, or product ID | High | Medium | Wrong order totals / failed cart API |
| **Cart integrity** | Qty/stock mismatch; cart clears unexpectedly; badge out of sync | High | High | Known flaky behavior reported on this app historically |
| **Checkout totals** | Subtotal/tax/shipping miscalculation | High | Medium | Revenue/trust failure |
| **Payment** | False success/failure; double submit | High | Medium | Fake gateway still needs deterministic outcomes |
| **Order confirmation** | Payment OK but no invoice / silent failure | High | Low–Med | Incomplete AC2 |
| **Environment** | Cloudflare bot challenge / rate limits | Medium | Medium | Blocks automation/manual runs |
| **Shared test data** | Seeded accounts mutated by other testers | Medium | High | Flaky E2E on public hosted env |
| **Inventory** | Concurrent purchases oversell stock | Medium | Medium | Race on public demo |

---

## 4. Dependencies

| Dependency | Needed for | Type |
|------------|------------|------|
| **UI** `practicesoftwaretesting.com` (Sprint 5) | All UI flows | External hosted app |
| **API** `api.practicesoftwaretesting.com` | Auth, products, carts, orders | Backend |
| **Auth/session mechanism** (token/cookie) | Login → protected checkout | Platform |
| **Product catalog data** | Search, PDP, pricing | Data |
| **Cart service** | Add-to-cart / checkout entry | Service |
| **Payment simulation** | Final purchase step | Simulated gateway |
| **Browsers + JS/cookies** | SPA (Angular) | Client |
| **Network / HTTPS / Cloudflare** | Reachability | Infra |
| **Test accounts or unique registration data** | Repeatable AC1/AC2 | Test data |
| **Stable product fixture** (e.g. Thor Hammer @ $11.00) | Deterministic price asserts | Data |

---

## 5. Assumptions

1. Scope is the **customer (user) role** on Sprint 5 production host, not admin or “with-bugs” variant unless specified.  
2. **Registration creates a customer** who can immediately log in and purchase.  
3. **Login is required** (or strongly expected) before completing checkout; guest checkout is not assumed.  
4. Payment uses **simulated/test card data**; no real money or real PSP settlement.  
5. Field rules (password strength, address formats, phone) match **current UI/API validation** on the live site.  
6. Seeded accounts remain usable (`welcome01` / `pass123`) unless registration-only tests use unique emails.  
7. Success criteria for AC2 include **visible confirmation** (e.g. payment success + invoice/order number).  
8. Currency and prices displayed in UI match API responses for assertions.  
9. Cart may support anonymous add, but E2E purchase under AC2 is validated as an **authenticated** journey.  
10. Non-functional targets (perf SLAs, a11y WCAG levels) are **not** part of these two ACs unless added later.

---

## 6. Out of Scope

Explicitly **not** covered by AC1 + AC2 unless separately requested:

| Out of scope | Reason |
|--------------|--------|
| Admin portal / role-based admin features | Different persona |
| Contact form, favorites, reviews, profile edit (beyond auth) | Not in ACs |
| Password reset / email verification / MFA | Not stated in AC1 |
| Category filter-only testing as primary objective | Supporting discovery only |
| Mobile native apps (v4 integration) | Different client |
| Sprint 1–4 or `with-bugs` environments | Different baselines |
| Real payment gateway / PCI compliance audits | Simulated shop |
| Performance, load, chaos, full security pen-test | Separate workstreams |
| Localization / multi-currency | Not indicated as AC |
| Backend-only contract testing (except as support) | ACs are user-facing journeys |
| CI/CD, infra, and deployment pipelines | Delivery concern, not AC |

---

## Traceability Summary

| AC | Must prove | Critical path modules |
|----|------------|------------------------|
| **AC1** | New user can register; existing/new user can log in securely with clear errors on failure | Registration, Login, Session |
| **AC2** | Logged-in user can discover a product, cart it, checkout, pay, and receive order confirmation | Catalog/Search, Cart, Checkout, Payment, Order Confirmation |

**Recommended test priority:** J1 → J2 → J3 (AC1) then J6 (AC2 happy path) before negatives (J4–J5, J9–J10) and multi-item/cart edge cases (J7–J8).

---

**User**

Save summary inside
ai-prompts/
requirements-and-planning.md


---

**Cursor**

> Auto routed to grok-4.5



Saved the QA analysis summary to `ai-prompts/requirements-and-planning.md`.

