Luxe Essentials — Next.js + Firebase + Stripe scaffold

Local dev:
1) cd luxe-next-full
2) npm install
3) copy .env.local.example -> .env.local and fill your NEXT_PUBLIC_* and (for local testing) STRIPE_SECRET_KEY and FIREBASE_ADMIN_KEY
4) npm run dev
5) Open http://localhost:3000

Deployment:
- Push repo to GitHub
- Add server-side secrets to Vercel (STRIPE_SECRET_KEY, FIREBASE_ADMIN_KEY, STRIPE_WEBHOOK_SECRET)
- Set SUCCESS_URL and CANCEL_URL env vars in Vercel