# Insighta Web Portal

The web portal for the Insighta Labs Intelligence Query Engine. Built with plain HTML, CSS, and JavaScript — no framework required.

---

## Live Portal

**https://your-app.onrender.com/web/login.html**

---

## Related Repositories

- [insighta-api](https://github.com/Ashbel11/insighta-api) — Backend API (serves this portal)
- [insighta-cli](https://github.com/Ashbel11/insighta-cli) — Python CLI tool

---

## Pages

| File | Route | Description |
|---|---|---|
| `login.html` | `/web/login.html` | GitHub OAuth login |
| `dashboard.html` | `/web/dashboard.html` | Overview + quick actions |
| `profiles.html` | `/web/profiles.html` | Filter + NLP search |
| `profile.html` | `/web/profile.html?id=<id>` | Single profile detail |
| `create.html` | `/web/create.html` | Create profile (admin only) |
| `export.html` | `/web/export.html` | Download profiles as CSV |

---

## How It Works

The portal is served as **static files by the FastAPI backend**:

```python
app.mount("/web", StaticFiles(directory="web", html=True), name="web")
```

All API calls go to the same domain via `fetch()`. Authentication uses **HTTP-only cookies** set by the backend — no tokens are stored in JavaScript or localStorage.

---

## Auth Flow

1. User clicks **Login with GitHub** on `login.html`
2. Browser generates PKCE `code_verifier` and `code_challenge`
3. Redirects to `/web/auth/login` → GitHub OAuth page
4. GitHub redirects to `/web/auth/callback`
5. Backend sets `access_token` + `refresh_token` as HTTP-only cookies
6. Backend sets `csrf_token` as a readable cookie (for CSRF protection)
7. User is redirected to `dashboard.html`

All subsequent API calls include:
- Cookies (sent automatically by browser)
- `X-CSRF-Token` header (read from `csrf_token` cookie)
- `X-API-Version: 3` header

Tokens auto-refresh transparently on 401 responses.

---

## Security

- **HTTP-only cookies** — tokens not accessible to JavaScript
- **CSRF protection** — every mutating request includes `X-CSRF-Token` header
- **Role enforcement** — admin-only pages (create) check role before rendering
- **Auth guard** — every page calls `/web/auth/me` on load; redirects to login if unauthenticated

---

## Deployment

The web files live inside the `insighta-api` backend repo under `backend/web/`. This repo contains the source for reference and submission.

To update the portal:
1. Edit files in this repo
2. Copy updated files into `insighta-api/web/`
3. Push and redeploy the backend on Render

---

## Project Structure

```
insighta-web/
├── app.js            ← shared utilities (PKCE, API client, nav, styles)
├── login.html        ← page 1: GitHub OAuth login
├── dashboard.html    ← page 2: overview and stats
├── profiles.html     ← page 3: filter + NLP search + table
├── profile.html      ← page 4: single profile detail
├── create.html       ← page 5: create profile (admin only)
└── export.html       ← page 6: export CSV download
```

---

## `app.js` — Shared Utilities

All pages load `app.js` which provides:

| Function | Description |
|---|---|
| `requireAuth()` | Checks auth via `/web/auth/me`, redirects to login if not authenticated |
| `apiRequest(method, path, body, params)` | Authenticated fetch with auto token refresh |
| `getCsrfToken()` | Reads CSRF token from cookies |
| `renderNav(user)` | Renders the top navigation bar |
| `logout()` | Calls `/web/auth/logout` and redirects to login |
| `SHARED_STYLES` | CSS variables injected into every page |