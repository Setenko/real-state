# Cyprus Estates

English-language Cyprus real estate prototype. Run `npm install` then `npm run dev`. Run `npm run typecheck` and `npm run build` before deployment. Set SITE_URL to the final HTTPS origin. All property data and remote Unsplash photos are illustrative. No live enquiry backend, database or agency credentials are configured. Indexing is intentionally disabled in robots.ts and layout.tsx until verified content and legal disclosures are ready. Replace demo images with licensed property photography. Review dependencies and generate a lockfile before production. Deploy using Vercel's Next.js preset.

## Supabase setup
Create a project, apply supabase/migrations/001_initial.sql once, disable public signups, create a staff user in Auth and insert their UUID into public.admins using the SQL editor. Configure the three Supabase variables in Vercel (service role key server-only). Redeploy. Before enabling public enquiries, add durable rate limiting or CAPTCHA and publish a privacy notice; keep indexing disabled until verified listings are ready. Storage images are public even for drafts; upload only approved images. Test RLS and admin flows in a staging project first.
