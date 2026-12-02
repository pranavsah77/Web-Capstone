# Wanderlust — Travel Agency Website (Web Dev I Lab Assignment 5)

## 1. Project Title & Theme
- **Project Title:** Wanderlust Travel Agency
- **Theme:** Travel Agency Website (Option 5)

## 2. Sections Implemented
- **Header & Navigation:** Sticky header with custom SVG compass logo, brand title, internal section links, and an accessible "Skip to main content" link.
- **Hero Banner:** Full-width scenic banner with gradient overlay, fade-up CSS keyframe animation, tagline, and primary call-to-action button.
- **Popular Destinations:** 4-column CSS Grid showcasing Maldives, Paris, Bali, and New York with hover zoom effects.
- **Tour Packages:** 3-column CSS Grid displaying package highlights, duration, pricing, and booking triggers.
- **How It Works, Itinerary & Travel Tips:** 3-step booking guide, a 5-day structured Paris itinerary (`<ol>`), and a semantic `<aside>` checklist.
- **Testimonials & Blog:** Traveler reviews with star ratings and a 3-column travel blog preview section.
- **Trip Inquiry Form:** Accessible contact/booking form with associated `<label>` elements, placeholders, and `required` validation.
- **Footer:** Quick navigation links, inline SVG social media icons, and copyright details.

## 3. Breakpoints & Layout Techniques
- **CSS Flexbox:** Used for the header bar, navigation links, package card footers, social icon rows, and site footer.
- **CSS Grid:** Used for destination cards (`repeat(4, 1fr)`), tour packages/reviews/blog (`repeat(3, 1fr)`), itinerary/aside split (`2fr 1fr`), and contact layout.
- **Responsive Breakpoints:**
  - `>= 1024px` (Desktop): Full multi-column grids and horizontal navbar.
  - `<= 1024px` (Small Laptop): 2-column card grids and stacked itinerary/contact wrappers.
  - `<= 768px` (Tablet): Stacked header navigation and single-column (`1fr`) card layouts.
  - `<= 480px` (Mobile): Compact hero height, stacked package footers, and mobile-optimized form padding.

## 4. How to Run Locally
1. Clone or download this repository.
2. Open the project folder and double-click `index.html` to view it in any modern web browser (or launch with VS Code Live Server).