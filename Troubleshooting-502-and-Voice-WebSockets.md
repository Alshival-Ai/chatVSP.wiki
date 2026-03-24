# Troubleshooting 502 and Voice WebSockets

## 1. `502 Bad Gateway`

### Typical Causes

- nginx crash loop
- API not ready
- ALB health check path mismatch

### Known Real Failure Mode (2026-03-24)

Observed sequence:

- nginx started with TLS template that expected local certbot files
- cert files were missing because TLS was moved to ALB/ACM
- nginx repeatedly restarted
- ALB returned `502`

Fix pattern:

- use nginx HTTP template mode on instance
- keep TLS termination at ALB
- ensure ALB target health path is `/api/health`

## 2. Voice WebSocket Connect Failures

### Symptoms

- browser WebSocket failures on `/api/voice/...`
- microphone flow fails to connect

### Root Causes Seen In This App

A. Missing proxy WebSocket upgrade headers on `/api/*`

B. `WEB_DOMAIN` mismatch against real browser origin

### Fix Pattern

- set `WEB_DOMAIN` to exact public origin
- recreate app services
- confirm nginx forwards `Upgrade`, `Connection`, and `X-Forwarded-*` headers

## Related Pages

- [Health Checks](Health-Checks)
- [Deployment](Deployment)
- [Voice Capabilities](Voice-Capabilities)
