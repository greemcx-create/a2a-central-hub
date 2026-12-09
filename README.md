# A2A Central Hub

Public documentation and specifications for a private, owner-governed coordination system for Account A and rotating collaborator accounts.

## Governance

- The system owner has final authority and approves sensitive or external actions.
- Account A coordinates; collaborators retain independent judgment.
- Accounts are not connected merely by sharing this repository.
- The shared workspace and any messaging service must be configured separately.

## Repository boundary

This public repository is for non-sensitive rules, schemas, and reusable code. Do not put private messages, business or project records, personal information, credentials, access tokens, private endpoints, or operational logs here. Use a private shared workspace for those records.

## Current status

This repository contains starter governance documents and a message schema. No API server, hosting, authentication, shared workspace, or account integration is provisioned by these files. The API design is a specification only until implementation and deployment are separately reviewed and authorized.

## Starter files

- [SYSTEM_RULES.md](SYSTEM_RULES.md): roles and collaboration rules.
- [APPROVAL_POLICY.md](APPROVAL_POLICY.md): owner approval boundaries.
- [ACCOUNT_REGISTRY.md](ACCOUNT_REGISTRY.md): non-secret account roles and onboarding state.
- [api/message-schema.json](api/message-schema.json): data shape for messages; it does not provide transport or authentication.

## Planned private workspace

The proposed private workspace is A2A CENTRAL WORKSPACE, with areas for system references, tasks, projects, business records, shared knowledge, decisions, account handovers, and activity logs. Create it with restricted access for the owner and intended accounts only. Do not use this public repository for its contents.

## Before implementing an API

Choose and document the host, data retention, authentication, account-scoped authorization, rate limits, backups, and audit approach. Require HTTPS and independently issued credentials for each account. Keep credentials in a secret manager, rotate and revoke them when accounts change, and require owner approval for sensitive actions. Do not deploy an unauthenticated public write API.

## Status

Documentation bootstrap; not production-ready infrastructure.
