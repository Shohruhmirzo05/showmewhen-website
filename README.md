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

Live and verified on December 16, 2026 at https://showmewhen.app.

GitHub Pages deploys the main branch from /docs. Domain ownership and DNS checks are successful. HTTPS certificate provisioning was restarted after it stalled, the certificate is active, and Enforce HTTPS is enabled.

Verified in Chrome: the coming-soon page renders with its stylesheet and graphic; the privacy link opens the privacy page; https://www.showmewhen.app redirects to https://showmewhen.app.

No GoDaddy hosting or paid hosting plan was purchased.
