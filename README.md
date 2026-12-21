# Platform Notifications
[![Build and Test](https://github.com/frasermolyneux/platform-notifications/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/frasermolyneux/platform-notifications/actions/workflows/build-and-test.yml)
[![Code Quality](https://github.com/frasermolyneux/platform-notifications/actions/workflows/codequality.yml/badge.svg)](https://github.com/frasermolyneux/platform-notifications/actions/workflows/codequality.yml)
[![Copilot Setup Steps](https://github.com/frasermolyneux/platform-notifications/actions/workflows/copilot-setup-steps.yml/badge.svg)](https://github.com/frasermolyneux/platform-notifications/actions/workflows/copilot-setup-steps.yml)
[![Dependabot Auto-Merge](https://github.com/frasermolyneux/platform-notifications/actions/workflows/dependabot-automerge.yml/badge.svg)](https://github.com/frasermolyneux/platform-notifications/actions/workflows/dependabot-automerge.yml)
[![Deploy Dev](https://github.com/frasermolyneux/platform-notifications/actions/workflows/deploy-dev.yml/badge.svg)](https://github.com/frasermolyneux/platform-notifications/actions/workflows/deploy-dev.yml)
[![Deploy Prd](https://github.com/frasermolyneux/platform-notifications/actions/workflows/deploy-prd.yml/badge.svg)](https://github.com/frasermolyneux/platform-notifications/actions/workflows/deploy-prd.yml)
[![Destroy Development](https://github.com/frasermolyneux/platform-notifications/actions/workflows/destroy-development.yml/badge.svg)](https://github.com/frasermolyneux/platform-notifications/actions/workflows/destroy-development.yml)
[![Destroy Environment](https://github.com/frasermolyneux/platform-notifications/actions/workflows/destroy-environment.yml/badge.svg)](https://github.com/frasermolyneux/platform-notifications/actions/workflows/destroy-environment.yml)
[![PR Controls](https://github.com/frasermolyneux/platform-notifications/actions/workflows/pr-controls.yml/badge.svg)](https://github.com/frasermolyneux/platform-notifications/actions/workflows/pr-controls.yml)
[![PR Verify](https://github.com/frasermolyneux/platform-notifications/actions/workflows/pr-verify.yml/badge.svg)](https://github.com/frasermolyneux/platform-notifications/actions/workflows/pr-verify.yml)
[![Release - Publish NuGet](https://github.com/frasermolyneux/platform-notifications/actions/workflows/release-publish-nuget.yml/badge.svg)](https://github.com/frasermolyneux/platform-notifications/actions/workflows/release-publish-nuget.yml)
[![Release - Version and Tag](https://github.com/frasermolyneux/platform-notifications/actions/workflows/release-version-and-tag.yml/badge.svg)](https://github.com/frasermolyneux/platform-notifications/actions/workflows/release-version-and-tag.yml)

## Documentation

* [Domain Setup](/docs/domain-setup.md) - Guide for adding new sending domains
* [Function App Telemetry](/docs/telemetry.md) - Host and isolated worker telemetry behavior

## Overview

Platform Notifications is a .NET 11 Function App with net10.0/net11.0 reusable public libraries backed by Azure Communication Services that provides domain-granular sending across six custom domains (xtremeidiots.com, molyneux.io, molyneux.me, molyneux.dev, geo-location.net, craftpledge.org). The API is fronted by an APIM Consumption instance with Entra ID app role authorization, and messages flow through a Service Bus queue for resilient delivery with Polly retries and dead-letter handling. Infrastructure is managed by Terraform and deployed via GitHub Actions workflows above.

## PR verification

[PR Verify](.github/workflows/pr-verify.yml) validates source events and alone reports the
required `build-and-test` check. [PR Controls](.github/workflows/pr-controls.yml) handles a
label addition by calling PR Verify for that one operation, even if the other label is
already present. Both skip drafts.

| Event | Workflow | Validation | Development | Production |
| --- | --- | --- | --- | --- |
| `opened`, `synchronize`, `reopened`, `ready_for_review` | PR Verify | Required `build-and-test` and test summary | Plan by default; `deploy-dev` selects apply and Function deployment instead (not for Dependabot) | Plan if `run-prd-plan` is present |
| Add `deploy-dev` (not Dependabot) | PR Controls | Run the standard build and tests to produce a same-run artifact; no duplicate PR test summary | Plan, apply and deploy the Function | None |
| Add `run-prd-plan` | PR Controls | Verify the latest source `build-and-test` for the exact head and merge commit, without rebuilding or reporting tests | None | Plan only if verified |
| Add any other label | PR Controls (all jobs skipped) | None | None | None |
| Remove any label | None | None | None | None |

Wait for the source build to succeed before adding `run-prd-plan`. A missing, pending,
failed, cancelled, skipped or stale build cannot authorize the plan. If the merge commit
changed, obtain fresh source validation; a label run cannot satisfy the required check.
No PR event applies Production changes.

When a Production plan reaches the front of the queue, it checks that the PR is still open,
non-draft and labelled `run-prd-plan`, with the same head and tested merge. Removing
the label starts no work but invalidates a waiting plan. If GitHub cannot confirm the
request, the job stops before Terraform. To retry a label-requested plan, choose
**Re-run all jobs** in PR Controls. Retrying only the plan would reuse verification
from an earlier attempt and is rejected.

Both control calls pass only `CLOUDFLARE_API_KEY` by name. The Terraform jobs select
the Development or Production environment; the read-only verifier receives neither
the secret nor cloud access.

In PR Verify, a new source push can cancel a superseded source build, not a running
Terraform job. PR plans, applies and deployments use `queue: max` in the existing
Development and Production groups. Feature, deployment and teardown workflows keep
their single-pending policy, so a non-PR job entering the same group can still
replace pending work. Feature, deployment and control builds have distinct check
names and cannot stand in for the required check.

Development is temporary. [Destroy Development](.github/workflows/destroy-development.yml)
is scheduled daily at 23:25 UTC. After successful teardown a Dev plan can show resources
to recreate; check the last destroy and deployment runs before treating that as drift.
Use `deploy-dev` only when a Dev deployment is intended, not to request a Production plan.

## Function host storage and deployment checks

Both deployment and host storage use the Function's system-assigned identity; shared-key access
remains disabled. Host storage is configured separately through
`AzureWebJobsStorage__accountName` and `AzureWebJobsStorage__credential`.
The AzureRM Flex resource also injects a reserved `AzureWebJobsStorage` connection string with an empty key,
which takes precedence over the identity settings. Before package upload, the managed workflow
validates the identity configuration and removes only that conflicting setting without logging
connection strings. After upload it requires the actual host's `/api/v1/health` endpoint to return 200
within five minutes. A successful package upload alone is not a healthy deployment.

Terraform changes build and deploy the application too, with build success required before
development provisioning and verified development health required before production promotion.
Scheduled runs follow the same development-health gate rather than bypassing development.
The `radar` sender username is registered only on the existing `molyneux.io` custom domain;
domain authorization alone does not make an arbitrary sender address valid in ACS.
The ACS client uses the service's actual provider-reported hostname, not a constructed
data-location suffix.
The public API's `202 Queued` remains queue acceptance, not proof of recipient delivery.

## NuGet Packages

| Package                                                                                                                       | Latest                                                                                                                                                                    | Description                                                            |
| ----------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| [`MX.Platform.Notifications.Abstractions.V1`](https://www.nuget.org/packages/MX.Platform.Notifications.Abstractions.V1)       | [![NuGet](https://img.shields.io/nuget/v/MX.Platform.Notifications.Abstractions.V1.svg)](https://www.nuget.org/packages/MX.Platform.Notifications.Abstractions.V1/)       | Interfaces and DTOs for the Notifications API                          |
| [`MX.Platform.Notifications.Api.Client.V1`](https://www.nuget.org/packages/MX.Platform.Notifications.Api.Client.V1)           | [![NuGet](https://img.shields.io/nuget/v/MX.Platform.Notifications.Api.Client.V1.svg)](https://www.nuget.org/packages/MX.Platform.Notifications.Api.Client.V1/)           | Typed HTTP client with DI registration via AddNotificationsApiClient() |
| [`MX.Platform.Notifications.Api.Client.Testing`](https://www.nuget.org/packages/MX.Platform.Notifications.Api.Client.Testing) | [![NuGet](https://img.shields.io/nuget/v/MX.Platform.Notifications.Api.Client.Testing.svg)](https://www.nuget.org/packages/MX.Platform.Notifications.Api.Client.Testing/) | In-memory fakes and DTO factory helpers for consumer test projects     |

## Quick Start

### 1. Register the client

```csharp
// In your Program.cs or Startup.cs
services.AddNotificationsApiClient(options => options
    .WithBaseUrl("https://apim-platform-notifications-prd-uksouth.azure-api.net/notifications")
    .WithEntraIdAuthentication("api://{tenant-id}/platform-notifications-api-prd"));
```

### 2. Send an email

```csharp
public class MyService(INotificationsApiClient notifications)
{
    public async Task NotifyUser(string email, string name)
    {
        var request = new SendEmailRequestDto
        {
            SenderDomain = "contoso.com",        // Must hold {domain}.email.sender app role
            Subject = "Your report is ready",
            HtmlBody = $"<p>Hi {name}, your report is ready to download.</p>",
            PlainTextBody = $"Hi {name}, your report is ready to download.",
            To = [new EmailRecipientDto { EmailAddress = email, DisplayName = name }]
        };

        var result = await notifications.Email.SendEmail(request);

        if (!result.IsSuccess)
        {
            // result.StatusCode and result.Result.Errors contain failure details
            throw new InvalidOperationException($"Email send failed: {result.StatusCode}");
        }

        // result.Result.Data.MessageId — unique tracking ID
        // result.Result.Data.Status — "Queued" (delivery happens asynchronously)
    }
}
```

### 3. Test with fakes

```csharp
// Replace the real client in your test DI container
services.AddFakeNotificationsApiClient();

// Or use directly in unit tests
var fakeClient = new FakeNotificationsApiClient();
await fakeClient.Email.SendEmail(SendEmailRequestDtoFactory.CreateSendEmailRequest());
Assert.Single(fakeClient.EmailApi.SentEmails);
```

## Contributing

Please read the [contributing](CONTRIBUTING.md) guidance; this is a learning and development project.

## Security

Please read the [security](SECURITY.md) guidance; I am always open to security feedback through email or opening an issue.
