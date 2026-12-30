# Viva Rhythmic Gymnastics Club

The club's website, [vivargc.com](https://www.vivargc.com), and the admin its staff use to run it. They change schedules, prices,
coaches, photos and announcements themselves, without a developer or a new deployment.

Built with Next.js, React, TypeScript and Tailwind CSS. Content and photos live in Supabase (Postgres and storage), the contact form
sends through Resend, and it's hosted on Vercel.

## What staff can edit

- The home page, the about page and the announcements board
- Programs, prices and the class schedule
- Coach profiles and the photo gallery

If someone saves a mistake, "Undo last save" brings back the version before it.

## How the admin is protected

- The `/admin` login checks `ADMIN_PASSWORD` and issues a signed, httpOnly
  session cookie valid for 8 hours. Middleware enforces it on every
  `/api/admin/*` request, so the API is not reachable without logging in.
- Writes to Supabase happen server-side with the service role key. The anon key
  in the browser bundle is read-only after `supabase-security.sql`.
- Media uploads use one-time signed upload URLs: the API route issues the token,
  the browser sends the file straight to Supabase. This keeps large files off the
  serverless request path, which Vercel caps at 4.5 MB.

To confirm the lockdown is actually in force, run:

```bash
npm run verify:security
```

It checks that the public anon key can still read every table the site needs and
can no longer write to any of them, that the snapshot table is server-only, that
uploaded files stay publicly readable while direct anon uploads are refused, and
that the service role can still write. The checks are non-destructive: write
permission is probed by inserting a uniquely named throwaway row, which is
removed again if it lands. Expect failures in sections 2 and 4 until
`supabase-security.sql` has been applied.

## Run it locally

To run this project locally, clone the repository and install dependencies:

```bash
npm install
```

### Environment Configuration

Configure the necessary environment variables by duplicating the example file:

```bash
cp .env.local.example .env.local
```

Populate the following variables in `.env.local` with your respective credentials:
- `NEXT_PUBLIC_SUPABASE_URL`: Supabase project URL
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`: Supabase anonymous public key
- `SUPABASE_SERVICE_ROLE_KEY`: Supabase service role key, server-side only
- `RESEND_API_KEY`: Resend API key for email services
- `ADMIN_PASSWORD`: Secure string required for accessing the admin CMS

### Database Setup

Run these in the Supabase SQL Editor, in order:

1. `supabase-schema.sql` - content tables and the images storage bucket
2. `supabase-page-content.sql` - editable copy for the home and about pages
3. `supabase-security.sql` - reduces the anon key to read-only and adds the
   snapshot table behind the admin's "Undo last save"

Step 3 requires `SUPABASE_SERVICE_ROLE_KEY` to be set first, in `.env.local` and
in the Vercel project. Once it is applied, the public anon key can only read;
every write goes through the authenticated admin API routes.

### Running the Server

Start the local development server:

```bash
npm run dev
```

The application will be available at `http://localhost:3000`. The secure admin dashboard is located at `/admin`.
