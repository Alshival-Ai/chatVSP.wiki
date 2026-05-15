# Branding and Custom Images

## Why You May See Stock Onyx UI

`docker-compose.prod.yml` references image names like:

- `onyxdotapp/onyx-web-server:${IMAGE_TAG}`
- `onyxdotapp/onyx-backend:${IMAGE_TAG}`

If you run `docker compose pull` and then `up` without building, runtime can use upstream images.

## Where ChatVSP Branding Exists

Examples:

- `web/src/refresh-components/Logo.tsx`
- `web/src/app/layout.tsx`
- multiple `web/src/**` text labels and strings

## First Paint Background

The root Next.js document sets the initial `html` and `body` background in
`web/src/app/layout.tsx` before `next-themes` hydrates. It uses the saved user
theme preference when available, falls back to `system`, writes that effective
preference to `localStorage`, and applies `#f7fbff` for light mode or `#0d1b2d`
for dark mode so stale browser storage does not make Auto mode paint the wrong
theme before the bundled CSS and theme provider finish loading.

## Sidebar Logo Header

The sidebar header uses `web/src/refresh-components/Logo.tsx`. It renders the
configured app logo and application name only; it does not include a
`Powered by chatVSP` subtitle.

## Correct Pattern for ChatVSP Branding

Build custom services from repository source:

```bash
cd deployment/docker_compose
sudo docker compose -f docker-compose.prod.yml build web_server api_server background
sudo docker compose -f docker-compose.prod.yml up -d --no-deps web_server api_server background nginx
```

## Operational Recommendation

- avoid routine `docker compose pull` for custom services unless intentionally updating upstream baseline
