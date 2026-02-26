<p align="center">
  <img src="https://img.shields.io/badge/status-active-brightgreen?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E" alt="JavaScript" />
  <img src="https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
</p>

# 🛒 ShopEase — Full-Stack E-Commerce Web Application

> A feature-rich, multi-page e-commerce platform built from scratch with **HTML, CSS, and Vanilla JavaScript** on the frontend and a **Node.js + Express + MongoDB Atlas** REST API on the backend. Designed to demonstrate real-world web development skills including CRUD operations, client-side state management, RESTful architecture, and responsive UI design.

---

## 📋 Table of Contents

- [Project Description](#-project-description)
- [Key Features](#-key-features)
- [Technologies Used](#-technologies-used)
- [Architecture Overview](#-architecture-overview)
- [Folder Structure](#-folder-structure)
- [How It Works — Technical Deep Dive](#-how-it-works--technical-deep-dive)
- [Setup Instructions](#-setup-instructions)
- [How to Run Locally](#-how-to-run-locally)
- [Deploying on GitHub Pages](#-deploying-on-github-pages)
- [Screenshots](#-screenshots)
- [Future Improvements](#-future-improvements)
- [Learning Outcomes](#-learning-outcomes)
- [Resume-Ready Summary](#-resume-ready-summary)
- [License](#-license)
- [Contact](#-contact)

---

## 📖 Project Description

**ShopEase** is a complete e-commerce web application that simulates a real-world online store. The project is split into two layers:

| Layer | Stack | Responsibility |
|-------|-------|----------------|
| **Frontend** | HTML5, CSS3, Vanilla JS | Multi-page UI — product browsing, cart, checkout, order tracking, admin dashboard |
| **Backend** | Node.js, Express.js, MongoDB Atlas | RESTful API — product & order CRUD, data persistence, static file serving |

The frontend communicates with the backend via the **Fetch API**, while the shopping cart is persisted in **localStorage** to survive page reloads without requiring user authentication. The admin dashboard provides a complete product and order management interface with real-time statistics.

This project is ideal for demonstrating end-to-end web development competence — from database schema design and API routing to dynamic DOM rendering and responsive CSS layouts — all **without relying on any frontend framework**.

---

## ✨ Key Features

### 🛍️ Customer-Facing Features
| Feature | Description |
|---------|-------------|
| **Homepage with Hero Section** | Gradient hero banner, category cards, and dynamically loaded featured products |
| **Product Catalog with Filtering** | Browse all products with real-time **search**, **category filtering**, and **sorting** (price, name, date) |
| **URL-Based Category Navigation** | Category links pass query params (`?category=Electronics`) for deep-link filtering |
| **Shopping Cart** | Add/remove items, adjust quantities, view subtotal, shipping cost calculation, and order total |
| **Smart Shipping Logic** | Free delivery on orders above ₹500; ₹50 flat-rate otherwise |
| **Checkout Flow** | Multi-section form — personal info, delivery address, payment method selection |
| **Order Tracking** | View all past orders with status badges (Pending, Processing, Shipped, Delivered, Cancelled) |
| **Order Cancellation** | Customers can cancel their orders directly from the orders page |
| **Stock Awareness** | Low-stock warnings and out-of-stock indicators on product cards |

### ⚙️ Admin Dashboard Features
| Feature | Description |
|---------|-------------|
| **Dashboard Statistics** | Real-time cards for total products, total orders, total revenue, and pending orders |
| **Product Management** | Full CRUD — add, edit, and delete products via modal forms |
| **Order Management** | View all orders, update status (Pending → Delivered), and delete orders |
| **Tab Navigation** | Switch between Products and Orders views within the admin panel |

### 🎨 UI/UX Highlights
- **Responsive grid layouts** with CSS Grid and `auto-fit` / `auto-fill`
- **Sticky navigation** with gradient background
- **Hover animations** and smooth transitions on cards and buttons
- **Consistent design system** — color palette, button variants, spacing tokens
- **Payment method selection** with custom radio button cards
- **Empty state illustrations** with call-to-action fallbacks

---

## 🛠️ Technologies Used

| Category | Technology | Purpose |
|----------|------------|---------|
| **Markup** | HTML5 | Semantic page structure, forms, and accessibility |
| **Styling** | CSS3 | Responsive layouts via CSS Grid & Flexbox, transitions, gradients, sticky positioning |
| **Logic** | Vanilla JavaScript (ES6+) | DOM manipulation, Fetch API, `async/await`, localStorage, template literals |
| **Runtime** | Node.js | Server-side JavaScript execution |
| **Framework** | Express.js | HTTP server, routing, middleware, static file serving |
| **Database** | MongoDB Atlas | Cloud-hosted NoSQL database for products and orders |
| **ODM** | Mongoose | Schema definitions, model validation, database queries |
| **Middleware** | CORS | Cross-Origin Resource Sharing for API access |
| **Dev Tooling** | Nodemon | Hot-reload during development |

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                     CLIENT (Browser)                     │
│                                                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐  │
│  │index.html│  │products  │  │cart.html  │  │checkout│  │
│  │(Home)    │  │.html     │  │          │  │.html   │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └───┬────┘  │
│       │              │             │             │       │
│       └──────────────┴──────┬──────┴─────────────┘       │
│                             │                            │
│                      ┌──────┴──────┐                     │
│                      │  script.js  │                     │
│                      │  (Shared)   │                     │
│                      └──────┬──────┘                     │
│                             │                            │
│              ┌──────────────┼──────────────┐             │
│              │              │              │             │
│         localStorage   Fetch API     DOM Updates         │
│         (Cart State)   (REST Calls)  (Template Literals) │
│                             │                            │
└─────────────────────────────┼────────────────────────────┘
                              │  HTTP (JSON)
                              ▼
┌─────────────────────────────────────────────────────────┐
│                   SERVER (Node.js + Express)             │
│                                                         │
│  ┌─────────────────────────────────────────────┐        │
│  │              server.js                       │        │
│  │  ┌──────────────┐  ┌──────────────────────┐ │        │
│  │  │ Product CRUD │  │ Order CRUD           │ │        │
│  │  │ POST/GET/    │  │ POST/GET/PUT/DELETE  │ │        │
│  │  │ PUT/DELETE   │  │ /api/orders          │ │        │
│  │  │ /api/products│  └──────────────────────┘ │        │
│  │  └──────────────┘                           │        │
│  └──────────────────────────┬──────────────────┘        │
│                             │  Mongoose ODM              │
│                             ▼                            │
│               ┌──────────────────────┐                   │
│               │    MongoDB Atlas     │                   │
│               │  ┌────────────────┐  │                   │
│               │  │ products       │  │                   │
│               │  │ orders         │  │                   │
│               │  └────────────────┘  │                   │
│               └──────────────────────┘                   │
└─────────────────────────────────────────────────────────┘
```

---

## 📁 Folder Structure

```
ecommerce-website/
│
├── index.html                 # 🏠 Homepage — hero, categories, featured products
├── server.js                  # ⚙️  Express server — API routes, MongoDB connection
├── package.json               # 📦 Project metadata and dependencies
├── package-lock.json          # 🔒 Dependency lock file
├── README.md                  # 📄 Project documentation (this file)
│
├── assets/                    # 🎨 Static assets
│   ├── css/
│   │   └── style.css          #    Global stylesheet — all layouts, components, themes
│   ├── js/
│   │   └── script.js          #    Shared JavaScript — cart logic, API config, utilities
│   └── images/                #    Image assets (product images, icons, etc.)
│
├── pages/                     # 📄 Application pages
│   ├── products.html          #    Product catalog with search, filter, and sort
│   ├── cart.html              #    Shopping cart with quantity controls and summary
│   ├── checkout.html          #    Checkout form with payment method selection
│   ├── orders.html            #    Order history and tracking
│   ├── about.html             #    About us page — mission, vision, contact info
│   └── admin.html             #    Admin dashboard — product & order management
│
└── node_modules/              # 📚 Installed npm dependencies (git-ignored)
```

---

## 🔍 How It Works — Technical Deep Dive

### 1. Shared JavaScript Module (`script.js`)

The global script loaded on every page establishes:

- **`API_URL`** — Base URL constant for all Fetch API calls (`http://localhost:3000/api`).
- **Cart State Management** — Three core functions manage the cart via `localStorage`:
  - `getCart()` — Reads and parses the cart array from `localStorage`.
  - `saveCart(cart)` — Serializes and persists the cart array.
  - `addToCart(id, name, price)` — Finds existing items by `id` and increments quantity, or pushes a new entry. Updates the cart badge and saves.
- **`updateCartCount()`** — Uses `Array.reduce()` to sum item quantities and writes the total into the nav badge (`#cartCount`).
- **Modal Management** — Utility to show/hide modals by toggling the `.active` CSS class.

### 2. Product Catalog (`products.html`)

- On page load, `loadProducts()` fetches all products from `GET /api/products`.
- URL query parameters are parsed using `URLSearchParams` to auto-select a category filter.
- `filterProducts()` runs a **pipeline**: category filter → text search (case-insensitive `includes()`) → sort (alphabetical via `localeCompare()`, price via numeric comparison, date via `Date` constructor).
- `displayProducts()` renders filtered results into `.products-grid` using `Array.map()` and template literals, with conditional rendering for stock warnings.

### 3. Shopping Cart (`cart.html`)

- `displayCart()` reads the cart from `localStorage` and renders each item with quantity controls and a remove button.
- `updateQuantity(index, change)` adjusts quantities; items with quantity ≤ 0 are removed via `Array.splice()`.
- **Order Summary** recalculates subtotal (`reduce()`), applies shipping logic (free above ₹500), and updates the DOM.
- `goToCheckout()` validates the cart is non-empty before redirecting.

### 4. Checkout (`checkout.html`)

- `displayOrderSummary()` renders the cart alongside the checkout form; redirects to cart if empty.
- `placeOrder(event)` prevents default form submission, collects form values, constructs an order payload, and sends it via `POST /api/orders`.
- On success, the cart is cleared from `localStorage`, the badge is updated, and the user is redirected to the orders page.

### 5. Order Tracking (`orders.html`)

- `loadOrders()` fetches all orders from `GET /api/orders` and renders them with status badges and date formatting (`toLocaleDateString('en-IN')`).
- `cancelOrder(id)` sends a `DELETE /api/orders/:id` request with a `confirm()` guard.

### 6. Admin Dashboard (`admin.html`)

- `loadDashboard()` orchestrates parallel data fetching using `Promise.all()` for stats, products, and orders.
- **Statistics** — Computes total products, total orders, total revenue (`reduce()`), and filters for pending orders.
- **Tab System** — Toggles between Products and Orders by managing `.active` class on both buttons and corresponding containers.
- **Product CRUD** — Add via modal (POST), edit by pre-filling modal fields (PUT), delete with confirmation (DELETE).
- **Order Status Management** — Dropdown on each order card fires `updateOrderStatus(id, status)` via PUT request.

### 7. Backend API (`server.js`)

- Express.js server with CORS, JSON body parsing, and static file serving.
- **Mongoose Schemas** — `Product` (name, description, price, category, image, stock) and `Order` (customerName, email, phone, address, items array, totalAmount, status).
- **RESTful Endpoints**:
  - `POST/GET/GET:id/PUT/DELETE` for `/api/products`
  - `POST/GET/GET:id/PUT/DELETE` for `/api/orders`
- Catch-all route serves `index.html` for SPA-like behavior.

---

## ⚡ Setup Instructions

### Prerequisites

| Tool | Minimum Version | Installation |
|------|-----------------|--------------|
| **Node.js** | v16+ | [Download](https://nodejs.org/) |
| **npm** | v8+ | Included with Node.js |
| **Git** | v2.30+ | [Download](https://git-scm.com/) |
| **MongoDB Atlas** | Cloud (Free Tier) | [Sign up](https://www.mongodb.com/cloud/atlas) |

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-username/ecommerce-website.git

# 2. Navigate to the project directory
cd ecommerce-website

# 3. Install dependencies
npm install
```

### Environment Configuration

> **Important:** Before running the application, update the MongoDB connection string in `server.js` with your own credentials:

```javascript
// server.js — Line 14
const MONGODB_URI = 'mongodb+srv://<username>:<password>@<cluster>.mongodb.net/myEcommerceDB?retryWrites=true&w=majority';
```

Replace `<username>`, `<password>`, and `<cluster>` with your MongoDB Atlas credentials.

---

## 🚀 How to Run Locally

### Development Mode (with auto-reload)

```bash
npm run dev
```

### Production Mode

```bash
npm start
```

The server starts on **http://localhost:3000** by default.

| Page | URL |
|------|-----|
| Home | `http://localhost:3000/` |
| Products | `http://localhost:3000/products.html` |
| Cart | `http://localhost:3000/cart.html` |
| Checkout | `http://localhost:3000/checkout.html` |
| Orders | `http://localhost:3000/orders.html` |
| About | `http://localhost:3000/about.html` |
| Admin | `http://localhost:3000/admin.html` |

---

## 🌐 Deploying on GitHub Pages

> **Note:** GitHub Pages only serves static files. The backend API will not work on GitHub Pages. For a full deployment, consider platforms like **Render**, **Railway**, or **Vercel** for the server, and update `API_URL` accordingly.

### Static Frontend Deployment (GitHub Pages)

1. **Push your code to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit — ShopEase e-commerce website"
   git branch -M main
   git remote add origin https://github.com/your-username/ecommerce-website.git
   git push -u origin main
   ```

2. **Enable GitHub Pages:**
   - Go to your repository on GitHub
   - Navigate to **Settings → Pages**
   - Under **Source**, select `main` branch and `/` (root) folder
   - Click **Save**

3. **Access your live site:**
   ```
   https://your-username.github.io/ecommerce-website/
   ```

### Full-Stack Deployment (Recommended)

For full functionality including the API:

| Component | Platform | Guide |
|-----------|----------|-------|
| **Backend** | Render / Railway | Deploy `server.js` as a Web Service |
| **Database** | MongoDB Atlas | Already cloud-hosted |
| **Frontend** | GitHub Pages / Netlify | Serve static HTML/CSS/JS |

After deploying the backend, update `API_URL` in `script.js`:
```javascript
const API_URL = 'https://your-backend-url.onrender.com/api';
```

---

## 📸 Screenshots

> Add your screenshots here to showcase the application:

| Page | Screenshot |
|------|------------|
| **Homepage** | _Add screenshot_ |
| **Product Catalog** | _Add screenshot_ |
| **Shopping Cart** | _Add screenshot_ |
| **Checkout** | _Add screenshot_ |
| **Order Tracking** | _Add screenshot_ |
| **Admin Dashboard** | _Add screenshot_ |

---

## 🔮 Future Improvements

| Priority | Feature | Description |
|----------|---------|-------------|
| 🔴 High | **User Authentication** | Implement JWT-based login/register with protected routes and personalized order history |
| 🔴 High | **Environment Variables** | Move MongoDB URI and secrets to `.env` with `dotenv` |
| 🟠 Medium | **Payment Gateway Integration** | Integrate Razorpay or Stripe for real payment processing |
| 🟠 Medium | **Product Image Upload** | Replace URL input with file upload using Multer + Cloudinary |
| 🟠 Medium | **Pagination** | Server-side pagination for products and orders to handle large datasets |
| 🟡 Low | **Wishlist** | Allow users to save favorite items for later |
| 🟡 Low | **Product Reviews & Ratings** | Star rating system with user-submitted reviews |
| 🟡 Low | **Email Notifications** | Order confirmation and status update emails via Nodemailer |
| 🟢 Enhancement | **PWA Support** | Service worker and manifest for offline capability and install-to-homescreen |
| 🟢 Enhancement | **Dark Mode** | Theme toggle with CSS custom properties |
| 🟢 Enhancement | **Accessibility Audit** | ARIA labels, keyboard navigation, screen reader optimization |

---

## 🎓 Learning Outcomes

Through building this project, the following skills were developed and demonstrated:

- **Multi-Page Architecture** — Structuring a website with shared scripts and styles across multiple HTML pages without a bundler or framework.
- **RESTful API Design** — Building a complete CRUD API with Express.js following REST conventions (proper HTTP methods, status codes, JSON responses).
- **Database Schema Design** — Defining Mongoose schemas with field validation, default values, and referenced documents.
- **Client-Side State Management** — Using `localStorage` as a lightweight, persistent data store for cart state across page navigation.
- **Asynchronous JavaScript** — Leveraging `async/await` with the Fetch API for clean, readable HTTP request handling.
- **Dynamic DOM Rendering** — Generating complex HTML structures using `Array.map()`, template literals, and `innerHTML` injection.
- **CSS Layout Mastery** — Building responsive layouts with CSS Grid (`auto-fit`, `minmax()`), Flexbox, and sticky positioning.
- **Form Handling** — Multi-section form validation, data collection, and programmatic submission prevention.
- **UI/UX Design Principles** — Consistent component design (buttons, cards, badges), hover states, empty state messaging, and visual feedback.
- **Deployment Understanding** — Knowledge of static hosting (GitHub Pages) vs. full-stack deployment (Render, Railway).

---

## 📝 Resume-Ready Summary

> **ShopEase — Full-Stack E-Commerce Web Application**
>
> Developed a multi-page e-commerce platform featuring a dynamic product catalog with search, filter, and sort; a localStorage-powered shopping cart with real-time quantity management; a multi-step checkout flow with form validation; order tracking with status management; and a full admin dashboard with analytics and product/order CRUD. Built the frontend from scratch with HTML5, CSS3 (Grid/Flexbox), and Vanilla JavaScript (ES6+ async/await, Fetch API, template literals) and the backend with Node.js, Express.js, and MongoDB Atlas (Mongoose ODM). Demonstrates proficiency in RESTful API design, client-side state management, responsive UI development, and end-to-end full-stack architecture without reliance on frontend frameworks.

---

## 📬 Contact

| Channel | Details |
|---------|---------|
| **Author** | Your Name |
| **Email** | your.email@example.com |
| **GitHub** | [@your-username](https://github.com/your-username) |

---

<p align="center">
  <b>⭐ If you found this project helpful, please give it a star on GitHub! ⭐</b>
</p>

<p align="center">
  Made with ❤️ by <a href="https://github.com/your-username">Your Name</a>
</p>
