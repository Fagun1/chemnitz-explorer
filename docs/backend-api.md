# Backend REST API (Express)

## Overview

- **Service location**: `backend/`
- **Entrypoint**: `backend/src/server.js` (starts `backend/src/app.js`)
- **Base URL (dev)**: `http://localhost:5001`
- **API base path**: `/api`
- **Auth**: Bearer JWT in `Authorization` header

## Running the backend

### Prerequisites

- Node.js installed
- MongoDB instance reachable
- Environment variables set (see below)

### Install & run

```bash
cd backend
npm install
npm run dev
```

## Utility scripts (CLI)

The `backend/scripts/` folder contains small one-off scripts that are useful in development.

### Import / delete Cultural Sites from GeoJSON

File: `backend/scripts/importData.js`

- Reads `dbwProjectOfflineData/Chemnitz.geojson`
- Transforms features into `CulturalSite` documents
- **Deletes all existing** `CulturalSite` records before inserting (on `-i`)

Run:

```bash
cd backend
node scripts/importData.js -i   # import
node scripts/importData.js -d   # delete all sites
```

Requires `MONGO_URI` to be set in `backend/.env`.

### Create test users

File: `backend/scripts/createTestUser.js`

Creates a couple of users if they do not already exist (emails are hardcoded in the script).

Run:

```bash
cd backend
node scripts/createTestUser.js
```

Requires `MONGO_URI` to be set in `backend/.env`.

## Environment variables

The backend loads `.env` from `backend/` (via `dotenv`).

- **`PORT`**: Port to bind (defaults to `5001`)
- **`MONGO_URI`**: MongoDB connection string
- **`JWT_SECRET`**: Secret used to sign/verify JWTs
- **`JWT_EXPIRES_IN`**: JWT expiry (e.g. `30d`, `1h`)

## Common response format

Most successful responses include:

- **`success`**: boolean
- **`data`**: payload (object/array)
- **`count`**: included on list endpoints

Errors are returned by the global error middleware in this shape:

```json
{
  "success": false,
  "error": "Human readable message"
}
```

## Authentication

### Bearer token

For protected routes, include:

```
Authorization: Bearer <JWT>
```

The `protect` middleware (`backend/src/middleware/authMiddleware.js`) will:

- Verify JWT with `JWT_SECRET`
- Load `req.user` from MongoDB (`User.findById(decoded.id).select('-password')`)
- Return `401` if the token is missing/invalid or user no longer exists

## Endpoints

### Health

#### `GET /api/health`

Simple liveness check used by the frontend.

**Response (200)**

```json
{
  "success": true,
  "status": "ok",
  "uptime": 123.45,
  "timestamp": "2025-12-24T12:34:56.000Z"
}
```

**Example**

```bash
curl -s http://localhost:5001/api/health | jq
```

---

### Auth (`/api/auth`)

#### `POST /api/auth/register` (public)

Create a new user account.

**Body**

- **`name`** (string, required)
- **`email`** (string, required, unique, email format)
- **`password`** (string, required, min length 6)

**Response (201)**

```json
{
  "success": true,
  "token": "<jwt>",
  "data": { "id": "<userId>", "name": "Alice", "email": "alice@example.com" }
}
```

**Example**

```bash
curl -s -X POST http://localhost:5001/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice","email":"alice@example.com","password":"secret123"}' | jq
```

#### `POST /api/auth/login` (public)

Authenticate a user.

**Body**

- **`email`** (string, required)
- **`password`** (string, required)

**Response (200)**: same shape as register.

**Example**

```bash
curl -s -X POST http://localhost:5001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"secret123"}' | jq
```

#### `GET /api/auth/me` (private)

Fetch the currently authenticated user.

**Headers**

- `Authorization: Bearer <JWT>`

**Response (200)**

```json
{
  "success": true,
  "data": { "id": "<userId>", "name": "Alice", "email": "alice@example.com" }
}
```

**Example**

```bash
TOKEN="<paste token here>"
curl -s http://localhost:5001/api/auth/me \
  -H "Authorization: Bearer $TOKEN" | jq
```

---

### Cultural Sites (`/api/sites`)

Backed by the `CulturalSite` model (`backend/src/models/CulturalSite.js`).

#### `GET /api/sites` (public)

List all sites.

**Response (200)**

```json
{
  "success": true,
  "count": 2,
  "data": [
    {
      "_id": "...",
      "name": "...",
      "description": "...",
      "latitude": 50.83,
      "longitude": 12.92,
      "category": "Museum",
      "address": "...",
      "website": "https://...",
      "imageUrl": "https://...",
      "createdAt": "...",
      "updatedAt": "..."
    }
  ]
}
```

**Example**

```bash
curl -s http://localhost:5001/api/sites | jq
```

#### `GET /api/sites/:id` (public)

Get one site by MongoDB ObjectId.

**Response (200)**

```json
{ "success": true, "data": { "_id": "...", "name": "...", "category": "..." } }
```

**Errors**

- `404` if not found
- `404` if `:id` is not a valid ObjectId (CastError is normalized by error middleware)

**Example**

```bash
SITE_ID="<mongo object id>"
curl -s "http://localhost:5001/api/sites/$SITE_ID" | jq
```

#### `POST /api/sites` (private)

Create a site. Currently any authenticated user can create.

**Headers**

- `Authorization: Bearer <JWT>`

**Body**

Required fields:

- **`name`** (string)
- **`description`** (string)
- **`latitude`** (number)
- **`longitude`** (number)
- **`category`** (string)

Optional fields:

- **`address`** (string)
- **`website`** (string, must match `http(s)://...` pattern)
- **`imageUrl`** (string)

**Response (201)**

```json
{ "success": true, "data": { "_id": "...", "name": "...", "category": "..." } }
```

**Example**

```bash
TOKEN="<paste token here>"
curl -s -X POST http://localhost:5001/api/sites \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name":"Art Museum",
    "description":"Modern art collection",
    "latitude":50.8278,
    "longitude":12.9242,
    "category":"Museum",
    "website":"https://example.com"
  }' | jq
```

#### `PUT /api/sites/:id` (private)

Update a site (partial update supported; only provided fields are changed).

**Headers**

- `Authorization: Bearer <JWT>`

**Body**: any writable `CulturalSite` fields.

**Response (200)**

```json
{ "success": true, "data": { "_id": "...", "imageUrl": "https://..." } }
```

#### `DELETE /api/sites/:id` (private)

Delete a site.

**Headers**

- `Authorization: Bearer <JWT>`

**Response (200)**

```json
{ "success": true, "data": {} }
```

---

### Favorites (`/api/favorites`) (private)

All favorites routes require `Authorization: Bearer <JWT>`.

Backed by the `Favorite` model (`backend/src/models/Favorite.js`), which enforces a unique `(user, site)` pair.

#### `GET /api/favorites`

Returns the authenticated user’s favorite sites as a list of **site objects** (not favorite records).

**Response (200)**

```json
{
  "success": true,
  "count": 1,
  "data": [
    { "_id": "<siteId>", "name": "...", "category": "...", "latitude": 0, "longitude": 0, "imageUrl": "..." }
  ]
}
```

#### `POST /api/favorites/:siteId`

Adds a site to favorites.

**Response (201)**

```json
{
  "success": true,
  "data": {
    "_id": "<favoriteId>",
    "user": "<userId>",
    "site": "<siteId>",
    "createdAt": "...",
    "updatedAt": "..."
  }
}
```

**Errors**

- `404` if the site does not exist
- `400` if already favorited (or if the unique index is violated)

#### `DELETE /api/favorites/:siteId`

Removes a site from favorites.

**Response (200)**

```json
{ "success": true, "data": {} }
```

#### `GET /api/favorites/check/:siteId`

Checks whether the given site is favorited.

**Response (200)**

```json
{
  "success": true,
  "data": { "isFavorited": true }
}
```

## Data models (Mongoose)

### `User`

Defined in `backend/src/models/User.js`.

- **`name`**: string, required
- **`email`**: string, required, unique, email regex validation
- **`password`**: string, required, min 6, stored hashed; excluded from queries by default (`select: false`)

### `CulturalSite`

Defined in `backend/src/models/CulturalSite.js`.

- **`name`**: string, required, trimmed, max 100
- **`description`**: string, required
- **`latitude` / `longitude`**: number, required
- **`category`**: string, required
- **`address`**: string, optional
- **`website`**: string, optional, must match `http(s)://...`
- **`imageUrl`**: string, optional
- **`timestamps`**: enabled (adds `createdAt` / `updatedAt`)

### `Favorite`

Defined in `backend/src/models/Favorite.js`.

- **`user`**: ObjectId(User), required
- **`site`**: ObjectId(CulturalSite), required
- Unique index on **`{ user: 1, site: 1 }`**

