# Security Engineering Portfolio

**Security Engineer | Application Security | DevSecOps | Cloud Security | Security Automation**

I have 3+ years of cybersecurity experience spanning security operations, threat detection, incident response, and security engineering. I enjoy building practical security controls that make software releases more accountable and help teams detect configuration changes before they become bigger problems.

## Featured project: GateFoundry

GateFoundry is an AI-assisted security engineering portfolio project focused on secure software delivery and multi-cloud configuration monitoring.

| Capability | Implementation |
| --- | --- |
| Secure release gates | Python policy engine with explicit pass, block, and incomplete outcomes |
| Application security | SAST, SCA, secret scanning, infrastructure-as-code scanning, container scanning, and controlled DAST |
| DevSecOps | GitHub Actions validation, repeatable testing, and software bill of materials (SBOM) evidence |
| Cloud security | Dedicated read-only AWS and Azure sandbox identities, scoped configuration checks, and drift detection |
| Security governance | FastAPI reference control plane with role-based access, tenant boundaries, review workflows, and audit records |

### Engineering approach

```text
Authorized source snapshot
        |
        v
Security checks + normalized findings
        |
        v
Policy evaluation --> PASS / BLOCK / INCOMPLETE
        |
        v
Release evidence and review
```

Cloud configuration monitoring follows a separate read-only workflow: verify the authorized identity and scope, collect selected configurations, compare them with an approved baseline, and report findings or drift.

### Validation highlights

- All 10 final CI jobs passed.
- 112 standard tests passed; one PostgreSQL-only test was skipped in the standard suite. A separate staging suite passed all nine tests.
- Owner-operated read-only sandbox checks were validated against selected AWS and Azure network configurations.
- A controlled Azure drift experiment detected an added network security group and returned to the baseline after removal.
- Separate automated security review informed remediation and regression tests.

**Status:** Private engineering preview, not a production deployment or security certification. Source code and cloud identifiers are intentionally private. Sanitized architecture and validation evidence can be discussed during interviews.

## Technical toolkit

| Area | Tools and practices |
| --- | --- |
| Application security | Bandit, Semgrep, OWASP ZAP, Gitleaks, pip-audit |
| DevSecOps and infrastructure | GitHub Actions, Docker, Checkov, Terraform security review, Trivy, Syft, Cosign |
| Cloud and identity | AWS, Azure, Microsoft Entra ID, IAM, least privilege, RBAC |
| Security operations | Google SecOps (Chronicle), Splunk, MITRE ATT&CK, SIEM, incident triage, log analysis |
| Automation and engineering | Python, Bash, PowerShell, Linux, FastAPI, SQL, JSON |

## What I focus on

- Integrating security checks into the software development lifecycle.
- Investigating findings and validating remediation with repeatable evidence.
- Automating cloud configuration assessments using least-privilege access.
- Improving detection coverage, auditability, and operational reliability.

## Let's connect

Open to discussing remote Security Engineering, Application Security, DevSecOps, Cloud Security, and Security Automation opportunities.
