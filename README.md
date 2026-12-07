# AI-Assisted Observability Bundle Exploration System

A York University ENG 4000 capstone project with Ciena. The system is designed to collect logs, traces, and metrics for a selected Linux application on a Raspberry Pi 4, package them into a portable ZIP bundle, and help engineers investigate the evidence on a separate workstation.

**Status:** Early implementation. Fall work defined the architecture and began generating test logs and trace events on the Pi. The collector, bundle workflow, and Copilot integration are planned implementation work.

## How it works

| Component | Planned behavior |
| --- | --- |
| Raspberry Pi 4 collector | Run a local Python CLI against a selected Linux process. Capture approved logs, LTTng traces in Common Trace Format (CTF), and Linux system and process metrics. |
| ZIP bundle | Package logs as JSON Lines, traces as native CTF, and metrics as CSV. Include a manifest with file sizes, SHA-256 checksums, and per-source collection status. Transfer the ZIP manually to the workstation. |
| Workstation investigator | Validate and open an approved ZIP, list available evidence, decode CTF with Babeltrace 2, and run bounded searches. |
| Copilot integration | Connect GitHub Copilot in VS Code to a local Python Model Context Protocol (MCP) server. Expose approved evidence for investigation while keeping device control and command execution outside the tool interface. |

## Implementation roadmap

| Milestone | Deliverable |
| --- | --- |
| Interim | Verify the Pi environment and instrumented fixture. Implement bounded local collection and validated ZIP packaging. Demonstrate the workflow using approved test data. |
| Proposed Alpha | Add safe bundle opening, evidence inventory, source readers, access checks, and basic queries. |
| Proposed Beta | Add cross-source comparison, authorized report and data exports, and end-to-end verification in VS Code with GitHub Copilot. |

The interim and full delivery plans are pending approval. See the Fall final report’s Appendix B for requirements and user stories, Appendix C for component interfaces, and Appendices N–P for candidate interface rules.

## Implementation checklist

- [ ] **Fixture and environment.** Confirm the Pi kernel, permissions, storage, and LTTng support. Generate known log messages, genuine CTF events, and metric samples. Verify that Babeltrace 2 can decode the trace on the workstation.
- [ ] **Collector lifecycle.** Support one active collection at a time. Validate the target using PID, boot ID, and process start time. Use a 60-second default with a 300-second maximum. Stop cleanly on cancellation, target exit, or identity change.
- [ ] **Source adapters.** Capture logs, traces, and metrics independently. Record unavailable or incomplete sources explicitly. Keep system-wide metrics distinct from process metrics and use elapsed time to calculate rates from counters.
- [ ] **Bundle publication.** Close source files, generate the manifest, verify file sizes and hashes, then publish the ZIP atomically. Verify that cancellation or a write failure leaves no incomplete published ZIP.
- [ ] **ZIP opening and inventory.** Validate approval and integrity, enforce extraction limits, and reject unsafe paths, duplicates, and unsupported entries. Extract into private staging and preserve the current bundle if replacement fails.
- [ ] **Time and queries.** Preserve source timestamps and map clocks where possible. Represent nanoseconds as decimal strings in JSON and use half-open time ranges `[start, end)`. Exclude evidence with unknown clock mapping from absolute-time comparisons.
- [ ] **MCP and exports.** Enforce disclosure policy before returning evidence, default to metadata access, and redact authorized content as required. Treat bundle text as untrusted data. Include evidence references and limitations in comparison results.

## Proposed MCP tools

| Tool | Purpose |
| --- | --- |
| `open_bundle` | Validate and activate an approved local ZIP. |
| `list_evidence` | List authorized evidence sources and their availability. |
| `query_evidence` | Retrieve matching logs, traces, or metrics using time bounds and source-specific filters. |
| `explore_together` | Compare evidence in a shared time window and optionally generate authorized Markdown, SVG, or CSV artifacts. |

The tool names and behaviors reflect the current design. Request and response schemas are pending review. Temporal associations should cite their sources and leave causal conclusions to the engineer.

## Development setup

| Environment | Planned dependencies |
| --- | --- |
| Collector | Raspberry Pi 4 running Linux, Python, LTTng, and an instrumented test application. |
| Investigation | Linux workstation, Python, Babeltrace 2, VS Code, and GitHub Copilot with MCP access for client integration checks. |

Setup commands and dependency versions will be documented as the corresponding entry points are implemented. Start with an approved fixture bundle so you can verify workstation changes independently of the Pi.

## Verification

Use the instrumented fixture and independently derived expected results. Check target exit and PID reuse, partial source failures, ZIP integrity and interrupted writes, rejected archive entries, time-window boundaries, and access restrictions. For the full workflow, verify that Copilot can open an approved bundle, query bounded evidence, and return findings with source references. Fall design checks provide regression cases for these product tests.

Keep customer data, credentials, and raw diagnostic bundles out of Git. Use approved fixtures for repository tests and demos.

## Team

| Workstream | Lead | Reviewer |
| --- | --- | --- |
| Collector | Faisal Kabir | Dawood Al-Janaby |
| Archive, inventory, and security | Dawood Al-Janaby | Sadia Jahan Shifa |
| Time, source adapters, and verification | Sadia Jahan Shifa | Ali Shandhor |
| MCP and artifacts | Ali Shandhor | Faisal Kabir |
