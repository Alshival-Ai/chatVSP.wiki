# Deployment

## Current AWS Layout (2026-03-24)

- Route 53 public DNS
- ALB for app traffic (`80` -> redirect `443`, TLS terminated with ACM)
- NLB for SSH traffic (`22`)
- EC2 instance runs Docker Compose stack

App hostname:

- `chatvsp.vsp-app-aws-us-west-2.com` -> ALB

SSH hostname:

- `ssh-chatvsp.vsp-app-aws-us-west-2.com` -> NLB

## Docker Compose

Primary files:

- `deployment/docker_compose/docker-compose.prod.yml`
- `deployment/docker_compose/.env`
- `deployment/docker_compose/.env.nginx`

Important environment variables:

- `WEB_DOMAIN`: set to exact public origin, currently `https://chatvsp.vsp-app-aws-us-west-2.com`
- `AUTH_TYPE`: authentication mode
- `USER_AUTH_SECRET`: required for secure production auth flows

## ALB Health Check Requirement

Target group health must use:

- path: `/api/health`
- matcher: `200-399`

Reason: root path can return redirect (`307`) and fail strict `200` checks.

## Production Bring-Up

```bash
cd deployment/docker_compose
sudo docker compose -f docker-compose.prod.yml up -d
```

## Custom Branding Build (Important)

If the app looks like stock Onyx, rebuild custom services from this repo source:

```bash
cd deployment/docker_compose
sudo docker compose -f docker-compose.prod.yml build web_server api_server background
sudo docker compose -f docker-compose.prod.yml up -d --no-deps web_server api_server background nginx
```


## Enterprise Feature Toggle

For this deployment, enterprise features were enabled with the following `deployment/docker_compose/.env` values:

- `ENABLE_PAID_ENTERPRISE_EDITION_FEATURES=true`
- `LICENSE_ENFORCEMENT_ENABLED=false`
- `NEXT_PUBLIC_ENABLE_PAID_EE_FEATURES=true`

Apply changes with:

```bash
cd deployment/docker_compose
sudo docker compose -f docker-compose.prod.yml build web_server
sudo docker compose -f docker-compose.prod.yml up -d --no-deps api_server background web_server nginx
sudo docker compose -f docker-compose.prod.yml up -d --no-deps --force-recreate nginx
```

Validation:

- `/api/health` returns `200`
- `/enterprise-settings` returns `200`

## Note on TLS

TLS is terminated at ALB via ACM. Instance nginx should run HTTP template mode for upstream routing.
