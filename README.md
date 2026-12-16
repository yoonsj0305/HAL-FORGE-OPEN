# HAL Forge

**An AI-native operating system for coordinating people, knowledge, tools, and autonomous agents.**

HAL Forge is an independently developed project exploring how an individual or a small team can carry out complex work with an organized network of AI agents, without giving up human control over consequential decisions.

## Why HAL Forge?

A capable AI model is not an organization. Complex work also requires relevant information, clear objectives, task ownership, tool access, permissions, verification, and continuity across sessions.

HAL Forge aims to provide that operating environment independently of any single AI model.

## Core design

```
Company State & Knowledge
          |
          v
       Mission
          |
          v
 Execution & Coordination
          |
          v
 Independent Verification
          |
          v
 Evidence & State Updates
```

- **Shared company state:** structured knowledge about work, resources, relationships, and outcomes.
- **Mission management:** translate objectives into accountable work with explicit task ownership and dependencies.
- **Agent coordination:** connect specialized agents to the information and tools relevant to their roles.
- **Governance:** constrain actions through scoped permissions, with human authorization for consequential decisions.
- **Verification:** distinguish proposed results from verified outcomes and preserve the evidence behind decisions.
- **Continuity:** retain work state across sessions so that work can resume without reconstructing its context from scratch.

## Development status

HAL Forge is an actively developed software prototype. Its development has included mission and task management, ontology-oriented knowledge representation, permission controls, verification and evidence records, and a local operator interface.

The next goal is practical validation: applying the system to a real workflow, measuring verified outcomes and the amount of human intervention required, and improving reliability and usability based on those results.

Full autonomous operation and production-scale commercial performance have not yet been established.

## Public repository

This repository is the public project overview. The development source code is maintained separately and is not included here. This repository does not currently provide an installable public release.

## 한국어 소개

HAL Forge는 기업의 목표, 데이터, 지식, 도구, 업무와 AI 에이전트를 하나의 운영 환경에 연결하기 위한 AI-native 기업 운영체제 프로젝트입니다.

핵심은 단순한 업무 자동화가 아니라 목표의 임무화, 역할과 권한에 따른 에이전트 협업, 작업 결과의 독립 검증, 작업 상태의 지속적인 관리입니다. 위험성이 높은 의사결정은 인간의 통제 아래 유지하면서 반복적인 업무의 위임 범위를 넓히는 것을 목표로 합니다.

현재 개발 중인 프로토타입이며, 다음 단계는 실제 업무에서 검증된 결과, 인간 개입 시간, 신뢰성과 운영 비용을 측정하는 것입니다.
