# jamiehamilton.dev

Single-page portfolio plus two project demos. No framework, no build step, no
dependencies. Deployed as a Cloudflare Worker serving static assets.

## Layout

```
wrangler.jsonc                                  tells Cloudflare what to serve
public/                                         everything that goes on the web
├── index.html                                  portfolio
├── Jamie-Hamilton-Resume.pdf                   linked from the Résumé button
├── _headers                                    security headers
└── projects/
    ├── protocol-tracker/index.html             live demo, single file
    └── program-builder/Program-Engine-Demo.xlsx   downloadable workbook
```

Everything web-facing lives under `public/`. Anything outside it, including this
README, is never uploaded. Paths inside `index.html` are relative to `public/`,
so moving or renaming a file there breaks its link.

## Deploying

Cloudflare has folded Pages into Workers. New static sites go through Workers,
which is why this repo has a `wrangler.jsonc` rather than Pages build settings.

1. Cloudflare dashboard, left sidebar, **Compute (Workers)**. If the nav looks
   different, go straight to `dash.cloudflare.com/?to=/:account/workers-and-pages`.
2. **Create application**, then **Import a repository**.
3. Authorise GitHub and pick this repo.
4. Leave the build command **blank**. Leave the deploy command at its default,
   `npx wrangler deploy`. Do not set a build output directory: `wrangler.jsonc`
   already declares it.
5. **Save and Deploy**. The site comes up on a `*.workers.dev` URL immediately.
6. Attach the real domain under the Worker's **Settings > Domains & Routes**.

Every push to `main` redeploys automatically.

## Notes

- `_headers` sits inside `public/` on purpose. Workers only reads it from the
  static asset directory.
- `public/projects/` is marked noindex so the demos do not compete with the
  portfolio in search results.
- The tracker demo keeps its data in the browser only. Nothing is transmitted,
  and it ships with fabricated records.
- If a deploy fails with "Missing entry-point to Worker script or to assets
  directory", `wrangler.jsonc` is not at the repo root or the build command was
  not left blank.
