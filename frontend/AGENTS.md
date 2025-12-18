# Repository Guidelines

## Project Structure & Module Organization

- Root:
  - `src/` – React application source code (components, pages, context, styles, entry files)
  - `public/` – Static assets served as-is
  - `index.html` – Vite HTML entry
  - `package.json` – Scripts, dependencies
  - `vite.config.js` – Vite configuration
  - `tailwind.config.js`, `postcss.config.js` – Styling pipeline configs
  - `.eslintrc.cjs` – ESLint rules

Key subfolders:
- `src/components/` – Reusable UI components (Navbar, Footer, ProductItem, etc.)
- `src/pages/` – Route-level pages (Home, Collection, Product, Cart, etc.)
- `src/context/` – Global state via React Context (ShopContext)
- `src/assets/` – Images and asset registry (`assets.js`)

## Build, Test, and Development Commands

```bash
# Start development server (Vite, default port 5173 per vite.config.js)
npm run dev

# Production build
npm run build

# Preview production build locally
npm run preview

# Lint codebase (JS/JSX, zero warnings allowed)
npm run lint
```

## Coding Style & Naming Conventions

- Indentation: 2 spaces (follow existing code style)
- File naming: PascalCase for React components (e.g., `Navbar.jsx`, `ProductItem.jsx`), camelCase for utilities; page files are PascalCase under `src/pages/`
- Function/variable naming: camelCase (e.g., `addToCart`, `getCartAmount`)
- Linting: ESLint with React, React Hooks, and React Refresh plugins
  - Config: `.eslintrc.cjs`
  - Command: `npm run lint`

## Testing Guidelines

No explicit test framework or tests are present in the repository. If adding tests, colocate under `src/` or create `tests/` and document conventions in this file.

## Commit & Pull Request Guidelines

- Commit format: Not enforced by tooling; prefer clear, imperative messages (e.g., "Add ShopContext cart update API integration").
- PR process: Ensure `npm run lint` passes and app builds with `npm run build`. Include a brief description and screenshots for UI changes.
- Branch naming: Not specified; recommend feature/bugfix prefixes (e.g., `feat/cart-quantity-update`).

---

# Repository Tour

## 🎯 What This Repository Does

frontend is a React + Vite single-page application for an e-commerce front end that lists products, supports search/filtering, cart management, and order workflows while integrating with a backend via REST APIs.

Key responsibilities:
- Render product catalog with filtering, sorting, and detail pages
- Manage cart state, authentication token, and checkout flow
- Communicate with a backend service for products, cart, and order actions

---

## 🏗️ Architecture Overview

This is a client-side SPA built with React and Vite. Global application state (products, cart, auth token, search state) is managed via a React Context provider (ShopContext). Routing is handled by React Router. Styling uses Tailwind CSS processed via PostCSS. Notifications are handled with react-toastify. The app consumes a backend REST API whose base URL is provided via `VITE_BACKEND_URL`.

### System Context
```
User (Browser) → React SPA (this repo, Vite) → Backend REST API (VITE_BACKEND_URL)
                                     ↓
                              Local Storage (token)
```

### Key Components
- ShopContext (`src/context/ShopContext.jsx`) – Centralized state: products fetching, cart manipulation, auth token, search UI state, totals. Encapsulates all API calls (axios) to the backend.
- Routing Shell (`src/App.jsx`) – Defines routes, persistent layout (Navbar, Footer, SearchBar), and ToastContainer.
- Pages (`src/pages/*.jsx`) – Route targets implementing features: Home, Collection (filter/sort), Product (details & size selection), Cart, Login, PlaceOrder, Orders, Verify, etc.
- UI Components (`src/components/*.jsx`) – Navbar, Footer, ProductItem, Listings, etc.

### Data Flow
1. On mount, ShopContext fetches products from `GET {VITE_BACKEND_URL}/api/product/list` and stores them in state.
2. If a token exists in localStorage, ShopContext loads user cart via `POST /api/cart/get` and keeps it in `cartItems`.
3. User interactions (add to cart, update quantity) update local state and POST to `/api/cart/add` or `/api/cart/update` when token is present.
4. Pages/components select data from context: e.g., Collection filters/sorts products; Product reads product by `:productId` param and calls `addToCart`.

---

## 📁 Project Structure [Partial Directory Tree]

```
frontend/
├── src/
│   ├── App.jsx                 # Routes and layout shell
│   ├── main.jsx                # React/Vite entry, BrowserRouter, ShopContextProvider
│   ├── index.css               # Global styles (Tailwind directives)
│   ├── assets/                 # Images and assets registry
│   ├── components/             # Reusable UI components
│   ├── context/
│   │   └── ShopContext.jsx     # Global state & API calls
│   └── pages/                  # Route-level pages
├── public/                     # Static files
├── index.html                  # Vite HTML entry
├── vite.config.js              # Vite config (port 5173, React plugin)
├── tailwind.config.js          # Tailwind content scanning and theme
├── postcss.config.js           # PostCSS pipeline
├── .eslintrc.cjs               # ESLint configuration
└── package.json                # Scripts and dependencies
```

### Key Files to Know

| File | Purpose | When You'd Touch It |
|------|---------|---------------------|
| `src/main.jsx` | App bootstrap: BrowserRouter + ShopContextProvider | When altering providers or bootstrapping |
| `src/App.jsx` | Route map, global layout, toast container | Adding/removing routes or layout elements |
| `src/context/ShopContext.jsx` | Products/cart state, axios calls, token handling | Changing API endpoints, cart logic, or global state |
| `src/pages/Collection.jsx` | Filtering/sorting of catalog | Adjusting filter logic or sort types |
| `src/pages/Product.jsx` | Product details and add-to-cart with size | Modifying PDP behavior or size handling |
| `src/components/ProductItem.jsx` | Catalog item card | Changing product tile layout or links |
| `vite.config.js` | Dev server and build config | Changing dev port or Vite plugins |
| `tailwind.config.js` | Tailwind setup | Adding theme customizations |
| `package.json` | Scripts and deps | Adding libraries or scripts |

---

## 🔧 Technology Stack

### Core Technologies
- Language: JavaScript (ES2020+)
- Framework: React 18
- Build Tool/Dev Server: Vite 5 with `@vitejs/plugin-react`
- Router: `react-router-dom` v6
- Styling: Tailwind CSS 3 via PostCSS and Autoprefixer

### Key Libraries
- axios – HTTP client for backend API calls
- react-toastify – Toast notifications for UX feedback
- react-router-dom – SPA routing and URL params

### Development Tools
- ESLint – Linting with React and Hooks plugins (`npm run lint`)
- Tailwind + PostCSS – Utility-first CSS pipeline
- Vite – Fast dev server and production bundling

---

## 🌐 External Dependencies

- Backend REST API at `VITE_BACKEND_URL` used for:
  - `GET /api/product/list` – Load product catalog
  - `POST /api/cart/get` – Retrieve user cart
  - `POST /api/cart/add` – Add item to cart
  - `POST /api/cart/update` – Update cart item quantity

Availability and response formats are assumed by the context logic; adjust if backend contract changes.

### Environment Variables

```bash
# Required
VITE_BACKEND_URL=  # Base URL for API endpoints used by ShopContext
```

---

## 🔄 Common Workflows

### Product Browsing and Add to Cart
1. User navigates to `/collection` or `/product/:productId`.
2. Data pulled from ShopContext.products (fetched on app start).
3. On PDP, user selects a size and clicks Add to Cart → `addToCart` updates `cartItems` and POSTs to backend if authenticated.

Code path: `src/App.jsx` → `src/pages/Product.jsx` → `src/context/ShopContext.jsx`

### Catalog Filtering and Sorting
1. User applies category/subcategory or search.
2. `Collection.jsx` filters/sorts a local copy of products based on context `search` and UI selections.

Code path: `src/pages/Collection.jsx` → `src/context/ShopContext.jsx`

---

## 📈 Performance & Scale

- Network: Products are fetched once at mount; consider pagination or lazy loading for large catalogs.
- Re-renders: Filtering/sorting works on in-memory arrays; monitor for large product lists.

---

## 🚨 Things to Be Careful About

### 🔒 Security Considerations
- Token Handling: ShopContext reads `localStorage.token` and sends it as `headers: { token }`. Ensure HTTPS and secure backend validation.
- Input Validation: Size selection is required before add-to-cart; server-side must also validate.
- Environment: Do not hardcode backend URLs; use `VITE_BACKEND_URL` and environment-specific `.env` files.


Updated at: 2025-11-15
