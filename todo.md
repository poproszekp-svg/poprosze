# Coffee Shop E-Commerce Website TODO

## Phase 1: Database & Authentication
- [ ] Design database schema (products, cart items, orders, order items)
- [ ] Create Drizzle ORM schema with all tables
- [ ] Push database migrations
- [ ] Set up tRPC procedures for authentication

## Phase 2: Design & Homepage
- [x] Design hand-drawn aesthetic system (colors, fonts, SVG elements)
- [x] Create global CSS with hand-drawn theme
- [x] Build homepage hero section with brand showcase
- [x] Add featured products section on homepage
- [x] Create navigation header with logo and menu

## Phase 3: Product Catalog
- [x] Create product database table and seed sample data
- [x] Build product listing page with grid layout
- [x] Implement product filtering (category, price range)
- [x] Implement product sorting (price, name, newest)
- [x] Create individual product detail pages
- [x] Add product images and descriptions

## Phase 4: Shopping Cart
- [x] Implement cart state management
- [x] Build add-to-cart functionality
- [x] Create cart page with item management (add, remove, update quantity)
- [x] Display cart summary with totals
- [x] Persist cart in localStorage/database

## Phase 5: Stripe Integration
- [x] Add Stripe to project dependencies
- [x] Set up Stripe API keys via secrets
- [x] Create Stripe payment intent procedure
- [x] Build checkout form with Stripe Elements
- [x] Handle payment confirmation and error handling

## Phase 6: Email Notifications
- [x] Set up email service integration
- [x] Create order confirmation email template
- [x] Send email to shop owner on new orders
- [x] Send email to customer on order placement

## Phase 7: Interactive Map
- [x] Integrate Google Maps API
- [x] Display coffee shop location on map
- [x] Add store hours and directions information
- [x] Create location/contact page

## Phase 8: Order History
- [x] Create order history page for authenticated users
- [x] Display past orders with details
- [x] Add order status tracking
- [x] Create order detail view

## Phase 9: Responsive Design
- [x] Test on mobile devices
- [x] Test on tablets
- [x] Test on desktop
- [x] Optimize images and performance
- [x] Ensure all features work across devices
- [x] Write comprehensive unit tests
- [x] Run and verify all tests pass

## Phase 10: Final Delivery
- [x] Review all features
- [x] Create final checkpoint
- [x] Deliver website to user


## Bug Fixes
- [x] Fix Google Maps API duplicate loading error by implementing script caching and deduplication


## Newsletter Feature
- [x] Create newsletter_subscribers database table
- [x] Add database helper for newsletter signup
- [x] Create tRPC procedure for newsletter subscription
- [x] Build newsletter signup form component
- [x] Integrate form into homepage
- [x] Add success/error handling and validation
- [x] Test newsletter signup functionality (6 tests passing)


## Welcome Email & Discount Feature
- [x] Create discount_codes database table
- [x] Add database helpers for discount code management
- [x] Create welcome email template with discount code
- [x] Implement automatic welcome email sending on subscription
- [x] Add discount code validation to checkout
- [x] Test welcome email and discount functionality (all 20 tests passing)


## Inventory Management System
- [x] Add stock quantity and low stock threshold fields to products table
- [x] Create inventory transaction tracking table
- [x] Implement database helpers for inventory operations
- [x] Add inventory validation to prevent overselling
- [x] Deduct inventory when orders are created
- [x] Update product listings to show stock status
- [x] Add "Out of Stock" indicators on product pages
- [x] Implement low stock warnings for admin
- [x] Test inventory system (8 tests passing, all 28 tests passing)


## Admin Dashboard
- [x] Add admin-only procedures to backend
- [x] Create sales analytics and reporting queries
- [x] Build admin dashboard layout with sidebar navigation
- [x] Implement orders management section with status updates
- [x] Implement inventory management section with restock controls
- [x] Implement sales analytics and revenue tracking
- [x] Add charts and visualizations for sales data
- [x] Add admin link to header navigation
- [x] Test admin dashboard functionality (6 admin tests passing, 34 total tests passing)


## Email Campaign Management
- [x] Create email_campaigns database table
- [x] Create campaign_sends tracking table
- [x] Add database helpers for campaign operations
- [x] Create tRPC procedures for campaign management
- [x] Build campaign creation form in admin
- [x] Build campaign list view in admin
- [ ] Implement campaign sending functionality
- [ ] Add campaign analytics and tracking
- [x] Test campaign management system (7 tests passing, 41 total tests passing)
