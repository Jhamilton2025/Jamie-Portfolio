# jamiehamilton.dev

Single-page portfolio plus two project demos. No build step, no dependencies,
no package.json. Cloudflare Pages serves the repo root as-is.

## Layout

```
index.html                                    portfolio
Jamie-Hamilton-Resume.pdf                     linked from the Résumé button
_headers                                      Cloudflare Pages security headers
projects/protocol-tracker/index.html          live demo, single file
projects/program-builder/Program-Engine-Demo.xlsx   downloadable sample workbook
```

Every path above is referenced from `index.html` relative to the site root.
Move or rename one and the link 404s.

## Deploying

Cloudflare dashboard, Workers & Pages, Create, Pages tab, Connect to Git.

| Setting | Value |
| --- | --- |
| Framework preset | None |
| Build command | *leave blank* |
| Build output directory | `/` |

Save and Deploy, then Custom domains to attach the real name. Every push to
`main` redeploys automatically.

If an old version keeps being served after a deploy, purge the Cloudflare cache.

## Notes

- `_headers` is a Cloudflare Pages convention. No extension, repo root.
- `projects/` is marked noindex so the demos do not compete with the portfolio
  in search results.
- The tracker demo holds its data in the browser only. Nothing is sent anywhere,
  and it ships with fabricated records.
