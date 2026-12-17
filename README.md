# 💌 Love Simulator

Love Simulator is a Next.js web app for making personalized surprise pages. A creator chooses a template, adds messages and photos, previews the page, and can share the resulting experience through its own link.

## Templates

- **Retro 8-Bit** turns the surprise into a pixel-art game with a relationship timer, a letter, a quiz, a photo gallery, and a surprise reward.
- **Recipe of Love** is a separate recipe-themed experience built around the same template structure.

## Example workflow

1. Start with the template catalog and choose an experience.
2. Personalize it with a message and photos, then check the preview.
3. In a configured deployment, complete checkout using the PromptPay QR code and submit the payment slip for verification.
4. Once the order is approved, share its individual play link with the recipient.

[Open the deployed app](https://love-simulator-teal.vercel.app/)

## How it fits together

- `src/app/create` handles the customization flow.
- `src/app/checkout` and the routes under `src/app/api` handle orders, checkout, and slip verification.
- `src/app/play` serves the recipient's experience.
- `src/components/templates` holds the individual template implementations.
- Supabase is used for persisted order data and storage. Checkout and verification depend on the configured services.

## Run locally

```bash
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). Use your own development configuration when testing checkout.
