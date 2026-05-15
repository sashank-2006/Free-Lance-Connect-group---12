# Freelance Connect

A complete full-stack marketplace application that connects buyers and sellers through authenticated gig posting, image uploads, and request management.

## 1. Project Overview

**Freelance Connect** allows users to sign up as buyers, sellers, or both and then publish or request services through an interactive marketplace.

### Main features
- User registration and JWT login
- Role selection: `buyer`, `seller`, or `both`
- Gig creation with image uploads (up to 5 images)
- Browsing and searching gigs on the home page
- Detailed gig view with request submission
- Request status tracking for both buyers and sellers
- Protected backend routes using a JWT auth middleware

---

## 2. Architecture

### High-level architecture

```
Frontend (React + Vite)
├─ src/App.js
├─ src/main.js
├─ src/context/AuthContext.js
├─ src/utils/api.js
├─ src/components/
│  ├─ Navbar.js
│  └─ GigCard.js
└─ src/pages/
   ├─ Home.js
   ├─ Login.js
   ├─ Register.js
   ├─ Dashboard.js
   ├─ CreateGig.js
   └─ GigDetails.js

Backend (Express + MongoDB)
├─ server.js
├─ middleware/authMiddleware.js
├─ models/
│  ├─ User.js
│  ├─ Gig.js
│  └─ Request.js
└─ routes/
   ├─ authRoutes.js
   ├─ gigRoutes.js
   └─ requestRoutes.js
```

### Communication
- Frontend uses Axios to call backend API at `http://localhost:5000/api`
- JWT token is stored in `localStorage`
- Backend validates token in `authMiddleware.js`
- Uploaded images are served from `/uploads`

---

## 3. Frontend Documentation

### 3.1 Pages and routes

| Page | Route | Purpose | Access |
|------|-------|---------|--------|
| Home | `/` | Browse gigs and search | Public |
| Login | `/login` | Sign in existing users | Public |
| Register | `/register` | Create a new account | Public |
| Dashboard | `/dashboard` | Manage requests and view status | Authenticated |
| CreateGig | `/create-gig` | Publish a new gig | Authenticated seller/both |
| GigDetails | `/gigs/:id` | View gig details and send request | Authenticated |

### 3.2 Page functionality

**Home**
- Fetches all gigs from backend
- Displays search and filtering by title/description
- Shows gig cards with preview info

**Login**
- Sends credentials to `/api/auth/login`
- Stores JWT and user data on success
- Redirects to `/dashboard`

**Register**
- Sends new user data to `/api/auth/register`
- Supports role selection
- Stores JWT and user data on success
- Redirects to `/dashboard`

**Dashboard**
- Fetches requests for current user
- Filters requests by buyer/seller role
- Allows sellers to accept, reject, or complete requests

**CreateGig**
- Builds multipart form data for gig creation
- Uploads images using Multer
- Redirects to dashboard after successful creation

**GigDetails**
- Shows gig details, gallery, seller info, and pricing
- Allows buyers to send a service request
- Disallows requesting your own gig

### 3.3 Components

| Component | Purpose |
|-----------|---------|
| Navbar | Responsive top navigation with auth-aware links |
| GigCard | Display gig preview cards on the home page |

### 3.4 State and auth

**AuthContext**
- Maintains authenticated user state
- Persists token and user in `localStorage`
- Provides `login()` and `logout()` helpers
- Sets default Axios `Authorization` header

**api.js**
- Axios client configured to use `http://localhost:5000/api`
- Attaches token automatically when present

---

## 4. Backend Documentation

### 4.1 Server setup

**`backend/server.js`**
- Loads environment variables with `dotenv`
- Configures Express middleware, CORS, and JSON parsing
- Serves files from `uploads/`
- Mounts route files under `/api`
- Connects to MongoDB and starts the server

### 4.2 Auth middleware

**`backend/middleware/authMiddleware.js`**
- Reads the `Authorization` header
- Verifies JWT token
- Attaches decoded payload to `req.user`
- Returns `401` on invalid or missing token

### 4.3 Model schema summary

**User**
- `name`: String
- `email`: String (unique)
- `password`: String (hashed)
- `role`: String enum `[buyer, seller, both]`

**Gig**
- `userId`: ObjectId ref `User`
- `title`: String
- `description`: String
- `price`: Number
- `images`: [String]

**Request**
- `buyerId`: ObjectId ref `User`
- `sellerId`: ObjectId ref `User`
- `gigId`: ObjectId ref `Gig`
- `status`: String enum `[pending, accepted, completed, rejected]`

### 4.4 Route modules

**`authRoutes.js`**
- `POST /api/auth/register`
- `POST /api/auth/login`

**`gigRoutes.js`**
- `GET /api/gigs`
- `GET /api/gigs/:id`
- `POST /api/gigs` (auth required)
- `PUT /api/gigs/:id` (auth required)
- `DELETE /api/gigs/:id` (auth required)

**`requestRoutes.js`**
- `GET /api/requests` (auth required)
- `POST /api/requests` (auth required)
- `PUT /api/requests/:id/status` (auth required)

---

## 5. API Reference

### Authentication

- `POST /api/auth/register`
  - Request: `{ name, email, password, role }`
  - Response: `{ token, user }`

- `POST /api/auth/login`
  - Request: `{ email, password }`
  - Response: `{ token, user }`

### Gigs

- `GET /api/gigs`
  - Fetch all gigs

- `GET /api/gigs/:id`
  - Fetch a specific gig

- `POST /api/gigs`
  - Create a new gig
  - Protected route
  - Request must contain: `title`, `description`, `price`, optional `images`

- `PUT /api/gigs/:id`
  - Update a gig if owned by the authenticated user

- `DELETE /api/gigs/:id`
  - Delete a gig if owned by the authenticated user

### Requests

- `GET /api/requests?role=buyer|seller`
  - Fetch requests for the authenticated user

- `POST /api/requests`
  - Create a new service request
  - Request body: `{ sellerId, gigId }`

- `PUT /api/requests/:id/status`
  - Update the request status
  - Request body: `{ status }`

---

## 6. Data Models & Relationships

### Relationships

- A `User` can create many `Gigs`
- A `Gig` belongs to one `User`
- A `Request` links a buyer, a seller, and a gig
- A `Request` status is updated by buyers and sellers

### Entity relationships

| From | To | Relationship |
|------|----|--------------|
| User | Gig | One-to-many |
| User | Request | One-to-many |
| Gig | Request | One-to-many |

---

## 7. Installation & Setup

### Prerequisites
- Node.js
- npm
- MongoDB

### Backend setup

```bash
cd backend
npm install
```

Create `.env`:

```env
MONGO_URI=mongodb://localhost:27017/freelance-connect
JWT_SECRET=your_secret_here
PORT=5000
```

Start backend:

```bash
npm run dev
```

### Frontend setup

```bash
cd frontend
npm install
npm run dev
```

### Start order
1. Backend
2. Frontend
3. Visit the Vite URL

---

## 8. Core Features

### Authentication
- JWT login and registration
- Role-based access for buyers/sellers
- Protected backend routes

### Gig management
- Create, view, update, delete gigs
- Upload images for gigs
- Gig details with seller info

### Request flow
- Buyer sends request to seller
- Seller receives request in dashboard
- Seller can accept, reject, or complete requests
- Requests are filtered by role

### UI experience
- Responsive navigation and mobile menu
- Search and category preview on home page
- Clean dark interface with gradients
- Image previews on gig upload

---

## 9. Tech Stack

### Frontend
- React
- Vite
- Tailwind CSS
- React Router DOM
- Axios
- Lucide React

### Backend
- Node.js
- Express
- MongoDB
- Mongoose
- JWT
- Bcrypt
- Multer
- CORS
- dotenv

---

## 10. Validation & Error Handling

### Frontend validation
- Required fields for forms
- Limits image uploads to 5
- Prevent self-request on own gig

### Backend validation
- User uniqueness on registration
- Password hashing
- JWT verification
- Request ownership checks for updates

### Error handling
- Clear JSON error responses
- Status codes: `400`, `401`, `403`, `404`, `500`

---

## 11. Security

- Passwords hashed with bcrypt
- JWT-based authentication
- Protected API routes
- CORS enabled

---

## 12. Future Enhancements

- Add form validation schemas
- Add search and filter for gigs
- Add user profiles and reviews
- Add pagination for gig listings
- Add file type and size validation for uploads

---

## 13. Notes

- Uploaded images are served from `backend/uploads`
- API base URL is configured in `frontend/src/utils/api.js`
- Backend default port is `5000`

---

## 14. PDF Export

If you want, I can also generate a `README.pdf` from this document.

```
backend/
  package.json
  server.js
  middleware/
    authMiddleware.js
  models/
    Gig.js
    Request.js
    User.js
  routes/
    authRoutes.js
    gigRoutes.js
    requestRoutes.js
  uploads/
frontend/
  package.json
  vite.config.js
  eslint.config.js
  src/
    App.js
    main.js
    index.css
    components/
      GigCard.js
      Navbar.js
    context/
      AuthContext.js
    pages/
      CreateGig.js
      Dashboard.js
      GigDetails.js
      Home.js
      Login.js
      Register.js
    utils/
      api.js
```

## 🔧 Backend Architecture

### Entry point
- `backend/server.js`
  - Configures Express, CORS, JSON parsing, static uploads, and routes
  - Connects to MongoDB and starts the server

### Middleware
- `backend/middleware/authMiddleware.js`
  - Extracts and verifies JWT from `Authorization` header
  - Protects gig and request routes

### Models
- `backend/models/User.js`
  - Stores user data and role (`buyer`, `seller`, `both`)
- `backend/models/Gig.js`
  - Stores gig metadata, price, description, images, and creator
- `backend/models/Request.js`
  - Tracks buyer/seller requests and status

### Routes
- `backend/routes/authRoutes.js`
  - `POST /api/auth/register`
  - `POST /api/auth/login`
- `backend/routes/gigRoutes.js`
  - `GET /api/gigs`
  - `GET /api/gigs/:id`
  - `POST /api/gigs`
  - `PUT /api/gigs/:id`
  - `DELETE /api/gigs/:id`
- `backend/routes/requestRoutes.js`
  - `GET /api/requests`
  - `POST /api/requests`
  - `PUT /api/requests/:id/status`

## ⚙️ Frontend Architecture

### Entry point
- `frontend/src/main.js`
  - Wraps the app with `AuthProvider`
  - Renders the React tree

### Main app
- `frontend/src/App.js`
  - Defines routes for `/`, `/login`, `/register`, `/dashboard`, `/create-gig`, `/gigs/:id`
  - Uses `Navbar` and `Routes`

### Authentication
- `frontend/src/context/AuthContext.js`
  - Manages `user`, `login`, and `logout`
  - Persists user state with `localStorage`
  - Sets Axios authorization header

### API utility
- `frontend/src/utils/api.js`
  - Axios instance targeting backend at `http://localhost:5000/api`
  - Automatically attaches bearer token from `localStorage`

### Pages
- `frontend/src/pages/Home.js`
  - Displays hero section, categories, gig listings, and search
- `frontend/src/pages/Login.js`
  - Login form and auth flow
- `frontend/src/pages/Register.js`
  - Registration form with role selection
- `frontend/src/pages/Dashboard.js`
  - Request management for buyers and sellers
  - Accept, reject, and complete request actions
- `frontend/src/pages/CreateGig.js`
  - Gig creation form
  - Image uploads and preview support
- `frontend/src/pages/GigDetails.js`
  - Details page with gig info, gallery, and request button

### Components
- `frontend/src/components/Navbar.js`
  - Responsive header with auth-aware links
  - Mobile menu and sticky styling
- `frontend/src/components/GigCard.js`
  - Displays individual gig previews with image, price, and user info

## 💾 Data Models

### User
- `name`: string
- `email`: string
- `password`: hashed string
- `role`: `buyer`, `seller`, or `both`

### Gig
- `userId`: reference to `User`
- `title`: string
- `description`: string
- `price`: number
- `images`: array of image URLs

### Request
- `buyerId`: reference to `User`
- `sellerId`: reference to `User`
- `gigId`: reference to `Gig`
- `status`: `pending`, `accepted`, `completed`, `rejected`

## 🔌 API Reference

### Authentication
- `POST /api/auth/register`
  - Body: `{ name, email, password, role }`
  - Returns: `{ token, user }`
- `POST /api/auth/login`
  - Body: `{ email, password }`
  - Returns: `{ token, user }`

### Gigs
- `GET /api/gigs`
  - Retrieve all published gigs
- `GET /api/gigs/:id`
  - Retrieve a specific gig by ID
- `POST /api/gigs`
  - Create a new gig
  - Protected route
  - Accepts multipart form-data with `title`, `description`, `price`, and optional `images`
- `PUT /api/gigs/:id`
  - Update a gig if the current user owns it
- `DELETE /api/gigs/:id`
  - Delete a gig if the current user owns it

### Requests
- `GET /api/requests?role=buyer|seller`
  - Fetch requests for the logged-in user
- `POST /api/requests`
  - Create a buyer request to a seller
  - Body: `{ sellerId, gigId }`
- `PUT /api/requests/:id/status`
  - Update request status
  - Body: `{ status }`

## 🔐 Authentication Flow

- User registers or logs in
- Backend returns JWT and user object
- Frontend stores token in `localStorage`
- Axios attaches `Authorization: Bearer <token>` header
- Protected backend routes verify JWT in `authMiddleware.js`

## 🛠️ Setup Instructions

### Backend
1. Open terminal in `backend/`
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create `.env`:
   ```env
   MONGO_URI=mongodb://localhost:27017/freelance-connect
   JWT_SECRET=your_jwt_secret
   PORT=5000
   ```
4. Start server:
   ```bash
   npm run dev
   ```

### Frontend
1. Open terminal in `frontend/`
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the app:
   ```bash
   npm run dev
   ```

### Recommended order
1. Start backend
2. Start frontend
3. Open Vite URL shown in terminal

## 📌 Important Notes

- Gigs image URLs are served from `http://localhost:5000/uploads`
- `backend/server.js` exposes static uploads via:
  - `app.use('/uploads', express.static('uploads'))`
- If you run backend on a different port, update `frontend/src/utils/api.js`

## ✅ User Experience Summary

### Buyer
- Search gigs
- View gig details
- Send requests to sellers
- Monitor requests from dashboard

### Seller
- Publish new gigs
- Receive buyer requests
- Approve, reject, or complete requests
- Use dashboard to manage work

## 📦 Extra Documentation

- `convert_readme_to_pdf.ipynb`
  - Notebook for converting `README.md` into `README.pdf`

## 🚀 Next Enhancements

- Add validation and form error handling
- Add user profiles and messaging
- Add search, filter, and sorting on gigs
- Add payment or escrow integration
- Add role-based dashboards with analytics
