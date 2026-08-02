# LArxsc kAI — Full Stack Food Ordering App

A food ordering app with a real backend API, JWT login, and two roles:
**customer** (browse menu, order, track status) and **admin** (manage menu & orders).

## Structure

```
larxsc-fullstack/
  backend/     Node.js + Express API (JWT auth, JSON file "database")
  frontend/    Plain HTML/CSS/JS pages that call the API
```

## 1. Run the backend

```bash
cd backend
npm install
npm start
```

This starts the API at **http://localhost:4000**. On first run it seeds:

| Role     | Email                  | Password     |
|----------|-------------------------|--------------|
| Admin    | admin@larxsckai.com     | admin123     |
| Customer | juan@example.com        | customer123  |

Data is stored in `backend/data/db.json` (created automatically). Delete that file
to reset everything back to the seed data.

## 2. Run the frontend

The frontend is plain static HTML — no build step. Easiest way to serve it locally:

```bash
cd frontend
npx serve .
# or: python3 -m http.server 5500
```

Then open the printed URL and go to `login.html`.

> The frontend calls `http://localhost:4000/api` — if you run the backend on a
> different host/port, update `API_BASE` at the top of `frontend/js/api.js`.

## 3. How it works

- **login.html** — login or register (new sign-ups are always customer accounts;
  admin access is only via the seeded account, to keep it controlled)
- **customer.html** — browse live menu with stock counts, build a cart, place
  orders, and see your own order history with live status
- **admin.html** — add/edit stock on menu items, delete items, and view +
  update the status of every order in the system (pending → preparing →
  out-for-delivery → completed / cancelled)

Both dashboards include the same light/dark mode toggle from before.

## API summary

| Method | Route                     | Access          |
|--------|----------------------------|-----------------|
| POST   | /api/auth/register          | public (→ customer) |
| POST   | /api/auth/login              | public          |
| GET    | /api/auth/me                 | logged in       |
| GET    | /api/menu                    | public          |
| POST   | /api/menu                    | admin           |
| PUT    | /api/menu/:id                | admin           |
| DELETE | /api/menu/:id                | admin           |
| POST   | /api/orders                  | customer        |
| GET    | /api/orders/mine              | customer        |
| GET    | /api/orders                   | admin           |
| PATCH  | /api/orders/:id/status        | admin           |

Auth uses a JWT bearer token (`Authorization: Bearer <token>`), issued on
login/register and stored in the browser's localStorage by the frontend.

## Notes

- The "database" is a single JSON file for simplicity — good for learning/demo,
  swap in a real database (Postgres, MongoDB, etc.) before going to production.
- Change `JWT_SECRET` (env var) before deploying anywhere public.
