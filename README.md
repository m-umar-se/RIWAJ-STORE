# RIWAJ-STORE
RIWAJ STORE is a responsive multi-page online clothing and fashion accessories storefront built with semantic HTML5 and modular CSS3. Designed for smooth browsing across desktop and mobile devices, it includes a hero landing page, direct category anchor navigation , a brand story page, and a customer contact form.

## Project Overview & Features
- **Consistent Header & Navigation:** Features the `RIWAJ STORE` brand logo and top-level navigation links (`Home`, `Products`, `About`, `Contact`) across all pages with hover state feedback.
- **Hero Section & Category Exploration:** Includes a full-width fashion hero banner with a call-to-action button and three category cards (`Women's Collection`, `Men's Collection`, and `Accessories`) that jump directly to matching sections on the Products page (`#women`, `#men`, `#accessories`) with smooth scrolling.
- **Categorized Product Grids:** Displays items under dedicated headings in uniform Flexbox card rows (`display: flex`, `flex-wrap: wrap`, `gap`), complete with product titles, short descriptions, prices in `Rs.`, hover lift effects, and `Order Now` buttons.
- **Portrait Image Framing:** Uses `object-fit: cover` paired with `object-position: top` on card images so faces and upper details remain visible without unwanted top cropping.
- **Responsive Layout:** Adapts multi-column layouts and navigation spacing on smaller screens using a `@media (max-width: 768px)` breakpoint.
- **Brand Story & Customer Contact:** Includes an `About` page highlighting RIWAJ's mission and a `Contact` page with store contact details and a structured message form.

## Project Structure & Pages
- `home.html` — Landing page with the navigation bar, hero banner, `Our Collections` category cards, and promotional callout section.
- `products.html` — Product catalog organized into `#women` (`Women's Collections`), `#men` (`Men's Collections`), and `#accessories` (`Accessories`) sections.
- `about.html` — Brand introduction, store imagery, mission statement, and link to browse products.
- `contact.html` — Store contact information (`RIWAJ`, `info@riwaj.com`, `Pakistan`) alongside a `Send Us a Message` form (`Your Name`, `Email Address`, `Subject`, `Your Message`).
- `style.css` — Centralized stylesheet managing typography (`Arial, sans-serif`), color palette (`#243C35` deep forest green, `#C49B63` / `#B58B52` warm gold, `#FAF9F6` cream background, `#FFFFFF` card surfaces), Flexbox grids, and mobile responsiveness.

## Technologies Used
- **HTML5** for page structure, semantic sections, forms, and anchor navigation
- **CSS3** for layout styling, Flexbox alignment, hover transitions, smooth scrolling, and responsive media queries

## Group Members
- **Muhammad Umar** (26F-3074)
- **Mujtaba Anjum** (26F-3088)
- **Faizan Haider** (26F-3087)
