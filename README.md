# CK Web Application

> Simple Node.js + Express bakery/shop admin and user app using PostgreSQL (Sequelize), EJS views, Cloudinary image uploads, and JWT-based cookie auth.

## About this web application
CK is a simple bakery/shop web application demonstrating a full-stack Node.js app with separate admin and user interfaces. Users can sign up, browse products, place orders, and leave feedback. Admins can manage products (upload images to Cloudinary), view orders and feedback, and update order statuses. The app uses server-side rendered EJS templates for views and Sequelize for Postgres ORM.

## Features
- User registration and login (cookie-based JWT tokens)
- Admin registration and login with protected routes
- Product listing, product detail pages, and search
- Product creation with image upload (Cloudinary + Multer)
- Place orders with quantity and address details
- View and update order status (admin)
- User feedback submission and admin feedback management
- Sequelize models for `User`, `Admin`, `Product`, `Order`, and `Feedback`
- Server-side EJS rendering and static assets under `public`


## Quick Summary
- **Tech stack:** Node.js, Express, EJS, Sequelize (Postgres), Cloudinary, Multer
- **Where to start:** `npm install` then `npm run dev` (uses `nodemon`).

## Prerequisites
- Node.js >= 18
- PostgreSQL running and accessible
- A Cloudinary account (optional for image upload)

## Environment variables
Create a `.env` file in the project root with the following variables:

```
PORT=3000
NODE_ENV=development
DB_HOST=localhost
DB_NAME=ck
DB_USER=postgres
DB_PASS=your_db_password
DB_PORT=5432
JWT_SECRET=your_jwt_secret
CLOUDINARY_URL=cloudinary://api_key:api_secret@cloud_name
```

## Install

```bash
npm install
```

## Run

Development (with nodemon):

```bash
npm run dev
```

Production:

```bash
npm start
```

The app's HTTP entrypoint is `bin/www`, which starts the server and loads `app.js`.

## Database
- The project uses Sequelize with the connection configured in [config/sequelize.config.js](config/sequelize.config.js).
- On app start, the code calls `sequelize.authenticate()` and then `sequelize.sync()` to create tables.
- Ensure the Postgres user and database match the `.env` settings.

## Key files and structure
- **App entry:** [app.js](app.js)
- **Server bootstrap:** [bin/www](bin/www)
- **Sequelize config:** [config/sequelize.config.js](config/sequelize.config.js)
- **Cloudinary config:** [config/cloudinary.config.js](config/cloudinary.config.js)
- **Auth helper:** [utils/auth.js](utils/auth.js)
- **Routes:** [routes/user/userRoutes.js](routes/user/userRoutes.js), [routes/user/adminRoutes.js](routes/user/adminRoutes.js)
- **Models:** [models/admin](models/admin) and [models/user](models/user)
- **Views:** EJS templates in [views](views)
