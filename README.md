# CalcMate Redirect Website

A minimal static site that sends visitors from its homepage to:
https://calcmate-eight.vercel.app/

## Deploy to Vercel

1. Extract this ZIP file.
2. Import the extracted project folder into Vercel (or deploy it with the Vercel CLI).
3. Keep `vercel.json` in the project root.
4. Deploy.

Vercel will issue an HTTP 301 redirect from `/` to the destination URL. The `index.html` file is a fallback for static hosts that do not process `vercel.json`.

## SEO note

A permanent server-side redirect is preferable for a permanent URL move. The destination site should use its own self-referencing canonical URL and remain crawlable.
