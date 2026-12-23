# Next.js Skeleton

A starter for Next.js apps that need a login flow and a ready-made data layer. It combines the App Router, NextAuth and RTK Query.

## Tech stack

- Next.js 14 (App Router) and React 18
- NextAuth 4 (credentials provider, JWT sessions)
- Redux Toolkit and RTK Query
- Tailwind CSS 3

## What's included

- Credentials sign-in with a custom login page
- A protected dashboard page, guarded by a `withAuth` wrapper
- A shared RTK Query API slice to add your endpoints to
- Session and Redux providers wired into the root layout

## Project structure

```
app/
  api/auth/[...nextauth]/   NextAuth configuration
  login/                    Login page
  dashboard/                Protected page
components/                 Nav, providers and the withAuth wrapper
features/
  apiSlice/                 Base RTK Query API
  auth/                     Session query
  store.js                  Redux store
```

## Getting started

```bash
git clone https://github.com/shaheen2013/nextjs-auth-rtk-boilerplate.git
cd nextjs-auth-rtk-boilerplate
yarn install
yarn dev
```

Open http://localhost:3000 and sign in with the demo account:

| Email | Password |
| --- | --- |
| `john@example.com` | `1234` |

## Environment variables

Create `.env.local`:

```
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=replace-with-a-long-random-string
```

`NEXT_PUBLIC_APP_BACKEND_URL` sets the base URL of the API slice (default `http://localhost:3000`). The session query uses the same slice, so see the notes below before changing it.

## Before using it in a real project

- Replace the hard-coded demo user in `app/api/auth/[...nextauth]/route.js` with a real user store and hashed passwords.
- The API slice sends a `Bearer` header, but the demo login issues no access token. Add `token.access_token` to the session when you connect a backend.
- To point the API slice at an external backend, first give the session query its own base URL, or `/api/auth/session` will be requested from that backend.
- Page protection runs on the client only. Add server-side checks or middleware for sensitive pages.
