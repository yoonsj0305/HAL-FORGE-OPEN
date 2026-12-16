# Engineering evidence

**Snapshot:** December 9, 2026 (UTC), private development main branch.
**Published evidence scope:** synthetic and integration testing, not production or customer validation.

## Latest validated development baseline

The development CI workflow completed successfully on December 9, 2026. The following values were extracted from the completed CI job's test summaries on December 16, 2026.

| Check | Passed | Skipped | Failed | Recorded test runtime |
| --- | ---: | ---: | ---: | ---: |
| Repository-root test suite | 2,213 | 13 | 0 | 103.47 s |
| Package-root test suite | 2,213 | 13 | 0 | 97.41 s |
| PostgreSQL / Redis integration gate | 14 | 0 | 0 | 1.23 s |

The two main suites are repeated invocations from different working directories; their counts must **not** be added together as if they represented independent test cases. The 14 integration tests may overlap with the broader suite. The main suites each reported two warnings. Test runtimes are CI measurements, not product latency or production benchmarks.

Additional successful workflow steps included compilation, changed-file linting, synthetic retrieval evaluation, representative retrieval proxy evaluation, and building the runnable software bundle.

## What has been exercised?

The release-candidate integration evidence covers:

- concurrent missions;
- checkpoint, restart and resume;
- human intervention and return to the agent;
- controlled model rollback;
- operation with a missing required capability (degraded mode);
- test fixtures from different domains.

These are controlled software scenarios. They do not establish general real-world reliability or safe unrestricted autonomy.

## Learning from a real operator run

A recorded Windows operator trial successfully installed the local software and started its local server, but the first browser navigation to the operator console failed. The development record documents reproduction of the problem, a repair to the navigation boundary without expanding execution permissions, and a retained regression test.

This is a concrete example of the development loop:

```mermaid
flowchart LR
    A[Operator observation] --> B[Reproduce]
    B --> C[Minimal repair]
    C --> D[Regression test]
    D --> E[Revalidate]
```

It demonstrates a real installation/navigation defect being addressed, not that all operator workflows are validated.

## Evidence boundaries

The source repository and complete logs are private. This is a sanitized, author-reported summary of recorded development results, not a third-party certification or a publicly reproducible test run. It deliberately omits internal logs, credentials, and implementation details.

There is not yet sufficient evidence to claim production readiness, verified commercial return on investment, actual human-attention reduction in customer workflows, or safe live external-write automation.

[Return to project overview](README.md) · [Recorded demo walkthrough](DEMO.md)
