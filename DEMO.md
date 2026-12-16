# Recorded prototype walkthrough

This walkthrough illustrates the mission-to-evidence concept with actual values from archived local synthetic demo outputs in the development repository. It is not a live product session, a screenshot, or a customer deployment. Internal record identifiers and implementation-specific details have been omitted.

## 1. A bounded mission

A human defines an objective. For illustration, imagine reviewing a small set of business records and producing a decision brief. The system decomposes the objective into work, assigns an eligible actor and evaluates whether an action is permitted.

```mermaid
flowchart TD
    A[Human objective] --> B[Mission and task]
    B --> C{Authority and capability available?}
    C -->|No| H[Hold or ask human]
    C -->|Yes| D[Execute scoped task]
    D --> E{Independent verification}
    E -->|Evidence sufficient| F[Verified outcome]
    E -->|Unclear or failed| H
    F --> G[Update shared state and audit record]
    H --> I[Resolve or remain unknown]
```

The business-record scenario above is illustrative; the following values are the archived synthetic run's actual recorded fields.

| Recorded field | Result |
| --- | --- |
| Action gate | Allow |
| Claim status | Verified |
| Open tasks after loop | 0 |
| Verified claims | 1 |
| Agent runs | 1 |
| Human intervention required | No (this controlled case only) |
| Audit chain valid | True |
| External writes enabled | False |

## 2. Repeated shadow execution

A separate archived local shadow demo recorded:

| Recorded field | Result |
| --- | ---: |
| Shadow execution loops | 1,000 |
| Shadow completed outcomes | 1,000 |
| Agent runs | 1,000 |
| Memory candidates | 1,000 |
| Human escalations in this fixture | 0 |
| Restored ledger valid after checkpoint | True |
| Audit chain valid | True |
| External writes enabled | False |

These metrics describe a synthetic shadow harness, using controlled fixture conditions and a local fallback. They are not evidence of 1,000 independently verified commercial tasks, real-world zero-intervention autonomy, or production economics. Estimated compute and attention values are intentionally omitted because they were not measured real-world costs.

## 3. How to assess the next milestone

The next real-workflow evaluation will compare the same bounded task with and without Forge while holding the outcome acceptance standard constant.

| Metric | Unit |
| --- | --- |
| Time to verified outcome | minutes / verified outcome |
| Human attention | minutes / verified outcome |
| Fully accounted execution cost | currency / verified outcome |
| Outcome acceptance | accepted / attempted |
| Unauthorized actions | count (target: zero) |

If permissions or evidence are insufficient, the expected behavior is to stop, retain the unresolved state, and ask for human review where needed. A missing measurement must remain unknown rather than becoming a fabricated score.

This repository contains the public overview and sanitized evidence, not a downloadable production build.

[Return to project overview](README.md) · [Engineering evidence](EVIDENCE.md)
