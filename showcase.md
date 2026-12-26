# Portfolio engineering overview

All three applications are portfolio/learning projects. Screenshots and business records are fictional, not real customers, students, orders or revenue. This page provides an implementation-level overview without sharing application source code, secrets or database contents. Live public deployments are not claimed.

## CampusHire

**Purpose:** Organize campus placement activity between students and administrators.

**Workflow:** A student browses jobs, checks eligibility, submits an application and tracks progress. An administrator manages listings, applications, interviews and reporting.

**Architecture:** React client → Express REST API → authentication/authorization and validation → business logic → MongoDB via Mongoose.

**Data model:** Students, administrators, job listings, applications and interview records. A unique student/job pair prevents duplicate applications; eligibility and deadlines are validated server-side.

**Security:** JWT authentication, role-aware API access, password hashing, input checks and protected resume handling.

**Verification:** Backend tests and frontend lint/build were run in a portfolio-quality review (21 backend tests passed on the review branch).

**Technical discussion:** Handling duplicate concurrent applications, enforcing ownership, and separating frontend presentation from API validation.

[View job listings demo](./assets/showcase/campushire-jobs.png) · [View admin dashboard demo](./assets/showcase/campushire-admin.png)

## LeadDesk CRM

**Purpose:** Help a small sales team manage enquiries, leads, follow-ups and customer conversion.

**Workflow:** Create a lead → contact and qualify → quotation/deal → conversion to customer or closed outcome.

**Architecture:** React client → Express REST API → session/auth and role-scoped middleware → lead, task and customer services → MongoDB/Mongoose.

**Data model:** User and role, lead, customer, deal, follow-up and activity history records. Role-aware filtering limits which business records each employee or manager may access.

**Security:** JWT cookie sessions, bcrypt, RBAC, CSRF protection, login rate limits and validation. Transactional conversion keeps related database changes consistent.

**Verification:** 68 backend tests and 26 frontend tests passed during the local portfolio review; CI also passed.

**Technical discussion:** Designing role-scoped data access, validating workflow transitions, and ensuring atomic lead conversion.

[View dashboard demo](./assets/showcase/leaddesk-dashboard.png) · [View sales pipeline demo](./assets/showcase/leaddesk-pipeline.png)

## SmartCommerce

**Purpose:** Connect customer shopping, order lifecycle and retail inventory administration.

**Workflow:** Browse products → add to cart → checkout (simulated payment) → track orders; administrators manage products, SKUs and stock.

**Architecture:** Next.js React interface → versioned server API routes → authentication and business services → Prisma ORM → PostgreSQL.

**Data model:** Product/category, SKU/stock, cart, order, order item and inventory history. Stock reservations help avoid overselling during concurrent checkout.

**Security:** Role-aware operations, password hashing and request validation. Production payment processing is not implemented; the checkout is a fictional test flow.

**Verification:** Automated and browser test workflows covered simultaneous checkout of limited stock, duplicate payment handling and order access restrictions.

**Technical discussion:** Choosing a relational database, handling inventory consistency and validating server-side input.

[View storefront demo](./assets/showcase/smartcommerce-storefront.png) · [View inventory demo](./assets/showcase/smartcommerce-inventory.png)

---

Source repositories and configuration are private. Technical walkthroughs, code-review sessions and demonstrations can be arranged for verified hiring teams.

[Back to profile](./README.md)
