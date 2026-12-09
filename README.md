# cvgellhorn.com

Personal site for [Christoph von Gellhorn](https://cvgellhorn.com), built with [Astro Tone](https://github.com/hanityx/astro-tone).

## Development

Requires Node.js 22.12.0 or newer (this repo pins **v24.21.0** in `.nvmrc`).

```sh
npm install
npm run dev
```

The local server binds to `http://localhost:4321`.

## Commands

| Command | Action |
| --- | --- |
| `npm run dev` | Start the local dev server |
| `npm run build` | Build the static site and generate the Pagefind index |
| `npm run preview` | Preview the production build |
| `npm run check` | Run Astro type checks |
| `npm run lint` | Run ESLint |
| `npm run lint:css` | Run Stylelint |

Site-level settings live in `astro-theme-config.ts`. Posts live in `src/content/posts/`.

## Deployment (GitHub Pages)

The site is a **static Astro build**. The `Deploy GitHub Pages` workflow (`.github/workflows/deploy.yml`) builds it on every push to `main` and publishes `dist` with GitHub Pages.

| Setting | Value |
| --- | --- |
| Pages source | **GitHub Actions** (Settings → Pages → Build and deployment) |
| Production branch | `main` |
| Build command | `npm run build` |
| Output directory | `dist` |
| Custom domain | `cvgellhorn.com` (Settings → Pages → Custom domain) |
| Site URL / `base` | `https://cvgellhorn.com` at `/` (`astro-theme-config.ts`) |

DNS for `cvgellhorn.com` must point at GitHub Pages: apex `A` records `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (plus `AAAA` `2606:50c0:8000::153` … `2606:50c0:8003::153` for IPv6), and `www` as a `CNAME` to `cvgellhorn.github.io`.
