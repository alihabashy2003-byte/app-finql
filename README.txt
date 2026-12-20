TONED on Cloudflare (Workers + static assets). Deploy command: npx wrangler deploy
Repo layout: wrangler.jsonc, src/worker.js, public/index.html  (DELETE the old "functions" folder and old index.html in the repo root)
Worker name in wrangler.jsonc must match your Cloudflare project name (currently "app").
Then: Worker > Settings > Variables and Secrets > add SECRET GEMINI_API_KEY (https://aistudio.google.com/apikey) > redeploy.
