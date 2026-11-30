# Invoicely

An invoicing app for freelancers and small businesses. Save clients, create
itemized invoices, track payment status, and download PDFs.

- **Live app:** [www.invoicely.online](https://www.invoicely.online)
- **API base URL:** `https://api.invoicely.online/api`
- **Backend repository:** [invoicely-backend](https://github.com/Tobi-Oyedele/invoicely-backend)

This repository contains the React frontend. The separate Express backend owns
authentication, database access, input validation, and record ownership checks.

## Features

- Registration, sign-in, sign-out, and password reset.
- Profile settings for personal information, business details, payment details,
  and preferred currency.
- Client creation, editing, searching, and deletion. The backend blocks deletion
  when a client still has invoices.
- Invoice creation, listing, viewing, draft editing, and deletion.
- Manual invoice status updates, including marking invoices sent or paid.
- Optional due dates and notes, line-item calculations, and currency-grouped totals.
- PDF generation in the browser with `@react-pdf/renderer`.
- Dark and light themes, with dark as the default.

## Stack

| Layer              | Tools                                            |
| ------------------ | ------------------------------------------------ |
| Interface          | React 19, TypeScript, React Router               |
| Build              | Vite 8                                           |
| Styling            | Tailwind CSS 4, React Icons                      |
| API requests       | Axios                                            |
| Runtime validation | Zod                                              |
| PDF generation     | `@react-pdf/renderer`                            |
| Separate backend   | Node.js, Express 5, TypeScript, MongoDB/Mongoose |
| Deployment         | Vercel frontend, Render backend                  |

## Run locally

Use Node.js 24 and npm. Start the separate backend first; its setup and private
configuration belong in the backend repository.

1. Clone and install:

   ```bash
   git clone https://github.com/Tobi-Oyedele/Invoicely.git
   cd Invoicely
   npm ci
   ```

2. Create a local `.env` file in the repository root:

   ```dotenv
   VITE_API_BASE_URL=http://localhost:4000/api
   ```

   Include `/api` and avoid a trailing slash. The backend must allow the frontend
   origin, normally `http://localhost:5173`, and requests with credentials.

3. Start the frontend:

   ```bash
   npm run dev
   ```

   Open the local URL printed by Vite, normally `http://localhost:5173`.

## Commands

| Command           | Purpose                                            |
| ----------------- | -------------------------------------------------- |
| `npm run dev`     | Start the development server                       |
| `npm run build`   | Type-check and create the production `dist` folder |
| `npm run lint`    | Run ESLint                                         |
| `npm run preview` | Serve the built frontend locally                   |

## How authentication and API requests work

`src/lib/http.ts` creates the shared Axios client. It reads `VITE_API_BASE_URL`
and sets `withCredentials: true` so the browser can include login cookies.

The backend sets an HttpOnly login cookie. Browser JavaScript cannot read that
cookie. The browser sends it with eligible API requests; the backend verifies it
and determines which user's records may be accessed.

`AuthProvider` loads the current user through `GET /api/auth/me`. It stores user,
loading, and error state. `AuthContext` shares that state and the sign-in,
registration, sign-out, and retry actions with components through `useAuth`.
The JWT is not stored in frontend local storage.

API clients receive responses as `unknown` and validate them with Zod
`safeParse` before using them. A missing login from `/auth/me` returns `null`
to the app; network and server failures remain errors so the interface can offer
retry. A successful logout clears local user state after the backend clears
the cookie.

## Invoice numbering and currency

The backend assigns invoice numbers using a reserved client code and a
per-client counter, such as `ACME-001`. The frontend does not generate or reserve
invoice numbers.

The backend copies the user's saved profile currency into each new invoice.
Existing invoices keep their stored currency when the profile changes. The
frontend displays the currency returned by the API without substituting a
local default.

`src/lib/currency.ts` contains dropdown options and display symbols for NGN,
USD, EUR, GBP, and CAD. These are used by the profile form and landing-page demo;
they do not determine the currency saved on an invoice. The frontend also formats
amounts and previews line-item totals for display.

Saved invoices use sender and client snapshots returned by the API. Editing
invoice contents is limited to drafts. Payment status is updated manually;
marking an invoice paid does not process a payment.

## Deploy on Vercel

1. Connect this repository and select the Vite framework preset.
2. Use `npm run build` as the build command and `dist` as the output directory.
3. Add this environment variable for **Production**:

   ```text
   VITE_API_BASE_URL=https://api.invoicely.online/api
   ```

4. Redeploy after changing the variable. Vite embeds `VITE_` values during the
   build; changing a setting without rebuilding does not update a deployed bundle.

The API URL is public configuration. Never put database credentials, JWT signing
secrets, or email-provider tokens in `VITE_` variables: they are exposed to the
browser. Configure preview deployments separately if they use another API.

The backend must allow the deployed frontend origin and credentialed requests.
Its frontend URL setting must also point password-reset links to the intended
site. Both live frontend and backend use HTTPS. Domain registration and DNS are
managed through Hostinger; the frontend itself is hosted on Vercel.

`vercel.json` rewrites frontend routes to `index.html`, allowing direct visits
to routes such as `/sign-in` and `/invoices`.

If login requests go to `www.invoicely.online/auth/login` instead of
`api.invoicely.online/api/auth/login`, check `VITE_API_BASE_URL` in the environment
used for that deployment and rebuild.

## Folder structure

```text
src/
├── auth/                 # AuthContext definition
├── assets/               # Images and other bundled assets
├── components/
│   ├── auth/             # AuthProvider and authentication form components
│   ├── brand/            # Logo and logo mark
│   ├── client/           # Client forms, lists, and deletion UI
│   ├── dashboard/        # Dashboard sidebar
│   ├── home/             # Landing-page sections and demo
│   ├── invoices/         # Line items, payment instructions, status, and PDF
│   ├── layout/           # Dashboard layout and public navigation
│   ├── profile/          # Profile form sections
│   └── ui/               # Shared controls
├── data/                 # Navigation configuration
├── hooks/                # useAuth and useTheme
├── lib/                  # Axios client, API functions, and Zod schemas
├── pages/                # Authentication, profile, clients, and invoice pages
├── utils/                # Date formatting
├── App.tsx               # Routes
├── main.tsx              # React entry point and providers
└── index.css             # Theme tokens and styles
```

## Contributing

Create a branch, make the change, and run `npm run build` and `npm run lint`
before opening a pull request. Keep private environment files out of Git.

## License

[MIT](LICENSE)
