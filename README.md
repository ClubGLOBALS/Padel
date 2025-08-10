# Lovable Clone Starter

A clean, modern scaffold to rebuild your Lovable.dev project in **Next.js 14 (App Router) + Tailwind + Prisma**.

## Features
- App Router with TypeScript
- TailwindCSS styling
- Prisma ORM with SQLite (easy to swap to Postgres)
- Projects CRUD (create/read/update/delete)
- Validated API routes (Zod)
- Simple, clean UI ready to extend

## Quickstart

```bash
# 1) Install deps
npm install

# 2) Set env
cp .env.example .env

# 3) Prepare DB
npm run db:push

# 4) Dev
npm run dev
```

Open http://localhost:3000 and start editing.

## Switch DB to Postgres (Optional)
Set `DATABASE_URL` like:
```
postgresql://USER:PASSWORD@HOST:5432/DB?schema=public
```
Then run:
```
npm run db:push
```

## Where to add your logic
- Models: `prisma/schema.prisma`
- API: `app/api/*`
- Pages/UI: `app/**/*`
- Utils: `lib/*`

## Notes
- Authentication is not included by default. Plug in NextAuth or Clerk if you need it.
- UI framework is kept minimal on purpose; easy to add shadcn/ui or Radix if desired.
