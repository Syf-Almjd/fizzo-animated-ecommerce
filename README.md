# Fizzo

An animated e-commerce demo storefront for a fictional sparkling-drinks brand, built with Next.js, Supabase and GSAP ScrollTrigger.

## What it does

A full storefront flow (browse, cart, checkout, accounts, admin) wrapped in a motion-heavy UI. The landing page features a GSAP ScrollTrigger "ticker-tape" sentence (`src/components/Ticker.tsx`). The product catalog is demo data (drinks, bottles, snacks, gift sets); there is no real brand or inventory behind it.

## Features

- **Storefront:** animated landing page (GSAP scroll-pinned ticker, review marquee), shop with category / price / stock / sale filters and sorting, instant search palette (Cmd/Ctrl+K), product pages with a drag-to-spin viewer, ratings and reviews, sticky add-to-cart bar, recently viewed.
- **Cart:** slide-out drawer, fly-to-cart animation, quick add, free-shipping meter, wishlist (persisted on the device).
- **Checkout:** coupon codes (`WELCOME10`, `FIZZ5` in the seed), server-verified prices and stock, order tracking timeline.
- **Accounts:** sign up / sign in, order history, profile editing.
- **Admin (`/admin`):** dashboard, product CRUD, order status, coupons.
- **Motion:** Lenis smooth scroll, page-transition wipe, scroll reveals, 3D tilt cards, magnetic buttons.
- **SEO:** metadata, product JSON-LD, `sitemap.xml`, `robots.txt`.

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router, Server Actions, `proxy.ts`), React 19, TypeScript |
| Backend / data | Supabase (Postgres, Auth, Row Level Security) |
| Styling | Tailwind CSS 4 |
| Motion | GSAP + ScrollTrigger, Lenis |
| State | Zustand (cart, wishlist, UI) |

## Architecture

```mermaid
flowchart LR
    Browser["Browser (React 19 + GSAP)"] -->|"pages, Server Actions"| Next["Next.js App Router"]
    Next -->|"proxy.ts: session refresh, route guard"| Auth["Supabase Auth"]
    Next -->|"queries via @supabase/ssr"| DB[("Supabase Postgres + RLS")]
    Browser -.->|"no env vars: built-in demo data"| Demo["src/lib/data.ts"]
```

Checkout never trusts cart prices sent by the browser:

```mermaid
sequenceDiagram
    participant U as Customer
    participant A as Server Action placeOrder
    participant D as Postgres place_order()
    U->>A: cart items, shipping, coupon code
    A->>D: rpc place_order(items, shipping, coupon)
    D->>D: re-read prices, stock, coupon discount
    D->>D: decrement stock, insert order and items atomically
    D-->>A: order id
    A-->>U: redirect to order tracking page
```

- **Security:** Row Level Security on every table. Customers only see their own orders; only admins write the catalog.
- **Checkout:** the `place_order()` Postgres function re-reads prices, stock and coupon discounts, decrements stock and creates the order atomically.
- **Demo mode:** without Supabase env vars the storefront runs on built-in demo data (browse and cart only; auth and checkout need Supabase).

## Project structure

```
src/
  app/            routes: products, cart, checkout, account, orders, admin, api/search
    actions/      Server Actions (auth, checkout, admin, site)
  components/     UI: Hero, Ticker, ProductViewer, CartDrawer, SearchPalette, ...
  lib/            demo data, queries, format, supabase clients
  store/          Zustand stores (cart, wishlist, ui)
  proxy.ts        session refresh and protected routes
supabase/         schema.sql (re-runnable), seed.sql
scripts/          make-seed.ts (regenerates seed.sql)
```

## Getting started

Prerequisites: Node.js 20+ and npm. A Supabase project is needed for auth, checkout and admin.

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create a Supabase project, then in the SQL Editor run `supabase/schema.sql` followed by `supabase/seed.sql`.
3. Create `.env.local` with your own project values (Settings, API):
   ```bash
   NEXT_PUBLIC_SUPABASE_URL=...
   NEXT_PUBLIC_SUPABASE_ANON_KEY=...
   NEXT_PUBLIC_SITE_URL=http://localhost:3000   # set to your domain in production
   ```
4. Start the dev server:
   ```bash
   npm run dev
   ```
   Open http://localhost:3000.
5. Sign up on the site, then make yourself admin in the SQL Editor:
   ```sql
   update public.profiles set role = 'admin'
   where id = (select id from auth.users where email = 'you@example.com');
   ```
   Then open `/admin` to manage products, orders and coupons.

For quick testing, disable "Confirm email" in Supabase Auth settings.

Other scripts: `npm run build`, `npm start`, `npm run lint`. To regenerate the seed after editing demo data: `node --experimental-strip-types scripts/make-seed.ts > supabase/seed.sql`.

## Status and notes

- Portfolio / demo project: catalog, reviews and coupons are sample data.
- Orders are "pay on delivery". Online payments are not implemented; the natural extension point is Stripe Checkout in `src/app/actions/checkout.ts`, with a webhook setting status to `paid`.
- Shipping is free over $50, otherwise $5 (`src/lib/format.ts` and `place_order`).

## License

MIT, see [LICENSE](LICENSE).

## Other things I've built

- [Ravel](https://github.com/Syf-Almjd/Ravel), checks LLM prompts and answers
- [fde-agent-kit](https://github.com/Syf-Almjd/fde-agent-kit), evals and failure rehearsal for agents
- [webhook-relay](https://github.com/Syf-Almjd/webhook-relay), SSRF-safe webhook delivery, Spring Boot

## Author

**Saif Almajd** - [github.com/Syf-Almjd](https://github.com/Syf-Almjd)
