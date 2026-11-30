# Art4Print

![Node.js](https://img.shields.io/badge/Node.js-20+-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1?logo=postgresql&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel)

Website for **Art4Print**, a printing and binding library in Minya, Egypt (Arabic: آرت فور برينت). It is a bilingual storefront for students and professionals with an admin dashboard for managing products and uploaded files.

## Features

**Storefront** (`public/`)
- Arabic and English content, responsive layout
- Sticky navigation, animated hero, marquee strip, brand section, services grid, special offer, "how it works" steps, testimonials, contact section and footer
- Scroll animations with Intersection Observer
- Order and contact links to WhatsApp

**Admin dashboard** (`private/admin/`)
- Login with a session cookie (served only to signed-in admins)
- Create, edit and delete products
- Upload and delete images and files (4 MB per file) with a media library

**API** (`server/`)
- `GET /api/products`, `GET /api/categories`
- `POST`, `PUT`, `DELETE /api/products` (admin only)
- `GET`, `POST`, `DELETE /api/uploads` (admin only)
- `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`
- Passwords are salted and hashed with scrypt. Database tables are created automatically on first run.

## Tech stack

| Part | Technology |
|---|---|
| Frontend | HTML5, CSS3, vanilla JavaScript, Cairo and Playfair Display fonts, Tabler Icons |
| Backend | Node.js 20+, Express 4, Multer |
| Database | PostgreSQL (Neon) through `pg` |
| File storage | Vercel Blob |
| Hosting | Vercel (static files plus an Express app as a serverless function) |

## Project structure

```text
public/          Storefront (index.html, style.css, script.js)
private/admin/   Admin dashboard
api/index.js     Vercel function entry point
server/          Express app: app.js, api.js, auth.js, db.js, index.js (local server)
vercel.json      Routing for /api and /admin
```

## Getting started

```bash
npm install
cp .env.example .env     # fill in the values below
npm start                # http://localhost:3000
```

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Postgres connection string |
| `BLOB_READ_WRITE_TOKEN` | Vercel Blob read-write token |
| `ADMIN_USERNAME`, `ADMIN_PASSWORD` | First admin account, created only when the users table is empty |
| `PORT` | Local server port |

Never commit a real `.env` file.

### Deploy on Vercel

1. Create a Neon Postgres database and a Blob store in the Vercel dashboard and connect them to the project. This adds `DATABASE_URL` and `BLOB_READ_WRITE_TOKEN`.
2. Add `ADMIN_USERNAME` and `ADMIN_PASSWORD` under Settings, Environment Variables.
3. Push to GitHub. Vercel redeploys and the tables are created on the first request.

## License

No license file is included in this repository yet.

## Author

Mahmoud El Safi, built for Art4Print Library.
