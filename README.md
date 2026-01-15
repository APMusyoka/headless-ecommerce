# Headless E-Commerce Store

A modern e-commerce storefront using headless CMS/commerce backend (Shopify Storefront API or Strapi) with a complete shopping experience.

## 🚀 Features

- 🛍️ **Product Catalog** - Organized categories and collections
- 🔍 **Search & Filter** - Advanced product discovery
- 📦 **Product Pages** - Detailed views with variants and options
- 🛒 **Shopping Cart** - Full cart management
- ❤️ **Wishlist** - Save favorite items
- 💳 **Checkout Flow** - Seamless purchase process
- 👤 **User Authentication** - Account management
- 📱 **Responsive Design** - Mobile-first approach
- 🖼️ **Image Galleries** - Zoom and product previews
- ⭐ **Reviews & Ratings** - Social proof integration
- 🚚 **Shipping Calculator** - Real-time shipping estimates
- 🏷️ **Discount Codes** - Promo code support

## 🛠️ Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Backend**: Shopify Storefront API / Strapi
- **Styling**: Tailwind CSS
- **State Management**: Zustand / React Context
- **Images**: Next.js Image optimization
- **Search**: Algolia (optional)
- **Deployment**: Vercel

## 📋 Prerequisites

- Node.js 18+ and npm/yarn/pnpm
- Shopify Partner account (free) OR Strapi setup
- Git

## 🏁 Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Set up backend

**Option A: Shopify Storefront API**
1. Create a Shopify Partner account
2. Create a development store
3. Generate Storefront API access token

 **Option B: Strapi**
1. Set up Strapi backend
2. Configure product content types

### 3. Environment variables

Create a `.env.local` file:

```env
# For Shopify
NEXT_PUBLIC_SHOPIFY_STORE_DOMAIN=your-store.myshopify.com
NEXT_PUBLIC_SHOPIFY_STOREFRONT_ACCESS_TOKEN=your_token

# For Strapi
NEXT_PUBLIC_STRAPI_URL=http://localhost:1337
```

### 4. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 💼 Project Info

- **Estimated Build Time**: 15-22 hours
- **Target Market**: E-commerce businesses, fashion brands, merchants
- **Project Value**: $1,500 - $5,000 per client

## 📚 Documentation

See the [/docs](./docs/) folder for detailed documentation.

---

Built with ❤️ for modern commerce
