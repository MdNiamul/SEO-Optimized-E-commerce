1. Brief Overview of Structure and Logic
Folder Structure:

public/ – Static assets like images, favicon, SVG files.

src/ – Source code (React/Next.js components and pages).

src/components/ – Reusable UI components (ProductCard, Header, Footer, etc).

src/pages/ – Application pages (Home, Product details, Checkout, etc).

src/store/ – Redux Toolkit store and slices for managing state (cart, user, products).

src/utils/ – Utility functions (API calls, formatting, etc).

styles/ – Global and component-specific styles (Tailwind CSS configured).

Logic:

Fetch products from external API (https://fakestoreapi.com/products).

Products displayed in a responsive grid on the homepage.

User can add/remove items to/from the cart (Redux manages cart state).

Checkout page collects user info with validation.

Routing managed by Next.js for fast page loads.

State management with Redux Toolkit for predictable app behavior.

2. SEO Techniques Used
Dynamic Meta Tags:

Each page has tailored <title>, <meta name="description">, and Open Graph (og:) tags.

Twitter card tags included for better link previews on social platforms.

Semantic HTML:

Proper use of HTML5 semantic tags (<main>, <header>, <section>, <article>, <footer>) for better accessibility and SEO.

Optimized Image Handling:

Images use Next.js <Image> component (if Next.js) or loading="lazy" attribute for lazy loading.

Proper alt attributes on images to improve accessibility and SEO.

Sitemap and robots.txt:

Included to help search engines crawl and index the site properly.

Clean URL Structure:

Meaningful and SEO-friendly URLs for products and categories.

Performance Optimization:

Static Site Generation (SSG) or Server Side Rendering (SSR) used for fast page loads.

Code splitting and optimized bundle sizes.

