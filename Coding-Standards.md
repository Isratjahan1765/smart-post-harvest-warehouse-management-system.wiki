# Coding Standards

This page describes the coding standards followed in the SPHWMS project.

## 1. Language and Framework
- Language: Java
- Framework: Spring Boot, following the Spring MVC (Model-View-Controller) pattern
- Build tool: Maven

## 2. Package Structure
| Package | Responsibility |
|---|---|
| `controller` | Handles web requests and returns views |
| `service` | Contains business logic |
| `repository` | Database access using Spring Data JPA |
| `model` | Entity classes mapped to database tables |

## 3. Naming Conventions
| Item | Convention | Example |
|---|---|---|
| Classes | PascalCase | `ProductController`, `ArrivalService` |
| Methods and variables | camelCase | `confirmArrival()`, `stockQuantity` |
| Packages | lowercase | `controller`, `service` |
| Constants | UPPER_CASE | `LOW_STOCK_LIMIT` |
| Database tables/columns | snake_case | `stock_transaction`, `product_code` |

## 4. Views (Front End)
- HTML pages styled with one shared CSS file so all screens look consistent.
- Same navigation menu on every page, consistent with the SPHWMS prototype.

## 5. Database
- MySQL with proper primary keys and foreign keys.
- All user input is validated before saving.
- Parameterized queries through Spring Data JPA (prevents SQL injection).

## 6. Code Quality
- Use meaningful names for classes, methods and variables.
- Keep methods short and focused on one task.
- Add comments for important logic.
- Do not commit passwords or secrets to Git.

## 7. Git and Version Control
- Never push directly to `main`.
- Create a separate branch for each task: `feature/...`, `bugfix/...`, `docs/...`
- Write clear commit messages, for example `Add product catalogue form`.
- Open a Pull Request and get at least one teammate's review before merging.