# HAL Forge

**An AI-native Company OS for turning ambitious objectives into verified outcomes.**

HAL Forge is an independently developed prototype designed to help individuals and small teams coordinate AI agents, knowledge, tools, and work without surrendering human authority over consequential decisions.

**Current status:** Functional release candidate (Company OS v1 RC1), validated in synthetic and integration environments. Real-workflow validation is the next milestone.

[Recorded prototype walkthrough](DEMO.md) · [Engineering evidence and test results](EVIDENCE.md)

## The problem

A capable AI model is not an organization. Even as models improve, humans still spend time assembling context, assigning work, supervising execution, recovering interrupted tasks, and checking whether the result is correct.

HAL Forge aims to reduce that operational burden by providing an organized work environment that can integrate different model providers.

## How it works

```mermaid
flowchart TD
    A[Human objective] --> B[Mission]
    S[Shared company state and knowledge] --> B
    B --> C[Tasks and accountable actors]
    C --> D{Permissions and required capability}
    D -->|Allowed| E[Scoped execution]
    D -->|Blocked or unclear| H[Human review or hold]
    E --> F[Independent verification]
    F -->|Verified| G[Evidence and state update]
    F -->|Not established| H
    G --> S
```

- **Company state:** connect structured knowledge, resources, relationships, tasks, and outcomes.
- **Missions:** transform objectives into accountable work with explicit scope and dependencies.
- **Coordination:** connect specialized agents and tools to the relevant tasks and information.
- **Governance:** separate capability from authorization; retain human control over consequential decisions.
- **Verification:** distinguish claims from verified outcomes and preserve the evidence.
- **Continuity:** preserve state for checkpoint, restart, and resume; hold when a required capability is unavailable.

## What has been built and tested?

| Result | Recorded evidence |
| --- | --- |
| Main test suite | 2,213 passed, 13 skipped, 0 failed |
| Database / queue integration gate | 14 passed, 0 skipped, 0 failed |
| Recorded shadow demo | 1,000 completed synthetic outcomes in 1,000 loops |
| Local operator experience | Local software installation and server startup; a navigation defect was reproduced, repaired, and covered by regression testing |

The CI results are from the December 9, 2026 development baseline. The shadow demo is a separate archived controlled experiment, not a customer deployment. The counts must not be summed as independent results. Full details and qualifications are in [EVIDENCE.md](EVIDENCE.md) and [DEMO.md](DEMO.md).

## Next milestone

Validate the prototype on a bounded real workflow, measure time and human attention per verified outcome, fully account for execution cost, and improve the user experience on the basis of operator evidence. Unverified outcomes and unsupported measurements must remain explicitly unresolved.

HAL Forge does not yet claim production readiness, unrestricted autonomy, or proven commercial performance.

## 한국어 소개

HAL Forge는 개인이나 소규모 팀도 복잡한 일을 수행할 수 있도록, 기업의 목표·정보·도구·업무·AI 에이전트를 하나로 연결하는 AI-native 기업 운영체제 프로젝트입니다.

핵심은 단순히 많은 에이전트를 동시에 실행하는 것이 아닙니다. 목표를 임무와 작업으로 나누고, 필요한 능력과 권한을 가진 실행 주체를 연결하며, 결과를 독립적으로 검증하고 작업 상태를 이어가는 것입니다. 위험성이 높은 판단과 권한은 인간의 통제 아래 유지합니다.

현재 기능적 릴리스 후보(RC1)를 개발했으며, 합성·통합 시험에서 기능을 검증하고 있습니다. 다음 단계는 실제 업무에서 검증된 결과, 인간 개입 시간, 운영 비용을 측정하는 것입니다.

- [실제 기록 기반 데모 흐름](DEMO.md)
- [개발 및 검증 결과](EVIDENCE.md)

## Repository scope

This is the public project overview and sanitized engineering evidence. The full development source is maintained separately and is not included here. There is no publicly downloadable installable release or live demo in this repository at present.
