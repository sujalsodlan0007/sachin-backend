# SRM Global Hub — Full Project Documentation

Document Version: 1.0
Date: 2026-08-06

---

## 1. Project Overview

SRM Global Hub is a B2B garment manufacturing and export website designed primarily for lead generation rather than e-commerce. The main goal of the platform is to convert visitors into business inquiries such as:

- Request for quotation
- Custom order inquiry
- Factory visit / meeting booking
- Distributor and dealer onboarding
- Private label and OEM/ODM consultation

The project has two major parts:

1. Frontend — a React + TypeScript + Vite marketing website for showcasing the company and collecting leads
2. Backend — a Node.js + Express + TypeScript API for capturing leads, supporting admin access, and serving content routes

---

## 2. Business Objective

SRM Global Hub targets:

- Boutiques
- Retailers
- Distributors
- Private label brands
- International buyers

The website acts as a digital sales and credibility platform for manufacturing services. It should make it easy for a prospect to:

- Learn about the company
- View products, collections, and factory capabilities
- See compliance and sustainability initiatives
- Submit an inquiry or request a quote
- Contact the business through WhatsApp or form submission

---

## 3. Technology Stack

### Frontend
- React 18
- TypeScript
- Vite
- React Router DOM
- Tailwind CSS
- Framer Motion
- React Icons
- Swiper
- Axios

### Backend
- Node.js
- Express.js
- TypeScript
- MongoDB + Mongoose
- Zod for validation
- JWT for admin authentication
- bcryptjs for password hashing
- express-rate-limit for spam protection
- nodemailer for email sending
- CORS + Helmet
- dotenv

### Development Tools
- TypeScript compiler
- Vite dev server
- MongoDB Memory Server for local testing
- npm

---

## 4. Project Architecture

The project follows a simple and practical layered architecture.

```text
User / Visitor
    │
    ▼
Frontend (React + Vite)
    │
    ├── Pages / Components / Layout
    │
    ▼
Backend API (Express + TypeScript)
    │
    ├── Routes
    ├── Controllers
    ├── Middleware
    ├── Models
    ├── Services
    │
    ▼
Database (MongoDB)
    │
    ▼
Email / Admin Notifications
```

### Frontend Flow
1. Visitor opens the website
2. They browse pages and products
3. They submit a form or quote request
4. Frontend sends data to backend API
5. Backend saves the lead and notifies the business

### Backend Flow
1. Backend validates the request
2. It sanitizes and stores the lead
3. It optionally sends email notifications
4. Admin can log in and view/update leads

---

## 5. Frontend Structure

```text
frontend/
├── index.html
├── package.json
├── postcss.config.js
├── tailwind.config.js
├── tsconfig.json
├── tsconfig.node.json
├── vite.config.ts
├── public/
├── src/
│   ├── App.tsx
│   ├── index.css
│   ├── main.tsx
│   ├── assets/
│   ├── components/
│   ├── data/
│   ├── hooks/
│   ├── layouts/
│   ├── pages/
│   ├── services/
│   ├── styles/
│   └── utils/
└── uploads/
```

### Frontend Responsibilities
- Present the brand and services
- Show factory, compliance, sustainability, and product pages
- Offer lead capture forms
- Provide a polished user experience for B2B buyers
- Prepare the system for real backend integration

### Main Frontend Entry Files
- [frontend/src/main.tsx](frontend/src/main.tsx)
- [frontend/src/App.tsx](frontend/src/App.tsx)
- [frontend/src/index.css](frontend/src/index.css)

### Main Frontend Pages
The project includes many pages such as:

- Home
- About
- Manufacturing
- Factory
- Compliance
- Gallery
- Testimonials
- Contact
- RequestQuotation
- NotFound

Additional pages are also present in the project folder for future expansion, including:

- Blog / Blogs
- Careers
- FAQ
- Login / Register
- Wishlist / Cart / Checkout
- UserDashboard / AdminDashboard
- ProductCategories / Shop / ProductDetails
- BecomeDealer / BecomeDistributor / CustomOrder / Wholesale / PrivateLabel / TrackOrder

### Frontend Routing
The currently wired routes in the app are:

- / — Home
- /about — About
- /manufacturing — Manufacturing
- /categories — Product Categories
- /factory or /infrastructure — Factory
- /compliance — Compliance
- /clients — Testimonials
- /gallery — Gallery
- /contact — Contact
- /request-quotation — Request Quotation
- * — Not Found

### Frontend UI Composition
The app uses a shared shell made of:

- AnnouncementBar
- Navbar
- StickyRequestQuote
- WhatsAppFloatingButton
- Footer

This creates a consistent B2B marketing experience across all pages.

### Frontend API Layer
The frontend currently uses a mock service for inquiries:

- [frontend/src/services/api.ts](frontend/src/services/api.ts)

This mock service simulates submission and returns a fake inquiry ID. It is intended to be replaced later by actual backend requests.

---

## 6. Backend Structure

```text
backend/
├── package.json
├── server.js
├── tsconfig.json
├── server/
│   └── src/
│       ├── server.ts
│       ├── config/
│       │   ├── db.ts
│       │   └── env.ts
│       ├── controllers/
│       │   └── leads.controller.ts
│       ├── middleware/
│       │   ├── auth.middleware.ts
│       │   ├── errorHandler.middleware.ts
│       │   ├── rateLimit.middleware.ts
│       │   └── validate.middleware.ts
│       ├── models/
│       │   ├── Admin.ts
│       │   └── Lead.ts
│       ├── routes/
│       │   ├── admin.routes.ts
│       │   ├── content.routes.ts
│       │   └── public.routes.ts
│       ├── services/
│       │   └── email.service.ts
│       ├── types/
│       ├── utils/
│       │   └── sanitize.ts
│       └── tests/
└── src/
    ├── app.js
    └── routes/
        ├── adminRoutes.js
        ├── contentRoutes.js
        └── healthRoutes.js
```

### Backend Responsibilities
- Receive inquiry submissions from frontend
- Validate and sanitize incoming request data
- Store leads in MongoDB
- Provide admin login and lead management routes
- Serve content routes for blog/gallery/testimonials
- Send emails for inquiry notifications

---

## 7. Backend Entry Points

The backend currently exposes two logical entrypoints:

- TypeScript server: [backend/server/src/server.ts](backend/server/src/server.ts)
- Legacy JS app: [backend/src/app.js](backend/src/app.js)

The TypeScript server is the main development target for the modern backend implementation.

---

## 8. Backend Routes

### Public Routes

#### Lead Submission
- POST /api/leads
- Used by the frontend inquiry/contact forms
- Accepts lead data like name, company, country, email, phone, product interest, quantity, message, and source

#### Health Check
- GET /health
- Used to verify that the server is live

#### Root Endpoint
- GET /
- Returns a JSON message confirming backend availability

### Admin Routes

- POST /api/admin/login
- GET /api/admin/leads
- PATCH /api/admin/leads/:id
- DELETE /api/admin/leads/:id

### Content Routes

- GET /api/blogposts
- GET /api/gallery
- GET /api/testimonials

---

## 9. Core Backend Logic

### Lead Capture Flow
When a user submits a lead:

1. Request body is validated using Zod
2. Fields are sanitized to remove unwanted markup
3. Duplicate checks are performed for recent submissions based on email
4. The lead is saved to MongoDB
5. Email notifications are sent to the owner and the customer
6. A success response is returned to the frontend

### Admin Flow
When an admin logs in:

1. The system checks credentials
2. A JWT token is created
3. Protected routes require the token in the Authorization header
4. Admin can view and update leads

### Content Flow
Content endpoints are available for future use in blog, gallery, and testimonial modules.

---

## 10. Data Models

### Lead Model
The main business entity is the lead.

Fields include:
- name
- company
- country
- email
- phone
- productInterest
- quantityRequired
- message
- status
- notes
- source
- isDuplicate
- createdAt

### Admin Model
Admin accounts include:
- email
- passwordHash
- role
- createdAt

---

## 11. Middleware and Security

The backend uses middleware for:

- Input validation
- Rate limiting
- JWT auth
- Error handling
- CORS configuration
- Helmet security headers

### Current Security Features
- Rate limiting on lead submissions
- Validation of request payloads
- Sanitization of text fields
- Protected admin routes
- Password hashing for admin accounts

---

## 12. Environment Variables

The backend expects environment variables such as:

- MONGODB_URI
- JWT_SECRET
- EMAIL_USER
- EMAIL_PASS
- OWNER_NOTIFICATION_EMAIL
- FRONTEND_URL
- PORT

When these are missing, the backend can still run in a development mode using fallback values and an in-memory MongoDB server.

---

## 13. Local Development Workflow

### Frontend
Run from the frontend folder:

```bash
npm install
npm run dev
```

### Backend
Run from the backend folder:

```bash
npm install
npm run dev
```

### Backend Notes
The backend currently uses an in-memory MongoDB server if no real database URL is configured. That makes local development possible without a full Atlas setup.

---

## 14. Build and Run Commands

### Frontend
```bash
npm run build
npm run dev
```

### Backend
```bash
npm run build
npm run start
```

### Testing
```bash
npm test
```

---

## 15. Current Project Status

### Frontend Status
- Marketing website structure is implemented
- Multiple pages and components are already present
- Lead capture UI is integrated in the contact flow
- The site is positioned as a polished B2B manufacturing website

### Backend Status
- Lead submission API is implemented
- Admin login and basic admin routes are implemented
- Content routes are available
- MongoDB and email services are wired at a basic functional level

---

## 16. Recommended Next Steps

### Short-Term Improvements
- Connect the frontend inquiry form to the real backend API instead of the mock service
- Add real admin dashboard UI for leads
- Persist content for blog/gallery/testimonials in MongoDB
- Add proper frontend error handling for API failures

### Medium-Term Improvements
- Create full CRUD admin panels for content management
- Add upload support for images and documents
- Add richer filtering and search for leads
- Add production-ready SMTP setup

### Long-Term Improvements
- Add real authentication for owners and staff
- Add role-based permissions
- Add analytics and reporting for inquiries
- Add CRM-style lead lifecycle tracking

---

## 17. Summary

This project is a modern B2B manufacturing website with:

- a polished React-based frontend
- a lead-capture backend
- admin support for managing inquiries
- future-ready content and media management capabilities

The current implementation is already suitable as a strong demo and as a foundation for a production system.
