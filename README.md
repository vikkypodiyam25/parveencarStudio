# Praveen Car Studio

A responsive public website and a small business API for consultation requests. The visual identity uses the supplied business details and does not present invented testimonials, awards, prices, or project results.

## Included

- Public studio site with responsive navigation, services, process, contact links, local business structured data, and reduced-motion support.
- Consultation request form with browser validation, API validation, rate limits, and unique reference numbers.
- Protected `/admin` sign-in and enquiry inbox with status updates.
- MongoDB models for admins, enquiries, services, and portfolio projects. The API includes protected service/project create, edit, and delete routes; public reads expose active services and published projects.
- Helmet security headers, restricted CORS, bcrypt password hashes, short-lived JWTs, and Zod request validation.

## Requirements

- Node.js 20 or later
- MongoDB 6 or later, local or hosted

## Local setup

1. Install dependencies from this directory: `npm install`, then `npm --prefix frontend install` and `npm --prefix backend install`.
2. Copy `backend/.env.example` to `backend/.env`. Set `MONGODB_URI`, a long random `JWT_SECRET`, and the owner account values. The seed command requires an admin password of at least 10 characters.
3. Copy `frontend/.env.example` to `frontend/.env.local` if the API is not at `http://localhost:4000/api`.
4. Start MongoDB, then initialize the owner: `npm run seed:admin`.
5. Start both apps: `npm run dev`. Open `http://localhost:5173`; the admin inbox is at `http://localhost:5173/admin`.

Frontend only: `npm run dev:web`.

Backend only: `npm run dev:api`.

## Environment variables

Backend variables are listed in `backend/.env.example`: `PORT`, `MONGODB_URI`, `JWT_SECRET`, `CORS_ORIGIN`, `ADMIN_NAME`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD`. Frontend uses `VITE_API_URL`. Never commit real environment files.

Cloudinary values are shown as optional future configuration. Direct file uploads are not enabled yet: the consultation form intentionally does not claim to upload vehicle photos. Service and project APIs currently accept image URLs. Connect a signed Cloudinary upload flow before offering photo upload in the UI.

## API overview

- `GET /api/health`
- `POST /api/enquiries` (public)
- `POST /api/auth/login`
- `GET /api/enquiries?page=1&limit=50&status=New&search=` (JWT)
- `PATCH /api/enquiries/:id` (JWT; status and internalNotes)
- `GET /api/services`, `GET /api/projects` (public active/published content)
- `POST/PATCH/DELETE /api/services`, `POST/PATCH/DELETE /api/projects` (owner JWT)

The current admin UI is focused on leads. Service and portfolio CRUD routes exist but do not yet have dashboard screens. The portfolio section is intentionally labeled as awaiting studio project photography; its car photograph is illustrative and is not represented as a completed Praveen Car Studio job. Before/after comparison and image upload need genuine supplied project photos and a configured storage flow.

## Build

Run `npm run build`. For production, build both packages, serve `frontend/dist` on a static host, run the backend package with `npm start`, provide the environment variables, configure MongoDB network access and backups, and set `CORS_ORIGIN` and `VITE_API_URL` to the production origins. HTTPS should terminate at the hosting platform or reverse proxy. No production hostname was supplied, so canonical URLs and a production sitemap are intentionally not fabricated.

## Known scope

This is a real starter application, not a fully deployed production CRM. It does not yet include Cloudinary uploads, customer/vehicle relationship screens, analytics, service/portfolio dashboard screens, appointment calendar, or activity audit logs. Those require additional interface work and, for media, service credentials. No admin account or customer data is bundled; initialize the owner with the seed command.
