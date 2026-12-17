# Releases and monorepo migration

## Ecosystem guide 1.15.0

These are source versions for the portable demo. Check each repository's release page before relying on a published wheel, tag or image. Record the exact source commits when building locally. The [quickstart](quickstart.md) keeps its verified Deploy revision and original component pins.

| Component | Source version | Compatibility |
| --- | --- | --- |
| SDK | 1.18.0 | Standard, interactive and conversational handlers on both task backends |
| Spooltail | 0.1.0 | Use the matching Python client for deferred work. Back up stopped volumes before the first start. |
| Gateway | 1.10.0 | Task grants for all modes and separate conversation access for revision usage |
| Studio | 1.17.0 | Upgrade backend and frontend together for portable history |
| Cell | 0.3.0 | Optional isolated summary and filter workloads |
| Cortex | 0.2.0 | Enable the Relayna workspace in the frontend build |
| Protocol | 1.1.0 | SDK and Gateway OpenAPI documents retain v1.0 task envelopes |
| Examples | 0.1.0 | Six workers with separate service identities |
| Deploy | 0.2.0 | Compose preview with Spooltail by default. The Helm chart packages the reference stack. |

For a queue-only service, start in standard mode. For interactive or conversational work, check advertised actions and persist the state needed to resume. Switching task backends requires draining existing work and starting with separate storage. See the [migration checklist](portable-services.md#migrate-an-existing-service).

## Component releases and archives

Use [Relayna SDK](https://github.com/Relayna/relayna-sdk) for Python runtime and transport development. The installed Python distribution is still named `relayna`. Use [Relayna Studio](https://github.com/Relayna/relayna-studio) for the backend, web application, and deployment docs. The backend distribution is named `relayna-studio`.

- [SDK installation and release channels](https://github.com/Relayna/relayna-sdk/blob/main/docs/releases.md) use `sdk-vX.Y.Z` tags.
- [Studio installation and release channels](https://github.com/Relayna/relayna-studio/blob/main/docs/releases.md) use `studio-vX.Y.Z` tags. Use the paired backend and frontend artifacts.
- [Deploy's source lock](https://github.com/Relayna/relayna-deploy/blob/main/sources.json) pins a tested set of component sources for the reference stack.

The [portable services migration](portable-services.md#migrate-an-existing-service) applies to coordinated preview builds. Existing SDK clients and workers can keep their current routes, broker configuration and package versions.

If an application installed the SDK from GitHub `relayna` **main**, point it to a reviewed SDK revision in `https://github.com/Relayna/relayna-sdk.git`. Studio source builds resolve the SDK version from the Studio backend lockfile.

Version 1.14.0 is available from the component repositories. Download the Python wheel and source distribution from [Relayna SDK 1.14.0](https://github.com/Relayna/relayna-sdk/releases/tag/sdk-v1.14.0). Get the backend wheel and the paired backend and frontend image references from [Relayna Studio 1.14.0](https://github.com/Relayna/relayna-studio/releases/tag/studio-v1.14.0).

The [combined release archive](https://github.com/Relayna/relayna/releases) contains earlier wheels and release notes. The [original 1.14.0 source tag](https://github.com/Relayna/relayna/tree/v1.14.0) and the [last monorepo revision](https://github.com/Relayna/relayna/tree/c3023be4a97b96d3e2449a7485179dbea8e33035) remain available for source inspection.
