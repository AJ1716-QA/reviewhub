# ReviewHub

A mobile-friendly storefront for curated digital review materials.

## Current build

- Premium responsive storefront landing page
- Board exam and academic reviewer categories
- Catalog placeholder ready for Supabase-backed products
- Clear customer journey: browse → order → manual GCash verification → email delivery

## Deployment

This is a static site and can be deployed with Cloudflare Pages.

1. Open Cloudflare Dashboard → Workers & Pages → Create → Pages.
2. Connect the GitHub repository `AJ1716-QA/reviewhub`.
3. Use the production branch `main`.
4. Leave the build command empty.
5. Set the build output directory to `/` (the repository root).
6. Deploy.

## Important setup status

The storefront is currently a visual foundation only. Supabase is not yet connected, and catalog, order submission, admin authentication/dashboard, payment approval, and email delivery are not active.

Before enabling customer orders, confirm the exact Supabase table columns and implement secure server-side operations (Supabase Edge Functions or an equivalent trusted backend). Never put a Supabase service-role key, email provider secret, or other private key in browser code. The public anon/publishable key may be used in the browser with correctly configured Row Level Security.

GCash payment confirmation remains a manual owner task. Do not treat uploaded screenshots or customer-entered reference numbers as proof of payment; verify the transaction in the GCash account before approving delivery.
