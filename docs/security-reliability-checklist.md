# Security and Reliability Checklist for GenAI Systems

Use this checklist before moving a GenAI use case from prototype to pilot or production.

## 1. Business and Ownership

- [ ] Business owner is named
- [ ] Technology owner is named
- [ ] Security owner is named
- [ ] SRE / operations owner is named
- [ ] Data owner is named
- [ ] Success metrics are defined
- [ ] Risk tier is assigned

## 2. Identity and Access

- [ ] User identity is passed through the AI workflow
- [ ] Application identity is known and auditable
- [ ] Retrieval enforces user permissions
- [ ] Tool access uses least privilege
- [ ] Privileged actions require human approval
- [ ] Service accounts are scoped and rotated
- [ ] Break-glass process is documented

## 3. Data Protection

- [ ] Data sources are approved
- [ ] Data classification is documented
- [ ] Sensitive fields are masked or excluded where required
- [ ] Prompt and response logging follows policy
- [ ] Vendor data retention settings are reviewed
- [ ] Data residency requirements are reviewed
- [ ] Knowledge index refresh and deletion process is defined

## 4. Prompt, Retrieval, and Agent Security

- [ ] System instructions are version controlled
- [ ] Agent behavior is version controlled
- [ ] Prompt injection tests are included
- [ ] Retrieved content is treated as untrusted input
- [ ] Citations or evidence are required for knowledge answers
- [ ] Agent tools are explicitly allowlisted
- [ ] Unsafe actions are denied by design
- [ ] Human approval is required for high-impact actions

## 5. Model and Vendor Risk

- [ ] Model provider is approved
- [ ] Fallback model or degraded mode is defined
- [ ] Model quality is benchmarked for the use case
- [ ] Cost model is understood
- [ ] Vendor security review is complete
- [ ] Terms, privacy, IP, and data-use policies are reviewed
- [ ] Model changes are tested before production rollout

## 6. Observability and Telemetry

- [ ] End-to-end trace ID is generated
- [ ] Prompt version is logged
- [ ] Agent or workflow version is logged
- [ ] Model name, latency, token usage, and cost are logged
- [ ] Retrieval sources, freshness, and permission checks are logged
- [ ] Tool calls, results, and approvals are logged
- [ ] Safety filter results are logged
- [ ] User feedback is captured
- [ ] Business outcome signal is captured where possible

## 7. SLOs and Reliability

- [ ] Availability SLO is defined
- [ ] Latency SLO is defined
- [ ] Quality SLO is defined
- [ ] Grounding / citation SLO is defined
- [ ] Safety SLO is defined
- [ ] Tool success SLO is defined
- [ ] Cost per task target is defined
- [ ] Error budget policy is defined
- [ ] Capacity plan covers users, tokens, retrieval, tools, and infrastructure

## 8. Incident Response

- [ ] Runbook exists for model outage
- [ ] Runbook exists for retrieval or index failure
- [ ] Runbook exists for prompt injection
- [ ] Runbook exists for unsafe tool action
- [ ] Runbook exists for sensitive data exposure
- [ ] Runbook exists for model quality regression
- [ ] Runbook exists for cost spike
- [ ] Feature disablement or rollback path is tested
- [ ] Post-incident review process includes business, security, data, product, and SRE

## 9. Production Readiness Decision

Recommended decision:

- [ ] Approved for production
- [ ] Approved for limited pilot
- [ ] Needs remediation
- [ ] Not approved

Notes:

```markdown
Decision:
Required remediation:
Decision owner:
Review date:
Next review date:
```

