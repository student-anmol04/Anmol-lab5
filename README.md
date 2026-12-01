# Foodie — Food Delivery App (Capstone Lab Assignment 5)

## Theme
**Option 4: Food Delivery App** — A responsive static web interface for discovering food categories, browsing featured restaurants, viewing promotional offers, reading customer testimonials, and subscribing to deals.

## Sections Implemented
- **Header & Navigation:** Brand logo (`Foodie`), internal navigation links, Login/Sign Up actions, and an accessible `Skip to main content` link.
- **Hero Banner & Search Bar:** Two-column hero banner with headline, tagline, CTA button, and an interactive location/category search bar.
- **Browse by Category:** 6-column responsive grid featuring Pizza, Burgers, Sushi, Indian, Chinese, and Desserts.
- **Featured Restaurants:** 4-column card grid displaying restaurant photos, names, cuisine types, and ratings.
- **Promo Offers (`<aside>`):** 3-card promotional banner highlighting discounts and free delivery offers.
- **Customer Testimonials:** 3-column review grid with customer avatars, 5-star ratings, and quotes.
- **Newsletter Sign-Up Form:** Accessible form with `<label>`, `required` validation, and placeholders.
- **Footer:** Brand summary, quick navigation links, inline SVG social media icons, and copyright notice.

## Layout Techniques & Breakpoints
- **CSS Flexbox:** Used for the header bar, navigation links, search bar, promo offer rows, sign-up form, and footer layout.
- **CSS Grid:** Used for the hero layout, category cards, featured restaurant cards, promo offers, and testimonials.
- **Breakpoints:**
  - **Desktop (`>= 1024px`):** Full multi-column grids (6-col categories, 4-col restaurants, 3-col offers & testimonials).
  - **Tablet (`<= 768px`):** Stacks header items vertically and collapses card grids into single-column layouts.
  - **Mobile (`<= 480px`):** Scales root font size (`15px`), adjusts hero typography, and stacks form inputs and buttons cleanly.

## How to Run
1. Download or clone the repository (`Food-Delivery-App`).
2. Ensure the `images/` folder contains the referenced image assets.
3. Open `index.html` directly in any modern web browser.