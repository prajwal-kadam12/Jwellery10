# Mrugaya Jewelry E-commerce Platform

## Project Overview
A full-stack jewelry e-commerce platform built for traditional Maharashtrian jewelry. The application features a React frontend with Express.js backend, MySQL database (cPanel), and payment integration.

## Architecture
- **Frontend**: React 18 with TypeScript, Wouter for routing, TailwindCSS + Shadcn UI
- **Backend**: Express.js with TypeScript, Drizzle ORM, MySQL
- **Database**: MySQL (cPanel/phpMyAdmin) with comprehensive schema for products, categories, orders, users, favorites, and cart
- **Payment**: Razorpay integration (API keys needed)
- **State Management**: React Context for cart and favorites (client-side), with server persistence

## Recent Changes

### MySQL Database Migration (September 30, 2025 - Latest)
Successfully migrated entire project from PostgreSQL to MySQL for cPanel compatibility:

**Database Migration Completed:**
- ✅ **Schema Conversion**: Converted all Drizzle schemas from PostgreSQL to MySQL syntax
- ✅ **Database Connection**: Updated db.ts and drizzle.config.ts to use MySQL connection pool
- ✅ **SQL Scripts Generated**: Created complete table creation and data insertion scripts
- ✅ **Environment Variables**: Configured MySQL credentials (MYSQL_HOST, MYSQL_USER, MYSQL_PASSWORD, MYSQL_DATABASE, MYSQL_PORT)
- ✅ **Documentation**: Created comprehensive MYSQL_SETUP_INSTRUCTIONS.md guide

**SQL Files Available:**
- `sql/create_tables.sql` - Complete database schema with all tables, indexes, and foreign keys
- `sql/insert_data.sql` - Sample product data with 30+ jewelry items across all categories

**Hero Section UI Enhancement:**
- ✅ **Blur Effect**: Added 10% black blur effect (bg-black/10 backdrop-blur-sm) to hero content section for enhanced visual appeal

### Fresh GitHub Import - Complete Replit Setup (September 30, 2025)
This is a fresh clone from GitHub. Successfully completed full setup to run in Replit environment:

**Environment Setup Completed:**
- ✅ **Dependencies Installed**: All 683 npm packages installed successfully
- ✅ **PostgreSQL Database**: Created fresh Replit PostgreSQL database instance
- ✅ **Database Schema**: Pushed complete schema using `npm run db:push` (users, products, categories, orders, cart, favorites, etc.)
- ✅ **Environment Variables**: Generated `.env` with secure JWT_SECRET for authentication
- ✅ **Git Configuration**: Verified .gitignore properly excludes node_modules, .env, and dist files

**Configuration Verified:**
- ✅ **Server Configuration**: Express server correctly binding to 0.0.0.0:5000 (pre-configured)
- ✅ **Vite Configuration**: Confirmed `host: true` in vite.config.ts for Replit proxy support
- ✅ **Vite Middleware**: Verified `allowedHosts: true` in server/vite.ts for development mode
- ✅ **Port Configuration**: Both frontend and backend properly configured on port 5000
- ✅ **Development Mode**: Cross-env and tsx successfully running the development server

**Workflow & Testing:**
- ✅ **Workflow Configuration**: "Start application" workflow configured with `npm run dev`, webview output on port 5000
- ✅ **Server Status**: Successfully started and running at http://0.0.0.0:5000
- ✅ **Frontend Verification**: Homepage loads correctly showing Mrugaya Jewellery e-commerce UI
- ✅ **Code Quality**: All TypeScript LSP diagnostics passed with no errors
- ✅ **Deployment Ready**: Autoscale deployment configured with build and production commands

**Key Project Components:**
- Backend: Express.js with TypeScript, Vite middleware in dev mode, running on port 5000
- Frontend: React 18 + TypeScript, Wouter routing, TailwindCSS + Shadcn UI components
- Database: MySQL (cPanel) with Drizzle ORM for type-safe database operations
- Authentication: JWT-based + Passport.js (supports Google, Facebook OAuth)
- State: React Context for client-side cart/favorites with database persistence

### Categories Page Banner Enhancement (September 30, 2025)
- ✅ **Full Screen Banner**: Increased banner height from h-96 to h-screen to match home hero section
- ✅ **Navbar Clearance**: Added pt-20 padding to prevent text from being cut by navbar
- ✅ **Theme Matching**: Updated font colors to amber/gold theme (text-amber-100, text-amber-200, text-amber-300)
- ✅ **Backdrop Blur**: Implemented backdrop-blur-lg effect on text containers for enhanced readability
- ✅ **Visual Enhancements**: Added dark gradient overlay and elegant badge design with blur effects
- ✅ **Text Shadows**: Enhanced drop shadows for crystal-clear text visibility on any background

### Auth0 Integration + WhatsApp Chat (August 19, 2025)
- ✅ **Auth0 Integration**: Successfully integrated Auth0 authentication with Google, Facebook, and contact-based login
- ✅ **Product Card Redesign**: Implemented modern rectangular product cards with dual buttons (Buy Now/Add to Cart)
- ✅ **Authentication Flow**: Added authentication-required flow for cart and purchase actions
- ✅ **Categories Page**: Created comprehensive categories page with circular product images for jewelry collections
- ✅ **WhatsApp Integration**: Replaced generic chat with WhatsApp functionality and welcome message
- ✅ **Navigation Enhancement**: "View All Collections" button now navigates to categories page with clickable category items
- ✅ **Environment Setup**: Auth0 secrets properly configured (VITE_AUTH0_DOMAIN, VITE_AUTH0_CLIENT_ID, VITE_AUTH0_AUDIENCE)

## Database Schema
- **users**: Customer information and authentication
- **categories**: Product categories with hierarchical structure
- **products**: Complete product catalog with specs, images, pricing
- **orders**: Order management with status tracking
- **order_items**: Individual items within orders
- **user_favorites**: User favorite products (supports guest sessions)
- **cart_items**: Persistent shopping cart (supports guest sessions)
- **product_images**: Multiple images per product

## API Endpoints
- `/api/products` - Product catalog
- `/api/categories` - Category management
- `/api/cart` - Shopping cart operations
- `/api/favorites` - User favorites
- `/api/orders` - Order management
- `/api/create-order` - Payment order creation
- `/api/verify-payment` - Payment verification
- `/api/search` - Product search

## Environment Variables
**Currently Configured:**
- `DATABASE_URL` - ✅ Configured (Replit PostgreSQL)
- `SESSION_SECRET` - ✅ Configured (Replit Secret)
- `JWT_SECRET` - ✅ Configured (.env file)

**Optional (for full functionality):**
- `RAZORPAY_KEY_ID` - Payment gateway key
- `RAZORPAY_SECRET_KEY` - Payment gateway secret
- `VITE_RAZORPAY_KEY_ID` - Frontend payment key
- `GOOGLE_CLIENT_ID` - Google OAuth (optional)
- `GOOGLE_CLIENT_SECRET` - Google OAuth (optional)
- `FACEBOOK_APP_ID` - Facebook OAuth (optional)
- `FACEBOOK_APP_SECRET` - Facebook OAuth (optional)

## Technology Stack
- Node.js 20
- React 18 + TypeScript
- Express.js
- Drizzle ORM
- PostgreSQL (Neon)
- TailwindCSS + Shadcn UI
- Wouter (routing)
- Razorpay (payments)

## User Preferences
- Professional, direct communication
- Focus on security and data integrity
- Database-first approach over client-side state
- Comprehensive error handling

## Next Steps for Production
1. Configure payment API keys
2. Implement user authentication
3. Add order tracking and management
4. Set up email notifications
5. Implement inventory management
6. Add product reviews system