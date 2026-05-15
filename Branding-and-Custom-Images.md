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
`web/src/app/layout.tsx` to `var(--background-tint-01, #f7fbff)`. Keep that
fallback aligned with the default light chatVSP tint so the browser does not
paint white before the bundled CSS and theme provider finish loading.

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
