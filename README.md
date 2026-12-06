# Doubtless — Cloudflare Worker project

This is the supplied Doubtless app packaged as a Cloudflare Worker project.

## Deploy

1. Upload this folder to a new GitHub repository (or create a repository and upload the files while preserving the `src` folder).
2. In Cloudflare Dashboard, open **Workers & Pages** → **Create** → **Import a repository** and connect that GitHub repository.
3. Set the build/deploy command to `npx wrangler deploy`. No build command is needed; leave it blank if the setup asks separately.
4. After the Worker is created, open **Settings** → **Variables and Secrets** and add a secret:
   - Name: `GEMINI_API_KEY`
   - Value: your key from Google AI Studio
5. Save and deploy. Open the `*.workers.dev` URL.

Optional: add a plain-text variable `GEMINI_MODEL` to override the model name configured in `src/index.js`.

Keep the Gemini API key in Cloudflare Secrets. Do not put it in the source code or share it in chat.
