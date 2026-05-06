# Leader Templates and Workshop Assets

Use these as copy-ready templates for leadership meetings, architecture reviews, and GitHub issues.

## 1. AI Use-Case Intake

```markdown
## Use Case

Name:
Business owner:
Technology owner:
Target users:

## Problem

What problem are we solving?
What process changes if this works?
What business metric should improve?

## AI Pattern

- [ ] Chat or assistant
- [ ] RAG over enterprise knowledge
- [ ] Agent with tools
- [ ] Workflow automation
- [ ] Classification or extraction
- [ ] Analytics or forecasting
- [ ] Multimodal: image, audio, video, document

## Data

Data sources:
Data classification:
PII/PHI/PCI/confidential data:
Data owner approval:
Freshness requirement:

## Risk

Can the AI take action?
Can it affect customers, money, legal, HR, security, or production systems?
Human approval required:
Failure impact:

## Success

Quality measure:
Safety measure:
Cost measure:
Adoption measure:
Production owner:
```

## 2. AI Architecture Review Checklist

```markdown
## Architecture Review

Use case:
Review date:
Reviewers:

## Model and Platform

- [ ] Model provider selected
- [ ] Model fallback considered
- [ ] Latency target defined
- [ ] Cost estimate completed
- [ ] Data retention settings reviewed

## Data and Retrieval

- [ ] Data sources approved
- [ ] Permissions enforced at retrieval time
- [ ] Chunking and indexing strategy defined
- [ ] Citation or evidence requirement defined
- [ ] Refresh schedule defined

## Agent and Tools

- [ ] Tool list approved
- [ ] Tool permissions scoped
- [ ] Human approval points defined
- [ ] Unsafe actions blocked
- [ ] Audit trail available

## Security and Risk

- [ ] Threat model completed
- [ ] Prompt injection controls tested
- [ ] Sensitive data handling reviewed
- [ ] Logging policy approved
- [ ] Incident response path defined

## Evaluation and Operations

- [ ] Test dataset created
- [ ] Quality threshold defined
- [ ] Safety threshold defined
- [ ] Monitoring dashboard defined
- [ ] SLOs defined for quality, latency, availability, safety, and cost
- [ ] Telemetry fields defined for prompt, retrieval, model, tools, and feedback
- [ ] Runbook created for model, retrieval, tool, safety, and cost incidents
- [ ] Owner assigned for ongoing review
```

## 3. Vendor Comparison Matrix

| Criteria | OpenAI | Microsoft Foundry | Google Vertex AI | AWS Bedrock | Anthropic | Open Source / Private |
|---|---|---|---|---|---|---|
| Model quality |  |  |  |  |  |  |
| Multimodal support |  |  |  |  |  |  |
| Agent support |  |  |  |  |  |  |
| RAG support |  |  |  |  |  |  |
| Guardrails |  |  |  |  |  |  |
| Enterprise identity |  |  |  |  |  |  |
| Observability |  |  |  |  |  |  |
| Data residency |  |  |  |  |  |  |
| Cost predictability |  |  |  |  |  |  |
| Portability |  |  |  |  |  |  |
| Existing enterprise fit |  |  |  |  |  |  |

## 4. AI Portfolio Dashboard

| Use Case | Owner | Pattern | Risk Tier | Stage | Value Metric | Monthly Cost | Quality Score | Status |
|---|---|---|---|---|---|---:|---:|---|
| Example: IT knowledge assistant | IT Ops | RAG | Medium | Pilot | Ticket deflection | TBD | TBD | Green |

Stages:

- Idea
- Discovery
- Prototype
- Pilot
- Controlled production
- Scaled production
- Retired

Risk tiers:

- Low: internal productivity, no sensitive data, no action
- Medium: internal data, recommendations, limited workflow impact
- High: customer, financial, legal, HR, security, production, regulated data, or autonomous action

## 5. AI Observability and SRE Readiness

```markdown
## AI Observability and SRE Readiness

Use case:
Service owner:
SRE / operations owner:
Business owner:
Review date:

## SLOs

Availability target:
Latency target:
Quality target:
Grounding / citation target:
Tool success target:
Safety target:
Cost per task target:
Recovery target:

## Telemetry

- [ ] End-to-end trace ID
- [ ] User/session context captured according to policy
- [ ] Prompt version logged
- [ ] Agent/workflow version logged
- [ ] Model name and parameters logged
- [ ] Token usage and cost logged
- [ ] Retrieval sources and freshness logged
- [ ] Permission checks logged
- [ ] Tool calls and outcomes logged
- [ ] Safety events logged
- [ ] Human approvals logged
- [ ] User feedback captured
- [ ] Business outcome captured where possible

## Dashboards

Primary dashboard:
Business value dashboard:
Reliability dashboard:
Cost dashboard:
Safety dashboard:

## Alerts

Latency alert:
Error-rate alert:
Quality-regression alert:
Cost-spike alert:
Safety-event alert:
Retrieval-failure alert:
Tool-failure alert:

## Runbooks

- [ ] Model provider outage
- [ ] Model quality regression
- [ ] Retrieval or vector index failure
- [ ] Unauthorized data exposure
- [ ] Prompt injection attempt
- [ ] Unsafe tool action
- [ ] Cost spike
- [ ] High latency
- [ ] Rollback or feature disablement

## Release Controls

- [ ] Canary release plan
- [ ] Prompt rollback plan
- [ ] Agent rollback plan
- [ ] Model fallback plan
- [ ] Index rebuild plan
- [ ] Human escalation path
- [ ] Post-incident review process
```

## 6. Prompt and Agent Review Template

```markdown
## Prompt / Agent Review

Name:
Owner:
Version:
Use case:

## Instructions

System instructions:
Developer instructions:
User-facing behavior:

## Knowledge

Approved data sources:
Retrieval method:
Citation requirement:

## Tools

Tool name:
Allowed action:
Disallowed action:
Approval required:

## Testing

Golden test cases:
Known failure cases:
Prompt injection tests:
Safety tests:
Cost test:

## Release

Release owner:
Monitoring owner:
SRE / operations owner:
Rollback plan:
Review date:
```

## 7. Leadership Learning Path

Week 1:

- Learn the AI stack layers.
- Compare prompting, RAG, fine-tuning, and agents.
- Review one real business process for AI fit.

Week 2:

- Study model platforms: OpenAI, Microsoft, Google, AWS, Anthropic, open-source.
- Create a vendor comparison matrix.
- Map existing enterprise data sources.

Week 3:

- Learn AI risk: hallucination, prompt injection, data leakage, unsafe tool use.
- Review NIST AI RMF and GenAI Profile.
- Create governance checklist.
- Define AI observability, SLO, and incident expectations.

Week 4:

- Build or sponsor one controlled prototype.
- Measure quality, cost, safety, and adoption.
- Present lessons learned to leadership.

## 8. Short Talk Track for Executives

AI is not just a chatbot or a model subscription. It is a new enterprise platform layer that connects models, data, tools, security, governance, and business workflows.

Our goal should be to move from experiments to governed outcomes. That means choosing high-value use cases, grounding AI in trusted data, controlling what tools it can use, evaluating quality and risk, instrumenting the system, and building reusable platform capabilities.

The leadership question is not "Which model is best?" The better question is "Which architecture lets us create business value safely, repeatedly, and at acceptable cost?"
