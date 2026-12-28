---
title: 'AppSec Lead Brief: isolate the agent runner'
seoTitle: 'vm2 security review: isolate agent and plugin execution'
description: 'Two reviewed vm2 advisories sharpen a year-end question: what can an agent runner reach if its JavaScript sandbox fails?'
date: '2026-12-28'
author: 'Suresh Kumar Mukhiya'
tags: 'appsec, nodejs, ai-security, software-supply-chain, sandboxing'
---

## Executive summary

If an agent or plugin runner executes untrusted JavaScript, review what the worker can access before accepting an in-process sandbox as the security boundary. On 22 December, GitHub published reviewed package records for two critical vm2 flaws first disclosed by the maintainer in September. The new records make the affected range and patch floor actionable in dependency inventory; they do not signal a new attack campaign. This shorter edition focuses on confirming exposure, patching any affected runtime and limiting what a worker can reach if its sandbox fails.

## Risk at a glance

- **Act now where untrusted scripts run — npm `vm2` through 3.12.0:** CVE-2026-93603 and CVE-2026-93606 can let sandboxed code execute in the host under specific embedding conditions. Both are fixed in **3.12.1**. The public advisories demonstrate the issues but do not report exploitation in the wild. **Owner:** execution-platform lead.

## vm2: review the host boundary, not just the version

**What changed.** On 22 December, GitHub published and reviewed [CVE-2026-93603](https://github.com/advisories/GHSA-j89j-5m6r-cr2q) and [CVE-2026-93606](https://github.com/advisories/GHSA-6454-5x88-m6jw) in its Advisory Database. The maintainer disclosures date to 3 September. This week's signal is the reviewed package data, not a newly discovered vulnerability.

**Evidence.** One issue concerns host functions shared with sandboxed scripts; the other concerns rejected promises from host APIs exposed to those scripts. Both records list `vm2` through **3.12.0** as affected and **3.12.1** as patched. Neither record establishes that a particular deployment was compromised.

**Why it matters to this stack.** A React or Next.js interface, or a FastAPI service, might submit jobs to a separate Node.js runner. The risk lives in that runner, not in React or FastAPI itself. If a shared worker carries a service identity that can read across tenants, a failure in script isolation can become a data-access incident even when the API enforces tenant authorization correctly.

**Exposure check.** Resolve `vm2` in npm, pnpm or Yarn lockfiles and deployed worker images. Trace which users or systems can submit scripts, which host APIs the worker exposes, and which identity, mounts and network destinations the worker receives. Distinguish a build-only dependency from a package used to execute external input. A missing deployment manifest is an unknown, not evidence of safety.

**Recommended response.** Upgrade affected runners to **3.12.1 or a later supported patched release**. If a reachable runner cannot be patched promptly, pause untrusted script submissions. Verify the version in the rebuilt image, run ordinary job smoke tests in staging and review execution and egress logs for potentially exposed deployments. Rotate credentials according to what the worker could access and what incident triage finds.

## Supply-chain watch

Keep a CycloneDX inventory for the actual worker image alongside the lockfile inventory. In Dependency-Track or an equivalent system, associate this finding with the worker's release and its owner; document why a build-only occurrence is not reachable before suppressing it. This edition does not recommend a change to the SBOM format or the Dependency-Track migration guidance from last week.

## AI-assisted development watch

Require agent-generated scripts to run in disposable, least-privilege workers with no ambient production credentials. Separate the identity that receives jobs from the identity that reads tenant data. Test that a worker running a normal job can reach its approved inputs and cannot reach a mock service outside its allowlist. That gives reviewers observable evidence of containment without reproducing a sandbox escape.

## Developer checklist

### Today

- [ ] Resolve `vm2` in lockfiles and worker images; record the exact version and image digest, or document its absence from both.
- [ ] Trace untrusted script submissions to `vm2` workers; record the submission handler, queue and worker identity.

### This week

- [ ] Rebuild affected `vm2` workers on **3.12.1 or later patched release**; retain the deployed version and successful staging smoke-test output.
- [ ] Inspect worker credentials, mounts and egress; retain a staging policy-test result showing permitted access succeeds and a disallowed mock destination is denied.

### Backlog

- [ ] Add the Node.js runner image to the CycloneDX SBOM pipeline; retain an inventory upload linked to its release and digest.

## Copy this prompt

```text
Assess <REPOSITORY> and <DEPLOYMENT_ENVIRONMENT> for vm2 CVE-2026-93603 and CVE-2026-93606. Begin in read-only assessment mode. Do not modify code, dependencies, infrastructure, access policies, or lockfiles without explicit user approval. Do not expose secrets or upload proprietary code.

Inspect repository code and resolved lockfiles before drawing conclusions. Check deployed worker manifests or inventories for vm2 through 3.12.0 (fixed in 3.12.1); identify whether untrusted scripts reach it, which host APIs are exposed, and which identities, mounts and outbound permissions are present. Cite exact files, versions and evidence. Classify every finding by urgency and confidence, distinguish confirmed facts from inference, and state "not affected" when evidence supports it or "unknown" when evidence is insufficient.

Propose minimal remediations and verification commands or tests for deployed version checks, normal staging job execution and mock-destination isolation. Do not reproduce the escape or test against production.
```

## Monday action plan

1. **Runner owner:** inventory execution workers; produce a version-and-reachability list tied to deployed releases.
2. **Platform lead:** patch exposed workers or pause untrusted submissions; record deployment or pause evidence.
3. **Security engineering:** verify worker containment; retain a staging policy result and assign any incident review raised by telemetry.

## References

- [GitHub Advisory Database — CVE-2026-93603, published and reviewed 22 December 2026](https://github.com/advisories/GHSA-j89j-5m6r-cr2q)
- [GitHub Advisory Database — CVE-2026-93606, published and reviewed 22 December 2026](https://github.com/advisories/GHSA-6454-5x88-m6jw)
