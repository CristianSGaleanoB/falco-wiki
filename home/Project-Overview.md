---
title: Project Overview
---
# QATU Marketplace - Current System Overview

---

## 1. Executive Summary

**Qatu** is an active digital e-commerce marketplace platform built to enable commercial transactions and real-time interaction between buyers and sellers. The platform currently includes product catalog management, seller onboarding and store administration, customer reviews and ratings, user moderation, and direct real-time chat between buyers and sellers regarding specific products.

The codebase is split into three independent Git repositories within the workspace:

```
Administración de Sistemas/
├── backend/                  # RESTful API (Node.js 20, Express 5, Clean Architecture)
├── frontend/                 # Client Web SPA (Vanilla JS ES Modules, Custom MVVM, Vite 7)
└── infrastructure/           # Docker Compose Blue-Green topology, Nginx Gateway & Ansible
```

---

## 2. Current High-Level System Architecture

The current production topology relies on a **Docker-based Blue-Green deployment architecture** orchestrated by Ansible and fronted by an Nginx reverse proxy:

```mermaid
flowchart TD
    Client["Client Browser<br/>(SPA & WebSockets)"] -->|HTTP / HTTPS :80/:443| Nginx["Nginx Reverse Proxy & API Gateway<br/>(nginx-proxy)"]
    Client -.->|WebSocket :9001| Mosquitto["Mosquitto MQTT Broker<br/>(qatu-mqtt)"]

    subgraph Infrastructure ["Shared Infrastructure (docker-compose-shared.yml)"]
        Nginx
        Mosquitto
        SonarQube["SonarQube Community :9000"]
        PostgresSonar[("PostgreSQL 15 (Sonar DB)")]
        SonarQube --- PostgresSonar
    end

    subgraph BlueGreen ["Active Deployment (Upstream in conf.d/app.conf)"]
        direction TB
        subgraph Blue ["Environment BLUE"]
            FE_Blue["Frontend Blue :80<br/>(Nginx Alpine SPA)"]
            BE_Blue["Backend Blue :3000<br/>(Node.js Express)"]
        end
        subgraph Green ["Environment GREEN"]
            FE_Green["Frontend Green :80<br/>(Nginx Alpine SPA)"]
            BE_Green["Backend Green :3000<br/>(Node.js Express)"]
        end
    end

    Nginx -->|/ route| FE_Blue
    Nginx -->|/api route| BE_Blue
    BE_Blue -->|TCP :1883| Mosquitto
    BE_Blue -->|SQL| Database[("External PostgreSQL<br/>(Supabase / Dedicated)")]
    BE_Blue -->|IAM Auth| FirebaseAdmin["Firebase Admin SDK"]
    FE_Blue -->|Auth SDK| FirebaseWeb["Firebase Web Auth"]
```

---

## 3. Backend

The backend is a RESTful API built on **Node.js 20+** and **Express 5.1.0** utilizing native ECMAScript Modules (`"type": "module"`). It is engineered strictly following **Clean Architecture (Onion / Hexagonal)** principles.

### 3.1. Clean Architecture Layers

```mermaid
flowchart LR
    Interfaces["Interfaces<br/>(Routes, Controllers, Serializers, Middlewares)"] --> Application["Application<br/>(Use Cases & Repository Interfaces)"]
    Application --> Domain["Domain<br/>(Sequelize Models & Domain Errors)"]
    Infrastructure["Infrastructure<br/>(Database Connection & MQTT Service)"] --> Domain
    Interfaces --> Infrastructure
```

1. **Domain Layer (`src/domain/`):**
   - **Sequelize Models:** Data schemas and relationships (`User`, `Store`, `Category`, `Product`, `ProductImage`, `ProductRating`, `SellerRequest`, `Conversation`, `Message`, `AuditLog`).
   - **Domain Errors:** Standardized HTTP exceptions (`NotFoundError`, `AuthorizationError`, `ValidationError`, `ConflictError`).
2. **Application Layer (`src/application/`):**
   - **Repositories:** Abstract database access classes (`UserRepository`, `ProductRepository`, `StoreRepository`, `MessageRepository`, `AuditLogRepository`, etc.) isolating Sequelize queries from business rules.
   - **Use Cases:** Decoupled business actions executed via static `execute()` methods (e.g., `CreateUser`, `PublishProduct`, `SetUpStore`, `SendMessage`, `ReviewSellerRequest`, `SuspendUser`).
3. **Infrastructure Layer (`src/infrastructure/`):**
   - **Database (`database/index.js`):** Sequelize connection manager with support for connection pooling, SSL encryption, and schema separation (`public` or `qatu-database`).
   - **MQTT (`mqtt/mqttService.js`):** Singleton client managing connection, auto-reconnection, and message publication to the Mosquitto broker over TCP (port 1883).
4. **Interfaces Layer (`src/interfaces/`):**
   - **Routers & Controllers:** Modular routing mounted on `/api`:
     - `/api/products`: Product catalog, creation, update, deletion, search, and ratings.
     - `/api/categories`: Category taxonomy management.
     - `/api/stores`: Merchant store profiles and setup.
     - `/api/users`: User profile endpoints.
     - `/api/seller-requests`: Applications to become a verified merchant.
     - `/api/admin/users`: User management, status toggles (activation/suspension), and audit logs.
     - `/api/conversations`: Buyer-seller chat threads and message history.
     - `/api/christmas`: Seasonal demo endpoint.
     - `/uploads`: Static delivery of uploaded product media.
   - **JSON:API Serializers:** Transforms domain models into standardized **JSON:API v1.0** payloads using `jsonapi-serializer`.
   - **Middlewares:**
     - `auth.middleware.js`: Firebase token decoding and local DB user hydration.
     - `role.middleware.js`: Role-based access control (`admin`, `seller`, `buyer`).
     - `validator.middleware.js`: Request payload validation powered by **Joi 18**.
     - `jsonapi.middleware.js`: Deserialization of incoming JSON:API request bodies.

### 3.2. Current Backend Dependencies
- **Core:** `express` (^5.1.0), `dotenv` (^17.2.3), `cors` (^2.8.5), `helmet` (^8.1.0), `morgan` (^1.10.1).
- **Database:** `sequelize` (^6.37.7), `pg` (^8.16.3).
- **Authentication & Security:** `firebase-admin` (^13.6.0), `jsonwebtoken` (^9.0.2), `bcryptjs` (^3.0.2).
- **Validation & Serialization:** `joi` (^18.0.1), `jsonapi-serializer` (^3.6.9).
- **Real-Time & Uploads:** `mqtt` (^5.14.1), `multer` (^2.0.2).
- **Testing:** `jest` (^29.7.0), `supertest` (^7.1.4).

---

## 4. Frontend

The frontend is a lightweight Single Page Application (SPA) developed in **modern Vanilla JavaScript (ES Modules)** bundled using **Vite 7**. It avoids external UI framework overhead by implementing a custom reactive **Model-View-ViewModel (MVVM)** framework.

### 4.1. Custom MVVM Architecture

```mermaid
flowchart TD
    subgraph MVVM ["Frontend MVVM Architecture"]
        View["View (HTML Template + CSS + DOM Events)<br/>e.g., HomeView, ProductDetailView"]
        ViewModel["ViewModel (Reactive State & Commands)<br/>e.g., HomeViewModel, LoginViewModel"]
        Model["Services & Models (API & MQTT)<br/>e.g., apiClient, AuthService, MQTTService"]
        
        View -->|Binds events via data-command| ViewModel
        ViewModel -->|Updates state & notifies observers| View
        ViewModel -->|Calls asynchronous operations| Model
        Model -->|Returns data| ViewModel
    end
```

1. **`core/Router.js`:**
   - HTML5 History API client-side router (`pushState`, `popstate`).
   - Dynamic parameter matching (e.g., `/products/:id`, `/products/:id/edit`).
   - Route Protection & Guards:
     - `protectedRoutes`: Requires authenticated user (`/setup-store`, `/publish-product`, `/profile`).
     - `adminRoutes`: Requires `user.role === 'admin'` (`/dashboard`, `/admin/users`).
2. **`core/View.js`:**
   - Base class managing dynamic template rendering, data binding, and DOM event dispatching via `data-command` and `data-event` attributes.
3. **`core/ViewModel.js`:**
   - State management container implementing the **Observer** (`subscribe`, `notify`, `setState`) and **Command** patterns (`registerCommand`, `executeCommand`).
4. **`core/InactivityManager.js`:**
   - Tracks client activity and initiates automatic logout on prolonged inactivity.

### 4.2. Application Pages & Views
- **Public & Catalog:** `HomeView`, `ProductDetailView`, `SearchView`, `ComponentDemoView`, `ChristmasView`.
- **Merchant Features:** `PublishProductView`, `EditProductView`, `SetUpStoreView`.
- **User & Auth:** `LoginView`, `RegisterView`, `UserProfileView`, `EditProfileModal`.
- **Administration:** `DashboardView`, `UserManagementView`.
- **Real-Time Communication:** `ChatView` (instant messaging via MQTT WebSocket).
- **Security:** `UnauthorizedView`, `NotFoundPage` (404).

### 4.3. Styling & Token Architecture
Styles are organized into a tokenized modular CSS design system:
- `tokens/`: Colors (`colors.css`), spacing (`spacing.css`), typography (`typography.css`), shadows (`shadows.css`), animations (`animations.css`).
- `base/`: Layout grids, CSS reset, base typography.
- `components/`: Button styles, form fields, and component-specific encapsulation.

---

## 5. Infrastructure & Deployment Subsystem (`infrastructure/`)

The infrastructure layer provisions and orchestrates local and production environments using **Docker Compose** and **Ansible**.

### 5.1. Blue-Green Zero-Downtime Deployment
The deployment model guarantees zero service interruption during updates:
- Two identical application stacks coexist:
  - **BLUE:** `backend-blue:3000` + `frontend-blue:80`
  - **GREEN:** `backend-green:3000` + `frontend-green:80`
- Shared bridge network: `qatu-net`.
- Traffic is dynamically routed by `nginx-proxy` via an included upstream configuration file: `/etc/nginx/conf.d/app.conf`.

### 5.2. Shared Services (`docker-compose-shared.yml`)
1. **`nginx-proxy`:**
   - Image: `nginx:alpine`
   - Ports: `80` (HTTP), `443` (HTTPS)
   - Virtual Hosts:
     - `qatu.localhost` / `dev.qatu.localhost`: Proxies `/` to `upstream frontend` and `/api` to `upstream backend`.
     - `sonar.qatu.localhost`: Proxies to SonarQube on port `9000`.
2. **`qatu-mqtt` (Eclipse Mosquitto):**
   - Image: `eclipse-mosquitto:latest`
   - Port `1883`: Native MQTT protocol over TCP (consumed by Backend).
   - Port `9001`: MQTT over WebSockets (consumed by Frontend browser clients).
3. **`sonarqube` & `postgres-sonar`:**
   - Images: `sonarqube:community` & `postgres:15`
   - Static code quality and security gate server.

### 5.3. Ansible Automation
- **`ansible/docker-engine-playbook.yml`:** Idempotent playbook to install Docker CE, `containerd`, and the Docker Compose plugin on Ubuntu servers without Snap dependencies.
- **`ansible/deploy-blue-green.yml`:**
  1. Inspects `nginx/conf.d/app.conf` to detect the currently active environment (`blue` or `green`).
  2. Selects the inactive target environment.
  3. Pulls the latest target images from the GitLab Container Registry.
  4. Starts target containers using `docker compose up -d --force-recreate`.
  5. Updates `app.conf` with new upstream definitions.
  6. Gracefully reloads Nginx (`docker exec nginx-proxy nginx -s reload`).
  7. Tears down the previous environment (`docker compose down`).

---

## 6. Current Domain Model & Entity Relationships

```mermaid
erDiagram
    USER ||--o{ STORE : owns
    USER ||--o{ SELLER_REQUEST : submits
    USER ||--o{ PRODUCT_RATING : rates
    STORE ||--o{ PRODUCT : contains
    CATEGORY ||--o{ PRODUCT : categorizes
    PRODUCT ||--o{ PRODUCT_IMAGE : has
    PRODUCT ||--o{ PRODUCT_RATING : receives
    USER ||--o{ CONVERSATION : participates_as_buyer
    USER ||--o{ CONVERSATION : participates_as_seller
    PRODUCT ||--o{ CONVERSATION : refers_to
    CONVERSATION ||--o{ MESSAGE : contains
    USER ||--o{ MESSAGE : sends
    USER ||--o{ AUDIT_LOG : generates
```

### Key Entities
| Entity | Key Attributes | Description |
|---|---|---|
| **User** | `id (UUID)`, `iamId (Firebase UID)`, `email`, `fullName`, `phone`, `role ('buyer'\|'seller'\|'admin')`, `isActive`, `emailVerified` | Central identity record linked to Firebase Auth. |
| **Store** | `id`, `sellerId`, `name`, `description`, `logoUrl`, `bannerUrl`, `isActive` | Storefront owned by a seller. |
| **Category** | `id`, `name`, `description`, `iconUrl`, `isActive` | Product taxonomy. |
| **Product** | `id`, `storeId`, `categoryId`, `name`, `description`, `price`, `stock`, `status` | Marketplace item listings. |
| **ProductImage** | `id`, `productId`, `imageUrl`, `isPrimary`, `order` | Uploaded product gallery media. |
| **ProductRating** | `id`, `productId`, `buyerId`, `rating (1-5)`, `comment` | Customer reviews and ratings. |
| **SellerRequest** | `id`, `userId`, `storeName`, `status ('pending'\|'approved'\|'rejected')` | Merchant application submitted by buyers. |
| **Conversation** | `id`, `buyerId`, `sellerId`, `productId` | Chat session between a buyer and seller. |
| **Message** | `id`, `conversationId`, `senderId`, `content`, `readAt` | Chat messages delivered via HTTP and MQTT. |
| **AuditLog** | `id`, `userId`, `action`, `resource`, `ipAddress`, `userAgent`, `details` | Security and moderation audit trail. |

---

## 7. Current CI/CD Pipelines

Each repository includes its own independent `.gitlab-ci.yml` pipeline configured with four baseline stages:

```mermaid
flowchart LR
    Check["check"] --> Build["build"] --> Test["test"] --> Deploy["deploy (manual/disabled)"]
```

- **`backend/.gitlab-ci.yml`:**
  - `check:backend`: Syntax verification (`find . -name '*.js' -exec node --check {} +`).
  - `build:backend`: Packaging dry-run (`npm pack --dry-run`).
  - `test:backend`: Automated test suite execution (`npm test` via Jest).
  - `deploy:backend`: Manual / disabled in baseline.
- **`frontend/.gitlab-ci.yml`:**
  - `check:frontend`: JavaScript syntax validation.
  - `build:frontend`: Vite production build producing `dist/` artifacts.
  - `test:frontend`: Unit tests with Jest & JSDOM.
  - `deploy:frontend`: Manual / disabled in baseline.
- **`infrastructure/.gitlab-ci.yml`:**
  - `check:ansible`: Playbook syntax checks (`ansible-playbook --syntax-check`).
  - `build:compose-plan`: Compose configuration linting (`docker compose config --quiet`).
  - `test:nginx-config`: Test Nginx configuration parsing inside container (`nginx -t`).
  - `deploy:infrastructure`: Manual / disabled in baseline.

---

## 8. Configuration & Environment Variables

### Backend Configuration
| Variable | Purpose |
|---|---|
| `PORT` | HTTP port for the Express application (`3000`). |
| `NODE_ENV` | Application environment (`development`, `production`, `test`). |
| `DB_HOST`, `DB_PORT` | PostgreSQL host and port (`5432`). |
| `DB_USER`, `DB_PASSWORD` | PostgreSQL credentials. |
| `DB_NAME`, `DB_SCHEMA` | Database name and schema (`public` or `qatu-database`). |
| `DB_SSL` | Enable SSL encryption for PostgreSQL (`true` for cloud DBs). |
| `JWT_SECRET` | Secret key for internal token operations. |
| `MQTT_BROKER_URL` | MQTT connection URI (e.g., `mqtt://localhost:1883` or `mqtt://qatu-mqtt:1883`). |
| `CORS_ORIGIN` | Allowed cross-origin domains. |
| `GOOGLE_SERVICE_ACCOUNT_JSON` | Firebase Admin SDK service account key. |

### Frontend Configuration
| Variable | Purpose |
|---|---|
| `VITE_FIREBASE_API_KEY` | Firebase Web API public key. |
| `VITE_FIREBASE_AUTH_DOMAIN` | Firebase authentication domain. |
| `VITE_FIREBASE_PROJECT_ID` | Firebase project ID. |
| `VITE_FIREBASE_STORAGE_BUCKET` | Firebase storage bucket. |
| `VITE_FIREBASE_MESSAGING_SENDER_ID`| Firebase messaging sender ID. |
| `VITE_FIREBASE_APP_ID` | Firebase Web App ID. |
| `VITE_FIREBASE_MEASUREMENT_ID` | Google Analytics / Firebase measurement ID. |

---

## 9. Current Local Execution Guide

### Running with Local Development Servers
```bash
# 1. Start shared local infrastructure (Mosquitto MQTT, Nginx, SonarQube)
cd infrastructure
docker compose -f infrastructure/docker-compose-shared.yml up -d

# 2. Start the Backend API
cd ../backend
npm install
npm run dev     # Serves on http://localhost:3000

# 3. Start the Frontend SPA
cd ../frontend
npm install
npm run dev     # Vite dev server running with /api proxy to :3000
```

### Running Test Suites
```bash
# Run backend Jest tests (ESM mode)
cd backend && npm test

# Run frontend Jest tests (JSDOM environment)
cd frontend && npm test
```

### Validating Infrastructure Manifests
```bash
cd infrastructure
# Validate Ansible playbooks
ansible-playbook --syntax-check -i ansible/inventory.ini ansible/deploy-blue-green.yml

# Validate Docker Compose definitions
docker compose -f infrastructure/docker-compose-shared.yml config --quiet
docker compose -f infrastructure/docker-compose-blue.yml config --quiet
docker compose -f infrastructure/docker-compose-green.yml config --quiet
```
