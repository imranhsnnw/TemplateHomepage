# Zentral Source - Sourcing Platform Homepage

A modern, responsive homepage for a manufacturing sourcing platform built with Next.js, React, Tailwind CSS, and GSAP animations.

## Features

- **Global Navigation Bar** - Sticky navigation with search, menu items, language selector, and auth buttons
- **Product Categories Grid** - Visual grid showcasing top-level product lines
- **Animated Hero Section** - GSAP-powered text animations with rotating taglines
- **Buyer & Supplier Sections** - Dedicated sections for both user types with clear CTAs
- **Value Proposition** - End-to-end sourcing solution highlights
- **How It Works** - Step-by-step guides for buyers and suppliers
- **Featured Suppliers Carousel** - Auto-rotating showcase of partner suppliers
- **Testimonials** - Customer testimonials from buyers and suppliers
- **Footer** - Comprehensive footer with sitemap, social links, and legal pages

## Tech Stack

- **Next.js 14** - React framework with App Router
- **React 18** - UI library
- **TypeScript** - Type safety
- **Tailwind CSS** - Utility-first CSS framework
- **GSAP** - Animation library for smooth transitions

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm, yarn, or pnpm package manager

### Installation

1. Install dependencies:

```bash
npm install
# or
yarn install
# or
pnpm install
```

2. Run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser to see the homepage.

## Project Structure

```
templating/
├── app/
│   ├── globals.css          # Global styles and Tailwind imports
│   ├── layout.tsx            # Root layout component
│   └── page.tsx              # Main homepage
├── components/
│   ├── NavigationBar.tsx     # Global navigation component
│   ├── ProductCategoriesGrid.tsx
│   ├── HeroSection.tsx       # Hero with GSAP animations
│   ├── BuyerSection.tsx      # Buyer-focused section
│   ├── SupplierSection.tsx   # Supplier-focused section
│   ├── ValueProposition.tsx
│   ├── HowItWorks.tsx
│   ├── FeaturedSuppliers.tsx # Carousel component
│   ├── Testimonials.tsx
│   └── Footer.tsx
├── package.json
├── tailwind.config.js
├── tsconfig.json
└── next.config.js
```

## Component Architecture

All components are modular and self-contained:
- Each component is in its own file
- Components use TypeScript for type safety
- Tailwind CSS classes for styling
- GSAP animations in HeroSection for text rotation
- Responsive design with mobile-first approach

## Customization

### Colors

Edit `tailwind.config.js` to customize the color scheme. The primary color is currently set to a blue palette.

### Content

Update component files in the `components/` directory to modify content, add new sections, or adjust layouts.

### Animations

GSAP animations are configured in `components/HeroSection.tsx`. Adjust timing, easing, and effects as needed.

## Build for Production

```bash
npm run build
npm start
```

## License

This project is created for the Zentral Source platform.

