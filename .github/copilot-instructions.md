# Copilot instructions

- This repository is the source of truth for the notification abstractions, typed API client,
  consumer testing package, email-processing Function App, and their Terraform.
- Use the SDK pinned in `global.json`; the Function App targets .NET 11 and the published libraries
  target .NET 10 and .NET 11.
- Keep the abstractions, client, testing, and Function App separation. Treat published DTOs,
  interfaces, package IDs, DI APIs, and serialized queue messages as consumer contracts.
- APIM validates domain-specific Entra ID app roles and queues email requests directly to
  `email_send_queue`. The Function App processes the queue through ACS; preserve the asynchronous
  `202 Queued`, retry, DLQ, and reprocessing semantics.
- Terraform owns ACS, APIM, Service Bus, Entra application roles, Function App, DNS verification
  records, Application Insights, and alerts. It uses dev/prd backends plus monitoring and
  connectivity remote state.
- Follow `docs/domain-setup.md` for sending-domain or DNS ownership changes.
- Build and test through `src/MX.Platform.Notifications.slnx`; use targeted tests where possible.
- Follow the [PR verification matrix](../README.md#pr-verification). Label controls run in
  PR Controls and must not report `build-and-test` or cancel Terraform jobs. `run-prd-plan`
  is plan-only after same-attempt verification and a live PR check in the Production
  slot. For plan retries, rerun all PR Controls jobs. `deploy-dev` provisions temporary
  Development and deploys a same-run artifact.
- Never commit credentials or generated `bin/`, `obj/`, `.terraform/`, or state files.

## Terraform toolchain

Commit each root's `.terraform-version` and `.terraform.lock.hcl`. Select the exact root CLI pin before invoking Terraform; normal initialization uses `-lockfile=readonly`. Regenerate provider selections only in a reviewed dependency-update PR; never commit state, plans, or `.terraform/`.
