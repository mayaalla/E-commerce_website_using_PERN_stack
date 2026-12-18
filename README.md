# MAISON

A full-stack e-commerce platform for a women’s clothing shop, with a customer storefront, an admin dashboard, and a REST API.

**Live storefront:** [maison-phi-six.vercel.app](https://maison-phi-six.vercel.app)

![Next.js](https://img.shields.io/badge/Next.js-16.4.6-black) ![React](https://img.shields.io/badge/React-19-149eca) ![TypeScript](https://img.shields.io/badge/TypeScript-5-blue) ![Node.js](https://img.shields.io/badge/Node.js-24+-green) ![Express](https://img.shields.io/badge/Express-5-lightgrey) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Drizzle-336791) ![Redis](https://img.shields.io/badge/Redis-Upstash-red) ![React Query](https://img.shields.io/badge/React_Query-5-ff4154) ![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-used-black) ![Vite](https://img.shields.io/badge/Vite-8-646cff) ![Docker](https://img.shields.io/badge/Docker-multi--stage-2496ed) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088ff)

> **Project at a glance**
>
> - Three applications: customer storefront, admin dashboard, and REST API.
> - Admin authentication with access and refresh tokens, refresh rotation, and logout revocation.
> - Permission-based admin authorization, with super-admin and `full_access` handling.
> - Transactional checkout and conditional stock updates to protect inventory during concurrent orders.
> - GitHub Actions workflows build the applications and publish Docker images to GitHub Container Registry.

**Jump to:** [Architecture](#architecture) · [Features](#features) · [Engineering decisions](#engineering-decisions) · [Security](#security-and-access-control) · [Database](#database) · [API](#api-overview) · [Getting started](#getting-started) · [Docker](#run-with-docker) · [CI/CD](#cicd-and-deployment)

## Applications

| Application | Technology | Responsibility |
|---|---|---|
| Customer storefront | Next.js, React, TypeScript, shadcn/ui | Product discovery, cart, and checkout |
| Admin dashboard | React, TypeScript, Vite, TanStack Query | Shop, inventory, and order management |
| REST API | Node.js, Express, TypeScript, Drizzle | API endpoints, authorization, business rules, and database access |

## Architecture

The storefront and admin dashboard use the same API, while PostgreSQL stores persistent commerce data and Redis supports token revocation and refresh-session tracking.

```mermaid
flowchart LR
    Shop["Customer storefront<br/>Next.js"] -->|REST| API["REST API<br/>Express"]
    Admin["Admin dashboard<br/>React + Vite"] -->|REST| API
    API -->|Drizzle ORM| DB[("PostgreSQL")]
    API -->|Refresh sessions and token revocation| Redis[("Upstash Redis")]
    API -->|Signed image uploads| Cloudinary["Cloudinary"]
```

The API separates HTTP routing, request handling, business rules, and database operations. This makes it easier to apply shared authentication, authorization, and validation before protected business operations run.

## Features

### Customer storefront

- Browse and search products and categories.
- Filter and sort the catalog, and view product variants.
- Keep the shopping cart in browser storage.
- Place orders with contact and delivery details.
- Pay on delivery.
- View product availability by color and size.

### Admin dashboard

- Manage products, categories, orders, coupons, shipping companies, shipping prices, wilayas, and communes.
- Manage product images, colors, sizes, and stock.
- Protect dashboard pages with authentication and permission guards.
- Restrict administrative actions according to the signed-in admin’s permissions.

### Admin roles

- **Super admins** can pass backend permission checks.
- **Admins with `full_access`** receive the same permission bypass.
- Other admins need the specific permission required for an action, such as `product_add` or `order_read`.
- Admin account management requires super-admin access or `full_access`.

## Engineering decisions

### Authentication and session revocation

Admin login verifies the username and bcrypt password hash. The API returns a short-lived access token and sets a refresh token in an HTTP-only cookie. Refresh tokens are tracked in Redis and rotated when refreshed; logout revokes the refresh session and blocks the current access token until it expires.

This allows access tokens to remain short-lived while giving the server a way to invalidate sessions before their natural expiry.

### Authorization at the API boundary

Authentication establishes the admin’s identity; authorization checks whether that admin may perform the requested action. Protected operations use permission checks in the API, rather than relying only on hidden or disabled dashboard controls.

A super admin or an admin granted `full_access` can bypass individual permission checks. Other admins require the matching resource permission.

### Transactional writes

Checkout updates inventory and creates an order as one database transaction. Related product and order operations also use transactions so a failure does not leave related records in a partially updated state.

If inventory is insufficient during checkout, the transaction rolls back and the order is not created.

### Concurrency-safe inventory

A conditional database update decrements stock only when enough units remain. If the requested quantity is no longer available, the update fails and the surrounding order transaction rolls back.

Order status changes lock the order row and reject already canceled or returned orders. This prevents concurrent status updates from restoring inventory more than once.

### Server-calculated order totals

The API calculates totals using current product prices, applicable promo prices, coupon rules, and shipping prices. It does not trust a total supplied by the browser.

The API also checks that the selected commune belongs to the selected wilaya, shipping options are active, and requested product variants exist. Coupon discounts apply to the product subtotal before shipping is added.

### Efficient product queries

Product colors are fetched in a batch for the products on a page instead of querying separately for each product. This avoids an N+1 query pattern as the catalog grows.

### Validation and error handling

Zod validates request bodies, IDs, and query parameters before requests reach business logic. For example, checkout validates the phone number and requires at least one product.

A shared error handler logs errors, returns appropriate client errors for 4xx responses, and avoids exposing internal details in generic 500 responses.

### Frontend data responsibilities

The storefront uses Next.js server components and caching for product and category data, while stock requests use a no-store policy. The admin dashboard uses TanStack Query for server reads and mutations, separating cached API data from local UI state.

### Docker image design

The API uses a multi-stage Docker build to separate build dependencies, production dependencies, migration tooling, and the runtime image. The storefront uses Next.js standalone output, and the admin dashboard is served with Nginx.

## Security and access control

- Admin routes authenticate requests and check the required permission before protected operations.
- Access tokens are short-lived. Refresh tokens are rotated, tracked in Redis, and revoked on logout.
- Refresh cookies are HTTP-only, use `SameSite=Strict`, and are secure in production.
- Helmet is enabled, `x-powered-by` is disabled, and JSON request bodies are limited to 1 MB.
- Credentialed CORS is configured for the local storefront and admin origins.
- Global API rate limiting allows 100 requests per 15 minutes; upload-token requests have a separate limit of 10 per 15 minutes.
- Upload signing credentials remain on the server; the browser receives signed upload details for Cloudinary.
- Rate limiting is configured separately and does not depend on Redis.

## Database

PostgreSQL stores the application’s persistent data. Drizzle provides the database schema and query layer.

The database has 11 tables: `admins`, `categories`, `products`, `product_colors`, `product_stock`, `wilayas`, `communes`, `shipping_companies`, `shipping_prices`, `coupons`, and `orders`.

```mermaid
erDiagram
    categories ||--o{ products : contains
    products ||--o{ product_colors : has
    products ||--o{ product_stock : tracks
    product_colors ||--o{ product_stock : identifies
    wilayas ||--o{ communes : contains
    wilayas ||--o{ shipping_prices : has
    shipping_companies ||--o{ shipping_prices : offers
    wilayas ||--o{ orders : receives
    communes ||--o{ orders : delivers_to
    shipping_companies ||--o{ orders : handles
```

### Data integrity

- Admin usernames and coupon codes are unique.
- Product colors are unique by product and color hex, and by product and color name.
- Stock is unique by product, color, and size.
- Shipping prices are unique by shipping company and wilaya.
- Orders reference their wilaya, commune, and shipping company.
- Database checks reject negative prices, stock, and order totals.
- Promo prices cannot exceed regular prices, and order items must be a non-empty JSON array.
- Wilaya codes are stored as text to preserve leading zeroes, such as `01`.
- Order line items are stored as JSONB snapshots rather than product foreign keys. The schema does not store a coupon-to-order relation.

## API overview

The table lists representative routes; the API also provides additional CRUD operations for its resources.

| Resource | Method | Route | Access | Purpose |
|---|---|---|---|---|
| Auth | `POST` | `/api/auth/login` | Public | Sign in an admin |
| Auth | `POST` | `/api/auth/refresh-token` | Refresh cookie required | Rotate and issue tokens |
| Auth | `POST` | `/api/auth/logout` | Authenticated admin | Revoke the session |
| Auth | `GET` | `/api/auth/me` | Authenticated admin | Return the current admin profile |
| Products | `GET` | `/api/products` | Public | Search, filter, sort, and paginate products |
| Products | `GET` | `/api/products/:id` | Public | Read a product |
| Products | `GET` | `/api/products/:id/stock` | Public | Read product stock variants |
| Products | `POST` | `/api/products` | Admin: `product_add` | Create a product |
| Products | `PUT` | `/api/products/:id` | Admin: `product_update` | Update a product |
| Products | `DELETE` | `/api/products/:id` | Admin: `product_delete` | Soft-delete a product |
| Categories | `GET` | `/api/categories` | Public | List categories |
| Categories | `POST` | `/api/categories` | Admin: `category_add` | Create a category |
| Orders | `POST` | `/api/orders` | Public | Place an order |
| Orders | `GET` | `/api/orders` | Admin: `order_read` | Search and filter orders |
| Orders | `PATCH` | `/api/orders/:id/status` | Admin: `order_update` | Change order status |
| Orders | `DELETE` | `/api/orders/:id` | Admin: `order_delete` | Soft-delete an order |
| Coupons | `GET` | `/api/coupons/validate?code=...` | Public | Validate a coupon code |
| Coupons | `POST` | `/api/coupons` | Admin: `coupon_add` | Create a coupon |
| Shipping | `GET` | `/api/shipping/companies` | Public | List shipping companies |
| Shipping | `GET` | `/api/shipping/prices/lookup` | Public | Look up shipping by company and wilaya |
| Shipping | `POST` | `/api/shipping/prices` | Admin: `shipping_add` | Add a shipping price |
| Admins | `GET` | `/api/admins` | Super admin or `full_access` | List admin accounts |

## Getting started

### Prerequisites

- Node.js 24 or newer and npm.
- PostgreSQL.
- Upstash Redis REST credentials.
- Cloudinary credentials for product image management.
- Docker and Docker Compose if using the container setup.

The Compose configuration does not start PostgreSQL, Redis, or Cloudinary. Configure those external services before running the API.

### Configure environment variables

Provide the following values to the applications. Examples are placeholders only; replace them with your own local or hosted service values.

| Variable | Purpose | Example or guidance |
|---|---|---|
| `PORT` | API port; defaults to `5000` | `5000` |
| `NODE_ENV` | Runtime environment | `development` |
| `CLIENT_ORIGIN` | Client origin used by the API | `http://localhost:3000` |
| `DATABASE_URL` | PostgreSQL connection for API requests | Your PostgreSQL connection string |
| `DATABASE_URL_UNPOOLED` | Direct PostgreSQL connection for migrations | Your direct connection string |
| `JWT_ACCESS_SECRET` | Access-token signing secret | Generate a unique secret of at least 32 characters |
| `JWT_REFRESH_SECRET` | Refresh-token signing secret | Generate a different secret of at least 32 characters |
| `JWT_ACCESS_EXPIRES_IN` | Access-token lifetime; defaults to `15m` | `15m` |
| `JWT_REFRESH_EXPIRES_IN` | Refresh-token lifetime; defaults to `7d` | `7d` |
| `UPSTASH_REDIS_REST_URL` | Upstash Redis REST URL | Your Upstash URL |
| `UPSTASH_REDIS_REST_TOKEN` | Upstash Redis REST token | Your Upstash token |
| `CLOUDINARY_URL` | Cloudinary connection URL | Your Cloudinary URL |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name | Your cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key | Your API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret | Your API secret |
| `NEXT_PUBLIC_API_URL` | Storefront API origin; also used at build time | `http://localhost:5000` |
| `API_INTERNAL_URL` | API origin used by the storefront in Compose | `http://api:5000` |
| `VITE_API_URL` | Admin API base URL, including `/api` | `http://localhost:5000/api` |

Never commit real credentials. Do not put secrets in `NEXT_PUBLIC_*` or `VITE_*` variables, because frontend variables can be exposed to browsers.

### Run locally

Install dependencies and start each application in its own terminal, from that application’s project root.

**API**

```bash
npm ci
npm run dev
```

**Customer storefront**

```bash
npm ci
npm run dev
```

**Admin dashboard**

```bash
npm ci
npm run dev
```

The API uses port `5000`, the storefront uses port `3000`, and the admin dashboard uses port `5174` by default. Apply the Drizzle migrations to your configured database before using the API.

## Run with Docker

Docker Compose starts the API, storefront, and admin dashboard. PostgreSQL and Redis must be provided separately.

From the project root:

```bash
docker compose up --build
```

The local services use these ports:

- API: `5000`
- Customer storefront: `3000`
- Admin dashboard: `5174`

To run the optional migration service:

```bash
docker compose --profile tools run --rm migrate
```

The migration command changes the configured database schema. Confirm the database connection before running it.

## CI/CD and deployment

GitHub Actions provides continuous integration and container image publishing:

- Pull requests and pushes to `main` run app-specific workflows when relevant application or workflow files change.
- Workflows install dependencies, run lint when a lint script is available, build the applications, and invoke `npm test --if-present`.
- CI builds Docker images but does not publish them.
- A separate workflow publishes API, storefront, admin, and migration images to GitHub Container Registry on pushes to `main`.
- Publishing images is **not the same as deploying the running services**. The production Compose configuration uses the published `latest` images; deployment of the services must be handled separately.

### Testing status

The supplied project information indicates that no test files or test scripts are currently present. CI uses `npm test --if-present`, so it does not currently run an automated test suite. The existing CI checks focus on dependency installation, available linting, and production builds.

## Screenshots

<!-- Add screenshots of the storefront, checkout, and admin dashboard here when available. -->

## Author

**Maya**
