# GitaGPT frontend

Next.js app for searching Bhagavad Gita verses. It talks to the FastAPI backend in the repo root.

## Local setup

Use Node.js 18 or newer.

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:3000.

To run the frontend beside a local backend, start the API from the repo root first:

```bash
pip install -r requirements.txt
python etl.py
python api.py
```

That serves the API at http://localhost:8000. Then start the frontend with the backend URL:

```bash
cd frontend
NEXT_PUBLIC_API_URL=http://localhost:8000 npm run dev
```

## Environment variables

`NEXT_PUBLIC_API_URL` is the backend base URL. The search page posts to `${NEXT_PUBLIC_API_URL}/search/`.

If it is unset, the frontend calls the hosted API at `https://gitagpt-1.onrender.com`.

Put local values in `frontend/.env.local`, which should stay out of git:

```bash
NEXT_PUBLIC_API_URL=http://localhost:8000
```

`next.config.mjs` also rewrites `/api/:path*` to the hosted backend. The search page does not use that rewrite; it calls `NEXT_PUBLIC_API_URL` directly.

## Other commands

```bash
npm run build
npm start
npm run lint
```
