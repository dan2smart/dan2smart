# Daniel Salami

**Security Engineer · Cybersecurity Engineer . Security Automation · Detection & Response · Cloud Security · DevSecOps**

I build security tools and controls that help teams detect threats, investigate incidents, and ship software securely. My background includes 6+ years in cybersecurity and technical operations, with hands-on experience in enterprise managed detection and response (MXDR), SIEM engineering, cloud security, and Python automation.

I am especially interested in the intersection of security engineering and software development: turning security requirements into testable controls, reliable detections, and repeatable operational workflows.

## Featured security engineering projects

### GateFoundry — DevSecOps & Cloud Security Platform

An AI-assisted engineering portfolio project that evaluates software releases against security policy and monitors selected cloud configurations for drift.

- Built policy-as-code release gates with explicit **PASS**, **BLOCK**, and **INCOMPLETE** decisions.
- Integrated SAST, SCA, secrets, infrastructure-as-code, container, and controlled DAST checks into GitHub Actions.
- Implemented scoped read-only AWS and Azure configuration assessments, baseline comparison, and drift detection.
- Added role-based access, tenant boundaries, audit records, review workflows, SBOMs, and signed release evidence.

```text
Source snapshot → Security checks → Policy evaluation → Release decision + evidence
Cloud configuration → Read-only collection → Baseline comparison → Findings / drift
```

| Validation | Observed result |
| --- | ---: |
| Final CI jobs | 10/10 passed |
| Standard automated tests | 112 passed |
| Separate staging test suite | 9/9 passed |

One PostgreSQL-only test was skipped in the standard suite. Selected AWS/Azure sandbox checks and a controlled Azure drift-and-recovery experiment were validated.

**Stack:** Python, FastAPI, GitHub Actions, Docker, AWS, Azure, Semgrep, Bandit, Gitleaks, Checkov, Trivy, OWASP ZAP, Syft, Cosign.

**Status:** Private engineering preview, not a commercial production deployment.

### SentinelForge — Detection & Response Platform

An AI-assisted cybersecurity engineering lab for investigating correlated security telemetry and exercising controlled, auditable response workflows.

- Built telemetry ingestion, event normalization and correlation, versioned detection rules, incident timelines, and investigation dashboards.
- Implemented tenant-scoped access, role-based permissions, duplicate suppression, replay protection, and approval-gated **simulated** response actions.
- Developed container and infrastructure deployment workflows using Docker, Terraform, and Azure; validated container persistence and encrypted off-VM backup recovery.
- Added audit integrity checks, regression tests, detection replay, dependency audits, and recovery validation.

```text
Telemetry → Event correlation → Detection → Investigation → Approval → Response simulation
                                   └────────────── Audit evidence ──────────────┘
```

| Validation | Observed result |
| --- | ---: |
| Release automated tests | 104 passed |
| Expanded suite including lab operations | 111 passed |
| Required CI validation jobs | 4/4 passed |
| Final container scan | 0 HIGH/CRITICAL findings at scan time |

**Stack:** Python, SQLite, REST APIs, Docker, Terraform, Azure, GitHub Actions, Linux, Trivy, automated browser testing.

**Status:** Private engineering lab using synthetic test events and simulated response actions. Not a production SIEM or a live containment service.

## Security engineering toolkit

| Domain | Tools and practices |
| --- | --- |
| Detection & response | Google SecOps (Chronicle), Splunk/SPL, Microsoft Sentinel, SIEM/SOAR, EDR/XDR, MITRE ATT&CK, threat hunting, log analysis, incident response |
| Cloud & infrastructure | AWS, Azure, IAM, Microsoft Entra ID, RBAC, least privilege, Terraform, Linux, Docker, Kubernetes |
| Application & API security | OWASP Top 10, threat modeling, secure code review, SAST/DAST/SCA, CodeQL, Semgrep, Bandit, OWASP ZAP |
| DevSecOps & software supply chain | GitHub Actions, Azure DevOps, Gitleaks, Checkov, Trivy, Syft, Cosign, SBOMs, policy-as-code |
| Programming & automation | Python, Bash, PowerShell, REST APIs, SQL, JSON, FastAPI, automated testing |
| Operational engineering | Telemetry pipelines, Bindplane, collector health, vulnerability management, Jira, ServiceNow, runbooks, backup and recovery |

## Professional background

- Enterprise MXDR, security telemetry, detection tuning, incident investigations, and automation.
- Cloud and application security assessments, infrastructure hardening, and secure CI/CD practices.
- Collaboration with developers, QA, security operations, and infrastructure teams to validate fixes and improve release reliability.

## Certifications

CompTIA Security+ · CompTIA CySA+ · CompTIA Linux+ · AWS Certified Cloud Practitioner · Splunk Core Certified User

## Connect

Open to opportunities in Cybersecurity Engineering, Security Automation, Detection & Response, Cloud Security, Security Engineering, and DevSecOps.

[LinkedIn](https://www.linkedin.com/in/daniel-salam/)

The featured projects are private portfolio work. Sanitized architecture, engineering decisions, and validation evidence can be discussed during interviews. No customer data, credentials, private source code, or cloud deployment identifiers are published here.
