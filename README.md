# Peter Christian Agbenyega — Technical Evidence Portfolio

This repository publishes [Peter Christian Agbenyega’s portfolio](https://petercagbenyega.com), focused on AWS cloud security, DevSecOps and security automation, Purple Team validation, and healthcare cloud security.

## Overview

The portfolio connects AWS identity and infrastructure guardrails with secure release workflows, detection and recovery evidence, and healthcare-specific data protection in independent study and labs.

- [OrphanProof](https://github.com/Peter-Agbenyega/cloud-nexus-orphanproof): cloud security automation prototype that assembles evidence about potentially idle AWS resources for human review.
- [LineageGuard](https://github.com/Peter-Agbenyega/cloud-nexus-lineageguard): release-review prototype, with deterministic fixtures and a documented read-only DataHub demo.
- The catalog below covers cloud foundations, Kubernetes, governance controls, multi-region recovery, and secure software delivery.

Reference designs, prototypes, and authorized labs are labeled separately. Public source and demos do not establish production use, formal compliance, or client adoption.

## Reference Architecture Catalog

### kubernetes-security-reference-architecture

- Overview: Secure Kubernetes platform baseline for teams that need controlled cluster access, private worker placement, and policy boundaries around workloads.
- Problem Statement: Container platforms can widen the attack surface when registry controls, secrets handling, and namespace isolation are added late.
- Reference Architecture: Source control, CI/CD, image scanning, registry controls, Kubernetes control plane, private worker nodes, RBAC, NetworkPolicy, and observability.
- Security / Resilience Focus: least privilege, image review gates, secrets management, monitoring, and audit-friendly logging.
- Public Benefit: reusable baseline patterns for smaller organizations and technical reviewers.
- Repository Scope: public reference work and design documentation.
- Diagram: [diagrams/kubernetes-security-reference-architecture.mmd](diagrams/kubernetes-security-reference-architecture.mmd)
- Disclaimer: educational and public-interest technical reference work.

### cloud-security-controls-framework

- Overview: Control-mapped cloud security framework connecting identity, network, encryption, monitoring, detection, and remediation.
- Problem Statement: Security controls are often implemented in isolation, which makes governance review harder and leaves gaps between control domains.
- Reference Architecture: IAM, network controls, KMS-backed encryption, logging, threat findings, compliance mapping, and remediation backlog.
- Security / Resilience Focus: least privilege, centralized logs, detection signals, control traceability, and governance continuity.
- Public Benefit: helps practitioners and reviewers understand how cloud controls fit together as a structured framework.
- Repository Scope: public control architecture and implementation guidance.
- Diagram: [diagrams/cloud-security-controls-framework.mmd](diagrams/cloud-security-controls-framework.mmd)
- Disclaimer: educational and public-interest technical reference work.

### multi-region-cloud-resilience-architecture

- Overview: Resilience and failover reference architecture for workloads that need regional continuity planning.
- Problem Statement: Single-region assumptions can leave organizations exposed when recovery workflows, backups, and health monitoring are incomplete.
- Reference Architecture: DNS routing, primary region workloads, database and object replication, secondary region recovery path, monitoring, alerting, and runbook execution.
- Security / Resilience Focus: backups, replication integrity, health checks, and defined recovery procedures.
- Public Benefit: supports continuity planning patterns that are understandable and reusable beyond large enterprises.
- Repository Scope: public resilience reference work and recovery design patterns.
- Diagram: [diagrams/multi-region-cloud-resilience-architecture.mmd](diagrams/multi-region-cloud-resilience-architecture.mmd)
- Disclaimer: educational and public-interest technical reference work.

### secure-devsecops-pipeline-reference-architecture

- Overview: Secure software delivery reference architecture with policy gates and release evidence.
- Problem Statement: Release pipelines need disciplined controls for secrets, insecure infrastructure changes, vulnerable artifacts, and rollback readiness.
- Reference Architecture: source code review, secret scanning, SAST and IaC checks, build and test, artifact handling, container scanning, approval, deployment, monitoring, and rollback path.
- Security / Resilience Focus: policy gates, audit logs, artifact integrity, promotion discipline, and operational feedback.
- Public Benefit: demonstrates a practical path for stronger release governance using accessible control stages.
- Repository Scope: public pipeline reference work and documentation.
- Diagram: [diagrams/secure-devsecops-pipeline-reference-architecture.mmd](diagrams/secure-devsecops-pipeline-reference-architecture.mmd)
- Disclaimer: educational and public-interest technical reference work.

## Repository Scope

- `index.html`, `style.css`, `script.js`: public portfolio site
- `diagrams/`: Mermaid architecture diagrams
- `evidence/`: technical evidence support documentation
- `assets/resume/`: public resume assets

## Disclaimer

This repository is independent, non-commercial, educational, and public-interest technical reference work. It does not represent client deliverables, legal advice, or operational security guidance for a specific environment.

## Local Preview

Run a static file server from the repository root:

```bash
python3 -m http.server 8080
```

Then open `http://127.0.0.1:8080`.
