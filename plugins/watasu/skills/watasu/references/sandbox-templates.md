# Sandbox templates and Dockerfile conversion

A template is a reusable recipe. Each successful build creates an immutable
template version; tags and `latest` are moving selectors over those versions.

Custom template builds require positive available funds in the account that
pays for the team. They are billed per running second at €0.000020/vCPU-second
plus €0.000004/GiB-second. The default 2 vCPU / 4 GiB builder costs €0.2016/hour.
Failed or canceled builds charge for actual builder running time. The builder
stops when its paid time is exhausted; unused reservations are released after
it stops. No saved card is required. Ready template storage is billed separately.
Creating a draft template without a build does not require positive funds.

## Package specification

The reproducible template model can describe:

- APT, pip, and npm packages;
- setup commands;
- environment defaults;
- working directory and command/entrypoint intent;
- whether template construction may use internet or package registries.

Keep credentials out of template inputs and build output. Use runtime encrypted
environment values for sandbox-specific secrets.

## Version workflow

1. Create or select the team-owned template.
2. Submit a package specification.
3. Track build status and logs, using offsets for incremental retrieval.
4. Tag a successful immutable version when useful.
5. Pin the version ID in reproducible automation.

Provider-owned templates may be visible to customers but are not customer-owned
mutable recipes.

## Dockerfile import is translation

Official SDK helpers can parse supported Dockerfile instructions such as
`FROM`, `WORKDIR`, `COPY`, `RUN`, `ENV`, `CMD`, and `ENTRYPOINT` into Watasu's
package-spec model. This is not an arbitrary OCI image import. Unsupported or
private-registry shapes fail closed rather than silently weakening provenance.

When conversion fails, reduce the Dockerfile to its durable package/setup
intent or write a package specification directly. Never pass registry passwords
through Dockerfile text.

## Template selection

- Version ID: deterministic and preferred for automation.
- Tag: readable but movable.
- `latest`: convenient for exploration, not reproducible.
- Snapshot: resumes from captured disk state and is a different artifact.

[Handbook](index.md) · [Lifecycle](sandbox-lifecycle.md) · [SDK recipes](sdk-recipes.md)
