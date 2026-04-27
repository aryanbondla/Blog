# React Assignment — BlogSphere

## 1. Assignment Overview

You will build **BlogSphere** — a multi-page blog browsing application that consumes the [JSONPlaceholder](https://jsonplaceholder.typicode.com/) public REST API.

The app has three pages:

| Page         | Route        | Purpose                                    |
| ------------ | ------------ | ------------------------------------------ |
| Home         | `/`          | Lists all blog posts; supports live search |
| Post Detail  | `/posts/:id` | Shows a single post and its comments       |
| User Profile | `/users/:id` | Shows author info and their posts          |

Every topic in this assignment maps directly to a part of the app you must build. There is no busywork — every component, hook, and route exists because the feature needs it.

---

## 2. Setup Instructions

Run these commands to scaffold the project before writing any code:

```bash
npm create vite@latest blogsphere -- --template react
cd blogsphere
npm install
npm install react-router-dom
npm run dev
```

Delete the default `App.css` and `index.css` files — replace them with the CSS files described in Section 7.

> **Note:** JSONPlaceholder is a free, read-only API. All POST/PATCH/DELETE calls are simulated — they will return a response but will not actually modify any data. You only need `GET` requests for this assignment.

---

## 3. Learning Objectives

By completing this assignment you will be able to:

1. Build reusable, prop-driven components and compose them into larger layouts
2. Manage local UI state and wire up DOM events using React hooks
3. Fetch remote data using the native `fetch` API and encapsulate the logic inside a custom `useFetch` hook
4. Set up client-side routing with React Router v6, including dynamic URL parameters

---

## 4. Topics & Requirements

### 4.1 Components and Props

- [ ] Create a `PostCard` component that accepts `id`, `title`, `body`, and `userId` as props
- [ ] Create a `UserCard` component that accepts `name`, `email`, `company`, and `website` as props
- [ ] Create a `CommentCard` component that accepts `name`, `email`, and `body` as props
- [ ] Create a `Navbar` component with navigation links to all pages
- [ ] No component may fetch data on its own — all data is passed in via props

### 4.2 State and Events

- [ ] The Home page must have a controlled search input that filters posts in real time by title
- [ ] The search state must live in the `Home` page component, not inside the search input itself
- [ ] When a user clears the search field, all posts must reappear immediately
- [ ] A "Load More" button (or pagination) must exist on the Home page; clicking it reveals additional posts
- [ ] Bonus: Add a toggle to switch between card grid view and compact list view

### 4.3 Fetching API (`fetch` + `useFetch`)

You must implement the custom `useFetch` hook described in Section 6 (JSX Structure). Then use it throughout the app to fetch:

| Data                | Endpoint                  |
| ------------------- | ------------------------- |
| All posts           | `GET /posts`              |
| Single post         | `GET /posts/:id`          |
| Comments for a post | `GET /posts/:id/comments` |
| Single user         | `GET /users/:id`          |
| All posts by a user | `GET /posts?userId=:id`   |

- [ ] `useFetch` must return `{ data, loading, error }`
- [ ] Show a loading indicator while data is in flight
- [ ] Show a visible error message if the request fails (simulate by passing a bad URL)
- [ ] Do **not** use any third-party data-fetching library (no Axios, SWR, React Query, etc.)

### 4.4 React Routing

- [ ] Install and configure React Router v6
- [ ] Define three routes: `/`, `/posts/:id`, `/users/:id`
- [ ] The `PostCard` component must link to `/posts/:id` on click (use `<Link>`)
- [ ] The Post Detail page must display a clickable author name that navigates to `/users/:id`
- [ ] The User Profile page must display all posts written by that user (each linking back to its detail page)
- [ ] A 404 fallback route must exist and display a friendly "Page not found" message
- [ ] The active navigation link in `Navbar` must be visually highlighted (use `<NavLink>`)

---

## 5. Folder Structure

Your project must follow this exact structure. Do not deviate from it.

```
blogsphere/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── PostCard.jsx
│   │   ├── UserCard.jsx
│   │   ├── CommentCard.jsx
│   │   └── SearchBar.jsx
│   ├── hooks/
│   │   └── useFetch.js
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── PostDetail.jsx
│   │   ├── UserProfile.jsx
│   │   └── NotFound.jsx
│   ├── styles/
│   │   ├── global.css
│   │   ├── navbar.css
│   │   ├── postcard.css
│   │   ├── usercard.css
│   │   ├── commentcard.css
│   │   └── pages.css
│   ├── App.jsx
│   └── main.jsx
├── package.json
└── README.md
```

---

## 6. JSX Structure

The code blocks below are **starter scaffolds** — they show the expected shape of each file. You must complete the `// TODO` sections.

---

### `src/main.jsx`

> ⚠️ **File mapping note:** `main.jsx` is listed in the folder structure above. This is the app entry point — create it with the content below. It is also where `global.css` must be imported so the design tokens and reset styles apply everywhere.

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import "./styles/global.css";
import App from "./App";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

---

### `src/hooks/useFetch.js`

This is the most important file in the assignment. Build it first.

```js
import { useState, useEffect } from "react";

export function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    // TODO: Reset state when url changes
    // TODO: Use fetch() to call the url
    // TODO: Parse the JSON response
    // TODO: Update data, loading, and error states appropriately
    // TODO: Handle cleanup to avoid setting state on unmounted components
  }, [url]);

  return { data, loading, error };
}
```

> **Hint:** Look up the AbortController API to handle cleanup correctly.

---

### `src/App.jsx`

```jsx
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Navbar from "./components/Navbar";
import Home from "./pages/Home";
import PostDetail from "./pages/PostDetail";
import UserProfile from "./pages/UserProfile";
import NotFound from "./pages/NotFound";

export default function App() {
  return (
    <BrowserRouter>
      <Navbar />
      <main className="main-content">
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/posts/:id" element={<PostDetail />} />
          <Route path="/users/:id" element={<UserProfile />} />
          {/* TODO: Add the 404 fallback route */}
        </Routes>
      </main>
    </BrowserRouter>
  );
}
```

---

### `src/components/Navbar.jsx`

```jsx
import { NavLink } from "react-router-dom";
import "../styles/navbar.css";

export default function Navbar() {
  return (
    <nav className="navbar">
      <span className="navbar__brand">BlogSphere</span>
      <ul className="navbar__links">
        {/* TODO: Add NavLink to Home ("/") */}
        {/* TODO: Add NavLink to a Users directory page if you attempt the bonus */}
      </ul>
    </nav>
  );
}
```

---

### `src/components/PostCard.jsx`

```jsx
import { Link } from "react-router-dom";
import "../styles/postcard.css";

// TODO: Destructure the correct props: id, title, body, userId
export default function PostCard(
  {
    /* props here */
  },
) {
  return (
    <article className="post-card">
      <h2 className="post-card__title">
        {/* TODO: Wrap title in a <Link> to the correct post detail route */}
      </h2>
      <p className="post-card__body">
        {/* TODO: Display a truncated version of body (first 100 characters + "...") */}
      </p>
      <footer className="post-card__footer">
        {/* TODO: Show a "By User #{userId}" link pointing to the user profile route */}
      </footer>
    </article>
  );
}
```

---

### `src/components/UserCard.jsx`

```jsx
import "../styles/usercard.css";

// TODO: Accept and destructure: name, email, company, website
export default function UserCard({ /* props here */ }) {
  return (
    <div className="user-card">
      <div className="user-card__avatar">
        {/* TODO: Render the first letter of `name` as an avatar placeholder */}
      </div>
      <div className="user-card__info">
        <h2 className="user-card__name">{/* name */}</h2>
        <p className="user-card__email">{/* email */}</p>
        <p className="user-card__company">{/* company.name */}</p>
        <a
          className="user-card__website"
          href={`https://${/* website */}`}
          target="_blank"
          rel="noreferrer"
        >
          {/* website */}
        </a>
      </div>
    </div>
  );
}
```

---

### `src/components/CommentCard.jsx`

```jsx
import "../styles/commentcard.css";

// TODO: Accept and destructure: name, email, body
export default function CommentCard(
  {
    /* props here */
  },
) {
  return (
    <div className="comment-card">
      <div className="comment-card__header">
        <span className="comment-card__name">{/* name */}</span>
        <span className="comment-card__email">{/* email */}</span>
      </div>
      <p className="comment-card__body">{/* body */}</p>
    </div>
  );
}
```

---

### `src/components/SearchBar.jsx`

```jsx
import "../styles/pages.css";

// TODO: Accept value and onChange as props (controlled input)
export default function SearchBar(
  {
    /* props here */
  },
) {
  return (
    <div className="search-bar">
      <input
        type="text"
        className="search-bar__input"
        placeholder="Search posts by title..."
        // TODO: Wire up value and onChange
      />
      {/* TODO: Show a clear "×" button only when value is not empty */}
    </div>
  );
}
```

---

### `src/pages/Home.jsx`

> ⚠️ **File mapping note:** Add `import "../styles/pages.css";` — this file uses `.page`, `.page__heading`, and `.load-more` classes which are defined in `pages.css`.

```jsx
import { useState } from "react";
import { useFetch } from "../hooks/useFetch";
import PostCard from "../components/PostCard";
import SearchBar from "../components/SearchBar";
import "../styles/pages.css";

const PAGE_SIZE = 10;
const API_URL = "https://jsonplaceholder.typicode.com/posts";

export default function Home() {
  const [query, setQuery] = useState("");
  const [visible, setVisible] = useState(PAGE_SIZE);

  const { data: posts, loading, error } = useFetch(API_URL);

  // TODO: Filter posts by title using the query state (case-insensitive)
  const filteredPosts = [];

  // TODO: Slice filteredPosts to only show `visible` number of posts

  if (loading) return <p className="status">Loading posts…</p>;
  if (error) return <p className="status status--error">Error: {error}</p>;

  return (
    <section className="page">
      <h1 className="page__heading">All Posts</h1>

      <SearchBar
        value={query}
        onChange={(e) => {
          setQuery(e.target.value);
          setVisible(PAGE_SIZE); // reset pagination on new search
        }}
      />

      <div className="post-grid">
        {/* TODO: Map over the sliced, filtered posts and render a PostCard for each */}
        {/* Key reminder: use post.id as the key */}
      </div>

      {/* TODO: Show "Load More" button only when there are more posts to show */}
      {/* Clicking it should increase `visible` by PAGE_SIZE */}
    </section>
  );
}
```

---

### `src/pages/PostDetail.jsx`

> ⚠️ **File mapping note:** Add `import "../styles/pages.css";` — this file uses `.page`, `.post-detail`, `.post-detail__title`, `.post-detail__meta`, `.post-detail__body`, `.comments`, and `.comments__heading` classes which are defined in `pages.css`.

```jsx
import { useParams, Link } from "react-router-dom";
import { useFetch }        from "../hooks/useFetch";
import CommentCard         from "../components/CommentCard";
import "../styles/pages.css";

export default function PostDetail() {
  const { id } = useParams();

  // TODO: Use useFetch to fetch the post at /posts/:id
  // TODO: Use useFetch to fetch comments at /posts/:id/comments

  if (/* loading */) return <p className="status">Loading…</p>;
  if (/* error */)   return <p className="status status--error">Something went wrong.</p>;

  return (
    <section className="page">
      <article className="post-detail">
        <h1 className="post-detail__title">{/* post.title */}</h1>
        <p className="post-detail__meta">
          By{" "}
          {/* TODO: Link to /users/:userId showing "User #userId" */}
        </p>
        <p className="post-detail__body">{/* post.body */}</p>
      </article>

      <section className="comments">
        <h2 className="comments__heading">Comments</h2>
        {/* TODO: Map over comments and render CommentCard for each */}
      </section>
    </section>
  );
}
```

---

### `src/pages/UserProfile.jsx`

> ⚠️ **File mapping note:** Add `import "../styles/pages.css";` — this file uses `.page`, `.page__subheading`, and `.user-posts` classes which are defined in `pages.css`.

```jsx
import { useParams, Link } from "react-router-dom";
import { useFetch }        from "../hooks/useFetch";
import UserCard            from "../components/UserCard";
import "../styles/pages.css";

export default function UserProfile() {
  const { id } = useParams();

  // TODO: Fetch user at /users/:id
  // TODO: Fetch all posts by this user at /posts?userId=:id

  if (/* loading */) return <p className="status">Loading…</p>;
  if (/* error */)   return <p className="status status--error">Something went wrong.</p>;

  return (
    <section className="page">
      {/* TODO: Render UserCard with the user's data */}

      <h2 className="page__subheading">Posts by {/* user.name */}</h2>
      <ul className="user-posts">
        {/* TODO: Map over the user's posts; each item links to /posts/:id */}
      </ul>
    </section>
  );
}
```

---

### `src/pages/NotFound.jsx`

> ⚠️ **File mapping note:** Add `import "../styles/pages.css";` — this file uses `.page`, `.page--centered`, `.not-found__code`, `.not-found__message`, and `.not-found__link` classes which are defined in `pages.css`.

```jsx
import { Link } from "react-router-dom";
import "../styles/pages.css";

export default function NotFound() {
  return (
    <section className="page page--centered">
      <h1 className="not-found__code">404</h1>
      <p className="not-found__message">Oops — this page doesn't exist.</p>
      <Link to="/" className="not-found__link">
        ← Back to Home
      </Link>
    </section>
  );
}
```

---

## 7. CSS

Place all CSS in `src/styles/`. CSS variables are defined once in `global.css` and reused everywhere. Do **not** use inline styles or a CSS-in-JS library.

---

### `src/styles/global.css`

```css
/* ── Design tokens ────────────────────────────────────── */
:root {
  --color-bg: #f4f5f7;
  --color-surface: #ffffff;
  --color-border: #e2e5ea;
  --color-text: #1a1d23;
  --color-text-muted: #6b7280;
  --color-primary: #3b5bdb;
  --color-primary-hover: #2f4ac7;
  --color-danger: #e03131;
  --color-success: #2f9e44;

  --radius-sm: 6px;
  --radius-md: 10px;
  --radius-lg: 16px;

  --shadow-sm: 0 1px 3px rgba(0, 0, 0, 0.08);
  --shadow-md: 0 4px 12px rgba(0, 0, 0, 0.1);

  --font-sans: "Inter", system-ui, sans-serif;
  --font-mono: "JetBrains Mono", monospace;
}

/* ── Reset ────────────────────────────────────────────── */
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: var(--font-sans);
  background: var(--color-bg);
  color: var(--color-text);
  line-height: 1.6;
  min-height: 100vh;
}

a {
  color: var(--color-primary);
  text-decoration: none;
}
a:hover {
  text-decoration: underline;
}

img {
  display: block;
  max-width: 100%;
}

/* ── Utility ──────────────────────────────────────────── */
.status {
  text-align: center;
  padding: 2rem;
  color: var(--color-text-muted);
  font-size: 1rem;
}

.status--error {
  color: var(--color-danger);
}
```

---

### `src/styles/navbar.css`

```css
.navbar {
  position: sticky;
  top: 0;
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 2rem;
  height: 60px;
  background: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
  box-shadow: var(--shadow-sm);
}

.navbar__brand {
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--color-primary);
  letter-spacing: -0.02em;
}

.navbar__links {
  display: flex;
  gap: 1.5rem;
  list-style: none;
}

.navbar__links a {
  font-size: 0.95rem;
  color: var(--color-text-muted);
  font-weight: 500;
  transition: color 0.2s;
}

.navbar__links a:hover,
.navbar__links a.active {
  /* NavLink adds .active automatically */
  color: var(--color-primary);
  text-decoration: none;
}
```

---

### `src/styles/postcard.css`

```css
.post-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1.25rem;
  margin-top: 1.5rem;
}

.post-card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: 1.25rem;
  box-shadow: var(--shadow-sm);
  transition:
    box-shadow 0.2s,
    transform 0.2s;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.post-card:hover {
  box-shadow: var(--shadow-md);
  transform: translateY(-2px);
}

.post-card__title {
  font-size: 1rem;
  font-weight: 600;
  line-height: 1.4;
  text-transform: capitalize;
}

.post-card__title a {
  color: var(--color-text);
}

.post-card__title a:hover {
  color: var(--color-primary);
  text-decoration: none;
}

.post-card__body {
  font-size: 0.875rem;
  color: var(--color-text-muted);
  flex: 1;
}

.post-card__footer {
  font-size: 0.8rem;
  color: var(--color-text-muted);
  border-top: 1px solid var(--color-border);
  padding-top: 0.75rem;
}
```

---

### `src/styles/usercard.css`

```css
.user-card {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg);
  padding: 1.5rem 2rem;
  box-shadow: var(--shadow-sm);
  margin-bottom: 2rem;
}

.user-card__avatar {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  background: var(--color-primary);
  color: #fff;
  font-size: 1.75rem;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.user-card__name {
  font-size: 1.25rem;
  font-weight: 700;
}
.user-card__email {
  font-size: 0.875rem;
  color: var(--color-text-muted);
}
.user-card__company {
  font-size: 0.875rem;
  color: var(--color-text-muted);
  margin-top: 0.25rem;
}
.user-card__website {
  font-size: 0.875rem;
  display: inline-block;
  margin-top: 0.5rem;
}
```

---

### `src/styles/commentcard.css`

```css
.comment-card {
  background: var(--color-bg);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  padding: 1rem;
  margin-bottom: 0.75rem;
}

.comment-card__header {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: 1rem;
  margin-bottom: 0.5rem;
  flex-wrap: wrap;
}

.comment-card__name {
  font-size: 0.875rem;
  font-weight: 600;
  text-transform: capitalize;
}
.comment-card__email {
  font-size: 0.8rem;
  color: var(--color-text-muted);
}
.comment-card__body {
  font-size: 0.875rem;
  line-height: 1.6;
}
```

---

### `src/styles/pages.css`

```css
/* ── Shared page layout ───────────────────────────────── */
.page {
  max-width: 960px;
  margin: 0 auto;
  padding: 2rem 1.5rem 4rem;
}

.page--centered {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 60vh;
  text-align: center;
  gap: 1rem;
}

.page__heading {
  font-size: 1.75rem;
  font-weight: 700;
  margin-bottom: 1.25rem;
}

.page__subheading {
  font-size: 1.25rem;
  font-weight: 600;
  margin: 2rem 0 1rem;
}

/* ── Search bar ───────────────────────────────────────── */
.search-bar {
  position: relative;
  max-width: 480px;
}

.search-bar__input {
  width: 100%;
  padding: 0.625rem 2.5rem 0.625rem 1rem;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  font-size: 0.95rem;
  font-family: var(--font-sans);
  background: var(--color-surface);
  color: var(--color-text);
  transition:
    border-color 0.2s,
    box-shadow 0.2s;
}

.search-bar__input:focus {
  outline: none;
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(59, 91, 219, 0.12);
}

.search-bar__clear {
  position: absolute;
  right: 0.625rem;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  cursor: pointer;
  font-size: 1rem;
  color: var(--color-text-muted);
  line-height: 1;
  padding: 0.125rem 0.25rem;
  border-radius: var(--radius-sm);
  transition: color 0.2s;
}

.search-bar__clear:hover {
  color: var(--color-danger);
}

/* ── Load More ────────────────────────────────────────── */
.load-more {
  display: block;
  margin: 2rem auto 0;
  padding: 0.625rem 2rem;
  background: var(--color-primary);
  color: #fff;
  border: none;
  border-radius: var(--radius-sm);
  font-size: 0.95rem;
  font-family: var(--font-sans);
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.load-more:hover {
  background: var(--color-primary-hover);
}

/* ── Post detail ──────────────────────────────────────── */
.post-detail {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: 2rem;
  margin-bottom: 2rem;
}

.post-detail__title {
  font-size: 1.5rem;
  font-weight: 700;
  text-transform: capitalize;
  margin-bottom: 0.5rem;
}

.post-detail__meta {
  font-size: 0.875rem;
  color: var(--color-text-muted);
  margin-bottom: 1.25rem;
}

.post-detail__body {
  line-height: 1.8;
}

/* ── Comments section ─────────────────────────────────── */
.comments__heading {
  font-size: 1.1rem;
  font-weight: 600;
  margin-bottom: 1rem;
}

/* ── User posts list ──────────────────────────────────── */
.user-posts {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.user-posts li a {
  display: block;
  padding: 0.625rem 1rem;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  font-size: 0.95rem;
  text-transform: capitalize;
  transition: background 0.15s;
}

.user-posts li a:hover {
  background: var(--color-bg);
  text-decoration: none;
}

/* ── 404 page ─────────────────────────────────────────── */
.not-found__code {
  font-size: 6rem;
  font-weight: 800;
  color: var(--color-border);
  line-height: 1;
}

.not-found__message {
  font-size: 1.25rem;
  color: var(--color-text-muted);
}

.not-found__link {
  margin-top: 0.5rem;
  font-weight: 600;
}
```

---

_Good luck — and remember: build `useFetch` first. Everything else depends on it._
