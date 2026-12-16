# SG Brasil Porcelanato: Landing Page & Store

Landing page and online catalogue for **SG Brasil Porcelanato**, a Brazilian porcelain tile brand. Visitors browse the collections, build an order and finish it on WhatsApp, where the sales team takes over.

🔗 **Live:** [sg-brasil-landing-page.vercel.app](https://sg-brasil-landing-page.vercel.app)

> The interface is in Portuguese because it serves Brazilian customers.

## Features

- **Landing page** (`/`): collections, environments, testimonials and a WhatsApp call to action.
- **Store** (`/loja`): porcelain niches grouped by model, with a collection filter, image carousel and product videos.
- **Cart**: quantities, running total and support for "price on request" items.
- **Address autocomplete**: the customer types a postal code (CEP) and the [ViaCEP](https://viacep.com.br) API fills in street and city.
- **Custom niche quote**: one form for several made-to-measure pieces in a single request.
- **WhatsApp checkout**: cart and quote become a pre-filled message, so there is no payment back end to maintain.
- **Meta Pixel events**: `PageView`, `Contact`, `InitiateCheckout` and `Lead`.

## Tech stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 3 · Heroicons · Lucide · Vercel

## Project structure

```
app/
├── page.tsx         # landing page
└── loja/page.tsx    # store
components/          # cart, carousel, video modal, quote form, Meta Pixel
lib/produtos.ts      # product catalogue and helpers
types/               # shared types
public/              # images and videos
```

## Running locally

```bash
git clone https://github.com/paulocesardev8/sg-brasil-landing-page.git
cd sg-brasil-landing-page
npm install
npm run dev     # http://localhost:3000
```

Production build: `npm run build && npm start`.
