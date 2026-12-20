# Publish LedgerLab on Render

1. Create a private GitHub repository and upload the **contents** of this project folder, not the outer ZIP file. Do not upload `.env` or any real API keys.
2. Open https://dashboard.render.com and create a Blueprint deployment from your GitHub repository using `render.yaml`. Choose a paid plan that supports a persistent disk; check pricing before confirming.
3. Set `STRIPE_SECRET_KEY` to a Stripe **test** secret key initially. Set `BASE_URL` to your actual Render HTTPS URL, without a trailing slash. Keep the generated `JWT_SECRET` private.
4. In Stripe Workbench/Webhooks, add an endpoint at `https://YOUR-SITE.onrender.com/api/webhook`. Select snapshot events `checkout.session.completed` and `checkout.session.async_payment_succeeded`. Copy its `whsec_...` signing secret into Render as `STRIPE_WEBHOOK_SECRET`.
5. Test account creation, $50 test checkout, verified webhook, lesson unlock, 100-question assessment, missed-answer review, study guide download, and a restart/redeploy (data should persist).
6. Before selling: add privacy/terms/refund and contact pages; review accessibility, security, tax obligations, backups, and course accuracy. Switch to live Stripe credentials and configure a **live-mode** webhook with its own signing secret. Test a live purchase and refund workflow.

## Environment variables
- `NODE_ENV=production`
- `DB_PATH=/opt/render/project/src/storage/training.db`
- `BASE_URL=https://YOUR-SITE.onrender.com`
- `JWT_SECRET` (random secret; Render blueprint generates one)
- `STRIPE_SECRET_KEY` (from Stripe)
- `STRIPE_WEBHOOK_SECRET` (from Stripe webhook endpoint)

The SQLite database must reside on a persistent disk. The `render.yaml` mounts a disk at `/opt/render/project/src/storage` and the server now reads `DB_PATH`.

**Do not publicly launch without end-to-end testing.** The website is a starter implementation, not an audited production platform.
