# Modern E-Commerce Store with Dark Mode Support

A sophisticated e-commerce storefront built with Next.js, React, and TailwindCSS. Features comprehensive dark mode support, animations, and a modular component system.

## Features

### 🌓 Complete Dark Mode Support
- Global dark mode implementation across all components
- Smooth transitions between light and dark themes
- User preference saved in localStorage
- Respects user system preferences with override capability
- Base color system for effortless theme development

### 🎨 UI/UX Enhancements
- Animated theme toggle with visual feedback
- Interactive product cards with hover effects
- Page transition animations
- Pulse, fade, and bounce animations for enhanced interactivity
- Responsive design for all screen sizes

### 🏗️ Architecture
- Modular component system
- React Context for global state management
- Central configuration through site-config.js
- Full TypeScript support
- Optimized for performance with proper code splitting

### 🧩 Components
- Enhanced product display with hover effects
- "You May Also Like" recommendations
- "Why Choose This Product" features section
- Newsletter signup with validation
- Breadcrumb navigation
- Payment integration with conditional rendering based on API keys

## Project Structure

```
app/
├── components/          # Shared UI components
│   ├── AddToCartButton.tsx
│   ├── AppFooter.tsx
│   ├── Breadcrumb.tsx
│   ├── Navbar.tsx
│   ├── Newsletter.tsx
│   ├── PageTransition.tsx
│   ├── PaymentButtons.tsx
│   ├── ProductCard.tsx
│   ├── ProductFeatures.tsx
│   ├── RelatedProducts.tsx
│   └── ThemeToggle.tsx
├── config/              # Configuration files
│   └── site-config.js   # Centralized site settings
├── lib/                 # Context providers and utilities
│   ├── CartContext.tsx  # Shopping cart state management
│   └── UIContext.tsx    # UI state including dark mode
├── models/              # Data models
├── styles/              # Global styles
└── utils/               # Helper functions
```

## Dark Mode Implementation

The dark mode is implemented using a combination of:

1. **TailwindCSS** - Using `darkMode: 'class'` in the configuration
2. **next-themes** - For theme detection and management
3. **CSS Variables** - For seamless color transitions
4. **React Context** - For global theme state management

The system respects user preferences while allowing overrides, and the theme setting persists across sessions.

## Configuration System

All site customization is done through `site-config.js`, which includes:

- Branding (name, logo, colors)
- Content (headings, descriptions, CTAs)
- Feature toggles (dark mode, animations, payment methods)
- Default settings and fallbacks

This centralized approach makes it easy to customize the store without changing component code.

## Getting Started

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

## Environment Variables

Create a `.env.local` file with the following:

```
STRIPE_PUBLIC_KEY=your_stripe_public_key
HELEKET_API_KEY=your_heleket_api_key
```

## Customization

### Colors

The color system is based on CSS variables that are dynamically swapped between light and dark modes. Customize the colors in `app/globals.css`.

### Content

Edit the text, headings, links, and other content in `app/config/site-config.js`.

### Components

All components are modular and can be customized or extended. They automatically adapt to dark mode through the use of TailwindCSS's dark: variant classes.

## Performance Considerations

- Next.js App Router for optimal performance
- Proper use of client and server components
- Image optimization with next/image
- CSS optimizations with Tailwind
- Animations respect "prefers-reduced-motion" setting
# store
