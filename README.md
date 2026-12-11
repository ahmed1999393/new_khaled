# KEMET LAB

Full-stack website and CMS for KEMET LAB, based on the supplied 41-page reference PDF.

## Project layout
- `client/`: React 18 + TypeScript + Vite frontend
- `server/`: Node.js + Express + TypeScript API
- `server/prisma/`: PostgreSQL schema, migration and seed data

## Features in the prepared source package
- Public pages: home, catalogue, product detail, about, projects, blog and contact/quote request.
- Admin CMS: products, categories, pages, posts, projects, clients, leads and site settings.
- JWT-based admin authentication and image uploads.
- 37 product records across 8 categories.

## Deployment status
The repository has been cleared and selected as the canonical KEMET LAB repository. The prepared source archive is being reviewed and adapted for shared hosting before source files are committed. Do not treat this repository as deployed or production-ready yet.

## Hosting target
Namecheap Stellar Plus:
- React static build served from the primary domain.
- Express API served as a Node.js application on an API subdomain.
- PostgreSQL database managed through cPanel.
- Persistent upload storage and production environment secrets required.

## Security
Never commit production credentials, JWT secrets, database passwords, or populated `.env` files. Configure secrets in the hosting environment.
