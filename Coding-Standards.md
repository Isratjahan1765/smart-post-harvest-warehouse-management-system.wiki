# Coding Standards

This page describes the coding standards followed in the SPHWMS project.

## 1. Language and Framework

- **Backend:** Java 17, Spring Boot 3.3.5 (REST API returning JSON), Spring Data JPA (Hibernate)
- **Frontend:** React (Vite), JavaScript (JSX)
- **Database:** MySQL
- **Build tools:** Maven (backend), npm (frontend)
- **Authentication:** JWT, with passwords stored as BCrypt hashes

## 2. Package Structure

### Backend

Code is grouped by feature, then by layer: `com.sphwms.<feature>.internal.<layer>` (for example `com.sphwms.arrival.internal.service`).

| Package | Responsibility |
|---|---|
| controller | Handles HTTP requests and returns JSON responses |
| dto/requests | Request bodies, validated with Bean Validation |
| dto/responses | Response objects, written as Java records |
| service | Business logic |
| repository | Database access using Spring Data JPA |
| entity | Classes mapped to database tables |
| enums | Fixed sets of values (for example `ArrivalStatus`) |
| exception | Custom exceptions |
| shared | Code used by several features (for example `shared.security`) |

### Frontend

| Folder | Responsibility |
|---|---|
| src/pages | One file per screen (`Products.jsx`, `TransportCost.jsx`) |
| src/components | Reusable parts (`Sidebar.jsx`, `TopBar.jsx`, `Modal.jsx`) |
| src/api | All HTTP calls in `endpoints.js` |
| src/auth | Login state and role rules (`AuthContext.jsx`, `permissions.js`) |

## 3. Naming Conventions

| Item | Convention | Example |
|---|---|---|
| Classes | PascalCase, with a role suffix | `AuthController`, `ArrivalRequest`, `ArrivalResponse` |
| Methods and variables | camelCase | `confirmArrival()`, `expiryDate` |
| Boolean variables | `is` or `has` prefix | `isRead` |
| Packages | lowercase, no underscores | `controller`, `service` |
| Constants and enum values | UPPER_SNAKE_CASE | `LOW_STOCK`, `NEAR_EXPIRY` |
| Database tables and columns | snake_case, singular tables | `app_user`, `last_login`, `is_read` |
| JSON fields | camelCase | `productId`, `capacityKg` |
| API URLs | lowercase, hyphens, plural nouns | `/api/trip-costs`, `/api/alerts/unread-count` |
| React components and files | PascalCase | `TopBar.jsx`, `TransportCost.jsx` |
| React state and handlers | camelCase | `activePage`, `setActivePage`, `handleSubmit` |
| API objects | camelCase with `Api` suffix | `alertApi`, `tripCostApi` |
| CSS classes | kebab-case | `topbar-icon`, `notification-badge` |

## 4. API and Front End

- All endpoints start with `/api`. The HTTP method describes the action (GET, POST, PUT, PATCH, DELETE).
- Errors use one JSON shape: `{"message": "...", "errors": {"field": "message"}}`.
- Every screen is a React page that uses the same sidebar and top bar, and one shared stylesheet, so all screens look consistent.
- Data shown on a screen comes from the API. Mock data is never used as the starting state.
- Every list rendered with `.map()` has a unique `key`.
- Values that may be missing are read with a safe default, for example `Number(t.allowance ?? 0)`.

## 5. Database and Security

- MySQL with proper primary keys (`<table>_id`) and foreign keys.
- All user input is validated on the server with Bean Validation before saving.
- Queries go through Spring Data JPA, which uses parameterized queries and prevents SQL injection.
- Passwords are stored only as BCrypt hashes. Login returns a JWT, which `JwtAuthFilter` checks on every request.
- Access is controlled by role (`ADMIN`, `MANAGER`, `DRIVER`). The backend enforces it in `SecurityConfig` and returns `401` or `403`. The frontend only hides the buttons using `canEdit`.
- Stack traces are never sent to the client.

## 6. Code Quality

- Use meaningful names for classes, methods and variables.
- Keep methods short and focused on one task.
- Add comments for important logic. Public classes and methods have Javadoc.
- Indentation: 4 spaces in Java, 2 spaces in JavaScript/JSX. No tabs.
- Remove unused imports. Do not use wildcard imports.
- Check the API with curl and check that the browser console shows no errors before committing.
- Do not commit passwords or secrets to Git.

## 7. Git and Version Control

- Never push directly to `main`.
- Create a separate branch for each task: `feature/...`, `bugfix/...`, `docs/...`
- Write clear commit messages, for example `Add product catalogue form`.
- Open a Pull Request and get at least one teammate's review before merging.