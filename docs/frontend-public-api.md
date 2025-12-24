# Frontend Public API (React + Vite)

## Overview

- **App location**: `frontend/`
- **Tech**: React 18, React Router, Axios, Tailwind, Leaflet (`react-leaflet`)
- **Backend base URL**: `VITE_API_URL` (falls back to `http://localhost:5001`)

## Running the frontend

```bash
cd frontend
npm install
npm run dev
```

### Environment variables

Set `frontend/.env` (or your shell env) to point the UI at a backend:

```bash
VITE_API_URL=http://localhost:5001
```

## HTTP client: `src/api/api.js`

Default export: an Axios instance named `api`.

### Base URL and `/api` prefixing

- The Axios `baseURL` is `import.meta.env.VITE_API_URL || 'http://localhost:5001'`.
- A request interceptor ensures **all relative requests** are prefixed with `/api`.

Example:

```js
// Calls http://localhost:5001/api/sites
const res = await api.get('/sites');
```

### Authentication header

If `localStorage.getItem('token')` exists, requests include:

```
Authorization: Bearer <token>
```

### Automatic 401 handling

On `401` responses, the client:

- Removes `token` from localStorage
- Redirects the browser to `/login`

### `api.isBackendAvailable()`

Helper method that calls `GET /api/health` and returns `true`/`false`.

```js
const ok = await api.isBackendAvailable();
```

## Auth context: `src/contexts/AuthContext.jsx`

### `AuthProvider`

Wraps the app and provides authentication state + actions.

In `src/main.jsx`, providers are wired like this:

```jsx
<AuthProvider>
  <FavoritesProvider>
    <App />
  </FavoritesProvider>
</AuthProvider>
```

On mount, if a token exists, it calls `GET /auth/me` (which becomes `GET /api/auth/me`) to populate `user`.

### `useAuth()`

Hook to consume auth state.

Returns:

- **`user`**: `null | { id, name, email }`
- **`loading`**: boolean
- **`error`**: `null | string`
- **`login(credentials)`**: async `{ email, password } -> user`
- **`register(userData)`**: async `{ name, email, password } -> user`
- **`logout()`**: clears token + user
- **`isAuthenticated`**: boolean (`!!user`)

Example:

```jsx
import { useAuth } from '../contexts/AuthContext';

export function AccountChip() {
  const { user, isAuthenticated, logout } = useAuth();
  if (!isAuthenticated) return null;
  return (
    <button onClick={logout}>
      Signed in as {user.name}
    </button>
  );
}
```

## Favorites (two public APIs)

This codebase exposes favorites in **two** ways:

1. **Hook used by most UI**: `src/hooks/useFavorites.js` (default export)
2. **Context**: `src/contexts/FavoritesContext.jsx` (`FavoritesProvider`, `useFavorites`)

### Hook: `src/hooks/useFavorites.js` (recommended in current app)

Default export: `useFavorites()`.

Returns:

- **`favorites`**: array (sites or favorite-wrapped sites)
- **`loading`**: boolean
- **`error`**: `null | string`
- **`fetchFavorites()`**: async, loads `GET /favorites`
- **`addFavorite(siteId)`**: async -> boolean
- **`removeFavorite(siteId)`**: async -> boolean
- **`isFavorited(siteId)`**: boolean

Example:

```jsx
import useFavorites from '../hooks/useFavorites';

export function FavoriteButton({ siteId }) {
  const { isFavorited, addFavorite, removeFavorite } = useFavorites();
  const active = isFavorited(siteId);
  return (
    <button onClick={() => (active ? removeFavorite(siteId) : addFavorite(siteId))}>
      {active ? 'Unfavorite' : 'Favorite'}
    </button>
  );
}
```

### Context: `src/contexts/FavoritesContext.jsx`

Exports:

- **`FavoritesProvider`**
- **`useFavorites()`**

Context values:

- **`favorites`**: array of site objects (from `GET /api/favorites` → `data`)
- **`loading`**, **`error`**
- **`addFavorite(siteId)`**, **`removeFavorite(siteId)`**
- **`isFavorite(siteId)`**

## Routes / pages: `src/App.jsx`

The router uses a shared `Layout` (Navbar + Footer + route outlet).

Public routes:

- **`/`** → `Home` (`src/pages/Home.jsx`)
- **`/map`** → `MapPage` (`src/pages/MapPage.jsx`)
- **`/sites`** → `SiteList` (`src/pages/SiteList.jsx`)
- **`/sites/:id`** → `SitePage` (`src/pages/SitePage.jsx`)
- **`/login`** → `Login` (`src/pages/Login.jsx`)
- **`/register`** → `Register` (`src/pages/Register.jsx`)

Protected routes (require auth):

- **`/dashboard`** → `Dashboard` (`src/pages/Dashboard.jsx`)
- **`/admin`** → `Admin` (`src/pages/Admin.jsx`) *(currently only checks “logged in”, not roles)*

## Components

All components are default exports under `src/components/`.

### `Button` (`src/components/Button.jsx`)

Props:

- **`children`**: ReactNode
- **`onClick`**: function
- **`type`**: `'button' | 'submit' | ...` (default `'button'`)
- **`variant`**: `'primary' | 'secondary' | 'danger' | 'outline'` (default `'primary'`)
- **`size`**: `'sm' | 'md' | 'lg'` (default `'md'`)
- **`disabled`**: boolean
- **`className`**: string

Example:

```jsx
<Button variant="outline" size="sm" onClick={() => alert('hi')}>
  Click me
</Button>
```

### `ErrorBoundary` (`src/components/ErrorBoundary.jsx`)

Class-based boundary used in `src/main.jsx` to prevent white screens.

Usage:

```jsx
<ErrorBoundary>
  <App />
</ErrorBoundary>
```

### `ProtectedRoute` (`src/components/ProtectedRoute.jsx`)

Wraps any route element that requires login. Redirects to `/login` when unauthenticated.

```jsx
<ProtectedRoute>
  <Dashboard />
</ProtectedRoute>
```

### `Navbar` / `Footer`

- `Navbar` (`src/components/Navbar.jsx`) shows navigation + auth controls.
- `Footer` (`src/components/Footer.jsx`) shows site branding.

### `LoadingScreen` (`src/components/LoadingScreen.jsx`)

Full-screen loading overlay. `Layout` shows it during route transitions via `usePageLoading()`.

### Maps

#### `MapDisplay` (`src/components/Map.jsx`)

Leaflet map component for showing markers for a list of sites.

Props:

- **`sites`**: array of site objects (default `[]`)
- **`center`**: `[lat, lng]` (default `[50.8333, 12.9167]`)
- **`zoom`**: number (default `13`)
- **`className`**: string (default `"h-[400px] w-full"`)

Example:

```jsx
<MapDisplay sites={sites} zoom={12} className="h-[600px] w-full" />
```

#### `MapView` (`src/components/MapView.jsx`)

Full map experience (fetches sites, category filter UI, “show my location”).

Used by `MapPage`:

```jsx
export default function MapPage() {
  return <MapView />;
}
```

#### `MapControls` (`src/components/MapControls.jsx`)

Reusable UI for search + category checkboxes.

Props:

- **`searchTerm`** (string)
- **`onSearchChange(next: string)`**
- **`selectedCategories`** (array of strings)
- **`onCategoryChange(category: string)`**
- **`categories`** (array of strings)

### Sites UI

#### `SiteCard` (`src/components/SiteCard.jsx`)

Props:

- **`site`**: a site object (must include at least `_id`, `name`, `description`, `category`)

Shows a “favorite” toggle using `useFavorites()` and a “View Details” button.

#### `SitesList` (`src/components/SitesList.jsx`)

Props:

- **`sites`**: array of site objects

Renders a card grid with inline favorite toggles and links to `'/sites/:id'`.

#### `SiteDetails` (`src/components/SiteDetails.jsx`)

Props:

- **`site`**: site object

Renders the site detail view with category chip, description, coordinates, and external links.

#### `SiteList` (`src/components/SiteList.jsx`)

Props:

- **`sites`**: array of site objects
- **`onSiteClick(site)`**: called when a list entry is clicked
- **`selectedSiteId`**: optional, highlights the selected item

## Public hook: `usePageLoading` (`src/hooks/usePageLoading.js`)

Returns a boolean that is `true` briefly after route changes (500ms minimum) to avoid flicker.

Example:

```jsx
import usePageLoading from '../hooks/usePageLoading';

export function Layout() {
  const isLoading = usePageLoading();
  return (
    <>
      {isLoading && <LoadingScreen />}
      {/* ... */}
    </>
  );
}
```

