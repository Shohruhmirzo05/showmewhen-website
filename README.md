# ShowMeWhen website

Static coming-soon website for https://showmewhen.app.

## Hosting

- Source: https://github.com/Shohruhmirzo05/showmewhen-website
- Host: GitHub Pages, `main` branch, `/docs` folder
- Domain registrar and DNS: GoDaddy
- Custom domain: `showmewhen.app`

Edit files in `docs/`, commit, and push to `main` to deploy. No packages, framework, database, or build command is required.

## Local preview

Run `python3 -m http.server 4173 --directory docs`, then open http://localhost:4173.

The two HTML pages share `style.css` and `favicon.svg`. Contact links use show.me.when.app@gmail.com. The privacy notice applies to the placeholder site only; review it when introducing product features or data collection.

## Deployment status

Source pushed and GitHub Pages deployment succeeded on December 15, 2026.

GoDaddy DNS has been configured for GitHub Pages, including the apex domain and the www address.

DNS propagation, domain ownership verification, and HTTPS certificate provisioning are pending. The .app domain requires HTTPS. Finish in https://github.com/Shohruhmirzo05/showmewhen-website/settings/pages by checking DNS again and enabling Enforce HTTPS when available. Complete ownership verification at https://github.com/settings/pages_verified_domains/showmewhen.app.

Local asset/link checks passed. Browser visual QA is pending a valid HTTPS certificate. No GoDaddy hosting or paid hosting plan was purchased.
