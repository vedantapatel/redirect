# CalcMate Redirect Website

A minimal static site that permanently redirects visitors to:
https://calcmate-eight.vercel.app/

## SEO & Redirect Setup

- **Netlify (`_redirects`)**: Issues an HTTP `301` permanent redirect from `/` to `https://calcmate-eight.vercel.app/` (and redirects unmatched paths via `/*`), while still serving static verification files such as `google14386823310d8d59.html`.
- **Vercel (`vercel.json`)**: Issues an HTTP `301` permanent redirect from `/` to `https://calcmate-eight.vercel.app/`.
- **HTML fallback (`index.html`)**: Includes `<link rel="canonical" href="https://calcmate-eight.vercel.app/">`, `<meta name="robots" content="noindex, follow">`, `meta http-equiv="refresh"`, and a JavaScript redirect for static hosts that do not process `_redirects` or `vercel.json`.
- **Google Search Console**: `google14386823310d8d59.html` is kept in the project root so site verification remains intact.
