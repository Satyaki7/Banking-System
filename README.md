# Banking System

A small full-stack banking application prototype. It pairs a React dashboard and sign-in/sign-up screens with a Spring Boot API backed by PostgreSQL. The current code demonstrates customer registration, account creation, balances, and transaction-history data structures; it is still under active development and is **not ready for real financial use**.

> **Project status:** The frontend source and backend source are present, but the repository currently has no frontend dependency manifest, and the backend contains a method-signature mismatch that prevents compilation. Read [Current limitations](#current-limitations) before trying to run it.

## What the application is intended to do

The application is organized around a simple customer → accounts → transactions model:

1. A visitor registers with a username and password, or signs in with an existing account.
2. The frontend stores the returned customer ID in browser `localStorage` and navigates to the dashboard.
3. The dashboard requests that customer's profile and accounts from the backend.
4. A customer with no bank account can create one. New accounts start with a zero balance.
5. The dashboard displays the customer's pocket balance, a selected account balance, and the account transaction history.

New customers are assigned a pocket balance of `1000` by the backend. The dashboard's net-worth card is currently a hard-coded placeholder, not a calculated value.

### Implemented versus unfinished

| Area | Current state |
| --- | --- |
| Login and registration screens | Implemented in the frontend and connected to customer API endpoints |
| Customer creation and login lookup | Implemented in the backend |
| Customer details and account listing | Implemented in the backend; the dashboard loads customer details |
| Create a bank account | Implemented in the backend and connected to the dashboard |
| Account selection and balance display | Implemented in the dashboard |
| Credit/debit form | UI placeholder only; it does not submit a transaction |
| Balance update endpoint | Exists in the backend, but is not connected to the transaction form |
| Pocket-to-account transfers | Not implemented as a consistent transfer: account balance changes do not update the customer's pocket balance |
| Net worth and dashboard chart/summary area | Placeholder content |
| Authentication/session protection | Not implemented; the customer ID in local storage is not authentication |

## Technology

- **Frontend:** React, TypeScript, Vite, React Router, Bootstrap, and Radix/shadcn-style UI components.
- **Backend:** Java 24, Spring Boot 3.5, Spring Web, Spring Data JPA, and Lombok.
- **Database:** PostgreSQL.

The frontend calls the backend at `http://localhost:8080` and the backend's CORS configuration allows the Vite development origin `http://localhost:5173`. These addresses are currently hard-coded in source.

## Repository layout

```text
.
├── README.md
├── Banking-System/                         # React frontend source
│   ├── index.html
│   └── src/
│       ├── App.tsx                         # Routes: /, /signup, /dashboard
│       ├── main.tsx                        # React entry point
│       ├── pages/                          # Login, sign-up, dashboard screens
│       ├── components/
│       │   ├── Login&SignUp/               # Forms, alerts, decorative image
│       │   ├── DashboardComponents/        # Balance cards, account menu, history table
│       │   ├── Transactions/               # Incomplete credit/debit UI
│       │   └── ui/                         # Shared UI primitives
│       └── assets/
└── BankingSystemBackend/
    └── BankingSystemBackend/               # Spring Boot / Maven module
        ├── pom.xml
        └── src/
            ├── main/java/.../
            │   ├── controller/             # HTTP endpoints
            │   ├── service/                # Customer and account logic
            │   ├── DAO/                    # Spring Data repositories
            │   └── model/                  # Customer, Account, Transaction entities
            ├── main/resources/
            │   └── application.properties  # Local database configuration
            └── test/java/.../              # Spring context smoke test
```

### How the pieces fit together

The browser renders the React routes and sends JSON requests to the Spring REST controllers. Controllers delegate to services, which use Spring Data JPA repositories to read and write the PostgreSQL database. The `Customer` entity owns a collection of `Account` entities; each account stores a balance and a collection of embedded transaction records.

## Backend API

The endpoints currently exposed by the backend are:

| Method | Path | Purpose | Request/response notes |
| --- | --- | --- | --- |
| `GET` | `/customer/check` | Basic connectivity check | Returns a short text response |
| `GET` | `/customer/All` | List customers | Returns customer records |
| `POST` | `/customer/createCustomer` | Register a customer | JSON customer fields; returns the created customer or `null` when the name already exists |
| `POST` | `/customer/Login` | Look up a customer by name and password | Returns a status list; on success it includes the customer ID |
| `POST` | `/customer/CustomerDetails` | Fetch a customer and their accounts | JSON body: `{"customerId":"..."}` |
| `GET` | `/account/check` | Basic connectivity check | Returns a short text response |
| `POST` | `/account/createAccount` | Create an account for a customer | JSON body: `{"customerId":"..."}`; returns a boolean |
| `POST` | `/account/updateBalance` | Add to or deduct from an account balance | JSON body uses `accountId`, `type` (`"Add"` or `"Deduct"`), and `amount` |
| `GET` | `/account/getAll` | Get a customer's accounts | The current implementation expects a JSON request body on a `GET` request |
| `POST` | `/account/transactions` | Get an account's transactions | JSON body: `{"accountId":"..."}` |

The frontend currently uses the registration, login, customer-details, and account-creation endpoints. The balance-update and transaction-list endpoints are not wired into the visible transaction workflow.

## Running locally

### Prerequisites

- Java 24 (the Maven project sets `java.version` to 24)
- Maven installed and available as `mvn`
- PostgreSQL running locally
- A PostgreSQL database named `Banking`, or an equivalent database URL configured for the backend
- A Node.js package manager and frontend dependencies once the frontend manifest is restored

### Backend

The backend module is in a nested directory:

```powershell
cd BankingSystemBackend\BankingSystemBackend
mvn spring-boot:run
```

The API uses Spring Boot's default port, `8080`. Configure the PostgreSQL URL and credentials in the backend's local configuration before starting it. Do not commit real database credentials to source control; prefer environment variables or an untracked local configuration file.

### Frontend

The frontend source is under `Banking-System`, but this repository does **not** include a `package.json`, lockfile, or Vite/TypeScript configuration. Consequently, there is no reliable install or `npm run dev` command available from the checked-in project as it stands. Restore the frontend project manifest and its dependency versions/scripts before attempting to launch the UI. When configured, its API URL and the backend's allowed CORS origin should be set through environment-specific configuration rather than being fixed in source.

## Data model

- **Customer** — generated customer ID, username, password field, pocket balance, and associated accounts.
- **Account** — generated account ID, integer balance, owning customer, and transaction collection.
- **Transaction** — date, source, amount, type, and account reference/label.

Balances are represented as whole-number `long` values. No currency or fractional-unit convention is defined in the current code, so these values should not be interpreted as production-ready monetary amounts.

## Tests and verification

The backend contains one Spring Boot context-load smoke test. It is not a set of API, persistence, or transaction correctness tests, and a working PostgreSQL setup may be needed for the application context to start.

From the backend module, the intended Maven test command is:

```powershell
mvn test
```

The repository currently has no frontend test or build scripts. The source has not been validated through a frontend build.

## Current limitations

These are visible in the checked-in source and should be addressed before treating the project as runnable or relying on its balances:

1. **Backend compile blocker:** `AccountService` calls `Account.setTransactions` with three arguments for the `"Add"` branch, while `Account` only defines a four-argument method. Align the method call and definition before the backend can compile.
2. **Frontend setup is incomplete:** no `package.json`, lockfile, or Vite/TypeScript configuration is tracked, so dependencies and runnable scripts are undefined.
3. **Database configuration needs attention:** the JPA schema property in `application.properties` is misspelled, and database connection settings are local configuration rather than a portable setup. Confirm schema behavior and externalize credentials.
4. **Transaction form is not functional:** the credit/debit tabs are a visual scaffold; they do not collect a complete transfer or call the API.
5. **Account balance is not the whole transfer:** the existing balance endpoint changes an account balance and records an entry, but does not update `Customer.pocketBalance`. It is not yet a balanced transfer between two ledgers.
6. **Authentication is demo-only:** passwords are stored and compared directly, there is no session/token mechanism or authorization check, and browser-stored customer IDs must not be treated as proof of identity.
7. **Input and error handling are minimal:** amount parsing and request validation are limited, and the API does not provide a consistent structured error contract.

## Improvement roadmap

Suggested priorities for turning the prototype into a maintainable application:

### 1. Make the project reproducible

- Add and commit frontend package metadata, lockfile, TypeScript/Vite configuration, and scripts for development, build, lint, and tests.
- Fix the backend compile blocker and correct the JPA configuration key.
- Add safe sample configuration or an `.env.example` without real credentials; use environment variables for secrets and service URLs.
- Add a concise local setup check and CI workflow that builds and tests both applications.

### 2. Establish safe account and transaction rules

- Hash passwords with a modern password-hashing algorithm and introduce authenticated sessions or tokens, protected routes, and server-side authorization.
- Validate all request fields and return appropriate HTTP status codes and structured error responses.
- Use a suitable decimal monetary type with an explicit currency and rounding policy.
- Implement transfers as atomic database transactions: validate ownership and available funds, update both balances, and persist auditable transaction records together.
- Add idempotency and concurrency controls so retries or simultaneous requests cannot duplicate or overdraw operations.

### 3. Complete the product workflow

- Connect the credit/debit/transfer form to the API, including account selection, amount validation, confirmation, and clear success/failure states.
- Calculate net worth from persisted balances instead of a placeholder; replace the empty dashboard panel with useful data or remove it.
- Add loading, empty, and recoverable error states and format amounts and dates consistently.
- Improve accessibility with semantic form submission, keyboard-operable controls, descriptive labels, and appropriate password input types.

### 4. Improve data quality and maintainability

- Replace generated random IDs without uniqueness guarantees with database-generated IDs or collision-safe identifiers.
- Add database migrations instead of relying on automatic schema updates.
- Add unit and integration tests for registration, account ownership, insufficient funds, transfer atomicity, and transaction history.
- Use DTOs rather than exposing persistence entities directly; avoid returning passwords or unnecessary customer fields from API responses.
- Move away from `GET` requests with bodies and define consistent REST resource paths and pagination for customer/account history.
- Centralize frontend API calls, configure the base URL by environment, and replace loosely typed dashboard data with explicit TypeScript types.

## Contributing

Keep changes focused, add tests for behavior that changes, and never commit credentials or real customer data. Update this README when setup instructions, API contracts, or the implemented feature set changes.
