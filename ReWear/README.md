# ReWear — Your Wardrobe, Your Style

A responsive React + TypeScript web MVP based on the ReWear product strategy presentation.

## Included features

- Digital wardrobe with clothing categories, search and filtering
- Add clothing items with a photo, colour, season, occasion and optional purchase price
- Outfit generator using items in the current wardrobe
- Save favourite outfit combinations
- Weekly outfit planner
- Wardrobe insights, wear counts and estimated cost-per-wear
- Responsive layout for desktop and mobile browsers

## Run locally

Requirements: Node.js 20 or newer and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173).

## Production build

```bash
npm run build
npm run preview
```

## Data and limitations

This ZIP contains the frontend MVP. Wardrobe items, outfit combinations and planner assignments are saved in the browser's `localStorage` on the current device and browser. There is no production backend, user authentication, shared database, cloud image storage, live weather integration or AI image recognition connected yet. The initial wardrobe entries are sample data. The outfit generator is a local rule-based prototype, not a trained AI model.

External sample clothing photos are loaded from Unsplash; an internet connection is needed to display those demo images and Google Fonts.
