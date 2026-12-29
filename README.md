# AUREN

> **Portfolio demo:** AUREN is fictional. Products and prices are illustrative; this does not verify inventory, process payments or orders, or provide delivery. WhatsApp links demonstrate an enquiry flow only.

[Live project](https://auren-store-delta.vercel.app)

![auren-store public interface](docs/portfolio/auren-store-portfolio-2026-12-29.jpg)

*Public interface captured 29 December 2026.*

AUREN is a modern fashion and lifestyle ecommerce storefront built around the idea of **The New Everyday**.

The store features a curated selection of shoes, bags, watches, and accessories, with a Nigeria-focused shopping experience and an illustrative WhatsApp enquiry flow.

## Live Demo

https://auren-store-delta.vercel.app/

## Features

- Responsive ecommerce storefront
- Product catalogue with 22 products
- Product search
- Category filtering
- Dynamic product detail pages
- Related product recommendations
- Demonstration WhatsApp enquiry flow
- Nationwide delivery messaging
- Cloudinary-hosted product imagery
- SEO metadata
- Open Graph and social sharing metadata
- Dynamic sitemap
- Robots.txt
- Responsive navigation
- Accessible interactive elements
- Custom favicon

## Categories

- Shoes
- Bags
- Watches
- Accessories

## Tech Stack

- Next.js
- React
- TypeScript
- Tailwind CSS
- Vercel
- Cloudinary

## Project Structure

```text
app/
├── about/
├── contact/
├── shop/
│   └── [slug]/
├── icon.svg
├── robots.ts
├── sitemap.ts
├── globals.css
├── layout.tsx
└── page.tsx

components/
├── home/
├── layout/
└── products/

data/
└── products.ts

types/
└── product.ts
```

## Run locally

```bash
npm ci
npm run dev
npm run build
```
