# Brightens Mart

A starter marketplace website for Nigeria. It uses **Node.js + Express + PostgreSQL**. It does not use Supabase.

## Included
- Responsive storefront and product search
- Customer registration and sign-in
- Seller application and admin approval
- Seller product listing
- Cart and order creation in NGN
- Admin view of seller applications and orders
- Cash-on-delivery order option
- Secure password hashing, server-side sessions, basic security headers and API rate limiting

## Important before launch
This is a working starter foundation, **not yet a fully launched or audited production marketplace**. Online Paystack payment is shown as a future setup option but is not integrated in this starter. Delivery-company integration, image uploads, email/SMS notifications, order-status management, refunds, tax/legal pages and full security testing still need to be completed before taking live customer payments.

## Run locally
1. Install Node.js 20 or newer.
2. Create a PostgreSQL database (Neon is one option).
3. Copy `.env.example` to `.env` and fill in `DATABASE_URL`, a long random `SESSION_SECRET`, and a strong `ADMIN_PASSWORD`.
4. Run `npm install`, then `npm start`.
5. Open `http://localhost:3000`.

The server creates the database tables on first start and creates the initial admin account if the configured admin email does not already exist.

## Deploy
This project can be deployed to a Node.js host such as Render with a managed PostgreSQL database. Add the environment variables from `.env.example` in the host dashboard. Use HTTPS and set `NODE_ENV=production` and `SITE_URL` to your real website URL. Do not upload `.env` or passwords to GitHub.

## Admin
Configured by `ADMIN_EMAIL` and `ADMIN_PASSWORD`. The requested admin email is prefilled in `.env.example`. Set your own strong password privately in your hosting dashboard; do not send it in chat or commit it to GitHub.
