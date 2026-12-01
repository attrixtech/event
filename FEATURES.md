# thrumble.event — Complete Feature Guide

> **Powered by Thrumble** | Enterprise Event Management ERP for Indian Event Agencies, Wedding Planners, Corporate Summit Producers, Live Concert Organizers, and Venue Operators.

---

## 1. Executive Overview

**thrumble.event** is a full-lifecycle **Event Management ERP** built on **Laravel 12** and **Tailwind CSS**, designed to unify CRM lead acquisition, event production planning, minute-by-minute run-of-show scheduling, vendor procurement, GST-compliant quoting and invoicing, equipment inventory, guest RSVP logistics, and QR-verified event ticketing into a single web platform.

### Ideal Target Businesses in India
- **Turnkey Wedding Planners & Destination Curators** managing multi-day ceremonies (Mehendi, Sangeet, Baraat, Varmala, Reception), VIP guest groups, dietary preferences (Veg / Non-Veg / Vegan / Jain), and high-value vendor contracts.
- **Corporate Event & Summit Agencies** producing conferences, product launches, dealer meets, and exhibitions with milestone billing and GSTIN tax invoicing.
- **Live Concert, Music Festival & College Fest Organizers** operating multi-tier ticketing (General Admission, VIP Lounge) and live gate turnstile verification via webcam QR or laser barcode scanners.
- **Multi-Branch Event Production Houses & Venue Operators** coordinating facilities, equipment stock, and event budgets across regional offices (e.g., Mumbai HQ, Delhi NCR, Bengaluru).

### Core Value Proposition
Instead of juggling spreadsheets for budgets, WhatsApp messages for run-of-show timelines, and separate tools for GST billing and gate check-in, **thrumble.event** connects every commercial and operational record to a central `Event` entity—giving management real-time visibility from initial lead enquiry through final cash collection and profit margin analysis.

### Quick Codebase Metrics

| Metric | Count / Value | Verification Source |
| :--- | :--- | :--- |
| **Product Name** | `thrumble.event` | `.env.example`, `resources/views/layouts/app.blade.php` |
| **Functional Modules** | 15 active controller-backed modules (plus 3 schema-level sub-modules) | `app/Http/Controllers/`, `routes/web.php`, `database/migrations/` |
| **Eloquent Models** | 44 models | `app/Models/*.php` |
| **HTTP Controllers** | 15 feature controllers (+ base `Controller`) | `app/Http/Controllers/*.php` |
| **Registered Routes** | 80 routes in `routes/web.php` (+ `/up` health endpoint = 81 total) | `routes/web.php`, `bootstrap/app.php` |
| **Database Migrations** | 11 migrations (8 domain + 3 Laravel core) across 35+ tables | `database/migrations/*.php` |
| **Seeded Roles** | 8 roles (`super_admin`, `company_admin`, `event_manager`, `sales_executive`, `accountant`, `staff`, `client`, `vendor`) | `database/seeders/DatabaseSeeder.php` |
| **Tech Stack** | PHP `^8.5`, Laravel `^12.0`, Blade + Alpine.js + Tailwind CSS, SQLite / MySQL | `composer.json`, `package.json`, `resources/views/layouts/app.blade.php` |

---

## 2. Technology Stack & Architecture

### Backend
- **PHP & Framework:** PHP `^8.5` with **Laravel `^12.0`** (`laravel/framework`), `laravel/tinker` `^2.9`.
- **Database Support:** Configured for **SQLite** by default in `.env.example` (`DB_CONNECTION=sqlite`) and **MySQL 8.0** in CI (`.github/workflows/ci.yml`), using Eloquent ORM with standard Laravel migrations and seeders.
- **Queue, Cache & Session Drivers:** Database-backed drivers (`SESSION_DRIVER=database`, `QUEUE_CONNECTION=database`, `CACHE_STORE=database`) configured in `.env.example`; `mail` defaults to `log` driver for safe local/sandbox execution.

### Frontend
- **Templating & Reactivity:** Server-rendered **Laravel Blade** templates paired with **Alpine.js 3.x** (via CDN) for interactive tabs, modals, dynamic quotation/invoice line-item calculators, and live QR scanner state.
- **Styling & Icons:** **Tailwind CSS** (CDN with custom `brand` and `navy` color extensions in `layouts/app.blade.php`, plus `tailwindcss` `^3.4.13` and `vite` `^6.0.11` in `package.json`) and **Font Awesome 6.5.1**.

### Supporting Packages & Client-Side Libraries
- **Installed Composer Packages (`composer.json`):**
  - `barryvdh/laravel-dompdf` (`^3.1`)
  - `picqer/php-barcode-generator` (`^3.3`)
  *(See Section 9 Implementation Notes regarding current HTML print views vs. DomPDF/Picqer usage.)*
- **Client-Side Libraries (`resources/views/`):**
  - `html5-qrcode` (via `unpkg.com/html5-qrcode`) in `tickets/index.blade.php` for webcam/mobile QR scanning with Web Audio API feedback beeps.
  - QR code image rendering via `api.qrserver.com/v1/create-qr-code/` on printable E-Ticket passes (`tickets/print.blade.php`).
- **Testing & Dev Tooling:** PHPUnit `^11.0.1`, Mockery `^1.6`, Faker `^1.23`, Laravel Pint `^1.13`, Laravel Pail `^1.1`, Laravel Sail `^1.26`.

---

## 3. User Roles & Access Control

### Authentication & Session Management (`AuthController`)
- **Guard & Provider:** Standard Laravel `web` session guard using `App\Models\User` (`config/auth.php`).
- **Login Flow (`/login`):** Email + password authentication with "Remember session" support and session regeneration (`$request->session()->regenerate()`).
- **One-Click Demo Role Switcher (`/demo-login/{id}`):** Available both on the `/login` screen (4 quick role cards) and in the authenticated top navbar dropdown (5 quick user switches) for instant persona evaluation.
- **Logout (`POST /logout`):** Invalidates session and regenerates CSRF token.

### Seeded Roles & Demo Accounts (`DatabaseSeeder.php`)
The `roles` table defines **8 organizational roles** under the seeded company (`thrumble.event`), with 6 pre-seeded user accounts (default password: `password`):

| Role Name | Role Slug | Seeded User | Email | Intended Access Scope |
| :--- | :--- | :--- | :--- | :--- |
| **Super Administrator** | `super_admin` | Vikramaditya Singhania | `admin@thrumble.event` | Full ERP System Access |
| **Company Admin** | `company_admin` | — | — | Company-wide administration |
| **Lead Event Manager** | `event_manager` | Priya Sharma | `manager@thrumble.event` | Production Staging, Run of Show & Tasks |
| **Senior Sales Executive** | `sales_executive` | Rajesh Verma | `sales@thrumble.event` | CRM Leads, Clients & Quotations |
| **Lead Accountant** | `accountant` | Anita Desai | `finance@thrumble.event` | Invoicing, Payments & Expenses |
| **Operations Staff** | `staff` | — | — | Event operations & shift assignments |
| **Client Portal User** | `client` | Rahul Oberoi | `client@thrumble.event` | Client Self-Service Portal |
| **Vendor Partner** | `vendor` | Farhan Qureshi | `vendor@thrumble.event` | Vendor Work Orders & Contracts |

### Role Helpers, Portals & RBAC Implementation Status
- **Model Helper Methods (`App\Models\User`):** `isSuperAdmin()`, `isAdmin()` (`super_admin`, `company_admin`, `admin`), and `isEventManager()` (`event_manager`, `super_admin`, `company_admin`, `admin`).
- **Dedicated Portal Routes:**
  - `/portal/client` (`PortalController@clientPortal`) — Client Portal view.
  - `/portal/vendor` (`PortalController@vendorPortal`) — Vendor Partner Portal view.
- **Access Control Implementation Note:** All ERP routes (except `/`, `/login`, `/logout`, and `/demo-login/{id}`) are protected by Laravel's `auth` middleware. However, granular permission middleware, Laravel Policies (`app/Policies/`), and role-specific route restrictions are **not enforced at the route/controller layer** in the current build—any authenticated user can access ERP endpoints, and the `permissions` table has no seeded records or role-permission pivot table.

---

## 4. Detailed Module-by-Module Feature Breakdown

### 4.1 Event Lifecycle & Production Management (`EventController`)
Central operational hub connecting clients, venues, schedules, tasks, vendors, budgets, guests, tickets, and invoices.

- **Event Directory (`GET /events`):**
  - Paginated (12/page) card-grid directory ordered by `start_date` descending.
  - **Filters & Search:** Filter by `status` (`confirmed`, `in_planning`, `active`, `completed`, `proposed`, `enquiry`), `category_id`, and keyword search across `title`, `event_code`, or linked `client.name`.
- **Event Creation & Automatic Initialization (`GET /events/create`, `POST /events`):**
  - Validates required `title`, `client_id`, `event_category_id`, `event_type`, `start_date`, `end_date` (`after_or_equal:start_date`), and `status`; optional `venue_id`, `manager_id`, `expected_guests`, `estimated_budget`, `contract_value`, `theme_concept`, `description`.
  - Auto-generates unique `event_code` (`EVT-YYYY-XXXXX`), sets `amount_received = 0`, and automatically creates **Day 1 (`EventDay`)** titled `"Day 1 Main Proceedings"` for the `start_date`.
  - Supported `event_type` options in UI: `wedding`, `conference`, `concert`, `birthday`, `festival`, `exhibition`, `product_launch`, `private_party`.
- **Event Editing & Deletion (`GET /events/{event}/edit`, `PUT /events/{event}`, `DELETE /events/{event}`):**
  - Updates commercial figures (`contract_value`, `estimated_budget`, `actual_budget`), `confirmed_guests`, `venue_id`, `manager_id`, `special_instructions`, and theme details.
- **Status Lifecycle Transitions (`POST /events/{event}/status`):**
  - Inline status dropdown in the Event Workspace header transitioning between: `enquiry` → `proposed` → `confirmed` → `in_planning` → `active` (Active Execution) → `completed` / `cancelled`.
- **8-Tab Event Production Workspace (`GET /events/{event}`):**
  - Displays a top financial KPI strip: **Agreed Contract (`₹`)**, **Received Payments (`₹`)**, **Actual Expenses (`₹`)**, and **Attendance & RSVPs (`attending / expected`)**.
  - **Tab 1 — Overview:** Thematic direction (`theme_concept`), scope description, linked **Catering & Banquet Menus** (`CateringMenu` showing `per_plate_cost`, `meal_type`, and itemized courses), Client card, Venue Logistics card (capacity, day rental, contact), and Production Lead card.
  - **Tab 2 — Run of Show (`POST /events/{event}/schedules`):** Chronological timeline (`orderBy('start_time')`) displaying start/end times, session title, activity/cue description, location within venue, speaker/performer, in-charge person, and schedule status (`scheduled`, `in_progress`, `completed`, `delayed`). Includes modal to add new schedule blocks.
  - **Tab 3 — Production Tasks & Checklists (`POST /events/{event}/tasks`, `POST /tasks/{task}/toggle`):** Milestone table with assigned staff user, due date, priority badges (`low`, `medium`, `high`, `urgent`), and one-click checkbox toggle between `pending` and `completed`.
  - **Tab 4 — Vendor Assignments:** Cards showing contracted vendor category, `service_title`, `scope_of_work`, `contract_amount`, `paid_amount`, and assignment status (`assigned`, `contracted`, `in_progress`, `delivered`, `completed`).
  - **Tab 5 — Budget & Costing:** Displays `EventBudget` contingency percentage/amount (`5%` default) and line-item table (`EventBudgetItem`) comparing **Estimated Budget** vs. **Actual Spent** with color-coded positive/negative **Variance (`+₹` emerald / `-₹` rose)**.
  - **Tab 6 — Guests & RSVPs:** Event-scoped guest table with group, plus-ones, unique `invitation_code`, RSVP status badge, table number, dietary preference, one-click gate admission toggle, and "Add Guest Pass" modal.
  - **Tab 7 — Tickets & Gates:** Displays event `TicketType` tiers (price, benefits, `sold_count / total_capacity`, tier revenue), issued `Ticket` table with status (`valid` / `checked_in`) and Print Pass link, plus shortcut to the Gate Scanner.
  - **Tab 8 — Invoices:** Lists event-linked GST invoices with status, due date, total amount, balance due, "View & Pay", and "Print GST Invoice" actions.

### 4.2 CRM & Lead Pipeline (`LeadController`)
Manages inbound enquiries from initial capture through client conversion.

- **Leads Pipeline (`GET /leads`):**
  - Paginated (15/page) table with quick status filter tabs (`All`, `New`, `Qualified`, `Converted`) and query support for `source`.
  - Displays inquiry title, lead source (`website`, `referral`, `social_media`, `phone`, `exhibition`, `direct`), contact name/phone/email, target `event_date`, `event_type`, and `estimated_budget (₹)`.
- **Lead Logging & Activity Audit (`GET /leads/create`, `POST /leads`):**
  - Validates `title`, `contact_name`, `source`, optional email/phone/event_type/event_date/estimated_guests/estimated_budget/assigned_to/requirements/notes.
  - Automatically sets initial status to `new` and logs a `LeadActivity` record (`activity_type: 'note'`).
- **Pipeline Stage Transitions (`POST /leads/{lead}/status`):**
  - Inline status dropdown supporting 7 stages: `new` → `contacted` → `qualified` → `proposal_sent` → `negotiating` → `converted` / `lost`.
  - Every stage change automatically creates a `LeadActivity` audit trail entry recording the new status and acting user.
- **One-Click Lead-to-Client Conversion (`POST /leads/{lead}/convert`):**
  - Automatically creates a new active `Client` profile (`CL-XXXX`) using the lead's contact details (`contact_name`, `email`, `phone`) and requirement reference, links `client_id` to the lead, marks the lead `converted`, and redirects directly to `/events/create` to onboard the event.

### 4.3 Client Management (`ClientController`)
Maintains corporate, wedding, individual, and agency client records.

- **Client Directory (`GET /clients`):**
  - Paginated (12/page) card grid with eager-loaded counts of `events` and `invoices`.
  - Supports keyword search across `name`, `company_name`, `email`, and `phone`.
- **Client Registration & Update (`GET /clients/create`, `POST /clients`, `PUT /clients/{client}`):**
  - Captures `name`, `company_name`, `email`, `phone`, `alternate_phone`, `address`, `city`, `state`, `tax_number` (GSTIN), `client_type` (`individual`, `wedding`, `corporate`, `agency`), `notes`, and auto-generates `client_code` (`CL-XXXX`).
- **Client Profile View (`GET /clients/{client}`):**
  - Displays client code, organization name, and portfolio of booked `events` with venue, date, contract value (`₹`), and direct links to the event workspace.

### 4.4 Venue & Facility Management (`VenueController`)
Tracks partner banquet halls, hotels, resorts, and convention centers.

- **Venue Directory (`GET /venues`):**
  - Paginated (12/page) card grid with `events_count` and `bookings_count`, filterable by `type` and `city`.
  - Displays `venue_code`, availability status, city/state, maximum guest `capacity`, `rental_cost_per_day (₹)`, and `amenities`.
- **Venue Onboarding & Updating (`GET /venues/create`, `POST /venues`, `PUT /venues/{venue}`):**
  - Supports venue types (`banquet_hall`, `hotel`, `resort`, `convention_centre`, plus schema types `lawn`, `stadium`, `auditorium`), capacity (`min:1`), daily rental rate, contact person/phone/email, address, and amenities. Auto-generates `venue_code` (`VEN-XXX`).
- **Venue Detail & Booking Timeline (`GET /venues/{venue}`):**
  - Lists all productions scheduled at the facility with date ranges, statuses, and links to event workspaces.
  - *Note:* `VenueBooking` table/model exists and is eager-loaded in `VenueController@show`, though dedicated UI forms to create standalone `VenueBooking` blocks are not yet built.

### 4.5 Vendor & Partner Management (`VendorController`)
Manages supplier categories, vendor profiles, ratings, and event assignments.

- **Vendor Directory (`GET /vendors`):**
  - Paginated (12/page) card grid eager-loading `category`, `assignments_count`, and `expenses_count`, filterable by `category_id` and `status`.
  - Displays `vendor_code`, category badge, star `rating` (`5.0` default on create), contact details, and `services_offered`.
- **Vendor Registration & Updating (`GET /vendors/create`, `POST /vendors`, `PUT /vendors/{vendor}`):**
  - Assigns `vendor_category_id` (e.g., Audio & Sound Engineering, Floral/Stage Decor, Gourmet Catering, Cinematography, Celebrity Booking), legal `business_name`, `tax_number` (GSTIN), `payment_terms`, `bank_details`, and `services_offered`. Auto-generates `vendor_code` (`VND-XXX`).
- **Vendor Profile & Work Orders (`GET /vendors/{vendor}`):**
  - Lists all `VendorAssignment` work orders with event code, `service_title`, total `contract_amount (₹)`, and `paid_amount (₹)` disbursed.

### 4.6 Quotations & Cost Estimates (`QuotationController`)
Itemized commercial estimating with dynamic GST calculation and printable estimates.

- **Quotation Registry (`GET /quotations`):**
  - Paginated (15/page) table ordered by newest first, showing `quotation_number`, client, linked event, `issue_date`, `grand_total (₹)`, and `status` (`draft`, `sent`, `accepted`, `rejected`, `expired`).
- **Interactive Quotation Builder (`GET /quotations/create`, `POST /quotations`):**
  - Supports pre-selecting an event via `?event_id=...`.
  - **Alpine.js Dynamic Line-Item Editor:** Add/remove unlimited line items (`item_name`, `quantity`, `unit_price`), with live client-side calculation of **Taxable Subtotal**, configurable **GST Rate %** (default `18%`), **GST Tax Amount**, and **Grand Total**.
  - Server-side recalculates `subtotal = Σ(quantity × unit_price)`, `tax_amount = (subtotal × tax_rate) / 100`, `grand_total = subtotal + tax_amount`, and generates `QTN-YYYY-XXXX`.
- **Quotation Detail & Printable View (`GET /quotations/{quotation}`, `GET /quotations/{quotation}/print`):**
  - Displays company header with GSTIN (`27AAACG1234F1Z5`), client billing block, event reference, itemized table, GST breakdown, terms/notes, and signature blocks for both Authorized Signatory and Client Acceptance (`window.print()` ready).

### 4.7 Tax Invoicing & Payment Collections (`InvoiceController`)
Handles GST milestone invoices, partial/full payment receipts, and balance reconciliation.

- **Invoice Registry (`GET /invoices`):**
  - Paginated (15/page) table filterable by `status` (`draft`, `sent`, `unpaid`, `partially_paid`, `paid`, `overdue`, `cancelled`), displaying `invoice_number`, client, linked event, `due_date`, `grand_total`, and `balance_due`.
- **Tax Invoice Builder (`GET /invoices/create`, `POST /invoices`):**
  - Dynamic Alpine.js line-item builder (`description`, `quantity`, `unit_price`) with live GST calculation (default `18%`), due date (default `+7 days`), and pre-filled RTGS/NEFT bank coordinates.
  - Server-side calculates totals, generates `INV-YYYY-XXXX`, initializes `paid_amount = 0`, `balance_due = grand_total`, and `status = 'unpaid'`.
- **Payment Recording & Event Ledger Sync (`POST /invoices/{invoice}/payments`):**
  - Modal enforces `amount` between `1` and `$invoice->balance_due`.
  - Records a `Payment` (`PAY-YYYY-XXXX`) with `payment_date`, `payment_method` (`bank_transfer` / RTGS/NEFT, `upi`, `credit_card`, `cheque`, `cash`), `transaction_reference` (UTR/Ref), and `notes`.
  - **Automated Calculations & Status Lifecycle:**
    - `paid_amount += amount`
    - `balance_due = max(0, grand_total - paid_amount)`
    - Status transitions automatically: `unpaid` → `partially_paid` (when `balance_due > 0`) → `paid` (when `balance_due <= 0`).
    - Automatically increments `amount_received` on the linked `Event` record.
- **Printable GST Tax Invoice (`GET /invoices/{invoice}/print`):**
  - Formatted **TAX INVOICE** displaying company GSTIN & PAN, client GSTIN (or `URP` for unregistered persons), itemized taxable amounts, **split CGST (`tax_rate / 2 %`) and SGST (`tax_rate / 2 %`)** breakdown, paid/balance summary, and HDFC Bank RTGS/NEFT coordinates.

### 4.8 Event Expenses & Procurement (`ExpenseController`)
Tracks direct production costs, vendor advances, and regulatory/licensing fees.

- **Expense Ledger (`GET /expenses`):**
  - Paginated (15/page) table ordered by `incurred_date` descending, with query filter support for `event_id` and `status`.
  - Shows `expense_number`, title, linked event (or General Corporate), vendor & expense category, incurred date, amount (`₹`), and status.
- **Record Expense (`POST /expenses`):**
  - Modal form captures `title`, optional `event_id`, `expense_category_id`, `vendor_id`, `amount`, `incurred_date`, `payment_method` (`bank_transfer`, `upi`, `cash`, `card`), `receipt_number`, and `notes`.
  - Auto-generates `EXP-YYYY-XXXX`, records `approved_by = auth()->id()`, and saves with `status = 'paid'`.
- **Expense Approval Endpoint (`POST /expenses/{expense}/approve`):**
  - Transitions expense `status` to `approved` and sets `approved_by` to the authenticated user.

### 4.9 Equipment & Rental Inventory (`InventoryController`)
Manages owned AV, staging, and furniture assets alongside stock availability.

- **Asset Catalog Grid (`GET /inventory`):**
  - Paginated (15/page) card grid filterable by `category_id`, showing `item_code`, category, `condition` (`good`, `fair`, `maintenance_required`), `total_quantity`, `available_quantity`, `unit` (`pcs`, `sets`, `meters`, `boxes`), `rental_rate (₹)`, and active `allocations_count`.
- **Add Asset (`POST /inventory`):**
  - Modal validates category, name, total quantity, unit, rental rate, optional replacement cost, and condition; generates `INV-XXX` and initializes `available_quantity = total_quantity`.
  - *Note:* `InventoryAllocation` (checkout/return tracking per event) is modeled and seeded in `DatabaseSeeder`, though allocation checkout/return UI actions are not exposed in `InventoryController` yet.

### 4.10 Guest List, RSVP & Gate Check-In (`GuestController`)
Handles VIP/family guest rosters, invitation pass codes, seating, and dietary tracking.

- **Global Guest Registry (`GET /guests`):**
  - Paginated (20/page) table with search (`name`, `email`, `invitation_code`) and filters (`event_id`, `rsvp_status`).
  - Displays guest name, `GuestGroup` (e.g., VIP Dignitaries, Bride Family, Groom Family), `plus_ones` count, unique `invitation_code`, `rsvp_status` (`pending`, `attending`, `declined`, `tentative`), `table_number`, and `dietary_preference` (`veg`, `non_veg`, `vegan`, `jain`, `gluten_free`).
- **Issue Guest Invitation (`POST /guests`):**
  - Validates event, optional group, contact info, plus-ones, table number, and dietary preference; generates unique `GUEST-XXXXXX` invitation code with `rsvp_status = 'pending'` and `checked_in = false`.
- **One-Click Gate Check-In Toggle (`POST /guests/{guest}/checkin`):**
  - Toggles `checked_in` boolean and timestamps `checked_in_at` (`Carbon::now()` or `null` when reverted).

### 4.11 Ticketing Tiers, E-Ticket Passes & Live QR Gate Scanner (`TicketController`)
Full event admission system with multi-tier capacities, printable QR passes, and duplicate-entry prevention.

- **Ticket Registry & Filters (`GET /tickets`):**
  - Paginated (20/page) table searchable by `ticket_number`, `qr_token`, `holder_name`, `holder_email`, or `holder_phone`, and filterable by `event_id` and `ticket_status` (`valid`, `checked_in`).
- **Ticket Tier Configuration (`POST /tickets/types`):**
  - Modal creates `TicketType` tiers per event with `name`, `price (₹)`, `total_capacity`, and `benefits`.
- **Ticket Issuance (`POST /tickets`):**
  - Supports batch issuance (`quantity`: 1 to 20, UI max 10) for an event and tier, custom `price_paid` override (defaults to tier price), and `payment_status` (`paid`, `complimentary`, `refunded`, `pending`).
  - Generates unique `ticket_number` (`TCK-YYYY-XXXX-XXXX`) and `qr_token` (`QR-XXXX-XXXX-XXXX`) per ticket, increments `TicketType.sold_count`, and increments `Event.confirmed_guests`.
- **Live Gate Entrance Scanner (`POST /tickets/verify`):**
  - Dual-mode scanner panel:
    1. **Barcode / Manual Mode:** Accepts laser barcode reader input or manual `qr_token` / `ticket_number` entry, plus clickable Quick Test Token chips.
    2. **Camera Scanner Mode (`html5-qrcode`):** Streams device rear camera (`facingMode: "environment"`), decodes QR passes in real time, submits JSON `fetch` verification, plays distinct Web Audio API confirmation tones (`880Hz` success vs `330Hz` warning/error), and auto-reloads after 2 seconds on admission.
  - **Duplicate & Invalid Pass Protection:**
    - Unrecognized token → HTTP `404` / error alert (`INVALID TICKET`).
    - Already checked in (`ticket_status === 'checked_in'`) → HTTP `409` / warning alert (`ALREADY ADMITTED!`) displaying original check-in timestamp and operator name (`checked_in_by`).
    - Valid pass → Transitions to `checked_in`, records `checked_in_at` and `checked_in_by`, and returns HTTP `200` / success alert.
- **Printable E-Ticket Pass (`GET /tickets/{ticket}/print`):**
  - Ticket card with perforated divider styling, event date/time/venue, holder details, tier badge, price/complimentary label, live admission status pill, and visual QR code rendered for gate scanning.

### 4.12 Client & Vendor Self-Service Portals (`PortalController`)
- **Client Portal (`GET /portal/client`):** Displays booked events, venue/date details, Run-of-Show program highlights (top 3 schedule blocks), contract value vs. amount paid, and direct link to full itinerary (`events.show`).
- **Vendor Portal (`GET /portal/vendor`):** Displays assigned work orders (`VendorAssignment`), event codes, technical scope of work, total purchase order value, and advance disbursement received.
- *(See Section 9 Implementation Notes: currently renders the first seeded Client/Vendor record for demo showcase rather than scoping by authenticated user.)*

### 4.13 Schema-Backed Sub-Modules (Models & Seeded Data without Dedicated Standalone Controllers)
The database schema, models, and `DatabaseSeeder` also include:
- **Catalog & Packages:** `ServiceCategory`, `Service` (unit pricing: `per_event`, `per_person`, `per_hour`, `per_day`, `per_sqft`), `EventPackage` (`standard`, `premium`, `luxury`, `customized` with `guest_count_included` and feature lists), and `Proposal` (`scope_of_work`, `deliverables`, `terms_and_conditions`).
- **Production Operations:** `CateringMenu` and `DecorationTheme` (rendered in Event Overview tab), plus `StaffShift` (crew shift scheduling with `attendance_status` and `allowance`).
- **Organization Hierarchy:** `Company`, `Branch`, `Department`, `Employee`, and `SystemSetting`.

---

## 5. Dashboards, Analytics, Reports & Exports

### Executive Operations Dashboard (`DashboardController@index`, `dashboard/index.blade.php`)
Calculates live KPIs directly from database tables:
1. **Active Productions Card:** `$activeEvents` (`confirmed`, `in_planning`, `active`) out of `$totalEvents`.
2. **Confirmed Pipeline Card:** Total `contract_value` of active/completed productions formatted in **Lakhs (`₹...L`)** alongside total completed `Payment` collections (`receivedRevenue`).
3. **Vendor Expenses Card:** Sum of `EventExpense` (`₹...L`) alongside total `outstandingInvoices` (`unpaid`, `partially_paid`, `overdue` `balance_due`).
4. **CRM Inquiries Card:** Total `Lead` count, active `Client` count, and checked-in `EventGuest` count.
5. **Upcoming Event Schedule Table:** Next 6 events with client, category, date, venue, contract vs. paid amounts, and status badge.
6. **Priority Milestones Widget:** Top 6 `pending`/`in_progress` `EventTask` items ordered by `due_date`, with inline one-click completion toggle.
7. **Portfolio Breakdown Widget:** Event counts grouped by `EventCategory`.

### Business Reports & Analytics (`ReportController@index`, `reports/index.blade.php`)
- **4 Financial Summary Cards:**
  - **Total Contract Value (`₹...L`)**
  - **Total Direct Spend (`₹...L`)**
  - **Gross Operating Margin (`₹...L` & `% Profit Margin`)** calculated as `((totalRevenue - totalCost) / totalRevenue) * 100`
  - **Realized Cash Collections (`₹...L`)** from completed `Payment` records
- **Turnover by Event Category Table:** Event count, total contract value, and total collected per `EventCategory`.
- **Key Account Clients:** Top 5 clients ranked by cumulative `contract_value` (`withSum('events', 'contract_value')`).
- **Top Vendor Disbursals:** Top 5 vendors ranked by total disbursed `EventExpense` amount and assignment count.

### Printable Documents & Exports
- **Printable Quotations:** `/quotations/{quotation}/print` (A4-styled HTML print layout with `window.print()`).
- **Printable GST Tax Invoices:** `/invoices/{invoice}/print` (A4-styled HTML print layout with CGST/SGST split and bank coordinates).
- **Printable E-Ticket Passes:** `/tickets/{ticket}/print` (Perforated E-ticket card with QR code for gate turnstile scanning).
- *Note:* Excel/CSV export endpoints and downloadable server-generated PDF streams are **not implemented** in controllers.

---

## 6. Indian Business & Compliance Features

Verified directly in migrations, seeders, controllers, and Blade templates:

- **Indian Rupee (`₹`) & Lakh Formatting:** Currency defaults to `INR` (`₹`) in `companies` and `system_settings`; KPI cards on the Dashboard and Business Reports format large totals in **Lakhs (`₹...L`)** (dividing by `100,000`).
- **GST Tax & Split CGST / SGST:**
  - Default `tax_rate` of **18.00%** across `quotations`, `invoices`, and `system_settings` (`tax_rate_gst = 18`).
  - Printable Tax Invoice (`invoices/print.blade.php`) explicitly splits GST into **CGST (`tax_rate / 2`%)** and **SGST (`tax_rate / 2`%)**, and marks clients without a tax number as **`URP` (Unregistered Person)**.
- **GSTIN & PAN Identifiers:**
  - Company and Client records store `tax_number` (seeded with valid-format Indian GSTINs such as `27AAACG1234F1Z5`, `27AAFCO9999M1Z8`, `29AAACN8888F1Z2`).
  - Printable Tax Invoice header displays both **GSTIN** and **PAN** (`AAACG1234F`).
- **Indian Banking & Payment Modes:**
  - Invoice payments support **Bank RTGS / NEFT (`bank_transfer`)**, **UPI / Instant Pay (`upi`)**, **Corporate Card (`credit_card`)**, **Cheque (`cheque`)**, and **Cash (`cash`)**, with **Transaction Reference / UTR Number** tracking.
  - Printable Tax Invoice includes **RTGS / NEFT Bank Coordinates** with **IFSC** code (`HDFC0000060`).
  - Expenses support `bank_transfer`, `upi`, `cash`, and `card` (seeded with NEFT, RTGS, and UPI municipal NOC payment examples).
- **Indian Hospitality & Event Workflows:**
  - Guest dietary options explicitly include **Jain Pure Veg (`jain`)** alongside `veg`, `non_veg`, and `vegan`.
  - Seeded events, venues, branches, and workflows cover Indian wedding functions (Mehendi, Sangeet, Baraat, Varmala, Pheras), Mumbai/Delhi/Bengaluru regional hubs, and municipal/police/fire NOC tracking tasks.

---

## 7. Data Model & Core Entities

The codebase defines **44 Eloquent models** organized across 6 domain layers:

| Domain Layer | Models (`app/Models/`) | Key Relationships & Purpose |
| :--- | :--- | :--- |
| **Multi-Tenant & Org** | `Company`, `Branch`, `Department`, `Employee`, `User`, `Role`, `Permission`, `SystemSetting` | `Company` owns `branches`, `users`, `clients`, `events`, `venues`, `vendors`; `Employee` links `User`, `Branch`, and `Department`. |
| **CRM & Sales** | `Lead`, `LeadActivity`, `Client` | `Lead` belongs to `Company`, `Client`, and `User` (`assigned_to`) with `hasMany(LeadActivity)`; `Client` links to `events`, `proposals`, `quotations`, `invoices`. |
| **Event Core & Execution** | `EventCategory`, `Event`, `EventDay`, `EventSchedule`, `EventTask`, `CateringMenu`, `DecorationTheme`, `StaffShift` | `Event` is the central aggregate (`belongsTo` `Company`, `Branch`, `Client`, `EventCategory`, `Venue`, `User` manager) with `hasMany` days, schedules, tasks, menus, themes, and staff shifts. |
| **Venues & Vendors** | `Venue`, `VenueBooking`, `VendorCategory`, `Vendor`, `VendorAssignment` | `Venue` has `bookings` and `events`; `Vendor` belongs to `VendorCategory` and links to `assignments` and `expenses`. |
| **Catalog, Quotes & Billing** | `ServiceCategory`, `Service`, `EventPackage`, `Proposal`, `Quotation`, `QuotationItem`, `Invoice`, `InvoiceItem`, `Payment` | `Quotation` has `items` and optional `Proposal`/`Event` links; `Invoice` has `items` and `payments`; `Payment` reconciles against `Invoice`, `Client`, and `Event`. |
| **Budgets, Assets & Attendance** | `EventBudget`, `EventBudgetItem`, `ExpenseCategory`, `EventExpense`, `InventoryCategory`, `InventoryItem`, `InventoryAllocation`, `GuestGroup`, `EventGuest`, `TicketType`, `Ticket` | `EventBudget` tracks `items` with contingency; `InventoryItem` tracks `allocations`; `EventGuest` belongs to `GuestGroup`; `Ticket` belongs to `TicketType` and `Event`. |

---

## 8. APIs, Automation & Integrations

### Endpoints & AJAX Support
- **Web Routes Only:** All 80 application routes are defined in `routes/web.php` under web session + CSRF middleware (there is no `routes/api.php` or Sanctum token API).
- **JSON Gate Verification Endpoint:** `POST /tickets/verify` (`TicketController@verifyTicket`) supports content negotiation (`$request->expectsJson() || $request->ajax()`), returning structured JSON (`status`, `message`, `ticket`) with HTTP `200` (Admitted), `404` (Invalid), or `409` (Already Admitted) for the webcam QR scanner (`html5-qrcode` + `fetch()`).

### External Integrations & Console Commands
- **QR Code Generation & Webcam Scanning:**
  - `tickets/index.blade.php` integrates `html5-qrcode` (via `unpkg.com` CDN) for browser camera scanning.
  - `tickets/print.blade.php` embeds QR code images via `https://api.qrserver.com/v1/create-qr-code/`.
- **Scheduled Jobs / Console Commands / Notifications:** `routes/console.php` contains only Laravel's default `inspire` command. No custom Artisan commands, queued jobs (`app/Jobs/`), mailables (`app/Mail/`), or notifications (`app/Notifications/`) are implemented.

### Multi-Branch & Multi-Tenant Architecture
- **Schema Level:** `companies` and `branches` tables exist with `company_id` foreign keys across nearly all domain tables and `branch_id` on `users`, `employees`, `clients`, `leads`, `venues`, `events`, `proposals`, `quotations`, `invoices`, and `payments`. Controllers assign `auth()->user()->company_id ?? 1` when creating new records.
- **Query Isolation Note:** Global Eloquent tenant scopes or automatic `company_id` query filters are **not** yet applied on `index()`/`show()` queries.

---

## 9. Deployment & Hosting Readiness

### Compatibility with Thrumble Managed Hosting
- **Zero-Config SQLite Demo Mode:** `.env.example` defaults to `DB_CONNECTION=sqlite` with database-backed sessions, cache, and queues—enabling immediate deployment on lightweight/free hosting without requiring Redis or external queue workers.
- **MySQL 8.0 Production Ready:** CI workflow (`.github/workflows/ci.yml`) verifies migrations and seeding against **MySQL 8.0** (`event_erp`) on PHP 8.5, and unit/feature tests against SQLite `:memory:`.
- **CDN Frontend Delivery:** Because `layouts/app.blade.php` and print templates load Tailwind CSS, Alpine.js, and Font Awesome via CDN, the UI renders cleanly without requiring a Node.js `npm run build` step on constrained hosting (while `vite.config.js` and `package.json` remain available for asset bundling).
- **Rich Seeded Demo Dataset (`DatabaseSeeder.php`):** Running `php artisan migrate:fresh --seed` provisions 1 company, 3 regional branches (Mumbai, Delhi, Bengaluru), 5 departments, 8 roles, 6 demo users, 3 clients, 2 leads, 7 event categories, 4 venues, 4 vendors, 2 service packages, **7 end-to-end demo events** (Wedding, Conference, Birthday, EDM Concert, College Fest, Auto Expo, Product Launch), run-of-show schedules, tasks, budgets, expenses, inventory, guests, tickets, quotations, invoices, and payments.
- **Automated Feature Test Suite (`tests/Feature/EventManagementTest.php`):** 8 feature tests covering login rendering, auth guard redirect, dashboard rendering, events directory, event workspace & run-of-show, status transitions, lead-to-client conversion, and ticket generation/printing/QR verification.

### Honest Implementation Notes & Known Gaps
To ensure complete transparency for technical buyers and sales teams:
1. **PDF & Barcode Packages Installed but Unused in PHP:** `barryvdh/laravel-dompdf` and `picqer/php-barcode-generator` are declared in `composer.json`, but quotation, invoice, and ticket printing currently use **browser-printable Blade HTML views** (`window.print()`) and an external QR image URL (`api.qrserver.com`) rather than server-side PDF/barcode rendering.
2. **RBAC & Multi-Tenant Query Isolation:** Roles, `User` role helpers, and `company_id`/`branch_id` columns are in place, but route-level role/permission middleware, `Policies`, and `company_id` global query scopes are not enforced in controllers yet.
3. **Portal Views Use Demo Record Lookup:** `PortalController@clientPortal` and `vendorPortal` load `Client::first()` and `Vendor::first()` respectively rather than matching `user_id = auth()->id()`.
4. **Partial Resource Views & CRUD:** `ClientController`, `VenueController`, and `VendorController` define `edit()`/`update()` methods, but `clients/edit.blade.php`, `venues/edit.blade.php`, and `vendors/edit.blade.php` view templates are not present; `LeadController` omits `show`/`edit`/`update`/`destroy`; `QuotationController` and `InvoiceController` omit `edit`/`update`/`destroy` and quotation-to-invoice/event conversion actions.
5. **Schema-Only Sub-Modules:** `Service`, `EventPackage`, `Proposal`, `VenueBooking`, `InventoryAllocation`, `StaffShift`, `Department`, `Employee`, `EventBudget` creation/editing, and `SystemSetting` have models, migrations, and seeded records, but lack dedicated CRUD controllers/UI routes (except read-only display of `EventBudget`, `CateringMenu`, and `VendorAssignment` inside the Event Workspace).
6. **MySQL-Specific Query in `ReportController`:** `ReportController@index` executes `DATE_FORMAT(start_date, '%b %Y')` for `$monthlyEvents`, which is MySQL-specific syntax (and `$monthlyEvents` is not currently rendered in `reports/index.blade.php`), meaning visiting `/reports` on SQLite will throw a SQL syntax error unless adapted.
7. **Static Header Badge & Company Branding in Templates:** `layouts/app.blade.php` displays a static `"7"` badge next to Events and `"Mumbai Corporate HQ"` in the top bar; `quotations/print.blade.php` and `invoices/print.blade.php` display the seeded company address/GSTIN directly in Blade rather than reading dynamically from `Company` / `SystemSetting`.
