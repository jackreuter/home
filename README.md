# home

The homepage at https://reuter.casa: a single static page linking to my projects.

- `public/index.html` is the whole site (no build step).
- `wrangler.jsonc` serves `public/` from a Cloudflare Worker on the `reuter.casa` domain.
- Pushing to `main` deploys (Cloudflare Workers Builds). To deploy by hand: `npx wrangler deploy`.
- Preview locally: `npx wrangler dev`, or just open `public/index.html`.

To add a project, copy the `<a class="tile">` block in `index.html`.
