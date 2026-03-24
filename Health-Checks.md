# Health Checks

## Main Endpoints

### API

- Endpoint: `http://localhost/api/health`
- Expected result: `{"success":true,"message":"ok","data":null}`

### Public URL

- Endpoint: `https://chatvsp.vsp-app-aws-us-west-2.com`
- Expected behavior: redirect flow (`307`) into `/app` and auth routes

## ALB Target Group

- path: `/api/health`
- matcher: `200-399`

## Docker Compose Quick Verification

```bash
cd deployment/docker_compose
sudo docker compose -f docker-compose.prod.yml ps
```

Verify `api_server`, `web_server`, `nginx`, `index`, and `opensearch` are up.

## Related Pages

- [Deployment](Deployment)
- [Troubleshooting 502 and Voice WebSockets](Troubleshooting-502-and-Voice-WebSockets)
