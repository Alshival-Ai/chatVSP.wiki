# chatVSP Wiki

chatVSP is a self-hosted AI chat application derived from Onyx, with support for chat, agents, document search, admin controls, code interpreter, and voice capabilities.

This wiki is organized for three audiences:

- Operators: deploy, restart, upgrade, and troubleshoot the stack
- Admins: configure providers, authentication, and user access
- Developers: understand repo layout, service interactions, and common failure modes

## Start Here

- [Deployment](Deployment)
- [Architecture](Architecture)
- [Health Checks](Health-Checks)
- [Troubleshooting 502 and Voice WebSockets](Troubleshooting-502-and-Voice-WebSockets)
- [Voice Capabilities](Voice-Capabilities)

## Core Components

- `web_server`: Next.js frontend
- `api_server`: FastAPI backend
- `nginx`: reverse proxy in front of web and API
- `relational_db`: PostgreSQL
- `cache`: Redis
- `index`: Vespa document index
- `opensearch`: OpenSearch search backend
- `inference_model_server` and `indexing_model_server`: model-serving processes
- `background`: async/background workers

## Operational Rules

- `WEB_DOMAIN` must match the public browser origin in proxied deployments
- Voice WebSockets require proxy layers to forward `Upgrade` and `Connection` headers
- API startup is sensitive to search backend readiness; container start order alone is not enough

## Recommended Next Wiki Pages

- Authentication and SSO
- Connectors and indexing
- Admin setup checklist
- Backup and restore
- Upgrade and rollback
