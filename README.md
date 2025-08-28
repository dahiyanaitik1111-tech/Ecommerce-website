# E-commerce Demo (React + Vite + Tailwind)

A lightweight e-commerce demo: product listing, search, filters, sorting, cart with localStorage persistence.

## Features
- React + Vite
- Tailwind CSS
- Framer Motion animations
- Lucide icons
- LocalStorage cart (add/remove/update qty)
- Simple Express mock server (products API)

## Quick start

1. Install dependencies
```bash
npm install
```

2. Run dev client + mock server (two terminals):

Terminal 1 (client):
```bash
npm run dev
```

Terminal 2 (server):
```bash
node server/index.js
```

Open http://localhost:5173 for the frontend and http://localhost:4000/api/products for the products API.

## Build
```bash
npm run build
npm run preview
```

## Deploy
- This is a frontend-first demo. You can host the built `dist/` on Netlify/Vercel. The `server/` folder is a tiny Express mock — move to a separate service or merge into serverless functions if needed.

## License
MIT
