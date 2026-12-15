# C QUEST · GitHub Pages

## Publish

Create a public GitHub repository, upload index.html, then open Settings → Pages and publish from the main branch root. The public URL will be `https://<github-username>.github.io/<repository-name>/`.

## AI review backend

GitHub Pages serves static files and cannot run the `/api/review` server function in this project. The AI review screen is present, but it needs a separate serverless backend before requests can succeed. Do not put OPENAI_API_KEY in index.html or browser storage. Deploy `outputs/c-quest-vercel-site/api/review.mjs` on Vercel, set `OPENAI_API_KEY` in Vercel project environment variables, then set `window.C_QUEST_REVIEW_ENDPOINT` in index.html to the deployed API URL and allow the exact GitHub Pages origin through `ALLOWED_ORIGINS`.
