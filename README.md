# Personal Job Search Agent — Frontend

Standalone React/Vite dashboard for the backend API hosted on Render.

## Run locally

```powershell
npm install
npm run dev
```

By default, Vite development mode connects to `http://localhost:8000`. Start
the backend separately. To use another API URL, set `VITE_API_URL` in
`.env.local`.

## Deploy to Vercel

1. Import this frontend repository into Vercel.
2. Leave the project root directory at `./`.
3. Use the Vite defaults: build command `npm run build`, output directory `dist`.
4. Optionally add `VITE_API_URL` as a **Config** environment variable:
   `https://personal-job-search-agent.onrender.com`
5. Redeploy after changing environment variables.

The production build defaults to the Render API above. Browser requests still
require the backend's `ALLOWED_ORIGINS` to include the exact Vercel origin.

## Testing mode

The current UI build enables read-only testing mode unless
`VITE_TEST_READ_ONLY=false` is set. Anyone who can access the site may view
profile/tracker data while it is enabled. Do not use this mode for private data.
To restore the login screen, set `VITE_TEST_READ_ONLY=false` in Vercel and set
`JOBHUNT_TEST_READ_ONLY=false` in Render, then redeploy both.
