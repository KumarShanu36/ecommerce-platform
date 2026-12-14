# NovaCart — Full-Stack E-Commerce Platform

[![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)](https://openjdk.org/projects/jdk/21/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.0-brightgreen?logo=springboot)](https://spring.io/projects/spring-boot)
[![Angular](https://img.shields.io/badge/Angular-21.2-dd0031?logo=angular)](https://angular.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-336791?logo=postgresql)](https://www.postgresql.org/)
[![Stripe](https://img.shields.io/badge/Stripe-Checkout%20%26%20Refunds-635bff?logo=stripe)](https://stripe.com/)
[![Cloudinary](https://img.shields.io/badge/Cloudinary-Media%20Storage-3448c5?logo=cloudinary)](https://cloudinary.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A full-stack multi-role e-commerce platform (**NovaCart**) built with a **Spring Boot 4** REST API backend and an **Angular 21** standalone-component frontend. It supports role-based access control (`ROLE_USER`, `ROLE_SELLER`, `ROLE_ADMIN`), JWT authentication with email verification and OTP password resets, seller KYC onboarding, category and product management, cart and wishlist workflows, paginated order management, Cloudinary media uploads, and Stripe Checkout payments with refunds and automated session expiration.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Configuration & Environment Variables](#configuration--environment-variables)
- [Getting Started (Local Setup)](#getting-started-local-setup)
- [Docker Deployment (Backend)](#docker-deployment-backend)
- [Authentication & Security Model](#authentication--security-model)
- [API Reference](#api-reference)
  - [Authentication & Profile (`/api/v1/auth`)](#authentication--profile-apiv1auth)
  - [Seller Onboarding (`/api/v1/seller`)](#seller-onboarding-apiv1seller)
  - [Categories (`/api/v1/categories`)](#categories-apiv1categories)
  - [Products (`/api/v1/products`)](#products-apiv1products)
  - [Shopping Cart (`/api/v1/cart`)](#shopping-cart-apiv1cart)
  - [Wishlist (`/api/v1/wishlist`)](#wishlist-apiv1wishlist)
  - [Orders (`/api/v1/orders`)](#orders-apiv1orders)
  - [Payments (`/api/v1/payments`)](#payments-apiv1payments)
- [Business Workflows](#business-workflows)
- [Background Scheduled Jobs](#background-scheduled-jobs)
- [Error Handling](#error-handling)
- [Frontend Overview](#frontend-overview)
- [Production & Security Checklist](#production--security-checklist)
- [License](#license)

---

## Architecture Overview

```mermaid
flowchart LR
    Client["Angular 21 SPA\n(http://localhost:3000)"] -->|REST + Bearer JWT| API["Spring Boot 4 API\n(http://localhost:8080/api/v1)"]
    API -->|Spring Data JPA| DB[("PostgreSQL\nE_Commerence_DB")]
    API -->|Checkout & Refunds| Stripe["Stripe API"]
    API -->|Images & KYC Docs| Cloud["Cloudinary"]
    API -->|Verification & Alerts| Mail["Gmail SMTP"]
    API -->|"@Scheduled Jobs"| Jobs["OTP Cleanup & Payment Expiry"]
```

---

## Features

### Authentication & Account Management
- User registration with optional profile image upload (`multipart/form-data`)
- Email verification via token link
- Stateless JWT authentication (`accessToken` + `refreshToken`) with token refresh and logout
- Authenticated profile retrieval (`GET /api/v1/auth/me`), profile update, and account deletion
- Email change workflow with verification link sent to the new address
- Authenticated password update and OTP-based forgot/reset password flow
- OAuth2 client dependency configured for Google and GitHub registration properties

### Seller Onboarding & RBAC
- Three system roles: `ROLE_USER`, `ROLE_SELLER`, `ROLE_ADMIN`
- Standard users can apply to become sellers by submitting a store name, optional reason, and KYC document
- Admins review pending seller requests and approve (promoting the user to `ROLE_SELLER` and creating/updating a `SellerProfile`) or reject with a reason, notifying applicants by email

### Catalog, Cart & Wishlist
- Hierarchical/parent-aware categories (`ADMIN`-managed write operations, authenticated read access)
- Seller product CRUD with UUID identifiers, stock tracking, category association, and Cloudinary image uploads (ownership enforced for sellers; admins can override)
- Persistent user shopping cart (add, update quantity, remove item, clear cart)
- Persistent user wishlist (add, remove, retrieve, clear)

### Orders, Payments & Background Automation
- Create orders directly from the user's cart or place a direct single-product order
- Paginated order history, single-order lookup, and order cancellation
- Stripe Checkout Session creation, payment confirmation against Stripe Session/PaymentIntent, and full or partial Stripe refunds
- Hourly cleanup of expired OTP records and per-minute expiration checks for unpaid payment sessions

---

## Tech Stack

### Backend (`backend/`)
| Layer | Technology |
| --- | --- |
| Language & Runtime | Java 21 |
| Framework | Spring Boot `4.0.0` (Web MVC, Data JPA, Validation, Mail) |
| Security | Spring Security, OAuth2 Client, `jjwt` `0.12.6` |
| Database | PostgreSQL (`org.postgresql:postgresql`), H2 (runtime) |
| Media Storage | Cloudinary (`cloudinary-http44` `1.32.0`) |
| Payments | Stripe Java SDK (`31.2.0-alpha.1`) |
| Build & Packaging | Maven Wrapper (`mvnw` / `mvnw.cmd`), Lombok, Docker (Temurin 21) |

### Frontend (`frontend/`)
| Layer | Technology |
| --- | --- |
| Framework | Angular `21.2.x` (Standalone Components, Signals, Reactive Forms) |
| Language & Styling | TypeScript `5.9.x`, SCSS |
| HTTP & Routing | `@angular/router`, `AuthGuard`, `AuthInterceptor`, `TokenService` |
| Testing & Formatting | Vitest `4.0.8`, JSDOM, Prettier `3.8.1` |

---

## Project Structure

```text
ecommerce-platform-main/
├── backend/
│   ├── .mvn/wrapper/                    # Maven wrapper files
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/backend/
│   │   │   │   ├── BackendApplication.java   # Entry point (@EnableScheduling)
│   │   │   │   ├── auth/                     # AuthController, JWT filter/service, SecurityConfig
│   │   │   │   ├── Cart/                     # Cart & CartItem entities, controller, service
│   │   │   │   ├── Category/                 # Category CRUD & hierarchy support
│   │   │   │   ├── Config/                   # CloudinaryConfig
│   │   │   │   ├── entity/                   # Users, Role, OTP, VerificationToken, PasswordResetAttempt
│   │   │   │   ├── exception/                # GlobalExceptionHandler & shared exceptions
│   │   │   │   ├── Order/                    # Orders, OrderItems, OrderStatus, OrderMapper
│   │   │   │   ├── payment/                  # Stripe Checkout, confirmation, refunds, expiry service
│   │   │   │   ├── Product/                  # Product CRUD, ownership & stock validation
│   │   │   │   ├── repository/               # Shared JPA repositories
│   │   │   │   ├── scheduler/                # OTPCleanupScheduler
│   │   │   │   ├── seller/                   # SellerRequest, SellerProfile, onboarding controller
│   │   │   │   ├── util/                     # EmailService
│   │   │   │   └── Wishlist/                 # Wishlist entity, controller, service
│   │   │   └── resources/
│   │   │       ├── application-example.properties
│   │   │       └── static/payment/success.html
│   │   └── test/java/com/example/backend/
│   ├── Dockerfile
│   ├── mvnw / mvnw.cmd
│   └── pom.xml
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── app/
│   │   │   ├── core/
│   │   │   │   ├── guards/auth.guard.ts
│   │   │   │   ├── interceptors/auth.interceptor.ts
│   │   │   │   └── services/token.service.ts
│   │   │   ├── features/
│   │   │   │   ├── auth/                # AuthComponent (NovaCart Sign In / Sign Up) & AuthService
│   │   │   │   └── home/                # Protected HomeComponent
│   │   │   ├── app.config.ts
│   │   │   ├── app.routes.ts
│   │   │   └── app.ts
│   │   ├── index.html
│   │   ├── main.ts
│   │   └── styles.scss
│   ├── angular.json
│   └── package.json
├── LICENSE
└── README.md
```

---

## Prerequisites

- **Java 21** (JDK 21+)
- **PostgreSQL 14+**
- **Node.js 20+** and **npm 10+** (for the Angular frontend)
- **Maven** (optional — the included `mvnw` / `mvnw.cmd` wrapper works out of the box)
- Accounts / API credentials for:
  - **Cloudinary** (profile, product, and KYC document uploads)
  - **Stripe** (Checkout sessions and refunds)
  - **Gmail SMTP** (App Password for verification and notification emails)
  - *(Optional)* **Google / GitHub OAuth2** client credentials

---

## Configuration & Environment Variables

`backend/src/main/resources/application.properties` is listed in `backend/.gitignore` so secrets are never committed. Create your local config from the provided template:

```bash
cp backend/src/main/resources/application-example.properties backend/src/main/resources/application.properties
```

On Windows PowerShell:

```powershell
Copy-Item backend\src\main\resources\application-example.properties backend\src\main\resources\application.properties
```

### Property Reference

| Property | Description | Example / Default |
| --- | --- | --- |
| `spring.datasource.url` | PostgreSQL JDBC connection URL | `jdbc:postgresql://localhost:5432/E_Commerence_DB` |
| `spring.datasource.username` | PostgreSQL username | `your_db_username` |
| `spring.datasource.password` | PostgreSQL password | `your_db_password` |
| `spring.jpa.hibernate.ddl-auto` | Hibernate schema strategy | `update` (use `validate` in prod) |
| `jwt.secret` | Secret key used to sign/verify JWTs (256+ bits recommended) | `your_jwt_secret_here` |
| `spring.mail.host` | SMTP host | `smtp.gmail.com` |
| `spring.mail.port` | SMTP port | `587` |
| `spring.mail.username` | Sender email address | `your_email@gmail.com` |
| `spring.mail.password` | SMTP / Gmail App Password | `your_email_password` |
| `cloudinary.cloud_name` | Cloudinary cloud name | `your_cloud_name` |
| `cloudinary.api_key` | Cloudinary API key | `your_cloudinary_api_key` |
| `cloudinary.api_secret` | Cloudinary API secret | `your_cloudinary_api_secret` |
| `stripe.secretKey` | Stripe secret API key (`sk_test_...` / `sk_live_...`) | `your_stripe_secret_key` |
| `app.base-url` | Base URL used for email verification & Stripe redirect URLs | `http://localhost:8080` |
| `payment.session.ttl.minutes` | Minutes before an unpaid Checkout session expires | `60` |
| `payment.expire-check-cron` | Cron expression for checking expired payments | `0 */1 * * * *` |
| `spring.security.oauth2.client.registration.google.*` | Google OAuth2 `client-id` & `client-secret` | Optional |
| `spring.security.oauth2.client.registration.github.*` | GitHub OAuth2 `client-id` & `client-secret` | Optional |

---

## Getting Started (Local Setup)

### 1. Clone the Repository

```bash
git clone https://github.com/KumarShanu36/ecommerce-platform.git
cd ecommerce-platform
```

### 2. Prepare PostgreSQL Database

Create the database and user matching your `application.properties`:

```sql
CREATE DATABASE "E_Commerence_DB";
CREATE USER your_db_username WITH PASSWORD 'your_db_password';
GRANT ALL PRIVILEGES ON DATABASE "E_Commerence_DB" TO your_db_username;
```

### 3. Configure and Run the Backend

```bash
cd backend
cp src/main/resources/application-example.properties src/main/resources/application.properties
# Edit src/main/resources/application.properties with your DB, JWT, SMTP, Cloudinary, and Stripe keys

# Build and run with Maven Wrapper (Linux/macOS)
./mvnw clean package
./mvnw spring-boot:run
```

On Windows PowerShell:

```powershell
cd backend
.\mvnw.cmd clean package
.\mvnw.cmd spring-boot:run
```

The backend starts on **`http://localhost:8080`** with API base path **`/api/v1`**.

### 4. Install and Run the Frontend

In a new terminal:

```bash
cd frontend
npm install
npm start
```

The Angular dev server is configured in `frontend/angular.json` to run on **`http://localhost:3000`** and communicate with `http://localhost:8080/api/v1/auth`.

Useful frontend commands:

| Command | Action |
| --- | --- |
| `npm start` | Starts `ng serve` on `http://localhost:3000` |
| `npm run build` | Builds production bundle into `frontend/dist/` |
| `npm run watch` | Rebuilds on file changes in development configuration |
| `npm test` | Runs unit tests via Vitest |

---

## Docker Deployment (Backend)

`backend/Dockerfile` provides a multi-stage build using `maven:3.9.9-eclipse-temurin-21` and `eclipse-temurin:21-jre`:

```bash
cd backend
docker build -t novacart-backend .
docker run -p 10000:10000 -e PORT=10000 novacart-backend
```

> **Note:** Pass Spring configuration properties via environment variables (`SPRING_DATASOURCE_URL`, `JWT_SECRET`, `STRIPE_SECRETKEY`, etc.) or mount `application.properties` when running in containers. The container defaults `PORT` to `10000` (Render-compatible).

---

## Authentication & Security Model

- **Stateless JWT Filter Chain (`SecurityConfig.java`)**:
  - Applies to `/api/**` with CSRF disabled and `SessionCreationPolicy.STATELESS`.
  - `/api/v1/auth/**` is publicly permitted at the HTTP filter level; all other `/api/**` endpoints require a valid `Authorization: Bearer <accessToken>` header.
  - Method-level authorization (`@EnableMethodSecurity`) enforces `@PreAuthorize` rules across controllers (`hasRole('ADMIN')`, `hasRole('SELLER')`, `isAuthenticated()`).
- **Tokens (`JWTserviceImpl.java`)**:
  - `accessToken`: signed with HMAC-SHA using `jwt.secret`, containing `sub` (email), `role`, and `roles` claims (currently configured with a 60-day TTL; a 15-minute option is commented in `JWTserviceImpl`).
  - `refreshToken`: 7-day TTL, exchanged at `POST /api/v1/auth/refresh-token`.
- **Password Encoding**: `BCryptPasswordEncoder`.
- **Frontend Auth Integration**:
  - `TokenService` stores `accessToken`, `refreshToken`, and `email` in `localStorage`.
  - `AuthInterceptor` attaches `Authorization: Bearer <token>` to outgoing `HttpClient` requests.
  - `AuthGuard` protects `/home` and redirects unauthenticated users to `/auth`.

---

## API Reference

Base URL: `http://localhost:8080/api/v1`

For all protected endpoints, include the header:

```http
Authorization: Bearer <ACCESS_TOKEN>
```

### Authentication & Profile (`/api/v1/auth`)

| Method | Endpoint | Auth / Role | Request Format | Description |
| --- | --- | --- | --- | --- |
| `POST` | `/register` | Public | `multipart/form-data` (`firstName`, `lastName`, `email`, `password`, optional `role`, optional `file`) | Register user & send email verification link |
| `GET` | `/verify-email?token=<token>` | Public | Query param `token` | Verify account email |
| `POST` | `/login` | Public | JSON `{ "email", "password" }` | Authenticate and receive `accessToken` & `refreshToken` |
| `POST` | `/refresh-token` | Public | JSON `{ "token" }` | Exchange refresh token for new tokens |
| `POST` | `/logout` | Authenticated | — | Log out current user |
| `GET` | `/me` | Authenticated | — | Fetch current user's profile |
| `PUT` | `/update-profile` | Authenticated | `multipart/form-data` (optional `firstName`, `lastName`, `file`) | Update name and/or profile photo |
| `DELETE` | `/me` | Authenticated | — | Permanently delete current user account |
| `POST` | `/update-email` | Authenticated | JSON `{ "newEmail", "verificationToken" }` | Request email change verification |
| `GET` | `/update-email/verify?token=<token>` | Public | Query param `token` | Confirm and apply new email address |
| `PUT` | `/update-password` | Authenticated | JSON `{ "oldPassword", "newPassword" }` | Update password while logged in |
| `POST` | `/forgot-password` | Public | JSON `{ "email" }` | Send password reset OTP to email |
| `POST` | `/reset-password` | Public | JSON `{ "email", "otp", "newPassword" }` | Reset password using OTP |
| `GET` | `/dev/users` | Public (Dev) | — | Development endpoint returning all users *(remove/lock down in prod)* |

### Seller Onboarding (`/api/v1/seller`)

| Method | Endpoint | Auth / Role | Request Format | Description |
| --- | --- | --- | --- | --- |
| `POST` | `/request` | Authenticated | `multipart/form-data` (`storeName`, optional `reason`, required `document` file) | Submit seller application & KYC document |
| `GET` | `/seller-requests` | `ROLE_ADMIN` | — | List all `PENDING` seller requests |
| `POST` | `/approve/{requestId}` | `ROLE_ADMIN` | Path `requestId` | Approve request, promote user to `ROLE_SELLER`, create/update `SellerProfile` |
| `POST` | `/reject/{requestId}?reason=...` | `ROLE_ADMIN` | Path `requestId`, optional query `reason` | Reject request and notify applicant |

### Categories (`/api/v1/categories`)

| Method | Endpoint | Auth / Role | Request Format | Description |
| --- | --- | --- | --- | --- |
| `GET` | `/` | Authenticated | — | List all categories |
| `GET` | `/{id}` | Authenticated | Path `id` (`Long`) | Get category by ID |
| `POST` | `/` | `ROLE_ADMIN` | JSON `{ "name", "description", "parentId" }` | Create a new category |
| `PUT` | `/{id}` | `ROLE_ADMIN` | JSON `{ "name", "description", "parentId" }` | Update category |
| `DELETE` | `/{id}` | `ROLE_ADMIN` | Path `id` (`Long`) | Delete category |

### Products (`/api/v1/products`)

| Method | Endpoint | Auth / Role | Request Format | Description |
| --- | --- | --- | --- | --- |
| `GET` | `/` | Authenticated | — | List all products |
| `GET` | `/{id}` | Authenticated | Path `id` (`UUID`) | Get product details by UUID |
| `POST` | `/` | `ROLE_SELLER` | `multipart/form-data` (`name`, `description`, `price`, `categoryId`, `stock`, optional `file`) | Create product with optional image |
| `PUT` | `/{id}` | `ROLE_SELLER` (owner) or `ROLE_ADMIN` | `multipart/form-data` (all fields optional) | Update product details or image |
| `DELETE` | `/{id}` | `ROLE_SELLER` (owner) or `ROLE_ADMIN` | Path `id` (`UUID`) | Delete product |

### Shopping Cart (`/api/v1/cart`)

| Method | Endpoint | Auth / Role | Request Format | Description |
| --- | --- | --- | --- | --- |
| `GET` | `/` | Authenticated | — | Get current user's cart |
| `POST` | `/add` | Authenticated | JSON `{ "productId": "<uuid>", "quantity": 1 }` | Add product to cart (creates cart if absent) |
| `PUT` | `/update` | Authenticated | JSON `{ "productId": "<uuid>", "quantity": 2 }` | Update item quantity (removes item if `<= 0`) |
| `DELETE` | `/remove/{productId}` | Authenticated | Path `productId` (`UUID`) | Remove product from cart |
| `DELETE` | `/clear` | Authenticated | — | Remove all items from cart |

### Wishlist (`/api/v1/wishlist`)

| Method | Endpoint | Auth / Role | Request Format | Description |
| --- | --- | --- | --- | --- |
| `GET` | `/` | Authenticated | — | Retrieve current user's wishlist |
| `POST` | `/add/{productId}` | Authenticated | Path `productId` (`UUID`) | Add product to wishlist |
| `DELETE` | `/remove/{productId}` | Authenticated | Path `productId` (`UUID`) | Remove product from wishlist |
| `DELETE` | `/clear` | Authenticated | — | Clear all wishlist items |

### Orders (`/api/v1/orders`)

| Method | Endpoint | Auth / Role | Request Format | Description |
| --- | --- | --- | --- | --- |
| `POST` | `/` | Authenticated | JSON `{ "shippingAddress": "..." }` | Create an order from the user's cart |
| `POST` | `/direct` | Authenticated | JSON `{ "productId": "<uuid>", "quantity": 1, "shippingAddress": "..." }` | Create a direct order for a single product |
| `GET` | `/` | Authenticated | Query params `page`, `size`, `sort` (`Pageable`) | List paginated orders for the authenticated user |
| `GET` | `/{id}` | Authenticated | Path `id` (`Long`) | Get single order details (owner only) |
| `PATCH` | `/{id}/cancel` | Authenticated | Path `id` (`Long`) | Cancel an order if still eligible |

### Payments (`/api/v1/payments`)

| Method | Endpoint | Auth / Role | Request Format | Description |
| --- | --- | --- | --- | --- |
| `POST` | `/create/{orderId}` | Authenticated | Path `orderId` (`Long`) | Create a Stripe Checkout Session (60-minute TTL) and return `sessionId` & `url` |
| `GET` | `/confirm?session_id=<id>` | Authenticated | Query param `session_id` | Verify Stripe Checkout Session / PaymentIntent and mark order & payment `PAID` |
| `POST` | `/refund` | Authenticated | JSON `{ "orderId": 1, "amount": 25.00 }` (`amount` optional) | Issue full or partial Stripe refund and mark order/payment `REFUNDED` |
| `GET` | `/payment/success` | Public (MVC) | Query param `session_id` | Forwards to `static/payment/success.html` after Stripe redirect |

---

## Business Workflows

### Seller Onboarding
1. Authenticated `ROLE_USER` submits `POST /api/v1/seller/request` with `storeName`, optional `reason`, and a KYC `document` (uploaded to Cloudinary).
2. A `SellerRequest` is saved with status `PENDING`.
3. An admin reviews pending requests via `GET /api/v1/seller/seller-requests`.
4. **Approve (`POST /api/v1/seller/approve/{requestId}`)**: Promotes the user to `ROLE_SELLER`, creates/updates `SellerProfile`, marks the request `APPROVED`, and sends an email notification.
5. **Reject (`POST /api/v1/seller/reject/{requestId}`)**: Marks the request `REJECTED` with the reason and notifies the applicant.

### Order & Stripe Payment Lifecycle
1. Customer places an order via `POST /api/v1/orders` (from cart) or `POST /api/v1/orders/direct`.
2. Customer starts checkout with `POST /api/v1/payments/create/{orderId}`, receiving a Stripe Checkout URL (`session.getUrl()`).
3. Stripe redirects on completion to `${app.base-url}/payment/success?session_id={CHECKOUT_SESSION_ID}`.
4. Client calls `GET /api/v1/payments/confirm?session_id=...`; the backend retrieves the Stripe Session and PaymentIntent, verifies user ownership, records payment metadata (`paymentIntentId`, `paidAt`, and Connect fee breakdown if present), and marks both `Order` and `Payment` as `PAID`.
5. Paid orders can be refunded (full or partial) via `POST /api/v1/payments/refund`, updating status to `REFUNDED`.

**Order Statuses:** `CREATED`, `PAID`, `DELIVERED`, `CANCELLED`, `FAILED`, `REFUNDED`  
**Seller Request Statuses:** `PENDING`, `APPROVED`, `REJECTED`

---

## Background Scheduled Jobs

Scheduling is enabled on `BackendApplication` via `@EnableScheduling`:

1. **`OTPCleanupScheduler`** (`com.example.backend.scheduler.OTPCleanupScheduler`)
   - Runs hourly (`cron = "0 0 * * * *"`) and deletes expired OTP records from the database.
2. **`PaymentExpirationService`** (`com.example.backend.payment.service.Impl.PaymentExpirationService`)
   - Runs on `${payment.expire-check-cron}` (default: every minute `0 */1 * * * *`).
   - Queries `CREATED` payments older than `payment.session.ttl.minutes` (default `60`), double-checks payment status with Stripe, marks confirmed ones as `PAID`, or marks unpaid ones as `FAILED` and attempts to cancel the Stripe `PaymentIntent`.

---

## Error Handling

`GlobalExceptionHandler` (`@RestControllerAdvice`) normalizes module exceptions (Auth, Seller, Category, Product, Wishlist, Order, Payment) into consistent JSON error payloads:

```json
{
  "status": 400,
  "timestamp": "2026-12-14T15:30:00",
  "message": "You already have a pending seller request",
  "error": "Seller Request Error"
}
```

JWT/authentication errors (`ExpiredJwtException`, `InvalidCredentialsException`) also include `"path"` with the request URI.

---

## Frontend Overview

The Angular frontend (`frontend/`) currently implements the **NovaCart** authentication shell and route protection:

- **`/auth`** (`AuthComponent`): Animated Sign In / Sign Up screen with reactive validation, profile photo upload + live preview, and error/success states connected to `AuthService`.
- **`/home`** (`HomeComponent`): Protected landing route guarded by `AuthGuard`.
- **Core Services**:
  - `TokenService`: Manages `accessToken`, `refreshToken`, and `email` in `localStorage`.
  - `AuthInterceptor`: Automatically injects `Authorization: Bearer <token>` headers.
  - `AuthGuard`: Prevents unauthenticated access to protected routes.

---

## Production & Security Checklist

Before deploying to production, address the following items present for local development:

- **Remove or restrict dev/test endpoints**: Secure or remove `GET /api/v1/auth/dev/users` (`AuthController`) and `GET /test-email` (`TestEmailController`).
- **Configure global CORS**: Currently `@CrossOrigin(origins = "http://localhost:3000")` is applied on `AuthController`; configure a centralized `CorsConfigurationSource` in `SecurityConfig` for your production frontend origin across all `/api/v1/**` routes.
- **Tighten JWT Access Token TTL**: `JWTserviceImpl` currently sets `ACCESS_TOKEN_EXPIRATION` to 60 days for convenience; switch back to a short-lived TTL (e.g., 15 minutes) alongside refresh token rotation/revocation.
- **Database migrations**: Replace `spring.jpa.hibernate.ddl-auto=update` with `validate` plus Flyway or Liquibase migrations.
- **Secrets management**: Never commit `application.properties` or real credentials; inject secrets via environment variables or a secret manager over HTTPS/TLS.
- **Frontend configuration**: Register `AuthInterceptor` with `provideHttpClient(withInterceptorsFromDi())` (or functional interceptor) in `app.config.ts` and externalize `AuthService.baseUrl` into Angular environment files as you expand product, cart, and checkout UI pages.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.
