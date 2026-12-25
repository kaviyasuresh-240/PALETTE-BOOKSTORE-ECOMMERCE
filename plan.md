# PALETTE | Pixel & Pages - Project Plan

**Tagline:** Every Story Has Its Own Shade

## 1. Project Overview

PALETTE | Pixel & Pages is a React-based bookstore e-commerce website selling physical books (Pages) and e-books (Pixel).

The website helps readers discover books through trending collections, best sellers, new releases, genre browsing and search.

**Tech Stack:** React, Vite, Tailwind CSS, shadcn/ui, React Router, JSON and localStorage.

The project is frontend-only and runs on localhost.

---

## 2. Page List

| Page | Route | Purpose |
|------|-------|---------|
| Home | `/` | Book discovery and featured collections |
| Product List | `/products` | Browse, search, filter and sort books |
| Product Detail | `/products/:id` | View book details and purchase options |
| Cart | `/cart` | Manage selected books and totals |
| Checkout | `/checkout` | Delivery details and mock payment |
| Login | `/login` | Simulated login and registration |

Additional pages planned: Order History, Order Confirmation and 404 Not Found.

---

## 3. Types of UI

| Page | UI Type |
|------|---------|
| Home | Landing Page |
| Product List | Listing Page |
| Product Detail | Detail Page |
| Cart | Listing and Summary Page |
| Checkout | Multi-Step Form Page |
| Login | Form Page |
| Order History | Dashboard/List Page |

---

## 4. Home Page Components

1. **Navbar:** PALETTE branding, tagline, Home, Books, Trending, New Releases, Login and Cart.
2. **Hero:** "Every Book Opens a New World", description, Explore Books button and physical book/e-reader placeholders.
3. **Search:** Search by title, author or genre.
4. **Browse by Genre:** Romance, Fantasy, Mystery, Thriller, Science Fiction and Nonfiction.
5. **Trending Now:** Four book cards with cover, title, author, price, format and View Details.
6. **Best Sellers:** Four book cards.
7. **New Releases:** Four book cards.
8. **Read Your Way:** Pixel (E-Books) and Pages (Physical Books).
9. **Footer:** About, Contact, Quick Links and copyright.

---

## 5. Product List Page Components

1. Shared navigation and "Explore Our Books" heading.
2. Search bar for title, author, genre or ISBN.
3. Filter sidebar: Genre, Price Range, Format and Availability.
4. Sorting: Popularity, Price Low to High, Price High to Low and Newest.
5. Four-column grid containing 12 book cards.
6. Each card shows cover, title, author, price, format and purchase buttons.
7. Pagination, empty-search message and footer.

---

## 6. Product Detail Page Components

**Featured Example:** The Inheritance Games by Jennifer Lynn Barnes.

1. Navigation and breadcrumb.
2. Large book-cover placeholder and three thumbnails.
3. Title, author, genre, description, price and rating.
4. Format selection: Pixel (E-Book) or Pages (Physical Book).
5. Stock availability and quantity selector.
6. Add to Cart and Add to Wishlist buttons.
7. Synopsis, Author Information, ISBN and Book Details.
8. Four related books and footer.

Prices, ratings and stock values remain placeholders until verified.

---

## 7. Cart Page Components

- Selected books with cover, title, format and price.
- Quantity controls and Remove button.
- Order Summary: subtotal, tax and total.
- Checkout and Continue Shopping buttons.
- Empty-cart message: "Your shelf is empty."

Cart information will be stored in localStorage.

---

## 8. Checkout Page Components

**Three-step checkout:**

1. **Address:** Name, phone, address and pincode for physical-book orders.
2. **Payment:** Mock Card, UPI or Wallet payment.
3. **Review:** Confirm items, formats, quantities and total.

Orders will be saved in localStorage. No real payments will be processed.

---

## 9. Login Page Components

- Email and password fields.
- Login button and Register link.
- Required-field and email validation.
- Minimum six-character password validation.

Login is simulated without real authentication or password storage.

---

## 10. Book Data

Book information will be stored in `src/data/books.json`.

Each book will contain:

`id`, `title`, `author`, `category`, `format`, `price`, `isbn`, `stock`, `rating`, `description` and `image`.

**Sample books:**
- Fourth Wing
- The Housemaid
- The Silent Patient
- The Midnight Library
- The Inheritance Games
- Before the Coffee Gets Cold
- Ikigai
- The Alchemist
- The Seven Husbands of Evelyn Hugo
- The Song of Achilles
- The Hobbit
- Gone Girl

These are real published titles. Trending, bestseller and release classifications will require verification.

Physical books have stock quantities; e-books do not require physical inventory.

**Order statuses:** Pending, Shipped, Delivered and Cancelled.

---

## 11. Wireframe Layouts and Design Direction

Three mid-fidelity wireframes were created in Figma.

### Design Style

- **Theme:** Pastel editorial bookstore
- **Background:** Cream `#FFFDF9`
- **Header:** Lavender `#D8C7FF`
- **Section Colours:** Baby Blue `#BDE0FE`, Blush Pink `#FFC8DD`, Soft Mint `#CDEAC0`, Butter Yellow `#FFF0B3`, Soft Peach `#FFD6BA`
- **Text:** Deep Plum `#493C58`
- **Fonts:** Playfair Display and Inter
- **Book Covers:** Grey placeholders
- **Buttons:** Simple and clearly labelled

### Home Page Wireframe

Navbar → Hero → Search → Browse by Genre → Trending Now → Best Sellers → New Releases → Read Your Way → Footer.

### Product List Wireframe

Navbar → Heading → Search → Filter Sidebar → Sorting → 12 Book Cards → Pagination → Footer.

### Product Detail Wireframe

Navbar → Breadcrumb → Book Cover → Book Information → Format Selection → Purchase Controls → Book Details → Related Books → Footer.

**Featured Book:** The Inheritance Games.

### Figma Specifications

- Desktop width: 1440 px
- Heights adjusted to fit content
- Three separate frames on one Figma page
- Editable text and shapes
- Mid-fidelity pastel styling

**Exported Files:**

- `docs/home-page.png`
- `docs/product-list.png`
- `docs/product-detail.png`

---

## 12. Folder Structure

```text
palette-bookstore-ecommerce/
├── public/
│   └── images/
├── src/
│   ├── components/
│   ├── pages/
│   ├── data/
│   │   └── books.json
│   ├── context/
│   └── lib/
├── docs/
│   ├── home-page.png
│   ├── product-list.png
│   └── product-detail.png
├── index.html
├── package.json
├── plan.md
├── project-brief.md
└── README.md
```

The React component folders and book data will be developed during later weeks.

---

## 13. Build Order

| Week | Task |
|------|------|
| 1 | Vite setup, GitHub and project brief |
| 2 | UI planning, Figma wireframes and AI review |
| 3 | Navbar, Footer, Layout and BookCard |
| 4 | Tailwind CSS and responsive design |
| 5 | shadcn/ui, MCP and coding standards |
| 6 | Search, filters and React state |
| 7 | Routing and page navigation |
| 8 | Login and checkout form validation |
| 9 | JSON data, CartContext and localStorage |
| 10 | Cart, quantities, totals and wishlist |
| 11 | Mock checkout and order history |
| 12 | Dark mode, accessibility and UI polish |
| 13 | 3D book viewer |
| 14 | Testing, README and optional deployment |
| 15 | Final demonstration and viva |

---

## 14. Plan Review (/grill-me)

**Q1. How are physical books different from e-books?**  
Physical books require stock and delivery; e-books do not require shipping.

**Q2. How will the website work without a backend?**  
Book data comes from JSON, while cart and orders use localStorage.

**Q3. What happens when a book is out of stock?**  
An Out of Stock badge appears and Add to Cart is disabled.

**Q4. How will payments work?**  
Only mock payments are supported. No real payment details are stored.

**Q5. Can guests check out?**  
The planned checkout requires simulated login.

**Q6. Is the project manageable in 15 weeks?**  
Yes. Core features are developed first, followed by additional features.

**Q7. Where will book-cover images come from?**  
Wireframes use placeholders; later development will use suitable licensed or self-created images.

**Q8. How will the cart survive a refresh?**  
CartContext saves and restores cart information using localStorage.

**Q9. Which features are excluded?**  
Real payments, backend integration, real authentication and admin management.

**Q10. How will users distinguish book formats?**  
Pixel and Pages badges, format selection and format-specific checkout behaviour.

---