# LedgerLab Accounting Training

A ready-to-customize accounting training website with a **$50 USD one-time purchase**, six server-protected lessons, account creation/login, and Stripe-hosted Checkout.

## Run locally
1. Install Node.js 20+ and run `npm install` in this folder.
2. Copy `.env.example` to `.env` and replace the Stripe test secret key and JWT secret.
3. Start with `npm start` and open `http://localhost:3000`.
4. In a separate terminal, use the Stripe CLI: `stripe listen --forward-to localhost:3000/api/webhook`. Copy its `whsec_...` value into `.env` and restart the app.
5. Use Stripe **test mode** to verify sign-up, checkout, webhook access, sign-in, and lesson locking before using live keys.

## Publish
Deploy to a Node.js hosting service with persistent storage (the app uses `training.db` SQLite). Set `BASE_URL` to your real HTTPS domain, set `NODE_ENV=production`, and configure Stripe's webhook endpoint as `https://YOUR_DOMAIN/api/webhook` for `checkout.session.completed` and `checkout.session.async_payment_succeeded`. Set the webhook signing secret from that endpoint. Use a strong random `JWT_SECRET` and real Stripe live credentials only when ready to sell. Back up the SQLite database.

## Important
- **No payments can be collected until you add your own Stripe keys and deploy the server.** This is not a hosted/live website.
- The $50 price is enforced on the server in cents. Lesson text is delivered only after payment is verified by Stripe's signed webhook. The return URL alone does not unlock content.
- Add your own brand, business contact, privacy policy, terms/refund policy, and any required tax settings before launch. This starter is not a substitute for a production security and compliance review.
- Educational content is introductory, not certification or professional advice.

Official references: https://docs.stripe.com/payments/checkout-sessions and https://docs.stripe.com/checkout/fulfillment

## Personalized study guide
After submitting the 100-question final assessment, students can click **Create my study guide from missed questions**. The server loads the signed-in student's latest submitted attempt, groups missed questions by topic, and supplies concept refreshers, practice tasks, answers, and original missed-question feedback. Students can download a standalone HTML study guide or print/save it as PDF. The study guide is behind the same $50 paid access requirement.
