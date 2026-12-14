# SVG Sprites Hub

A library for SVG icon sprites: browse sprite sets and their icons, search by category and popular tags, favourite sprites, upload your own and download them. Includes social image generation for sharing and a stats endpoint.

## Features

- Sprite and icon browsing with categories and popular tags (`/sprites`, `/icons`)
- Upload sprites (`/upload`) and download them via `/api/download`
- Sign-in with GitHub or Google (Better Auth) and a favourites list per user
- Dynamic Open Graph images (`/api/og`)
- PostgreSQL through Prisma (users, sessions, sprites, icons, favourites)

## Run locally

```bash
npm install
cp .env.example .env     # see the table below
npx prisma migrate deploy
npm run dev
```

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string (Prisma) |
| `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL` | Better Auth configuration |
| `NEXT_PUBLIC_APP_URL` | Public URL of the app |
| `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` | GitHub sign-in |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google sign-in |

There is no hosted demo at the moment: running it needs a database and OAuth client credentials, and the sprite library starts empty.

## Tech stack

Next.js 15, React, TypeScript, Tailwind CSS, shadcn/ui, Prisma, PostgreSQL, Better Auth.

## License

MIT, see [LICENSE](LICENSE).

Built by [Waseem Anjum](https://fabwaseem.com).
