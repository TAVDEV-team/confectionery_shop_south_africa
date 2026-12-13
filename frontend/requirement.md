# Technical Engineering Specification: Local Confectionery Digital Menu & Quick-Order Web App

**Document Version:** 1.0

**Stack:** Next.js (App Router), TypeScript, Tailwind CSS, Lucide Icons

**Architecture Type:** Static / Client-Side State (No Backend / No Database in v1)

**Target Environments:** Mobile-first (375px+ viewport), Low-bandwidth / 3G–4G connections, Desktop responsive

---

## 1. System Overview & Technical Objectives

Build a fast, lightweight, single-page digital menu and quick-order web application tailored for walk-in and break-time customers in South Africa.

### Core Engineering Goals

* **Sub-1.5s Load Performance:** Minimize bundle size, avoid heavy third-party UI/animation libraries, and optimize assets for spotty mobile reception and metered mobile data.
* **Single Source of Truth:** All menu items, categories, prices, operating hours, and contact endpoints must live in a single typed configuration file (`src/data/menu.ts`) so non-structural updates require editing one file without touching UI components.
* **Zero-Backend Order Flow:** Users build an order list in client-side state and dispatch a formatted, pre-filled order message directly to WhatsApp via `[https://wa.me/](https://wa.me/)`.
* **v2 Backend Readiness:** Structure TypeScript interfaces and data models cleanly so migrating from static data to a REST/GraphQL API or database in future versions requires minimal component refactoring.

---

## 2. Project Directory Structure

```text
src/
├── app/
│   ├── layout.tsx              # Root layout, Google/local font config, SEO & OpenGraph metadata
│   ├── page.tsx                # Main digital menu & quick-order interface
│   ├── globals.css             # Tailwind directives, custom CSS variables, print styles
│   └── qr/
│       └── page.tsx            # Dedicated printable counter poster with QR code
├── components/
│   ├── Header.tsx              # Shop title, live open/closed status badge, hours, Call/WhatsApp CTAs
│   ├── FilterBar.tsx           # Sticky horizontal category pills + real-time search input
│   ├── MenuSection.tsx         # Category heading + responsive grid/list of MenuItemCard
│   ├── MenuItemCard.tsx        # Item details, Rand price, dietary/promo badges, +/- quantity stepper
│   ├── QuickOrderBar.tsx       # Fixed bottom summary bar showing item count & total Rand amount
│   ├── OrderReviewModal.tsx    # Slide-up drawer/modal to review items, select pickup note, send to WhatsApp
│   ├── LocationSection.tsx     # Address, landmark notes, and external Google Maps link
│   └── Footer.tsx              # Hours summary, quick links, and agency attribution link
├── data/
│   └── menu.ts                 # Static shop configuration, categories, and menu items
├── types/
│   └── menu.ts                 # Strict TypeScript interfaces and union types
└── utils/
    ├── formatCurrency.ts       # Consistent South African Rand (R) formatting helper
    ├── shopStatus.ts           # Timezone-aware (Africa/Johannesburg) Open/Closed status checker
    └── whatsappBuilder.ts      # Encodes selected items, quantities, and total into a clean wa.me URL

```

---

## 3. Data Models (`src/types/menu.ts`)

Implement strict TypeScript definitions to enforce data consistency across components:

```typescript
export type CategoryId =
  | 'all'
  | 'under-20'
  | 'combos'
  | 'pastries'
  | 'sweets'
  | 'drinks'
  | 'share-packs';

export type ItemBadge = 'Popular' | 'Fresh Daily' | 'Web Special' | 'Best Value';

export interface OperatingHour {
  days: string;       // e.g., "Mon – Fri"
  open: string;       // 24h format: "06:00"
  close: string;      // 24h format: "18:00"
  dayIndices: number[]; // 0 = Sunday, 1 = Monday ... 6 = Saturday
}

export interface ShopConfig {
  name: string;
  tagline: string;
  whatsappNumber: string; // International format without '+' or spaces, e.g., "27820000000"
  phoneNumber: string;    // e.g., "+27 82 000 0000"
  address: string;
  landmarkNote: string;   // e.g., "2-minute walk from the main factory gate"
  googleMapsUrl: string;
  timezone: string;       // "Africa/Johannesburg"
  hours: OperatingHour[];
  attribution: {
    label: string;        // "Tavdev"
    url: string;          // "https://tavdev.com?utm_source=confectionery_menu&utm_medium=footer"
  };
}

export interface MenuItem {
  id: string;
  name: string;
  description: string;
  priceZar: number;
  category: Exclude<CategoryId, 'all' | 'under-20'>;
  badge?: ItemBadge;
  isAvailable: boolean;
  imageUrl?: string;      // Optional compressed WebP (< 40KB)
}

export interface CartItem {
  item: MenuItem;
  quantity: number;
}

```

---

## 4. Functional Specifications

### 4.1 Header & Live Shop Status (`Header.tsx` & `utils/shopStatus.ts`)

* **Display Elements:** Shop name, short tagline, operating hours schedule, and two primary action buttons: **Call** (`tel:`) and **WhatsApp** (`[https://wa.me/](https://wa.me/)...`).
* **Dynamic Open/Closed Badge:** Calculate current local time in `Africa/Johannesburg` (`SAST`, UTC+2) on the client side and display a clear visual status pill:
* **Open Now** (green dot + closing time, e.g., *"Open · Closes at 18:00"*)
* **Closed** (amber/red dot + next opening time)


* Handle hydration safely (`useEffect` or fallback neutral state) to avoid server/client timezone mismatch warnings in Next.js.

### 4.2 Sticky Search & Category Filter (`FilterBar.tsx`)

* **Sticky Positioning:** Sticks cleanly below the top edge on scroll (`sticky top-0 z-20`) with subtle backdrop blur and bottom border.
* **Search Input:** Instant case-insensitive filtering matching `MenuItem.name` or `MenuItem.description`. Include a one-tap clear (`X`) button when text is entered.
* **Category Pills:** Horizontal scrollable strip (`overflow-x-auto no-scrollbar`) with active state highlighting:
* `All`
* `Under R20` (computed dynamically where `priceZar <= 20`)
* `Tea-Time Combos`
* `Cakes & Pastries`
* `Sweets & Chocolates`
* `Cold Drinks`
* `Share Packs`


* **Empty State:** If a search/filter combination yields zero results, display a clean message with a **"Reset Filters"** button.

### 4.3 Menu Grid & Item Cards (`MenuSection.tsx` & `MenuItemCard.tsx`)

* **Layout:** Single-column compact cards on mobile (`< 640px`), 2-column grid on tablet (`640px–1024px`), 3-column grid on desktop (`> 1024px`).
* **Card Anatomy:**
* Title, concise 1–2 line description, and optional badge pill (`Popular`, `Fresh Daily`, `Web Special`, `Best Value`).
* Bold, high-contrast price formatted via `formatCurrency.ts` (e.g., `R15` for whole numbers, `R15.50` when cents exist).
* **Availability State:** If `isAvailable === false`, mute card opacity slightly, display a `Sold Out` tag, and disable the add button.
* **Quantity Control:**
* When `quantity === 0`: Render a clear `+ Add` button (minimum touch target `44px × 44px`).
* When `quantity > 0`: Render a compact `- [qty] +` stepper control with active border highlight on the card.




* **Images (Optional):** If `imageUrl` is omitted, cards must still look balanced and intentional without empty broken image boxes. If provided, use `next/image` with lazy loading and strict `< 40KB` WebP assets.

### 4.4 Quick-Order Bar & WhatsApp Checkout Drawer (`QuickOrderBar.tsx`, `OrderReviewModal.tsx`, `utils/whatsappBuilder.ts`)

* **Floating Bottom Bar (`QuickOrderBar.tsx`):**
* Visible only when total items in cart `> 0`.
* Displays total item count badge, formatted subtotal in Rand (`R`), and a primary CTA button: **"Review & Order"**.


* **Order Review Modal / Drawer (`OrderReviewModal.tsx`):**
* Lists selected items with `+` / `-` / `Remove` controls and a **"Clear All"** option.
* Optional quick-select **Pickup Window** pills (e.g., *"In 10 mins"*, *"Tea Break (10:00)"*, *"Lunch (13:00)"*, *"Custom"*).
* Optional short note input (e.g., *"Extra serviettes"* or *"No ice"*).
* Primary CTA: **"Send Order on WhatsApp"**.


* **WhatsApp Payload Format (`utils/whatsappBuilder.ts`):**
* Must URL-encode (`encodeURIComponent`) a structured, readable plain-text receipt:
```text
Hi! I'd like to place a menu order:

• 2x Factory Tea Combo (R32) = R64
• 1x Fresh Cream Doughnut (R18) = R18

Total: R82
Pickup: Tea Break (10:00)
Note: Extra serviettes

```


* Target URL: `[https://wa.me/$](https://wa.me/$){shopConfig.whatsappNumber}?text=${encodedMessage}` (opens in `_blank` with `rel="noopener noreferrer"`).



### 4.5 Printable Counter QR Route (`/qr/page.tsx`)

* Create a dedicated route (`/qr`) designed to be printed on A4/A5 paper and placed on the shop counter.
* Includes:
* High-contrast headline (*"Skip the Queue — Scan to View Our Menu & Pre-Order on WhatsApp"*).
* Crisp SVG QR code pointing to the deployed root URL with query parameter `/?src=qr_counter`.
* Print-friendly CSS (`@media print`) that hides navigation/footer clutter and centers the poster cleanly on a single page.



### 4.6 Location & Footer (`LocationSection.tsx` & `Footer.tsx`)

* **Location Block:** Street address, practical landmark directions from nearby entrances, operating hours table, and a **"Get Directions"** button linking to `googleMapsUrl`.
* **Footer Attribution:** Clean, understated credit line linking to `ShopConfig.attribution.url` with `target="_blank"` and `rel="noopener noreferrer"`.

---

## 5. UI/UX & Visual Design Guidelines

* **Color Palette:** Warm, high-contrast bakery/confectionery theme:
* **Background:** Warm Alabaster / Off-White (`#FAF7F2`)
* **Card Surface:** Pure White (`#FFFFFF`) with subtle warm border (`#E8E0D5`)
* **Primary Text:** Deep Espresso (`#1F1712`) — must meet WCAG AA contrast (`>= 4.5:1`) for outdoor sunlight readability
* **Secondary Text:** Warm Slate/Cocoa (`#5C4F46`)
* **Primary Accent (CTAs / Active States):** Terracotta / Warm Amber (`#C85A17` or `#D97706`) with crisp white text
* **WhatsApp CTA Accent:** Emerald Green (`#15803D`) for immediate visual recognition


* **Typography:** Clean, legible geometric or humanist sans-serif via `next/font/google` (e.g., `Plus Jakarta Sans` or `Inter`), using `tabular-nums` on all prices and quantity counters so numbers align neatly.
* **Touch Accessibility:** Every interactive button, filter pill, and stepper control must have a minimum clickable area of `44px × 44px` and clear `:focus-visible` outlines.

---

## 6. Performance, SEO & Analytics Requirements

* **Bundle & Asset Discipline:**
* Do not install Redux, Zustand, Framer Motion, or heavy component suites; use React `useState` / `useMemo` and CSS transitions.
* Keep initial First Load JS under `100 KB` gzipped.


* **SEO & Social Sharing (`app/layout.tsx`):**
* Configure complete `Metadata` export including `title`, `description`, `openGraph`, and `twitter` cards so sharing the link inside WhatsApp chats generates a clean, trustworthy preview card.


* **Traffic & Attribution Tracking:**
* Integrate `@vercel/analytics` (lightweight, zero-cookie script).
* Preserve URL query parameters (such as `?src=qr_counter` or `?src=whatsapp`) cleanly without breaking client-side filtering.



---

## 7. Placeholder Seed Data (`src/data/menu.ts`)

Populate `src/data/menu.ts` with realistic South African confectionery and snack-shop items across all categories (`combos`, `pastries`, `sweets`, `drinks`, `share-packs`) so the application is immediately testable end-to-end:

* **Tea-Time Combos:** *Pie & 330ml Cold Drink Combo (R32)*, *2x Vetkoek & Mince + Tea/Coffee (R35)*, *Sausage Roll & 300ml Juice (R28)*
* **Cakes & Pastries:** *Fresh Cream Doughnut (R18)*, *Traditional Koeksisters — 2 Pack (R15)*, *Peppermint Crisp Tart Slice (R24)*, *Chocolate Muffin (R16)*
* **Sweets & Chocolates:** *Homemade Coconut Ice — 100g (R14)*, *Assorted Fudge Squares — 4 Pack (R20)*, *Milk Tartlets — 2 Pack (R18)*
* **Cold Drinks:** *330ml Assorted Fizzy Can (R15)*, *500ml Still Water (R12)*, *300ml 100% Fruit Juice (R16)*
* **Share Packs:** *Shift Break Sweet Box — 12 Pieces (R55)*, *Office & Team Pastry Platter — 8 Assorted (R95)*

---

## 8. Acceptance Criteria & QA Checklist

Before marking the build complete, developers must verify:

1. **Responsive Layout:** Zero horizontal overflow at `360px`, `375px`, `768px`, and `1280px` widths.
2. **Search & Filter Accuracy:** Category tabs, `Under R20` filter, and keyword search work smoothly together and reset cleanly.
3. **Cart & Math Integrity:** Adding, incrementing, decrementing, and removing items updates item counts and Rand totals accurately.
4. **WhatsApp Deep Link:** Clicking **"Send Order on WhatsApp"** opens WhatsApp on both Android/iOS mobile and WhatsApp Web with properly encoded line breaks and currency symbols.
5. **Timezone Accuracy:** Open/Closed badge accurately reflects `Africa/Johannesburg` (`SAST`) hours across weekdays and weekends.
6. **Print View:** Navigating to `/qr` and triggering browser print (`Ctrl+P` / `Cmd+P`) renders a clean single-page poster with a scannable QR code.
7. **Lighthouse Audit:** Mobile Lighthouse scores of **95+ Performance**, **95+ Accessibility**, and **100 Best Practices / SEO**.