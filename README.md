# SkillPath 🚀

A responsive multi-page React application built with reusable components and React Router. This project was created as part of the **AI-Driven Web and Product Development** course (Assignment 1).

---

## 📸 Pages Overview

| Page | Route | Description |
|------|-------|-------------|
| Landing | `/` | Hero, Features, Testimonials, CTA |
| About | `/about` | Mission, Timeline, Team |
| Contact | `/contact` | Validated contact form |
| 404 | `*` | Custom not-found page |

---

## 🛠️ Tech Stack

- **React 18** — UI library
- **React Router v6** — Client-side routing
- **Vite** — Build tool and dev server
- **CSS Custom Properties** — Theming and design tokens

---

## 📁 Project Structure

```
skillpath/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── index.css
    ├── components/
    │   ├── Navbar.jsx
    │   ├── Footer.jsx
    │   ├── HeroSection.jsx
    │   ├── FeatureCard.jsx
    │   ├── TestimonialSection.jsx
    │   └── CTABanner.jsx
    └── pages/
        ├── LandingPage.jsx
        ├── AboutPage.jsx
        ├── ContactPage.jsx
        └── NotFoundPage.jsx
```

---

## ⚙️ Getting Started

### Prerequisites

- Node.js v18+
- npm v9+

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/amitttsingh56/skillpath.git

# 2. Navigate into the project
cd skillpath

# 3. Install dependencies
npm install

# 4. Start the development server
npm run dev
```

The app will be available at `http://localhost:5173`

### Build for Production

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

---

## 🧩 Components

### `Navbar.jsx`
Sticky top navigation bar with links to Home, About, and Contact. Includes a responsive hamburger menu for mobile.

### `Footer.jsx`
Site footer with brand info, navigation links, and social links. Uses React Router `<Link>` for internal navigation.

### `HeroSection.jsx`
Full-width landing hero with headline, subtext, CTA buttons, stat counters, and animated floating course cards.

### `FeatureCard.jsx`
Reusable card component that accepts `icon`, `title`, and `description` as props. Used in a responsive grid on the Landing Page.

```jsx
<FeatureCard
  icon="🎯"
  title="Structured Learning Paths"
  description="Curated sequences from beginner to job-ready."
/>
```

### `TestimonialSection.jsx`
Displays a grid of learner testimonials with star ratings, quotes, and author info. Data is defined as a local array.

### `CTABanner.jsx`
Full-width call-to-action banner with gradient background, heading, description, and two action buttons.

---

## 📄 Pages

### `LandingPage.jsx`
Assembles `HeroSection`, `FeatureCard` grid, `TestimonialSection`, `CTABanner`, and `Footer`.

### `AboutPage.jsx`
Introduces SkillPath's mission, vision, values, a milestone timeline, team members, and platform features.

### `ContactPage.jsx`
Contact form with four controlled inputs managed via `useState`:

- **Name** — text input
- **Email** — email input with format validation
- **Subject** — text input
- **Message** — textarea

Form behavior:
- Uses `e.preventDefault()` to block page reload
- Validates all fields before submission
- Shows inline error messages per field
- Displays a success message on valid submission

### `NotFoundPage.jsx`
Custom 404 page shown for any unmatched route. Includes a styled "404" display and a button to return home.

---

## 🗺️ Routing

Configured in `App.jsx` using React Router v6:

```jsx
<Routes>
  <Route path="/"        element={<LandingPage />} />
  <Route path="/about"   element={<AboutPage />} />
  <Route path="/contact" element={<ContactPage />} />
  <Route path="*"        element={<NotFoundPage />} />
</Routes>
```

---

## 📚 Concepts Covered

- ✅ React functional components
- ✅ Component reusability and composition
- ✅ Props
- ✅ State management with `useState`
- ✅ Controlled form inputs
- ✅ Event handling (`onChange`, `onSubmit`)
- ✅ Form validation
- ✅ Conditional rendering
- ✅ React Router (BrowserRouter, Routes, Route, Link, NavLink)
- ✅ Page navigation
- ✅ Layout composition (shared Navbar + Footer)
- ✅ Responsive design (mobile-first CSS)

---

## 📝 License

This project was created for educational purposes as part of a course assignment.
