<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=180&section=header&text=SwipeShop&fontSize=42&fontColor=fff&animation=twinkling&fontAlignY=32&desc=Tinder-style%20swipe%20shopping%20%7C%20React%20%2B%20TypeScript%20%2B%20Vite&descAlignY=55&descSize=16"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=800&lines=SwipeShop;Swipe%2Bright%2Bto%2Bwishlist;Swipe%2Bup%2Bto%2Badd%2Bto%2Bcart;React%2B%252B%2BTypeScript%2B%252B%2BCapacitor" alt="Typing SVG" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/ankit-notnani-24b11823a)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ankitnotnani6497@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ankitnotnani/SwipeShop)

</div>

---

## 1. Live URLs

| What | URL | Notes |
|---|---|---|
| Source code | https://github.com/Ankitnotnani/SwipeShop | This repo |

There is no hosted deployment right now. Run it locally with `npm run dev` (steps below).

---

## About the Project

A Tinder-style shopping app. One product at a time: swipe right to wishlist, swipe up to add to cart, swipe left to skip. Built mobile-first with React, TypeScript and Vite, with a Capacitor config for iOS.

It is a front-end project with a small built-in product catalog. There is no backend and no real payment.

---

## Features

| Gesture | Action |
|---|---|
| Swipe right | Add to wishlist |
| Swipe up | Add to cart |
| Swipe left | Skip product |
| Double tap | Add to wishlist |

Works with touch on mobile and mouse drag on desktop.

- Category tabs to filter products (Electronics, Clothing, Beauty, Sports, Home, Accessories and more)
- Real-time search as you type
- Cart and wishlist with add, remove and clear actions, kept in app state (React Context + useReducer)
- Toast feedback on swipes and actions
- Cart page with total price and a demo checkout that shows an "order placed" message and clears the cart
- Capacitor configuration for iOS (`capacitor.config.ts`)

---

## Tech Stack

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge&logo=shadcnui&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=for-the-badge&logo=capacitor&logoColor=white)

| Layer | Tech |
|---|---|
| Frontend | React 18, TypeScript, Vite |
| UI | shadcn/ui, Radix UI |
| Styling | Tailwind CSS |
| State | React Context API with useReducer |
| Routing | React Router v6 |
| Mobile | Capacitor (iOS config) |

---

## Project Structure

```
SwipeShop/
├── src/
│   ├── components/
│   │   ├── ProductCard.tsx      Swipe card with gesture handling
│   │   ├── CategoryTabs.tsx     Category filter tabs
│   │   ├── SearchBar.tsx        Search bar
│   │   └── Navigation.tsx       Bottom navigation
│   ├── pages/                   Home, Wishlist, Cart, NotFound
│   ├── context/ShopContext.tsx  Global state (useReducer)
│   ├── data/products.ts         Product catalog and categories
│   └── hooks/                   use-mobile, use-toast
├── capacitor.config.ts
└── vite.config.ts
```

---

## Getting Started

Needs Node.js 18+.

```bash
git clone https://github.com/Ankitnotnani/SwipeShop.git
cd SwipeShop
npm install
npm run dev
```

Open http://localhost:5173. Build with `npm run build` (output in `dist/`).

---

## Team and Contributions

**Ankit Notnani**
- ProductCard swipe engine: touch and mouse gestures, left/right/up detection, overlays, double tap
- CategoryTabs and category filtering on the Home page
- SearchBar with real-time filtering
- Product catalog (`products.ts`)
- UI polish: overlays, animations, responsive layout, Tailwind styling

**Kushagra Agarwal**
- Global state with Context API and useReducer
- Cart and Wishlist pages
- Routing with React Router v6
- Capacitor setup for iOS

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer"/>

</div>
