# 🛒 KSHB (كشب) — E-Commerce Platform

> A full-featured **mobile-first e-commerce** platform built with **Laravel 11**, targeting customers in **Sudan** with weak mobile internet.
> The system includes a **REST API** for the native app and a **fully operational admin dashboard** for catalog, orders, wallet, and marketing.

---

## ✨ Features

### 📱 Customer (Mobile API)

- OTP + email/password authentication, profile, addresses, account restore
- **Home** — banners, main categories, featured & best-sellers preview 
- Product catalog — search, filters (category, brand, price, rating), PDP with variants (color / size / SKU)
- Flash sale packages, category browsing, favorites, reviews
- Checkout preview, coupon validation, wallet payment, order tracking
- Wallet balance, bank-transfer top-up requests, transaction history
- Push notifications (FCM), multi-language (Arabic / English)

### 🌐 Public API

- App settings, splash screens, CMS pages
- Categories (main + sub), brands, banners 
- Product listing, PDP, section endpoints, flash sale

### 🛠️ Admin Dashboard

- Full catalog: products (variants, media, featured / new-arrival toggles), brands, categories, flash sales, banners, splash screens
- Users, orders (status workflow, sticker PDF), reviews
- **Wallet ops** — credit from admin, transfer-request approval (pending / approved / declined)
- App settings — shipping fee, delivery days, section toggles, quick wallet amounts, bank transfer accounts
- Staff, roles (Spatie), custom notifications (FCM bulk)
- Multi-language support (Arabic / English), activity log, Telescope

---

## 👤 My Role

Built end-to-end as the **sole backend developer** — architecture, API design , admin dashboard, wallet/checkout, and deployment.

---

## 🏗️ Tech Stack


| Layer       | Technology                                 |
| ----------- | ------------------------------------------ |
| Backend     | Laravel 11 (PHP 8.2)                       |
| Auth        | Laravel Sanctum + OTP (SMS)                |
| Admin UI    | Blade + Yajra DataTables                   |
| Permissions | Spatie Laravel Permission                  |
| Media       | Spatie Media Library (WebP conversions)    |
| i18n        | Spatie Translatable + Laravel Localization |
| Push        | Firebase Cloud Messaging (FCM)             |
| Export      | Maatwebsite Excel + MisterSpelik PDF       |
| Monitoring  | Laravel Telescope                          |


---

## 📐 Architecture

```
├── app/
│   ├── Http/Controllers/     # Thin controllers (Admin + API V1)
│   ├── Core/
│   │   ├── Services/         # Business logic (Checkout, Product, Home, Wallet…)
│   │   ├── Datatables/       # Yajra DataTable definitions
│   │   ├── Enums/            # Order status, coupon type, payment method…
│   │   └── Helpers/          # SKU generation, media upload, Firebase
├── routes/
│   ├── admin.php             # Admin dashboard routes
│   └── apis/V1/              # public · auth · user · notifications
└── resources/views/          # Blade templates
```

---

## 🧩 Technical Challenges & Solutions

### 1. Weak internet in Sudan — performance, caching & lean API payloads

**Challenge:** Mobile data in Sudan is slow and expensive. Sending the full database record for every product on every screen wastes bandwidth and slows the app — especially on home and catalog lists where users only need a small card preview.

**Solution:** Designed every read path around **minimum necessary data**:

- Return only the fields each screen actually displays — never ship full model dumps to the mobile client.
- Use a dedicated API response layer so list views, detail pages, and admin tables each expose a tailored shape.
- Cache data that changes rarely (banners, categories, app settings) and invalidate that cache when admins update the source — so repeat visits do not hammer the database.
- Pre-compute heavy metrics (sales count, ratings, view counts) on the product record and refresh them when orders or reviews change, instead of running aggregates on every list request.
- Serve compressed WebP thumbnails in lists and reserve full-size images for the product detail screen.

---

### 2. Product variants — color, size, SKU & stock per combination

**Challenge:** Each product can have many sellable combinations (e.g. Blue / L, Red / M). Stock, fulfillment, and package stickers must track **which combination** was sold. On top of that, admins need to add, edit, or remove combinations without breaking open carts, past orders, or stable variant references in checkout.

**Solution:** Split the catalog into a **parent product** and **child variants** (color, size, SKU, stock per combination):

- One price on the product — variants represent inventory identity, not separate pricing.
- Product-level stock summary kept in sync with variant totals for quick list display.
- Checkout always references the variant record, not the SKU string — so SKU edits in admin do not break in-flight orders.
- On admin save, existing combinations keep their IDs (update in place), new ones are created, and removed ones are dropped — the API never returns deleted variants. A variant already in the customer’s cart stays valid as long as it still exists; the ID does not change on edit, only when that combination is removed.

### 3. Checkout, coupons & race conditions

**Challenge:** Two customers can try to buy the last unit at the same time. A limited-use coupon can be applied twice in parallel. Wallet balance can be double-spent if stock deduction and payment are not handled as one atomic operation.

**Solution:** Run the full checkout inside a **single database transaction** with row-level locking:

- Lock variant stock rows before decrementing — merge duplicate cart lines for the same variant first.
- Lock the coupon row when a code is applied — validate rules (expiry, minimum order, one use per customer) before marking it used.
- Lock the wallet row before debit — reject the order if balance is insufficient inside the same transaction.
- If any step fails, the entire order, payment, stock change, and coupon usage roll back together.

---

### 4. Bandwidth-aware home screen — fast first load, sections on demand

**Challenge:** Loading every home section (featured, best sellers, recommended, new arrivals, most viewed, top rated) in one large response wastes bandwidth on first open. Most users only scroll the top of the screen.

**Solution:** **Two-tier loading**:

1. **Home bootstrap** — one lean response with banners, main categories, and a short preview of key sections (e.g. featured and best sellers), controlled by admin toggles. Stable content is cached; product previews stay fresh enough for personalization such as favorites.
2. **Section endpoints** — each full list (new arrivals, most viewed, recommended, etc.) is a separate paginated request, fetched only when the user taps “See all” or opens that section.

---

## 📄 License

Private commercial project — source shared for **portfolio purposes only**. Not for redistribution or reuse.
