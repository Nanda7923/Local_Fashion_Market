# Fashion Marketplace

A full-stack fashion e-commerce platform built to provide a seamless online shopping experience. The application enables customers to explore fashion products, manage shopping carts and wishlists, place orders, and manage their accounts. It also provides a dedicated administrative portal for managing products and marketplace operations.

The project demonstrates full-stack development practices, RESTful API design, authentication and authorization, database management, and modern frontend state management.

---

## Key Features

### Customer Features

- **User Authentication:** Secure registration and login using JSON Web Tokens (JWT).
- **Product Browsing:** Explore fashion products through an organized product catalog.
- **Product Search & Filtering:** Search and filter products to find relevant items.
- **Product Details:** View detailed product information and available product images.
- **Shopping Cart:** Add, remove, and manage products in the shopping cart.
- **Wishlist:** Save favorite products for future purchases.
- **Order Management:** Complete checkout workflows and manage customer orders.
- **Product Reviews:** Support product reviews and customer feedback.
- **User Profile:** Manage personal account information and profile details.

### Admin Features

- **Admin Dashboard:** Dedicated administrative interface for marketplace management.
- **Product Management:** Create, update, and manage product listings.
- **Product Image Management:** Upload and manage product images.
- **Brand Management:** Manage fashion brands and associated brand information.
- **Order Management:** Manage customer orders and marketplace operations.
- **Role-Based Access Control:** Restrict administrative functionality to authorized users.

---

## Tech Stack

### Frontend

| Technology | Purpose |
|---|---|
| Next.js | React framework and application routing |
| React.js | Component-based user interface development |
| JavaScript | Frontend application logic |
| Redux Toolkit | Global state management |
| RTK Query | API data fetching and caching |
| Tailwind CSS | Utility-first styling |
| Material UI (MUI) | Reusable UI components |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime environment |
| Express.js | Backend web framework |
| MongoDB | NoSQL database |
| Mongoose | MongoDB object modeling |
| JWT | Authentication and authorization |
| Multer | File upload handling |

### Development Tools

- Git & GitHub
- Visual Studio Code
- Postman
- MongoDB

---

## System Architecture

The application follows a client-server architecture with a separated frontend and backend.

### Frontend Architecture

- Next.js App Router for application routing and page organization.
- Reusable React components for maintainable UI development.
- Redux Toolkit for centralized application state management.
- RTK Query for API communication, caching, and server-state management.
- Protected routes and role-based UI access.

### Backend Architecture

The backend follows a **Controller-Service architecture** to separate HTTP request handling from business logic.

| Layer | Responsibility |
|---|---|
| Routes | Define RESTful API endpoints |
| Controllers | Handle HTTP requests and responses |
| Services | Implement business logic and coordinate operations |
| Models | Define MongoDB schemas using Mongoose |

Additional backend capabilities include:

- JWT-based authentication.
- Role-based authorization.
- Request validation and error handling.
- MongoDB database operations.
- Local file upload and static file serving.

---

## Project Structure

```text
fashion_market_place/
│
├── backend/
│   ├── bin/
│   │   └── www                  # Server entry point
│   │
│   ├── controllers/             # HTTP request handling
│   ├── models/                  # Mongoose schemas and models
│   ├── routes/                  # REST API route definitions
│   ├── services/                # Business logic
│   ├── uploads/
│   │   ├── products/            # Product images
│   │   ├── brandLogo/           # Brand logos
│   │   └── profile/             # User profile images
│   │
│   └── package.json
│
├── frontend/
│   ├── app/                     # Next.js App Router
│   │   ├── admin/               # Admin dashboard
│   │   ├── cart/                # Shopping cart and checkout
│   │   ├── products/            # Product catalog and details
│   │   └── profile/             # User profile
│   │
│   ├── lib/                     # Redux store and API configuration
│   ├── components/              # Reusable UI components
│   ├── public/                  # Static assets
│   │
│   └── package.json
│
└── README.md
```

---

## Installation & Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure the following tools are installed:

- [Node.js](https://nodejs.org/)
- [MongoDB](https://www.mongodb.com/)
- [Git](https://git-scm.com/)
- npm

### 1. Clone the Repository

```bash
git clone https://github.com/Nanda7923/Local_Fashion_Market.git
```

Navigate into the project directory:

```bash
cd Local_Fashion_Market
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Configure your backend environment variables in a `.env` file.

```env
PORT=3000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

The environment variable names above are illustrative. Use the exact variable names referenced by your backend configuration.

Start the backend server:

```bash
nodemon ./bin/www
```

Backend API:

```text
http://localhost:3000
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Configure your frontend environment variables in `.env.local` according to your API configuration.

Example:

```env
NEXT_PUBLIC_API_URL=http://localhost:3000
```

Use the actual environment variable name expected by your frontend API configuration.

Start the development server:

```bash
npm run dev
```

Frontend application:

```text
http://localhost:8080
```

If your Next.js configuration uses a different port, update the command or configuration accordingly.

---

## Database

The application uses **MongoDB** as its primary database and **Mongoose** as the Object Data Modeling (ODM) library.

Database name:

```text
Fashion_website
```

MongoDB is used to manage application data, including:

- User accounts and authentication information.
- Product information and inventory data.
- Brand information.
- Shopping cart and wishlist data.
- Customer orders.
- Product reviews.

---

## Authentication & Authorization

The application implements JWT-based authentication to secure user accounts and protected API endpoints.

Key security mechanisms include:

- Token-based user authentication.
- User identity verification through JWT.
- Role-based authorization for administrative operations.
- Protected backend endpoints.
- Access restrictions for administrative functionality.

---

## File Upload Management

The backend supports local file uploads for managing application images.

Upload directories include:

| Directory | Purpose |
|---|---|
| `uploads/products/` | Product images |
| `uploads/brandLogo/` | Brand logos |
| `uploads/profile/` | User profile images |

Uploaded files are served through the backend's static file configuration.

---

## API Integration

The frontend communicates with the backend through RESTful APIs.

RTK Query is used to manage API requests, caching, and server-state synchronization.

The backend exposes endpoints for application operations such as:

- User authentication.
- Product management.
- Brand management.
- Shopping cart operations.
- Wishlist management.
- Order processing.
- Product reviews.
- User profile management.

---

## Future Improvements

Potential enhancements for future development include:

- Advanced product recommendation functionality.
- Improved product filtering and sorting.
- Enhanced analytics and reporting for administrators.
- Cloud-based image storage.
- Automated backend and frontend testing.
- Performance optimization and deployment improvements.

---

## Author

**Nanda Ko Ko**

Junior Full-Stack Developer

- **GitHub:** [Nanda7923](https://github.com/Nanda7923)

---

## License

This project was developed for educational and portfolio purposes.
