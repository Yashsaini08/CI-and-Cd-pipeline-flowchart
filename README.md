## AI-Enhanced CI/CD Workflow

This diagram illustrates our Continuous Integration and Continuous Deployment pipeline, featuring various AI agents.

```mermaid
flowchart LR
  %% Lanes
  subgraph DEV[Developer Workflow]
    A[Code change\n(commit/PR)]
    A --> AI1[AI Code Review Agent\n(quality, style, anti-patterns)]
    AI1 -->|suggest fixes| A
  end

  subgraph CI[Continuous Integration]
    A --> B[Build]
    B --> AI2[AI Test Gen Agent\n(unit/e2e from diffs)]
    AI2 --> C[Test Suite\n(run unit/integration/e2e)]
    C --> AI3[AI Sec Agent\n(SAST, secrets, dep vulns)]
    AI3 --> D{Quality Gates\n(coverage, lint, vulns)}
  end

  D -- pass --> E[Artifact Publish\n(container/image/pkg)]
  D -- fail --> R1[Auto Triage by AI\n(root-cause, PR comments)] --> A

  subgraph CD[Continuous Delivery/Deployment]
    E --> F[Stage Deploy\n(ephemeral/preview)]
    F --> G[Smoke & Contract Tests]
    G --> AI4[AI Release Planner\n(risk score, rollout plan)]
    AI4 --> H{Manual / Policy Gate?}
    H -- yes --> AP[Approval Needed]
    AP --> I[Prod Deploy\n(canary/blue-green)]
    H -- no --> I
  end

  subgraph RUNTIME[Operations & Feedback]
    I --> M[Observability\n(metrics/logs/traces)]
    M --> AI5[AI Ops Agent\n(anomaly detect, drift, SLOs)]
    AI5 -->|auto-remediation?| J{Remediate?}
    J -- yes --> K[Progressive Rollout/Config tweak]
    J -- rollback --> L[Automated Rollback]
    J -- no --> N[Create Ticket & Notify\n(PR hints to dev)]
  end

  %% Feedback loops
  N --> A
  L --> A
