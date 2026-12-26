<p align="center"><img src="images/hero.svg" alt="TRON" width="720"></p>

# TRON: samples

<p align="center"><b>The TRON samples lane: 5 of 5 Harbor task bundles.</b></p>

<p align="center"><a href="#task-overview"><img src="https://img.shields.io/badge/bundles-5_of_5-845EF7" alt="bundles: 5 of 5"></a> <a href="#task-overview"><img src="https://img.shields.io/badge/sealed-0-845EF7" alt="sealed: 0"></a> <a href="#task-overview"><img src="https://img.shields.io/badge/measured-0_of_5-845EF7" alt="measured: 0 of 5"></a> <a href="#task-overview"><img src="https://img.shields.io/badge/grandfathered--advisory-5-845EF7" alt="grandfathered-advisory: 5"></a></p>

<p align="center"><sub><a href="#research-paper">Research paper</a> | <a href="#research-problem-statement">Research problem statement</a> | <a href="#research-experimentation-design">Research experimentation design</a> | <a href="#task-overview">Task overview</a> | <a href="#harbor-format-walkthrough">Harbor format walkthrough</a> | <a href="#contact">Contact</a></sub></p>

## Research paper

_Not yet written._

## Research problem statement

_Not yet written._

## Research experimentation design

_Not yet written._

## Task overview

The public sample of this corpus: at most 5 Harbor task bundles, anchors first, then in seal order.

Each bundle is one Harbor task in a directory named by its content-derived uuid5, so the name doubles as an integrity check. This page is rendered from the resident bundles on every reconcile; a value a bundle does not carry reads `absent`, and the page never fills one in.

| Property | Value |
| --- | --- |
| Bundles | 5 of 5 |
| Sealed | 0 of 5 |
| Registrations | unregistered (5) |
| Audit verdicts | none (5) |
| Harbor schema | absent (5) |

Pass rates are measured by the trials recorded in each bundle, not by a signed pilot, and no tier is claimed.

| Bundle | Model | Trials | Successes | pass@1 | pass@5 |
| --- | --- | --- | --- | --- | --- |
| 0a1be4f9-e234-58e6-9c00-5d4f50e95b3a | not yet measured | - | - | - | - |
| 227fb08f-ad85-5ec6-a030-c4c71f623001 | not yet measured | - | - | - | - |
| 84c3f2b6-ca84-5f07-8119-dae07eff3084 | not yet measured | - | - | - | - |
| d6e96910-5aa6-5edc-8bbc-b00e3fa6537d | not yet measured | - | - | - | - |
| f41e0601-5e1a-5c54-a9d4-07130cca7f0f | not yet measured | - | - | - | - |

The verdict is the audit outcome recorded at the sealed digest, and `none` means no verdict has landed for that digest yet. Only an authoring run removes a bundle from this lane, so removal waits for the next one.

| uuid | Verdict | Sealed digest | Stream |
| --- | --- | --- | --- |
| 0a1be4f9-e234-58e6-9c00-5d4f50e95b3a | none | absent | none |
| 227fb08f-ad85-5ec6-a030-c4c71f623001 | none | absent | none |
| 84c3f2b6-ca84-5f07-8119-dae07eff3084 | none | absent | none |
| d6e96910-5aa6-5edc-8bbc-b00e3fa6537d | none | absent | none |
| f41e0601-5e1a-5c54-a9d4-07130cca7f0f | none | absent | none |

No resident bundle declares a keyword.

| Bundle | Task | Keywords | Registration | Sealed at |
| --- | --- | --- | --- | --- |
| [`0a1be4f9-e234-58e6-9c00-5d4f50e95b3a`](0a1be4f9-e234-58e6-9c00-5d4f50e95b3a/) | `default/0a1be4f9-e234-58e6-9c00-5d4f50e95b3a` | absent | unregistered | unsealed |
| [`227fb08f-ad85-5ec6-a030-c4c71f623001`](227fb08f-ad85-5ec6-a030-c4c71f623001/) | `default/227fb08f-ad85-5ec6-a030-c4c71f623001` | absent | unregistered | unsealed |
| [`84c3f2b6-ca84-5f07-8119-dae07eff3084`](84c3f2b6-ca84-5f07-8119-dae07eff3084/) | `default/84c3f2b6-ca84-5f07-8119-dae07eff3084` | absent | unregistered | unsealed |
| [`d6e96910-5aa6-5edc-8bbc-b00e3fa6537d`](d6e96910-5aa6-5edc-8bbc-b00e3fa6537d/) | `default/d6e96910-5aa6-5edc-8bbc-b00e3fa6537d` | absent | unregistered | unsealed |
| [`f41e0601-5e1a-5c54-a9d4-07130cca7f0f`](f41e0601-5e1a-5c54-a9d4-07130cca7f0f/) | `default/f41e0601-5e1a-5c54-a9d4-07130cca7f0f` | absent | unregistered | unsealed |

## Harbor format walkthrough

| Entry | Role |
| --- | --- |
| `task.toml` | runner manifest |
| `instruction.md` | objective the agent reads |
| `environment/` | agent sandbox image |
| `tests/` | verifier, hidden from the agent |
| `solution/` | private oracle |
| `trajectories/` | - |

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#131a33","primaryTextColor":"#e8ecff","primaryBorderColor":"#845EF7","lineColor":"#22d3ee","fontFamily":"monospace"}}}%%
flowchart LR
    bundle["&lt;uuid&gt;/"]
    bundle --> n0["task.toml<br/>runner manifest"]
    bundle --> n1["instruction.md<br/>objective the agent reads"]
    bundle --> n2["environment/<br/>agent sandbox image"]
    bundle --> n3["tests/<br/>verifier, hidden from the agent"]
    bundle --> n4["solution/<br/>private oracle"]
    bundle --> n5["trajectories/"]
```

1. `task.toml` declares the schema, the metadata, the agent, and the environment.
2. `instruction.md` is what the agent reads.
3. `environment/` builds the sandbox the agent works in.
4. `tests/` grades the result.
5. `solution/` is the private oracle.
6. Run one bundle with Harbor against its directory: `harbor run -p <bundle> -a <agent> -e docker`.

Each bundle directory is a complete Harbor task: `task.toml` is the runner manifest, `instruction.md` the objective, `environment/` the sandbox image, and `tests/` the verifier. Point a Harbor runner at one bundle directory to reproduce it; `solution/` stays private.

## Contact

[research@ethara.ai](mailto:research@ethara.ai)

Copyright (c) 2026 Green Rider Technology LLP (Ethara AI). All rights reserved.
