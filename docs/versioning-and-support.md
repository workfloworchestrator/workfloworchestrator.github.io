---
description: "How the Workflow Orchestrator Programme versions, patches and supports its projects, and why we ask you to stay up to date."
---

# Versioning and Support Policy

This page describes how the projects of the Workflow Orchestrator Programme are versioned, which releases
receive security fixes, and what we expect of you in return.

## Why we ask you to stay up to date

The way software is built has changed. Projects depend on deeper trees of open-source packages, tooling finds
vulnerabilities faster than ever, and as a result the number of security advisories published every week is far
higher than it used to be. Most of them are about dependencies, not about the code we write ourselves, and most
are fixed by simply moving to a newer release.

We could respond by maintaining many old release lines and backporting every fix to all of them. That does not
scale for a programme of our size, and old branches get less testing than `main`, so the result would be a less
reliable product for everyone.

So we take a different approach: **we encourage you to stay up to date, and we would rather help you do that than
backport fixes again and again.** Concretely, that means:

- Fixes land on the latest release first and, where this policy says so, on a small number of older ones.
- Major releases come with an upgrading guide, and we try to keep the steps between releases small.
- If an upgrade is hard for you, tell us on [Discord](https://discord.gg/fQkQn5ajFR) or in the project's issue
  tracker. Helping you upgrade is a better use of our time than maintaining another release line.

## Which policy applies

Every project follows one of two policies:

- **The default policy** for backend and library projects, described [below](#default-policy).
- **The frontend policy** for the user interface projects, described [below](#frontend-policy).

If a repository has no `SECURITY.md` of its own, the programme default applies, and the organisation-wide
`SECURITY.md` on GitHub points to this page. A repository that deviates from this page documents only its
exceptions in its own `SECURITY.md`; everything it does not mention still follows this page.

| Project | Policy | Versioning | Repository `SECURITY.md` |
| --- | --- | --- | --- |
| [Orchestrator Core](orchestrator-core/index.md) | Default | Semantic versioning | [View](https://github.com/workfloworchestrator/orchestrator-core/blob/main/SECURITY.md) |
| [LSO](lightweight-service-orchestrator/index.md) | Default | Semantic versioning | None, default applies |
| [Pydantic Forms](pydantic-forms/index.md) | Default | Semantic versioning | None, default applies |
| [Orchestrator Agent](orchestrator-agent/index.md) | Default, [pre-1.0 exception](#pre-10-releases) | Semantic versioning, 0.x | None, default applies |
| [Orchestrator UI Library](orchestrator-ui-library/index.md) | Frontend | Backend major + 10 | [View](https://github.com/workfloworchestrator/orchestrator-ui-library/blob/main/SECURITY.md) |
| [Pydantic Forms UI](pydantic-forms-ui/index.md) | Frontend | Semantic versioning, independent | None, frontend policy applies |

## Default policy

This policy applies to Orchestrator Core, LSO, Pydantic Forms and Orchestrator Agent. It is the policy of
Orchestrator Core, which the other projects follow unless their own `SECURITY.md` says otherwise.

We respond to any vulnerability in these projects. Security support is limited as follows:

- **Current major release:** only the current major release is fully supported. Security fixes are applied to it
  and backported to the last three minor releases of that major release.
- **Previous major release:** the last previous major release is only patched when the vulnerability has a CVSS
  score of Critical (9.0 - 10.0), or when the latest major release is very young. This is evaluated on a case by
  case basis.
- **Older releases:** all other major and minor releases are not supported and will not receive security fixes.
  Please upgrade to a supported version.

Fixes backported to previous releases are provided on a best effort basis. Only the `main` branch receives full
QA.

### Pre-1.0 releases

While a project has not reached 1.0 (currently Orchestrator Agent, 0.x), its minor releases may contain breaking
changes. Only the **latest minor release** is supported, and security fixes are not backported. Once the project
reaches 1.0 it follows the default policy above.

## Frontend policy

This policy applies to the Orchestrator UI Library and Pydantic Forms UI. The frontend moves with the same
pressure as the backend, from the browser, the JavaScript package ecosystem and Next.js, so we ask you to stay
close to the latest release.

- **Latest release only:** security fixes are released for the latest release only, and not backported. Keep your
  application on the latest release, and on the Next.js version that its `next` peer dependency asks for.
- **Fewer major releases:** we aim for fewer major releases than in the past, so that staying current means
  fewer breaking changes in one step. Each major release comes with an upgrading guide.
- **Tied to the backend:** the Orchestrator UI Library is released in step with Orchestrator Core. Its major
  version is the Orchestrator Core major version plus 10, so a UI Library 15.x release is built for, and tested
  against, Orchestrator Core 5.x. Minor and patch versions are independent of the backend, so the UI Library can
  ship a fix without waiting for a backend release.

| Orchestrator Core | Orchestrator UI Library |
| --- | --- |
| 5.x | 15.x |
| 6.x | 16.x |

When you upgrade the backend to a new major release, upgrade the UI Library to the matching major release in the
same step. The upgrading guides of both projects describe what changes:

- [Orchestrator Core upgrading guides](orchestrator-core/guides/upgrading/5.0.md)
- [Orchestrator UI Library upgrading guides](orchestrator-ui-library/guides/upgrading/10.0.md)

!!! note "Transition"

    The Orchestrator UI Library is currently on the 12.x line. Its next major release moves to the 15.x line to
    align with Orchestrator Core 5.x. Until then, use the latest 12.x release.

Pydantic Forms UI is a separate library that is not tied to a backend release. It follows the same
latest-release-only rule, but keeps its own independent semantic version.

## Reporting a vulnerability

Please do not report vulnerabilities in public issues, pull requests or discussions. Use the private reporting
tool of GitHub instead: open the **Security** tab of the affected repository and choose **Report a
vulnerability**. We will let you know as soon as possible whether we accept or reject the issue.

For questions about this policy, join us on [Discord](https://discord.gg/fQkQn5ajFR).
