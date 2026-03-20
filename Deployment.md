# Deployment

## Primary Deployment Modes

- Docker Compose: best fit for small and medium self-hosted deployments
- Helm/Kubernetes: best fit for clustered production environments
- Terraform/cloud-specific deployments: best fit when infrastructure is already managed as code

## Docker Compose

Primary files:

- `deployment/docker_compose/docker-compose.yml`
- `deployment/docker_compose/docker-compose.prod.yml`
- `deployment/docker_compose/docker-compose.prod-no-letsencrypt.yml`
- `deployment/docker_compose/docker-compose.prod-cloud.yml`
- `deployment/docker_compose/.env`

Important environment variables:

- `WEB_DOMAIN`: public app URL; required for correct redirects, cookie security, and WebSocket origin checks
- `AUTH_TYPE`: authentication mode
- `OPENSEARCH_FOR_ONYX_ENABLED`: enables OpenSearch-backed features
- `HOST_PORT`, `HOST_PORT_80`, `HOST_PORT_443`: port bindings
- `USER_AUTH_SECRET`: required for secure production auth flows

### Production Notes

- Set `WEB_DOMAIN` to the exact public origin, for example `https://chatvsp.alshival.cloud`
- Do not rely only on `depends_on: service_started` for startup-sensitive services
- Ensure Vespa and OpenSearch are healthy before treating the API as ready
- If nginx fronts `/api/voice/*`, it must pass WebSocket upgrade headers

### Service Order

The API depends on:

- PostgreSQL
- Vespa
- OpenSearch
- Redis
- model server
- optional MinIO

If search backends are still booting, the API can fail startup and nginx may return `502 Bad Gateway`.

## Helm

Primary chart location:

- `deployment/helm/charts/onyx`

Key notes:

- OpenSearch admin password must be set on first install unless an existing secret is supplied
- resource requests in the chart are starting points and should be tuned per environment
- nginx config in Helm must also preserve WebSocket upgrade headers for voice endpoints

## Deployment Validation

After deploy or restart, verify:

1. `api_server` becomes healthy
2. `web_server` is up
3. `nginx` serves the public site without `502`
4. `opensearch` is healthy
5. voice token generation works at `POST /api/voice/ws-token`

## Related Pages

- [Health Checks](Health-Checks)
- [Troubleshooting 502 and Voice WebSockets](Troubleshooting-502-and-Voice-WebSockets)
