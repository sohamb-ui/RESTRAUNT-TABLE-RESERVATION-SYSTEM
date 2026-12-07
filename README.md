# Restaurant Table Reservation and Menu Management System

![Angular](https://img.shields.io/badge/Angular-20-DD0031?logo=angular&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4-6DB33F?logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1?logo=mysql&logoColor=white)
![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg)

A portfolio-ready full-stack restaurant operations application built with Angular, Spring Boot and MySQL. The system combines menu management, dining-table management, customer records and reservation workflows in one application, with server-side validation for availability, capacity and booking conflicts.

> **Demo note:** This repository is configured for a single restaurant location and is intended as an academic/demo application. Authentication, payments, POS billing, delivery and multi-location support are intentionally out of scope.

## Demo

![Restaurant RMS dashboard](docs/screenshots/dashboard.png)

The dashboard shows today's reservations, live table availability/occupancy, customer totals and menu totals.


A full-stack web application for the staff of **one restaurant location**. It manages the menu (categories and items), dining tables, customers and table reservations. It prevents double-bookings and over-capacity bookings.

| Layer | Technology |
|---|---|
| Frontend | Angular 20, TypeScript, Angular Router, Reactive & template-driven Forms, HttpClient, Bootstrap 5.3 + Bootstrap Icons |
| Backend | Java 21, Spring Boot 3.4, Spring Web (REST), Spring Data JPA, Hibernate, Bean Validation, Maven (wrapper included) |
| Database | MySQL 8.4, InnoDB |
| API testing | Postman collection (also runnable with Newman) |

---

## Repository map

| Path | Purpose |
|---|---|
| `frontend/restaurant-angular` | Angular SPA, routing, forms, services and UI components |
| `backend/restaurant-springboot` | Spring Boot REST API, validation, business rules and persistence |
| `database` | MySQL schema and repeatable sample data |
| `postman` | Importable API collection and automated assertions |
| `docs` | ER diagram and demo screenshots |

## 1. Problem statement

Small restaurants often take bookings on paper or in shared spreadsheets. This causes:

* **Double-bookings**: two parties promised the same table at overlapping times.
* **Over-capacity bookings**: a party of six seated at a four-seat table.
* No quick view of **today's bookings** and which tables are free.
* Menu information (prices, availability, dietary labels) kept separately and going out of date.

## 2. Objective and proposed solution

One web application, used by reception staff, floor managers and administrators, that:

* keeps the menu, tables, customers and reservations in **one relational database** (MySQL)
* exposes them through a **layered Spring Boot REST API** that enforces all business rules on the server
* gives staff a responsive **Angular** interface with a dashboard, CRUD screens and a guided booking workflow (*check availability → choose table → save*)

**Target users:** reception staff (bookings, customers), floor managers (table occupancy, seating, cancellations) and restaurant administrators (menu, tables).

**Out of scope (by design):** online ordering, payments, delivery, POS billing, kitchen management, authentication and multi-restaurant support.

### Typical workflow

1. The customer phones in. Staff search **Customers**, or register a new customer.
2. **New Reservation**: staff pick the customer, date, start/end time and guest count, then click **CHECK AVAILABILITY**.
3. The API returns every table with *available* or *unavailable + reason* (`TABLE_NOT_AVAILABLE`, `CAPACITY_EXCEEDED`, `TABLE_OUT_OF_SERVICE`).
4. Staff choose an available table and save. The server re-checks the rules and returns `201` (or `409`/`400`).
5. On the day, the **Dashboard** shows today's reservations and live table occupancy. Staff can mark a reservation *Seated*, *Completed* or *Cancelled*.

## 3. Features

| Page | Features |
|---|---|
| **Dashboard** | Today's reservations, available tables now, reserved/occupied tables, total customers, total menu items, live table-occupancy grid, today's reservation list |
| **Menu Categories** | List, search, status filter, add, edit, view details (with its items), activate/deactivate, delete (blocked while the category has items) |
| **Menu Items** | List, search, filter by category (server-side) and availability, add, edit, view details, toggle availability, delete |
| **Dining Tables** | List, search/filter by section, status and seats, add, edit, view details (with reservation history), capacity, section, status, delete (blocked while future reservations exist) |
| **Customers** | Server-side search (name/phone/email), register, edit, view details (with reservation history), delete (blocked while future reservations exist) |
| **Reservations** | List with filters (upcoming/today/all/date, status, search), create, edit, view details, cancel, mark seated/completed, permanent delete, **availability check** |

Cross-cutting UI: sidebar navigation (collapses on mobile), dashboard cards, status badges (`AVAILABLE`, `RESERVED`, `OCCUPIED`, `CONFIRMED`, `SEATED`, `COMPLETED`, `CANCELLED`, `ACTIVE`, `INACTIVE`, `OUT_OF_SERVICE`), confirmation dialogs, success/error toasts, inline validation messages, and loading indicators.

## 4. Architecture

```
┌────────────────────────┐   HTTP/JSON    ┌───────────────────────────────────────────┐   JDBC   ┌──────────────┐
│ Angular SPA :4200      │ ─────────────▶ │ Spring Boot :8080                         │ ───────▶ │ MySQL :3306  │
│ components → services  │ ◀───────────── │ controller → service → repository → entity│ ◀─────── │ restaurant_db│
│ (HttpClient)           │   CORS enabled │ (REST)    (rules)    (Spring Data JPA)    │ Hibernate│ InnoDB       │
└────────────────────────┘                └───────────────────────────────────────────┘          └──────────────┘
```

* **Controllers** only map HTTP to service calls and status codes.
* **Services** hold all validation and business rules (overlap, capacity, delete protection, cancellation, uniqueness).
* **Repositories** are Spring Data JPA interfaces (derived queries plus JPQL for the overlap query, with a pessimistic row lock on the table during booking).
* **Entities** are JPA/Hibernate mappings of the five tables.
* A `@RestControllerAdvice` turns every error into a consistent JSON body.

## 5. Database design

Five tables in `restaurant_db`: `menu_categories`, `menu_items`, `dining_tables`, `customers`, `reservations`.

![ER diagram](docs/ER-diagram.png)

* `MenuCategory 1 ── 0..* MenuItem` (FK `menu_items.category_id`, mandatory)
* `Customer 1 ── 0..* Reservation` (FK `reservations.customer_id`, mandatory)
* `DiningTable 1 ── 0..* Reservation` (FK `reservations.table_id`, mandatory)

Full key and constraint documentation: [`docs/ER-diagram.md`](docs/ER-diagram.md). DDL: [`database/schema.sql`](database/schema.sql). Sample data: [`database/sample-data.sql`](database/sample-data.sql). The sample reservations are dated relative to `CURDATE()`, so the dashboard always has data for today.

## 6. Project structure

```
restaurant-management-system/
├── backend/restaurant-springboot/
│   ├── pom.xml, mvnw, mvnw.cmd, .mvn/        Maven build + wrapper
│   ├── .env.example                           example DB variables (no real secrets)
│   └── src/main/
│       ├── resources/application.properties   reads DB_URL / DB_USERNAME / DB_PASSWORD
│       └── java/com/restaurant/
│           ├── RestaurantApplication.java
│           ├── controller/   MenuCategory-, MenuItem-, DiningTable-, Customer-, ReservationController
│           ├── service/      MenuCategory-, MenuItem-, DiningTable-, Customer-, ReservationService
│           ├── repository/   MenuCategory-, MenuItem-, DiningTable-, Customer-, ReservationRepository
│           ├── entity/       MenuCategory, MenuItem, DiningTable, Customer, Reservation + status enums
│           ├── dto/          MenuItemRequest, ReservationRequest, AvailabilityResponse, MessageResponse
│           ├── exception/    ApiException, ErrorResponse, GlobalExceptionHandler
│           └── config/       WebConfig (CORS)
├── frontend/restaurant-angular/
│   ├── package.json, angular.json, tsconfig*.json
│   └── src/
│       ├── environments/environment.ts        apiUrl = http://localhost:8080/api
│       └── app/
│           ├── app.ts / app.html / app.css     shell with sidebar navigation
│           ├── app.routes.ts                   all routes
│           ├── app.config.ts                   provideRouter + provideHttpClient
│           ├── models/models.ts                TypeScript interfaces
│           ├── services/                       menu-category, menu-item, dining-table, customer,
│           │                                   reservation (HttpClient), notification, confirm
│           ├── shared/                         utils, form-utils
│           └── components/
│               ├── dashboard/
│               ├── menu-categories/  list, form, detail
│               ├── menu-items/       list, form, detail
│               ├── dining-tables/    list, form, detail
│               ├── customers/        list, form, detail
│               ├── reservations/     list, form (availability workflow), detail
│               └── shared/           status-badge, confirm-dialog, toast-container,
│                                     loading-spinner, page-header, reservation-table
├── database/schema.sql, sample-data.sql
├── postman/restaurant-api.json
├── docs/ER-diagram.png, ER-diagram.svg, ER-diagram.md
└── README.md
```

## 7. REST API

Base URL: `http://localhost:8080/api`

| Resource | Endpoints |
|---|---|
| Menu categories | `GET /menu-categories` · `GET /menu-categories/{id}` · `POST /menu-categories` · `PUT /menu-categories/{id}` · `DELETE /menu-categories/{id}` |
| Menu items | `GET /menu-items[?categoryId=]` · `GET /menu-items/{id}` · `POST /menu-items` · `PUT /menu-items/{id}` · `DELETE /menu-items/{id}` |
| Dining tables | `GET /dining-tables` · `GET /dining-tables/{id}` · `POST /dining-tables` · `PUT /dining-tables/{id}` · `DELETE /dining-tables/{id}` |
| Customers | `GET /customers[?search=]` · `GET /customers/{id}` · `POST /customers` · `PUT /customers/{id}` · `DELETE /customers/{id}` |
| Reservations | `GET /reservations[?date=&status=&customerId=&tableId=&search=]` · `GET /reservations/{id}` · `POST /reservations` · `PUT /reservations/{id}` · `PATCH /reservations/{id}/cancel` · `DELETE /reservations/{id}` |
| Availability | `GET /reservations/availability?date=2026-12-01&startTime=19:00&endTime=20:00[&guestCount=4][&tableId=3][&excludeReservationId=12]` |

`DELETE /reservations/{id}` permanently removes the record. **Cancellation** (`PATCH …/cancel`, or `PUT` with `"status":"CANCELLED"`) keeps it for history.

### Example bodies

```json
POST /api/menu-items
{ "itemCode": "MC-005", "itemName": "Grilled Sea Bass", "categoryId": 3, "price": 24.50,
  "dietaryLabel": "GLUTEN_FREE", "availabilityStatus": "AVAILABLE" }

POST /api/reservations
{ "customerId": 1, "tableId": 3, "reservationDate": "2026-12-01",
  "startTime": "19:00", "endTime": "20:00", "guestCount": 4, "specialRequest": "Window seat" }
```

### Status codes and error format

`200 OK` · `201 Created` (with `Location` header) · `400 Bad Request` · `404 Not Found` · `409 Conflict`

```json
{
  "error": "TABLE_NOT_AVAILABLE",
  "message": "The selected table is already reserved for the requested time (conflicts with RES-0009 19:00-20:00).",
  "status": 409,
  "path": "/api/reservations",
  "timestamp": "2026-11-29T17:20:11.123"
}
```

Validation errors (`400 VALIDATION_FAILED`) also include `fieldErrors`, for example `{"price": "Price must be greater than 0"}`.

| Error code | Status | When |
|---|---|---|
| `VALIDATION_FAILED` | 400 | Missing or invalid fields |
| `INVALID_TIME_RANGE` | 400 | End time not after start time |
| `CAPACITY_EXCEEDED` | 400 | Guest count > table seating capacity |
| `PAST_DATE` | 400 | New reservation dated in the past |
| `TABLE_NOT_AVAILABLE` | 409 | Overlaps an active reservation on the same table |
| `TABLE_OUT_OF_SERVICE` | 409 | Table status is `OUT_OF_SERVICE` |
| `FUTURE_RESERVATIONS_EXIST` | 409 | Deleting a customer or table with active reservations today or later |
| `CATEGORY_HAS_MENU_ITEMS` | 409 | Deleting a category that still has items |
| `ALREADY_CANCELLED` | 409 | Cancelling twice |
| `DUPLICATE_*` | 409 | Duplicate category name, item code, table number, phone or email |
| `*_NOT_FOUND` | 404 | Unknown id |

## 8. Business rules (implemented in `ReservationService`)

1. **No overlapping reservations.** A table cannot have two *active* reservations (`CONFIRMED`, `SEATED`) on the same date whose intervals overlap. The check is `newStart < existingEnd AND newEnd > existingStart`, so `19:00–20:00` blocks `19:30–20:30`, while `20:00–21:00` is allowed. It runs on `POST` and `PUT`. On `PUT`, the reservation is excluded from the comparison so it is never compared with itself. The table row is locked (`SELECT … FOR UPDATE`) during the check, so two simultaneous bookings cannot both succeed. A violation returns **409** `TABLE_NOT_AVAILABLE`.
2. **Guest count ≤ table capacity.** Otherwise the server returns **400** `CAPACITY_EXCEEDED`.
3. **Future reservations protect deletes.** A customer or table with an active reservation dated today or later cannot be deleted (**409** `FUTURE_RESERVATIONS_EXIST`). When deletion is allowed, that record's past and cancelled reservation history is removed with it.
4. **Cancellation.** Status becomes `CANCELLED`. Cancelled and completed reservations never block availability, so the slot can be booked again.
5. **Other validation:** `endTime > startTime`, `guestCount > 0`, `price > 0`, `seatingCapacity > 0`, required fields, valid email format, and unique business identifiers. Out-of-service tables cannot be booked.

The Angular form also validates on the client, and it only enables **Create reservation** after a successful availability check. The server remains the authority: it re-validates every request.

---

## 9. Prerequisites

| Tool | Version used | Check with |
|---|---|---|
| JDK | 21 (Eclipse Temurin) | `java -version` |
| Maven | not required; the project includes the Maven wrapper (`mvnw`) | — |
| Node.js | 20.19+, 22.12+ or 24.x (tested with 24.20) | `node -v` |
| Angular CLI | used through `npx`, no global install required | `npx ng version` |
| MySQL Server | 8.0.16+ (tested with 8.4) | `mysql --version` |
| Postman | any recent version (or Newman via `npx newman`) | — |

On Windows they can be installed with:

```bash
winget install EclipseAdoptium.Temurin.21.JDK
```

```bash
winget install Oracle.MySQL
```

```bash
winget install OpenJS.NodeJS.LTS
```

> **Windows tip:** keep the project in a short path such as `C:\projects\restaurant-management-system`. Very long paths (over 260 characters) can stop Angular's `esbuild.exe` from starting.

## 10. Database setup (MySQL)

### Option A: MySQL installed as a Windows service (MySQL Installer / Workbench)

If you configured MySQL with the installer, it is already running as a service. Continue with **Create the schema** below.

### Option B: MySQL installed by `winget` (not yet configured)

`winget install Oracle.MySQL` only copies the binaries. Initialize a data directory once and start the server (PowerShell):

```bash
& "C:\Program Files\MySQL\MySQL Server 8.4\bin\mysqld.exe" --initialize-insecure --datadir="$env:USERPROFILE\mysql-data\restaurant" --console
```

Start the server and keep this window open while you work:

```bash
& "C:\Program Files\MySQL\MySQL Server 8.4\bin\mysqld.exe" --datadir="$env:USERPROFILE\mysql-data\restaurant" --port=3306 --bind-address=127.0.0.1 --console
```

`--initialize-insecure` creates `root@localhost` with an **empty password**. Set your own password right away. Choose it yourself, and never commit it:

```bash
& "C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe" -u root -h 127.0.0.1 -e "ALTER USER 'root'@'localhost' IDENTIFIED BY 'choose_a_password';"
```

(Optional) To run MySQL as a Windows service instead, open an **Administrator** terminal and run `mysqld --install MySQL84 --datadir="C:\Users\<you>\mysql-data\restaurant"`, then `net start MySQL84`.

### Create the schema and load the sample data

From the project root:

```bash
Get-Content database\schema.sql -Raw | & "C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe" -u root -p -h 127.0.0.1
```

```bash
Get-Content database\sample-data.sql -Raw | & "C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe" -u root -p -h 127.0.0.1 restaurant_db
```

In Git Bash, macOS or Linux: `mysql -u root -p < database/schema.sql`, then `mysql -u root -p restaurant_db < database/sample-data.sql`. Re-running `schema.sql` drops and recreates the five tables, which resets the demo.

Verify:

```sql
USE restaurant_db;
SHOW TABLES;
SELECT table_name, engine FROM information_schema.tables WHERE table_schema = 'restaurant_db';
SELECT r.reservation_code, c.customer_name, t.table_number, r.reservation_date, r.start_time, r.status
FROM reservations r JOIN customers c ON c.customer_id = r.customer_id JOIN dining_tables t ON t.table_id = r.table_id;
SELECT constraint_name, table_name, referenced_table_name FROM information_schema.referential_constraints
WHERE constraint_schema = 'restaurant_db';
```

## 11. Configure and run Spring Boot

The connection settings come from environment variables (see `backend/restaurant-springboot/.env.example`):

| Variable | Default |
|---|---|
| `DB_URL` | `jdbc:mysql://localhost:3306/restaurant_db?useSSL=false&allowPublicKeyRetrieval=true` |
| `DB_USERNAME` | `root` |
| `DB_PASSWORD` | *(empty)* |
| `SERVER_PORT` | `8080` |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:4200` |

PowerShell (the variables last for the current window):

```bash
cd backend\restaurant-springboot
```

```bash
$env:DB_USERNAME="your_username"; $env:DB_PASSWORD="your_password"
```

```bash
.\mvnw.cmd spring-boot:run
```

Or build a jar and run it:

```bash
.\mvnw.cmd clean package -DskipTests
```

```bash
java -jar target\restaurant-springboot-1.0.0.jar
```

On macOS or Linux, use `./mvnw spring-boot:run` and `export DB_PASSWORD=...`. Hibernate runs with `ddl-auto=none`, so the schema is owned by `schema.sql` and **data persists across restarts**.

Smoke test: open <http://localhost:8080/api/dining-tables> in a browser.

## 12. Run the Angular frontend

```bash
cd frontend\restaurant-angular
```

```bash
npm install
```

```bash
npm start
```

Open <http://localhost:4200>. The API URL is set in `src/environments/environment.ts`. Production build: `npm run build` (output in `dist/restaurant-angular`).

Angular's persistent build cache is disabled in `angular.json`. It relies on a native module (`lmdb`) whose install script newer npm versions skip by default, which crashed the build in testing.

## 13. Testing with Postman

1. Start MySQL and Spring Boot.
2. In Postman: **Import** → `postman/restaurant-api.json`.
3. Open the collection → **Run collection** and keep the default order. The first request generates a unique `runId` and a `testDate` 14 days ahead, so the collection can be re-run without duplicate-key errors.

Command-line alternative:

```bash
npx newman run postman/restaurant-api.json
```

The collection has 55 requests and 106 assertions in 5 folders. It covers GET all, GET by id, POST, PUT and DELETE for every entity, plus the availability endpoint and these scenarios:

| Scenario | Request(s) in folder 5 |
|---|---|
| Successful reservation | `POST successful reservation 19:00-20:00 (TEST 5)` → 201 |
| Overlapping reservation rejected | `POST overlapping reservation 19:30-20:30 rejected (TEST 6)` → 409 |
| Back-to-back allowed | `POST back-to-back reservation 20:00-21:00 allowed` → 201 |
| Guest count above capacity rejected | `POST guest count above capacity rejected (TEST 7)` → 400 |
| Invalid input rejected | `POST invalid - end time before start time`, `POST invalid - missing fields` → 400 (plus invalid category, item, table and customer in folders 1–4) |
| Customer/table deletion blocked | `DELETE customer with future reservations blocked`, `DELETE table with future reservations blocked` → 409 |
| Cancellation | `PATCH cancel reservation (TEST 8)` → status `CANCELLED` |
| Cancelled reservation no longer blocks | `Availability - cancelled reservation no longer blocks`, `POST rebook same table/time after cancellation (TEST 9)` → 201 |
| Update persists | `PUT update reservation …` then `GET reservation - update persisted (TEST 10)` |

## 14. Testing scenarios (manual demonstration in the UI)

| # | Scenario | How to demonstrate | Expected |
|---|---|---|---|
| 1 | Create menu categories | Menu Categories → Add Category | Saved, detail page shown |
| 2 | Create menu items | Menu Items → Add Menu Item | Saved under the chosen category |
| 3 | Create dining tables | Dining Tables → Add Table | Saved with capacity and section |
| 4 | Register a customer | Customers → Register Customer | Saved, detail page shown |
| 5 | Book a table | Reservations → New → Check availability → pick a table → Create | Status `CONFIRMED`, code `RES-yyMMdd-XXXX` |
| 6 | Overlapping reservation | Same table and date, overlapping time → Check availability | Red *Table not available* message, save disabled. The API also returns 409 |
| 7 | Guest count > capacity | Guests 6 on a 4-seat table → Check availability | *Capacity exceeded* message. The API returns 400 |
| 8 | Cancel a reservation | Reservation detail → Cancel reservation → confirm | Status becomes `CANCELLED` |
| 9 | Re-book after cancellation | New reservation, same table and time → Check availability | Table available, booking succeeds |
| 10 | Update a reservation | Reservation → Edit → change guests/time → Save → refresh (F5) | New values persist |

## 15. Screenshot checklist (for submission)

Take these screenshots from the running application (the project has no pre-made screenshots):

1. **Project setup:** IDE explorer with `frontend/restaurant-angular` and `backend/restaurant-springboot` expanded, plus `application.properties`, `pom.xml` and `package.json`.
2. **Dashboard:** <http://localhost:4200/dashboard> with the sidebar.
3. **Create:** a filled form (for example New Reservation after a successful availability check), then the saved detail page.
4. **Read/list:** a list with a search term typed in, plus a detail page.
5. **Update:** an Edit form, then the detail page after refresh showing the new value.
6. **Delete/status:** Cancel a reservation (status `CANCELLED` in the list) or deactivate a category.
7. **API:** Postman `GET`, `POST`, `PUT` and `DELETE`/`PATCH cancel` with response bodies and status codes.
8. **Database:** MySQL Workbench or the CLI showing `SHOW TABLES`, sample rows, and the foreign-key query from section 10.

## 16. Final checklist

- [x] Problem, objective, target users, scope and workflow documented
- [x] Angular components, routing, forms and HttpClient services
- [x] Spring Boot controller, service and repository layers
- [x] MySQL database with five entities and PK/FK relationships, ER diagram
- [x] CRUD for all five entities
- [x] Reservation conflict detection, capacity validation, future-reservation delete rules, cancellation, availability API
- [x] Angular connected to the real backend (no mock data)
- [x] Postman collection, sample data, README
- [x] Backend and frontend build and run. Data persists after restart. All Postman tests pass.
