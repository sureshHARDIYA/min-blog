---
title: 'AppSec Lead Brief: patch control planes and parser limits'
seoTitle: 'SQL Server security rollup, Mobile MCP exposure and parser denial of service'
description: 'Database protocol handlers, agent control planes and parsers fail before normal authorization, so patching must follow the reachable input path.'
seoDescription: 'AppSec briefing for 14 December 2026 covering SQL Server security updates, Mobile MCP exposure, aws-smithy-json stack exhaustion and node-tar denial of service.'
date: '2026-12-14'
author: 'Suresh Kumar Mukhiya'
tags: 'appsec, sql-server, rust, javascript, mcp, ai-security, software-supply-chain, api-security, denial-of-service'
---

## Executive summary

This week's priority is to patch components that process hostile input before normal application authorization can help. Microsoft's 8 December SQL Server release fixes a broad set of remote-code-execution, information-disclosure and privilege issues; an exposed Mobile MCP server can hand an unauthenticated network peer control of an attached device; and small crafted inputs can terminate Rust and Node.js parser processes. These are not reasons to label every installation vulnerable: exposure depends on product build, transport mode and reachable code path. Inventory the deployed component, prove the input path, patch the confirmed cases and retain a regression test for the boundary that failed.

## Risk at a glance

- **Act now — December SQL Server security release:** Microsoft shipped security updates for supported SQL Server 2017, 2019, 2022 and 2025 lines on **8 December**. The release documentation lists multiple remote-code-execution and information-disclosure fixes. **Owner:** database platform lead.
- **Act now if remote mode is used — Mobile MCP device control:** `@mobilenext/mobile-mcp` before **0.0.51**, started with `--port`, binds the unauthenticated MCP endpoint to all interfaces. The default stdio mode is not affected. A public proof of concept exists; the primary source does not report exploitation in the wild. **Owner:** mobile/agent platform lead.
- **Plan urgently if generated Rust servers parse untrusted JSON — stack exhaustion:** `aws-smithy-json` before **0.62.7** recurses without a depth limit while skipping unknown keys. A small unauthenticated request can abort the process. **Owner:** Rust/API service owner.
- **Plan urgently if extracting untrusted archives — `node-tar` process-fatal denial of service:** `tar` before **8.0.0** can exhaust the V8 heap through a deeply nested symlink target in the default asynchronous extractor on POSIX. Windows and synchronous extraction are outside the demonstrated path. **Owner:** JavaScript ingestion/build-platform owner.
- **No material update — remaining core stack:** no verified primary-source development in this review window materially changed the previous guidance for FastAPI, React/Next.js, PostgreSQL, Azure or Entra ID. **Owner:** service owners continue their established patch baselines.

## SQL Server: the December release is a database-platform event

**What changed.** Microsoft released December security updates for SQL Server on 8 December. The [official version history](https://support.microsoft.com/en-us/servicing/sql/kb321185-download-and-install-latest-updates) now lists new GDR and CU-plus-GDR builds for SQL Server 2017, 2019, 2022 and 2025.

**Evidence.** The release pages enumerate multiple SQL Server remote-code-execution, information-disclosure and elevation-of-privilege vulnerabilities. Current Microsoft build targets include **14.0.2160.6** or **14.0.3580.5** for SQL Server 2017, **15.0.2220.5** or **15.0.4520.7** for 2019, **16.0.1230.4** or **16.0.4335.5** for 2022, and **17.0.1165.4** or **17.0.5075.4** for 2025, depending on whether the installation follows the GDR or CU servicing branch. The cited Microsoft pages do not claim active exploitation.

**Why it matters to this stack.** SQL Server often sits behind an API, but protocol parsing, restore operations, extensions and engine features run below the application's authorization checks. A multi-tenant service may isolate rows correctly while still sharing one vulnerable engine process. Patch planning therefore belongs to the database platform, not only the application backlog.

**Exposure check.** Record `SERVERPROPERTY('ProductVersion')`, edition, operating system and servicing branch for every instance, including developer, reporting and restore-test systems. Compare the result with Microsoft's version history rather than a generic “latest CU” label. Inventory Machine Learning Services, Language Extensions, replication, SQL Agent, JSON, XML and restore workflows because the December notes include fixes across those areas.

**Recommended response.** Apply the matching GDR or CU-plus-GDR build in a tested maintenance window. Do not cross from the GDR branch to the CU branch accidentally. Validate application connectivity, failover, Agent jobs, backups and a restore after patching; preserve the exact build query and test evidence for every instance. For SQL Server on Windows, follow Microsoft's recommendation to use encryption with Extended Protection where supported.

## Mobile MCP: “localhost” in a log was not a network boundary

**What changed.** GitHub published [CVE-2026-108391 / GHSA-7fcv-4hr6-54fw](https://github.com/mobile-next/mobile-mcp/security/advisories/GHSA-7fcv-4hr6-54fw) to reviewed advisory data on 8 December. It covers Mobile Next's MCP server for controlling Android and iOS devices.

**Evidence.** Before **0.0.51**, starting the package in SSE mode with `--port` called Express `listen` without a host. The process therefore listened on `0.0.0.0` while logging a `localhost` URL, and `/mcp` had no authentication or access-control middleware. A machine on the same network could invoke tools that take screenshots, install applications, type text or open URLs on an attached device. The opt-in network mode is affected; the default stdio transport is not. Version **0.0.51** replaced `--port` with `--listen [host:]port`, defaults to loopback and supports bearer authentication through `MOBILEMCP_AUTH`.

**Why it matters to this stack.** Mobile automation often runs on a developer workstation or CI host with a logged-in test device, source code and cloud credentials nearby. The MCP endpoint is a control plane: network reachability plus tool invocation is equivalent to device access, even if the application under test has strong authentication.

**Exposure check.** Search lockfiles, global npm tools, shell history, process definitions and CI scripts for `@mobilenext/mobile-mcp`, `--port` and exposed port **3000**. Inspect host firewalls, container publishing, VPN access and shared office networks. Determine whether the attached device contains real accounts, notifications, tokens, screenshots or production data.

**Recommended response.** Upgrade to **0.0.51 or later**. Keep remote mode bound to loopback unless there is a documented need; if remote access is necessary, require `MOBILEMCP_AUTH`, TLS and a network allowlist. Use a dedicated test device and account with no production credentials. Verify from a second host that an unauthenticated `/mcp` request is rejected and that only the intended interface is listening.

## aws-smithy-json: unknown fields can exhaust the Rust stack

**What changed.** RustSec issued [RUSTSEC-2026-0661 / CVE-2026-18140](https://rustsec.org/advisories/RUSTSEC-2026-0661.html) on 9 December for `aws-smithy-json`, the JSON runtime used by Smithy-generated Rust clients and servers.

**Evidence.** In versions before **0.62.7**, the unknown-key skip path recurses without a depth bound. Smithy-generated struct deserializers call this path, so a remote unauthenticated caller can send a small JSON body with deeply nested unknown values and exhaust the stack. RustSec rates the issue **7.5 high**, states that no configuration workaround exists and identifies **0.62.7** as the patched release. The advisory does not report exploitation in the wild.

**Why it matters to this stack.** Rejecting unknown properties at business-validation time is too late if the generated deserializer has already walked the value. A shared Rust API process can lose availability across tenants from one small request, and an upstream gateway's body-size limit will not reliably stop a depth-based attack.

**Exposure check.** Resolve `aws-smithy-json` transitively with `cargo tree -i aws-smithy-json` and the deployed `Cargo.lock`. Identify Smithy-generated server handlers reachable from untrusted networks, then confirm whether unknown JSON keys reach generated struct deserializers before authentication or tenant routing.

**Recommended response.** Upgrade to **0.62.7 or later**. Add a bounded, deeply nested unknown-key fixture through the real HTTP handler and assert a controlled client error without a process restart. Keep request-size limits, but do not treat them as the fix; add process restart and rate-limit telemetry to detect repeated attempts.

## node-tar: path validation covered the member but not its link target

**What changed.** GitHub reviewed [CVE-2026-140119 / GHSA-5qxq-cgm8-6j7r](https://github.com/advisories/GHSA-5qxq-cgm8-6j7r) on 7 December, after the previous brief's research window closed. The issue affects the default asynchronous extraction path in the npm `tar` package.

**Evidence.** Versions before **8.0.0** can pass a deeply nested symlink or hardlink `linkpath` into quadratic path-reservation logic. The depth guard checks the archive member path but not the link target. On POSIX, a small crafted archive can exhaust the V8 heap and abort the process; a surrounding `try/catch` cannot recover from the fatal out-of-memory condition. The demonstrated path does not apply to Windows or the synchronous extractor. Version **8.0.0** is the patched release. The advisory includes a proof of concept but does not report exploitation in the wild.

**Why it matters to this stack.** Archive extraction appears in uploads, CI artifacts, package handling and agent-downloaded files. A fatal heap abort can take down an API worker or create a retry loop in a shared ingestion queue, turning a single tenant's upload into a service-wide outage.

**Exposure check.** Resolve every `tar` version in application and global-tool lockfiles. Find asynchronous `tar.extract`, `Unpack` and wrapper-library calls that accept uploads, external artifacts or agent-fetched archives on Linux or macOS. Record worker isolation, retry limits and whether extraction occurs in the API process.

**Recommended response.** Upgrade to **8.0.0 or later**. Until deployment, stop asynchronously extracting untrusted archives in a long-lived service process; use a disposable worker with memory, CPU, filesystem and retry limits. Add a safe regression fixture with a bounded deep `linkpath` and verify controlled rejection without increasing memory or restarting the worker.

## Supply-chain watch

`node-tar` illustrates why a clean dependency scan is not the same as an exposure decision. The vulnerable package may be transitive, while exploitability depends on the asynchronous API, a POSIX host and attacker-controlled archives. Store the resolved dependency, operating system and reachable extraction path together in the finding.

No CycloneDX specification or OWASP Dependency-Track release during this review window changes last week's baseline. Continue generating SBOMs from deployed images as well as lockfiles, then attach VEX-style justification only after the actual call path and runtime conditions are checked. “Not affected” should name the missing condition; “unknown” is the correct result when the call path cannot be proven.

## AI-assisted development watch

The Mobile MCP issue is a direct warning for agent tooling: a log line that prints `localhost` is not evidence of a loopback bind. Generated setup scripts and documentation should verify the actual listening address, authentication middleware and firewall rule. Any MCP tool capable of device input, screenshots, package installation or URL opening needs explicit authorization at the transport and tool-dispatch layers.

Agents also tend to produce parser wrappers that rely on body-size limits and `try/catch`. Neither control addresses this week's failures: `aws-smithy-json` fails on nesting depth, while `node-tar` can abort outside JavaScript exception handling. Require adversarial depth tests and OS-level resource isolation when agents add new document, archive or protocol parsers.

## Developer checklist

### Today

- [ ] **SQL Server:** inventory every instance's exact product version and servicing branch; evidence is a saved query result mapped to the 8 December GDR or CU-plus-GDR target.
- [ ] **Mobile MCP:** search current and historical tooling for versions below **0.0.51** and `--port`; evidence is a version report plus a remote unauthenticated `/mcp` rejection or a documented “not present.”
- [ ] **Rust/Smithy:** resolve `aws-smithy-json` and reachable generated server handlers; evidence is **0.62.7+** or a cited lockfile and code-path finding marked “not affected.”
- [ ] **Node.js archives:** resolve `tar` and identify POSIX asynchronous extraction of untrusted input; evidence is **8.0.0+** or an exact call-path assessment.

### This week

- [ ] **Database platform:** patch and validate SQL Server connectivity, failover, Agent jobs, backup and restore; evidence is the post-patch build plus signed test output for each instance.
- [ ] **Agent control plane:** bind Mobile MCP to loopback or enforce bearer authentication, TLS and an allowlist; evidence is `ss`/`netstat` output and a second-host negative test.
- [ ] **Parser availability:** run bounded nested-JSON and deep-linkpath fixtures through isolated test workers; evidence is controlled rejection, stable memory and no process restart.
- [ ] **Multi-tenant ingestion:** cap archive-worker resources and retries; evidence is a poison-item test that quarantines one tenant's input without affecting another tenant.

### Backlog

- [ ] **SBOM/VEX workflow:** require runtime and reachability evidence before suppressing parser findings; evidence is a policy test that rejects package-only “not affected” statements.

## Copy this prompt

```text
Assess <REPOSITORY> and <DEPLOYMENT_ENVIRONMENT> for the verified issues in the 14 December 2026 AppSec brief. Begin in read-only assessment mode. Do not modify code, dependencies, lockfiles, generated output, databases, infrastructure, access policies or credentials without explicit approval from <APP_OWNER>. Do not expose secrets or upload proprietary code.

Inspect source, resolved lockfiles, historical SBOMs, deployed image digests, database build queries, process definitions, CI scripts, network listeners and reachable input paths before drawing conclusions. Determine whether these conditions are actually present and reachable:
- SQL Server 2017, 2019, 2022 or 2025 below the applicable 8 December 2026 GDR or CU-plus-GDR build; identify the exact version, OS, edition, servicing branch, exposed protocol path, extensions, replication, Agent, JSON/XML and restore use;
- @mobilenext/mobile-mcp below 0.0.51 started with --port or a non-loopback listener; unauthenticated /mcp reachability; attached device scope; and tools capable of screenshots, app installation, typing or URL opening;
- aws-smithy-json below 0.62.7; Smithy-generated Rust server deserializers reachable with untrusted JSON; deeply nested unknown keys; and whether parsing occurs before authentication or tenant routing;
- npm tar below 8.0.0; POSIX execution; asynchronous tar.extract/Unpack or wrapper calls; attacker-controlled archives with link targets; worker memory limits, process isolation and queue retries.

For every finding, cite exact files, lines, resolved versions, image digests, build numbers, commands, flags, listeners, identities and reachable data flows. Classify urgency as Act now, Plan, Watch or No action and confidence as high, medium or low. State "not affected" when evidence supports it and "unknown" when evidence is insufficient. Do not infer exposure from a package name alone.

Propose the smallest remediation plus verification commands or tests. Include a SQL Server post-patch validation, a second-host unauthenticated MCP probe, a bounded deeply nested unknown-key JSON fixture and a bounded deep-linkpath archive fixture where relevant. Tests must not contain real secrets or intentionally exhaust production resources. Distinguish confirmed facts from inference and do not alter systems without approval.
```

## Monday action plan

1. **Database platform lead:** map and patch all supported SQL Server instances; complete with exact post-patch builds and restore evidence.
2. **Mobile/agent platform lead:** upgrade and contain Mobile MCP; complete with listener output, authentication configuration and a remote negative test.
3. **Rust/API service owner:** upgrade `aws-smithy-json`; complete with lockfile evidence and a non-crashing nested-JSON regression.
4. **JavaScript ingestion owner:** upgrade `tar` and isolate extraction; complete with the resolved version, worker limits and a controlled deep-linkpath test.
5. **Security engineering:** connect SBOM findings to runtime reachability; complete with evidence-backed affected, not-affected or unknown decisions for all four items.

## References

- [Microsoft Support — latest SQL Server updates and version history, updated 8 December 2026](https://support.microsoft.com/en-us/servicing/sql/kb321185-download-and-install-latest-updates)
- [Microsoft Support — SQL Server 2025 GDR KB5136058, released 8 December 2026](https://support.microsoft.com/en-us/servicing/sql/sql-server-2025/general-distribution-release/kb5136058-december-2026)
- [Microsoft Support — SQL Server 2022 CU28 + GDR KB5133578, released 8 December 2026](https://support.microsoft.com/en-au/servicing/sql/sql-server-2022/cumulative-update/kb5133578-cu28-gdr-december-2026)
- [Mobile Next maintainer advisory — CVE-2026-108391 / GHSA-7fcv-4hr6-54fw, reviewed data published 8 December 2026](https://github.com/mobile-next/mobile-mcp/security/advisories/GHSA-7fcv-4hr6-54fw)
- [RustSec — RUSTSEC-2026-0661 / CVE-2026-18140, issued 9 December 2026](https://rustsec.org/advisories/RUSTSEC-2026-0661.html)
- [GitHub Advisory Database — CVE-2026-140119 / GHSA-5qxq-cgm8-6j7r, reviewed 7 December 2026](https://github.com/advisories/GHSA-5qxq-cgm8-6j7r)
