# Book Blueprint: Agentic IT Operations

Dec 30, 2026

## Title and argument

**Agentic IT Operations**\
*Designing, Governing, and Running AI Agents Across ITIL, DevOps, and the Service Desk*

Alternative titles:

- *The Agentic Service Desk: Building Governed AI Workflows for ITIL and DevOps*
- *Operations with Agents: A Practitioner’s Guide to AI-Driven Service Management*

The argument of the book is that an agent is a new kind of operational actor, so it needs what every other actor in IT operations already has: an identity, a scope, a change record, a service level, and a person who answers for it. ITIL (Version 5) supplies the accountability. DevOps supplies the delivery mechanism. The book joins the two in one Git repository that grows chapter by chapter.

A reader who finishes the book will be able to:

- Decide which ITSM work an agent should do, at what level of autonomy, and with which human checkpoint.
- Build, test, and deploy governed agents that work with ServiceNow, Jira Service Management, PagerDuty, Slack, and GitHub.
- Show an auditor what an agent did, why it did it, and who approved it.
- Plan a phased rollout with measurable gates and a defensible business case.

## Chapters and word targets

The book has 18 chapters and a target of 64,400 words. Targets count prose only. Code, configuration, prompts, and diagrams come on top. Chapters 1 to 17 keep the numbering of the original scope, and Chapter 18 is an added capstone.

| Ch. | Title | Part | Target words |
| --- | --- | --- | --- |
| 1 | From Tickets to Value: The Evolution of ITSM | I | 3,000 |
| 2 | ITIL (Version 5) in the Age of AI | I | 3,400 |
| 3 | DevOps, SRE, and Platform Engineering | I | 3,400 |
| 4 | How LLMs Are Used in ITSM | II | 3,800 |
| 5 | Designing and Building Agents and Agentic Workflows | II | 4,000 |
| 6 | Governance, Security, and Guardrails | II | 4,000 |
| 7 | Business Continuity Planning and Disaster Recovery | III | 3,500 |
| 8 | Developing SLAs, OLAs, and XLAs | III | 3,400 |
| 9 | Change Management and Revision Control | III | 4,000 |
| 10 | Capacity Planning | III | 3,400 |
| 11 | Impact Analysis | III | 3,600 |
| 12 | Testing and Quality Assurance | III | 3,600 |
| 13 | Communication with Vendors, Customers, and Constituents | III | 3,300 |
| 14 | Managing IT Professionals | III | 3,200 |
| 15 | Using LLMs for Coding Agents and Agentic Workflows | IV | 4,000 |
| 16 | GitHub as the Operational Backbone | IV | 4,000 |
| 17 | Organizational Change Management and Roadmap | IV | 3,300 |
| 18 | Capstone: One Major Incident, End to End | IV | 3,500 |
|  | **Total** |  | **64,400** |

Chapter 18 is there because the original scope covers incident and problem management only in pieces, in Chapters 4, 11, and 13. The capstone runs one major incident through every agent in the book, from first alert to permanent fix.

Every chapter in Parts II, III, and IV follows the same order:

1. An opening scenario at Apex Global Financial
2. Concepts and design decisions
3. Architecture, with at least one Mermaid diagram
4. Implementation artifacts, with file paths in the book’s repository
5. Failure modes and HITL controls
6. Pitfalls and anti-patterns
7. Chapter summary and key takeaways checklist
8. A three-bullet continuity summary for our review, which is removed from the final manuscript

## Part I: Foundations of Modern IT Operations

In the detailed contents, bold entries are H2 sections and the entries under them are H3 subsections.

### Chapter 1: From Tickets to Value: The Evolution of ITSM

3,000 words. Shows why ticket-centred operations stopped scaling, and introduces Apex through the outage that starts its program.

- **1.1 The March 14 outage at Apex Global Financial**
  - 1.1.1 Three hours and fifty-two minutes, minute by minute
  - 1.1.2 What the tickets recorded and what they missed
  - 1.1.3 The question the board asked
- **1.2 Four generations of service management**
  - 1.2.1 Help desk: log and dispatch
  - 1.2.2 Process-driven ITSM: control and consistency
  - 1.2.3 Value-driven ITSM: products, services, and experience
  - 1.2.4 AI-augmented ITSM: work done by people and agents together
- **1.3 Why the ticket became the bottleneck**
  - 1.3.1 Queues, handoffs, and lost context
  - 1.3.2 Metrics that reward closing instead of fixing
  - 1.3.3 The cost model of a ticket
- **1.4 What LLMs change and what they do not**
  - 1.4.1 Unstructured work becomes automatable
  - 1.4.2 Rules, scripts, LLMs, and agents: choosing the cheapest tool that works
  - 1.4.3 Accountability stays with people
- **1.5 The Apex baseline**
  - 1.5.1 Service, cost, and people metrics at month 0
  - 1.5.2 How to take the same baseline in your organization
- **1.6 Pitfalls and anti-patterns**
- **1.7 Chapter summary and key takeaways**

**Artifacts:** baseline metrics worksheet, outage timeline, automation choice decision table.

### Chapter 2: ITIL (Version 5) in the Age of AI

3,400 words. Uses ITIL (Version 5) as the operating model for agents and shows which practices are ready for automation.

- **2.1 The ITIL Value System with agents in it**
  - 2.1.1 Digital products and services as the unit of management
  - 2.1.2 The five components: guiding principles, governance, value chain, practices, and continual improvement
  - 2.1.3 Governance and continual improvement as agent controls
- **2.2 The Product and Service Lifecycle**
  - 2.2.1 Discover, Design, Acquire, and Build
  - 2.2.2 Transition, Operate, Deliver, and Support
  - 2.2.3 Where agents fit in each of the eight activities
- **2.3 The seven guiding principles as agent design rules**
  - 2.3.1 Focus on value, and start where you are
  - 2.3.2 Progress iteratively with feedback
  - 2.3.3 Collaborate and promote visibility, and think and work holistically
  - 2.3.4 Keep it simple and practical, then optimize and automate
- **2.4 The four dimensions applied to an agent**
  - 2.4.1 Organizations and people: who owns the agent
  - 2.4.2 Information and technology: data, models, and tools
  - 2.4.3 Partners and suppliers: the model provider as a supplier
  - 2.4.4 Value streams and processes: where the agent sits in the flow
- **2.5 What ITIL says about AI**
  - 2.5.1 The AI Capability Model: creation, curation, clarification, cognition, communication, and coordination
  - 2.5.2 Linking each capability to this book’s autonomy ladder
  - 2.5.3 The ITIL AI Governance guidance
- **2.6 Mapping ITIL practices to automated workflows**
  - 2.6.1 Scoring a practice: volume, reversibility, data quality, and risk
  - 2.6.2 The practice-to-agent map used in this book
  - 2.6.3 Practices that should stay human-led
- **2.7 A value stream redesigned: restore a payment service**
  - 2.7.1 The current state at Apex
  - 2.7.2 The future state with agents and checkpoints
- **2.8 Moving from ITIL 4: the Apex transition**
  - 2.8.1 What carries forward: 34 practices, seven principles, and four dimensions
  - 2.8.2 What changes: the value system, the lifecycle, and the practice groups
  - 2.8.3 Working with practice guides that have not been updated yet
- **2.9 Pitfalls and anti-patterns**
- **2.10 Chapter summary and key takeaways**

**Artifacts:** practice readiness scoring matrix, practice-to-agent map, value stream maps, AI capability to autonomy map, ITIL 4 to Version 5 crosswalk.

### Chapter 3: DevOps, SRE, and Platform Engineering

3,400 words. Connects ITSM control to engineering flow so that later chapters can put change records, policy, and agents in the delivery pipeline.

- **3.1 Two cultures, one outcome**
  - 3.1.1 The false choice between control and speed
  - 3.1.2 Shared vocabulary: change, release, deployment, incident, problem
- **3.2 The delivery pipeline as a control system**
  - 3.2.1 CI/CD stages as evidence
  - 3.2.2 Infrastructure as Code with Terraform
  - 3.2.3 GitOps with Argo CD: desired state, drift, and reconciliation
- **3.3 DevSecOps and the software supply chain**
  - 3.3.1 Policy as code with Open Policy Agent
  - 3.3.2 Signed artifacts, provenance, and SBOMs
- **3.4 SRE for service managers**
  - 3.4.1 SLIs, SLOs, and error budgets
  - 3.4.2 Error budget policy as a change control
  - 3.4.3 Measuring toil and choosing what to remove
- **3.5 Platform engineering**
  - 3.5.1 Golden paths and the Backstage service catalog
  - 3.5.2 The platform as the place where agents get their tools
- **3.6 Measuring the bridge**
  - 3.6.1 DORA software delivery metrics next to ITSM metrics
  - 3.6.2 The Apex scorecard
- **3.7 Pitfalls and anti-patterns**
- **3.8 Chapter summary and key takeaways**

**Artifacts:** SLO definition for ApexPay, error budget policy, toil inventory, Backstage catalog entry, combined scorecard.

**Files:** `services/apexpay/slo.yaml`, `services/apexpay/catalog-info.yaml`, `policy/opa/error_budget.rego`

## Part II: LLMs and Agentic Architecture for ITSM

### Chapter 4: How LLMs Are Used in ITSM

3,800 words. Covers the single-model uses that pay back first, before any agent is allowed to act.

- **4.1 Scenario: 38,000 tickets a month and a 23 percent misroute rate**
- **4.2 Triage and classification**
  - 4.2.1 Structured output against a fixed taxonomy
  - 4.2.2 Confidence, abstention, and the human queue
  - 4.2.3 When a small classifier beats an LLM
- **4.3 Summarization**
  - 4.3.1 Shift handover and incident timeline summaries
  - 4.3.2 Keeping summaries faithful to the record
- **4.4 Knowledge management with RAG**
  - 4.4.1 Ingestion, chunking, and metadata
  - 4.4.2 Hybrid retrieval, reranking, and citations
  - 4.4.3 Access control at retrieval time
  - 4.4.4 Closing the loop: drafting and retiring knowledge articles
- **4.5 Root cause analysis**
  - 4.5.1 Gathering evidence from logs, metrics, traces, and changes
  - 4.5.2 Ranked hypotheses with evidence for and against
  - 4.5.3 Correlation is not cause: limits of LLM reasoning in RCA
- **4.6 AIOps integration**
  - 4.6.1 Event correlation first, language model second
  - 4.6.2 Enriching alerts before they page a person
- **4.7 Evaluating the results**
  - 4.7.1 Building a labelled set from closed tickets
  - 4.7.2 Precision, recall, groundedness, and cost per ticket
- **4.8 Failure modes and HITL controls**
- **4.9 Pitfalls and anti-patterns**
- **4.10 Chapter summary and key takeaways**

**Diagrams:** triage flow with abstention, RAG pipeline.\
**Artifacts:** triage system prompt, JSON Schema for triage output, Python retrieval function, evaluation script.\
**Files:** `agents/triage/`, `agents/knowledge/`, `agents/rca/`, `schemas/triage-result.v1.json`, `evals/triage/`\
**Autonomy ceiling:** A3 for routing, A1 for RCA.

### Chapter 5: Designing and Building Agents and Agentic Workflows

4,000 words. Defines the runtime, patterns, and checkpoints that every Part III agent reuses.

- **5.1 Scenario: the agent that restarted the wrong cluster**
- **5.2 Anatomy of an operational agent**
  - 5.2.1 Model, instructions, tools, state, and policy
  - 5.2.2 Workflow or agent: how much freedom the task needs
  - 5.2.3 The agent manifest
- **5.3 Single-agent patterns**
  - 5.3.1 ReAct for investigation
  - 5.3.2 Plan-and-Execute for changes and failovers
  - 5.3.3 Reflection for drafts and plans
- **5.4 Tool use and function calling**
  - 5.4.1 Designing narrow, typed, idempotent tools
  - 5.4.2 Tool classes T0 to T3
  - 5.4.3 Model Context Protocol servers as the tool boundary
- **5.5 Memory systems**
  - 5.5.1 Working, episodic, semantic, and procedural memory
  - 5.5.2 What an operational agent must forget
- **5.6 Multi-agent orchestration**
  - 5.6.1 Supervisor, pipeline, and event-driven topologies
  - 5.6.2 Handoffs with a shared decision envelope
  - 5.6.3 Stopping rules, budgets, and deadlock
- **5.7 Human-in-the-loop checkpoints**
  - 5.7.1 The autonomy ladder A0 to A4
  - 5.7.2 Designing an approval that a tired engineer can judge
  - 5.7.3 Timeouts, escalation, and the kill switch
- **5.8 Durable execution: checkpoints, retries, and resuming**
- **5.9 Failure modes and HITL controls**
- **5.10 Pitfalls and anti-patterns**
- **5.11 Chapter summary and key takeaways**

**Diagrams:** reference architecture, supervisor topology, approval sequence.\
**Artifacts:** agent manifest, LangGraph workflow with an approval interrupt, tool definition, decision envelope schema.\
**Files:** `platform/runtime/`, `platform/tools/`, `agents/orchestrator/`, `schemas/agent-manifest.v1.json`, `schemas/agent-decision.v1.json`\
**Autonomy ceiling:** set per agent, by the manifest.

### Chapter 6: Governance, Security, and Guardrails

4,000 words. Gives the CISO and the auditor what they need before any agent touches production.

- **6.1 Scenario: a prompt injection hidden in a support ticket**
- **6.2 Identity and RBAC for autonomous agents**
  - 6.2.1 One agent, one workload identity, short-lived credentials
  - 6.2.2 Acting for a user versus acting as the agent
  - 6.2.3 Separation of duties between proposing and approving agents
- **6.3 Threat model**
  - 6.3.1 The OWASP Top 10 for Agentic Applications applied to ITSM
  - 6.3.2 Direct and indirect prompt injection
  - 6.3.3 Defense in depth: isolation, least privilege, output checks, and egress control
- **6.4 Data privacy**
  - 6.4.1 Classification, redaction, and retention of prompts
  - 6.4.2 Residency and model provider terms
- **6.5 Policy as code for agent actions**
  - 6.5.1 The autonomy and tool class matrix in Rego
  - 6.5.2 Change freezes, blast radius limits, and spend limits
- **6.6 Audit trails**
  - 6.6.1 What to record for each decision
  - 6.6.2 Tamper-evident storage and replay
- **6.7 Compliance mapping**
  - 6.7.1 ISO/IEC 20000-1, ISO/IEC 42001, and ITIL AI Governance
  - 6.7.2 NIST AI RMF and SOC 2
  - 6.7.3 Sector and regional rules: the EU’s DORA regulation and the EU AI Act
  - 6.7.4 One control, many frameworks: the crosswalk
- **6.8 AgentOps**
  - 6.8.1 Offline evaluation, shadow mode, and canary release
  - 6.8.2 Tracing with OpenTelemetry
  - 6.8.3 Detecting drift in models, prompts, data, and behavior
  - 6.8.4 Agent SLOs and the agent incident runbook
- **6.9 Pitfalls and anti-patterns**
- **6.10 Chapter summary and key takeaways**

**Diagrams:** trust boundaries, policy decision flow, AgentOps loop.\
**Artifacts:** Rego policy, control crosswalk, audit event schema, drift alert rule, injection test cases.\
**Files:** `policy/opa/agent_actions.rego`, `schemas/audit-event.v1.json`, `governance/control-crosswalk.yaml`, `evals/security/`\
**Autonomy ceiling:** this chapter defines the ceilings for all others.

## Part III: Agentic Workflows for Core ITSM Processes

Every chapter in this part has the same five anchors: an end-to-end architecture, a Mermaid workflow, a failure mode table, named HITL checkpoints, and working artifacts.

### Chapter 7: Business Continuity Planning and Disaster Recovery

3,500 words. Turns a plan that is tested once a year into one that is checked every day.

- **7.1 Scenario: the recovery plan that named a retired data center**
- **7.2 Continuity foundations**
  - 7.2.1 Business impact analysis, RTO, RPO, and maximum tolerable downtime
  - 7.2.2 Plans as versioned, testable files
- **7.3 Automated risk scanning**
  - 7.3.1 Comparing plans with the CMDB, cloud inventory, and backup evidence
  - 7.3.2 Supplier concentration and single points of failure
- **7.4 Tabletop simulation agents**
  - 7.4.1 Scenario generation from real dependencies
  - 7.4.2 Facilitator, injector, and observer roles
  - 7.4.3 Scoring the exercise and opening improvement work
- **7.5 Failover orchestration**
  - 7.5.1 Plan-and-Execute with gated steps
  - 7.5.2 The human go or no-go decision
  - 7.5.3 Failback
- **7.6 Post-incident recovery validation**
  - 7.6.1 Data reconciliation and integrity checks
  - 7.6.2 Producing evidence for the regulator
- **7.7 Failure modes and HITL controls**
- **7.8 Pitfalls and anti-patterns**
- **7.9 Chapter summary and key takeaways**

**Diagrams:** risk scan flow, gated failover sequence.\
**Artifacts:** continuity plan YAML, tabletop facilitator prompt, failover workflow, recovery validation script.\
**Files:** `agents/continuity/`, `services/apexpay/continuity-plan.yaml`, `runbooks/failover/apexpay.yaml`\
**Autonomy ceiling:** A3 for scanning, A2 for failover.

### Chapter 8: Developing SLAs, OLAs, and XLAs

3,400 words. Sets targets from evidence and warns people before a target is missed.

- **8.1 Scenario: a 99.99 percent promise on a 99.9 percent dependency**
- **8.2 The agreement stack**
  - 8.2.1 SLA, OLA, underpinning contract, SLO, and XLA
  - 8.2.2 Measuring experience without survey fatigue
- **8.3 Setting realistic targets from telemetry**
  - 8.3.1 Percentiles, seasonality, and excluded time
  - 8.3.2 The arithmetic of dependent availability
- **8.4 Drafting and negotiating with an agent**
  - 8.4.1 Clause library and drafting prompt
  - 8.4.2 Preparing trade-offs for a human negotiator
  - 8.4.3 Checking OLAs and contracts against the SLA
- **8.5 Real-time breach prediction**
  - 8.5.1 Burn rate alerts and ticket breach models
  - 8.5.2 What the agent does with a warning
- **8.6 Automated reporting**
  - 8.6.1 Numbers from queries, words from the model
  - 8.6.2 The monthly service review pack
- **8.7 Failure modes and HITL controls**
- **8.8 Pitfalls and anti-patterns**
- **8.9 Chapter summary and key takeaways**

**Diagrams:** agreement stack, breach prediction flow.\
**Artifacts:** SLA as code, target-setting function in Python, burn rate rule, report prompt.\
**Files:** `agents/service-level/`, `services/apexpay/sla.yaml`, `schemas/sla.v1.json`\
**Autonomy ceiling:** A1 for agreements, A3 for breach warnings.

### Chapter 9: Change Management and Revision Control

4,000 words. Makes the pull request and the change record two views of the same event.

- **9.1 Scenario: the parameter change nobody connected to the failover test**
- **9.2 Change enablement when deployment is continuous**
  - 9.2.1 Standard, normal, and emergency changes
  - 9.2.2 From a weekly CAB to risk-based approval
- **9.3 Tying the change record to revision control**
  - 9.3.1 The commit, pull request, change, and deployment chain
  - 9.3.2 Creating and closing ServiceNow changes from GitHub
  - 9.3.3 Detecting unauthorized change through drift
- **9.4 Automated CAB pre-checks**
  - 9.4.1 Completeness, test evidence, and policy
  - 9.4.2 The one-page CAB brief
- **9.5 Risk scoring**
  - 9.5.1 A transparent scoring model with rules first
  - 9.5.2 Where the LLM contributes and where it does not
  - 9.5.3 Calibrating the score against outcomes
- **9.6 Conflict detection**
  - 9.6.1 Calendar, resource, and dependency conflicts
  - 9.6.2 Freeze windows and error budget state
- **9.7 Rollback planning**
  - 9.7.1 Generating and testing the rollback
  - 9.7.2 Changes that cannot be rolled back
- **9.8 Failure modes and HITL controls**
- **9.9 Pitfalls and anti-patterns**
- **9.10 Chapter summary and key takeaways**

**Diagrams:** pull request to change record sequence, risk scoring flow.\
**Artifacts:** change manifest schema, risk scoring module, CAB brief prompt, ServiceNow change integration.\
**Files:** `agents/change/`, `schemas/change-manifest.v1.json`, `policy/opa/change_risk.rego`\
**Autonomy ceiling:** A4 for standard changes, A2 for normal changes, A1 for emergency changes.

### Chapter 10: Capacity Planning

3,400 words. Joins demand forecasting to cloud cost so that every scaling decision has a price.

- **10.1 Scenario: paying for month-end all month**
- **10.2 Capacity at three levels**
  - 10.2.1 Business, service, and component capacity
  - 10.2.2 Mainframe, cloud, and people as constraints
- **10.3 Predictive demand forecasting**
  - 10.3.1 Statistical models do the forecast
  - 10.3.2 The agent brings business events into the forecast
  - 10.3.3 Forecast error and safety margin
- **10.4 Bottleneck detection**
  - 10.4.1 Saturation signals and queueing basics
  - 10.4.2 Finding the next bottleneck after the current one
- **10.5 Cloud FinOps optimization**
  - 10.5.1 Unit cost per payment
  - 10.5.2 Rightsizing, commitments, and idle resources
  - 10.5.3 The cost of the agents themselves
- **10.6 Automated scaling recommendations**
  - 10.6.1 Recommendations as Terraform pull requests
  - 10.6.2 Limits on automatic scaling
- **10.7 Failure modes and HITL controls**
- **10.8 Pitfalls and anti-patterns**
- **10.9 Chapter summary and key takeaways**

**Diagrams:** forecast to pull request pipeline.\
**Artifacts:** forecasting script, capacity recommendation schema, generated Terraform change, analyst prompt.\
**Files:** `agents/capacity/`, `schemas/capacity-recommendation.v1.json`, `services/apexpay/capacity.yaml`\
**Autonomy ceiling:** A3 inside pre-approved limits, A2 beyond them.

### Chapter 11: Impact Analysis

3,600 words. Answers one question before a deployment and during an incident: what else will this touch?

- **11.1 Scenario: the dependency missing from the CMDB**
- **11.2 Building a service graph you can trust**
  - 11.2.1 Declared, discovered, and observed dependencies
  - 11.2.2 Reconciling the CMDB, Backstage, Terraform state, and traces
  - 11.2.3 Confidence and age on every edge
- **11.3 Blast radius simulation**
  - 11.3.1 Graph traversal with weights
  - 11.3.2 Business impact: customers, payments, and obligations
  - 11.3.3 What the graph cannot tell you
- **11.4 Risk assessment before a deployment**
  - 11.4.1 The impact statement on a pull request
  - 11.4.2 Feeding the change risk score
- **11.5 Impact analysis during a major incident**
  - 11.5.1 From symptom to probable shared cause
  - 11.5.2 A live impact view for the incident commander
- **11.6 The graph repair loop**
  - 11.6.1 Proposing CMDB corrections
  - 11.6.2 Learning from incidents
- **11.7 Failure modes and HITL controls**
- **11.8 Pitfalls and anti-patterns**
- **11.9 Chapter summary and key takeaways**

**Diagrams:** graph reconciliation flow, ApexPay dependency graph.\
**Artifacts:** graph schema, blast radius module in Python, impact statement prompt, pull request comment template.\
**Files:** `agents/impact/`, `platform/graph/`, `schemas/service-graph.v1.json`\
**Autonomy ceiling:** A3 for analysis, A2 for CMDB corrections.

### Chapter 12: Testing and Quality Assurance

3,600 words. Uses agents to widen test coverage without letting them mark their own work.

- **12.1 Scenario: 4,000 passing tests and one failed release**
- **12.2 A test strategy for agent-assisted delivery**
  - 12.2.1 Which tests to generate and which to write by hand
  - 12.2.2 Independence between the coding agent and the testing agent
- **12.3 Automated test generation**
  - 12.3.1 From acceptance criteria to test cases
  - 12.3.2 Mutation testing as the quality check on generated tests
- **12.4 Regression testing**
  - 12.4.1 Risk-based test selection
  - 12.4.2 Flaky test diagnosis
- **12.5 Synthetic monitoring**
  - 12.5.1 User journeys as production tests
  - 12.5.2 Generating probes from incidents
- **12.6 Chaos engineering agents**
  - 12.6.1 Hypothesis, steady state, and abort conditions
  - 12.6.2 Selecting experiments from the service graph
- **12.7 Release readiness verification**
  - 12.7.1 The readiness evidence bundle
  - 12.7.2 Go, no-go, and who decides
- **12.8 Failure modes and HITL controls**
- **12.9 Pitfalls and anti-patterns**
- **12.10 Chapter summary and key takeaways**

**Diagrams:** test generation loop, chaos experiment with abort path.\
**Artifacts:** test generation prompt, pytest suite, chaos experiment YAML, readiness gate.\
**Files:** `agents/release-quality/`, `chaos/experiments/`, `schemas/release-readiness.v1.json`\
**Autonomy ceiling:** A3 in test environments, A2 for chaos in production.

### Chapter 13: Communication with Vendors, Customers, and Constituents

3,300 words. Produces one set of facts and many accurate messages, with a person approving anything that leaves the company.

- **13.1 Scenario: three audiences, three different stories**
- **13.2 The single fact sheet**
  - 13.2.1 Known, unknown, and next update time
  - 13.2.2 Who may change a fact
- **13.3 Multi-audience status updates**
  - 13.3.1 Customers, staff, executives, regulators, and the public
  - 13.3.2 Channel, tone, reading level, and language
- **13.4 Executive summaries**
  - 13.4.1 Impact, decision needed, and confidence
  - 13.4.2 The two-minute brief
- **13.5 Vendor SLA and escalation management**
  - 13.5.1 Matching vendor performance to the contract
  - 13.5.2 Building the escalation case and claiming service credits
- **13.6 Empathetic, brand-aligned customer communication**
  - 13.6.1 A voice guide the model can follow
  - 13.6.2 Honest apology without unapproved admissions
  - 13.6.3 Telling people when they are talking to an AI system
- **13.7 Failure modes and HITL controls**
- **13.8 Pitfalls and anti-patterns**
- **13.9 Chapter summary and key takeaways**

**Diagrams:** fact sheet fan-out, vendor escalation flow.\
**Artifacts:** fact sheet schema, audience prompts, voice guide, vendor escalation template.\
**Files:** `agents/comms/`, `schemas/incident-facts.v1.json`, `comms/voice-guide.md`\
**Autonomy ceiling:** A3 for internal updates, A2 for anything external.

### Chapter 14: Managing IT Professionals

3,200 words. Uses agents to protect people’s time and skills, with firm limits on monitoring them.

- **14.1 Scenario: 31 pages in one on-call week**
- **14.2 AI-assisted workforce planning**
  - 14.2.1 Demand, skills, and capacity
  - 14.2.2 How agent work changes the staffing model
- **14.3 Shift and on-call scheduling**
  - 14.3.1 A constraint solver for the rota, an agent for the conversation
  - 14.3.2 Fairness, rest rules, and swaps
- **14.4 Skill-gap identification**
  - 14.4.1 Skills evidence that people can see and correct
  - 14.4.2 Learning plans tied to the service roadmap
- **14.5 Onboarding**
  - 14.5.1 A 90-day plan with an onboarding assistant
  - 14.5.2 Practice on replayed incidents
- **14.6 Reducing alert fatigue and burnout**
  - 14.6.1 Alert hygiene as a weekly routine
  - 14.6.2 Measuring load on teams without scoring individuals
- **14.7 Leading hybrid human-agent teams**
  - 14.7.1 New roles: agent owner, agent supervisor, and evaluator
  - 14.7.2 Keeping skills alive when agents do the routine work
  - 14.7.3 Decisions that agents must never make about people
- **14.8 Failure modes and HITL controls**
- **14.9 Pitfalls and anti-patterns**
- **14.10 Chapter summary and key takeaways**

**Diagrams:** alert reduction loop, hybrid team operating model.\
**Artifacts:** rota solver in Python, alert hygiene report prompt, RACI for hybrid teams, people data policy.\
**Files:** `agents/workforce/`, `policy/people-data.yaml`, `governance/raci.yaml`\
**Autonomy ceiling:** A1 for anything about a named person.

## Part IV: Engineering and Implementation

### Chapter 15: Using LLMs for Coding Agents and Agentic Workflows

4,000 words. Shows how the agents in this book are specified, written, integrated, and tested.

- **15.1 Scenario: the integration that worked in the demo**
- **15.2 Prompt-driven development**
  - 15.2.1 Prompts as versioned source
  - 15.2.2 Where prompting alone stops being enough
- **15.3 Spec-driven coding**
  - 15.3.1 Requirement, contract, and acceptance test before code
  - 15.3.2 Repository instructions for coding agents
  - 15.3.3 Reviewing agent-written code
- **15.4 Selecting a framework**
  - 15.4.1 Selection criteria: control flow, state, HITL, observability, and exit cost
  - 15.4.2 LangGraph, CrewAI, Microsoft Agent Framework, and custom SDKs compared
  - 15.4.3 AutoGen: what to do with existing code
- **15.5 Writing tool integrations**
  - 15.5.1 ServiceNow
  - 15.5.2 Jira Service Management
  - 15.5.3 PagerDuty
  - 15.5.4 Slack approvals in TypeScript
  - 15.5.5 Packaging integrations as MCP servers
- **15.6 Testing agent code**
  - 15.6.1 Unit tests with recorded model responses
  - 15.6.2 Contract tests for tools
  - 15.6.3 Scenario evaluations and regression thresholds
- **15.7 Failure modes and HITL controls**
- **15.8 Pitfalls and anti-patterns**
- **15.9 Chapter summary and key takeaways**

**Diagrams:** spec to merge flow, integration layer.\
**Artifacts:** feature specification, four integration clients, MCP server, evaluation suite, framework comparison table.\
**Files:** `AGENTS.md`, `specs/`, `platform/integrations/`, `platform/mcp/`, `tests/`\
**Autonomy ceiling:** A2, because a person merges all agent-written code.

### Chapter 16: GitHub as the Operational Backbone

4,000 words. Turns the repository into the system of record for how operations work.

- **16.1 Scenario: the auditor who only needed a repository link**
- **16.2 Repository structure for agentic ITSM**
  - 16.2.1 The complete repository, explained
  - 16.2.2 CODEOWNERS, rulesets, and environments
- **16.3 GitHub Actions for automated workflows**
  - 16.3.1 Validation, evaluation, and deployment workflows
  - 16.3.2 OIDC federation instead of stored secrets
  - 16.3.3 Pinning, permissions, and runner isolation
- **16.4 Pull request-based change management**
  - 16.4.1 The complete change workflow
  - 16.4.2 Required checks as CAB conditions
  - 16.4.3 Deployment protection rules and the change window
- **16.5 GitHub Issues and Projects integration**
  - 16.5.1 Problems, improvements, and the operations backlog
  - 16.5.2 Synchronizing with ServiceNow without duplicate truth
- **16.6 AI coding agents within GitHub**
  - 16.6.1 Assigning issues to coding agents
  - 16.6.2 GitHub Agentic Workflows for repository operations
  - 16.6.3 Guardrails for agents that open pull requests
- **16.7 Failure modes and HITL controls**
- **16.8 Pitfalls and anti-patterns**
- **16.9 Chapter summary and key takeaways**

**Diagrams:** pull request change lifecycle, issue synchronization.\
**Artifacts:** Actions workflows, CODEOWNERS, ruleset export, agentic workflow file, issue forms.\
**Files:** `.github/workflows/`, `.github/CODEOWNERS`, `.github/ISSUE_TEMPLATE/`\
**Autonomy ceiling:** A2 for merges to protected branches.

### Chapter 17: Organizational Change Management and Roadmap

3,300 words. Takes the program from one shadow-mode agent to a managed portfolio.

- **17.1 Scenario: the pilot everyone liked and nobody used**
- **17.2 Phased adoption: crawl, walk, run**
  - 17.2.1 Crawl: observe and recommend, months 1 to 6
  - 17.2.2 Walk: act with approval, months 7 to 12
  - 17.2.3 Run: act within policy, months 13 to 24
  - 17.2.4 Promotion and demotion gates
- **17.3 Measuring ROI**
  - 17.3.1 Benefits you can bank and benefits you cannot
  - 17.3.2 Full cost: tokens, platform, evaluation, and people
  - 17.3.3 The Apex business case at month 18
- **17.4 Overcoming cultural resistance**
  - 17.4.1 What people are worried about, by role
  - 17.4.2 Champions, training, and visible demotions
- **17.5 The operating model**
  - 17.5.1 The agent review board
  - 17.5.2 Portfolio, funding, and retirement
- **17.6 The future of autonomous IT operations**
  - 17.6.1 What is likely in the next three years
  - 17.6.2 What should stay a human decision
- **17.7 Pitfalls and anti-patterns**
- **17.8 Chapter summary and key takeaways**

**Diagrams:** roadmap with gates, operating model.\
**Artifacts:** promotion gate checklist, ROI model in Python, stakeholder plan, agent review board charter.\
**Files:** `governance/promotion-gates.yaml`, `governance/roi_model.py`\
**Autonomy ceiling:** sets the rules for moving between levels.

### Chapter 18: Capstone: One Major Incident, End to End

3,500 words. Replays the March 14 failure pattern at month 18 with every agent in place, and shows what still goes wrong.

- **18.1 Scenario: the same failure pattern, eighteen months later**
- **18.2 Detect and triage**
  - 18.2.1 Correlated alerts, triage, and the major incident declaration
  - 18.2.2 The first decision envelope
- **18.3 Diagnose and assess impact**
  - 18.3.1 Hypotheses, change history, and blast radius
  - 18.3.2 The wrong hypothesis and how it was caught
- **18.4 Restore and communicate**
  - 18.4.1 The approved rollback
  - 18.4.2 Customer, executive, and regulator updates
- **18.5 Learn and fix permanently**
  - 18.5.1 The blameless review and the problem record
  - 18.5.2 From problem record to merged pull request
  - 18.5.3 Updating the graph, the tests, and the continuity plan
- **18.6 Reading the audit trail from start to finish**
- **18.7 Month 0 and month 18 compared**
- **18.8 Failure modes and HITL controls**
- **18.9 Pitfalls and anti-patterns**
- **18.10 Chapter summary: a checklist for the whole book**

**Diagrams:** full incident sequence across agents and people.\
**Artifacts:** end-to-end orchestration workflow, complete audit trail in JSON, replay script.\
**Files:** `workflows/major_incident.py`, `examples/capstone/`\
**Autonomy ceiling:** A2 for production restoration, A3 for internal coordination.

## Case study: Apex Global Financial

Apex Global Financial is a fictional bank and payments company. All of its people, figures, and incidents are invented for the book. The product names in its tech stack are real.

### Company profile

| Item | Detail |
| --- | --- |
| Business | Retail and commercial banking, card and account-to-account payments, wealth management |
| Head office | Chicago, with an EU entity in Dublin and operations in London, Kraków, and Singapore |
| People | 14,000 employees, of whom 1,150 work in IT |
| Customers | 6.2 million retail and 48,000 business |
| Regulation in scope | US bank supervision and SOX, PCI DSS, GDPR, the EU’s DORA regulation, and the EU AI Act |
| Recent history | Bought Northlake Wealth two years ago and still runs its separate service desk |

### Critical services

| Service | ID | Runs on | Availability SLO |
| --- | --- | --- | --- |
| ApexPay, payments platform | `svc-apexpay` | Amazon EKS, Aurora PostgreSQL, Kafka | 99.95% |
| ApexOnline, web and mobile banking | `svc-apexonline` | Amazon EKS | 99.9% |
| Meridian Core, core banking ledger | `svc-meridian` | IBM z/OS mainframe | 99.95% |
| Northlake Portal, wealth management | `svc-northlake` | Microsoft Azure | 99.5% |
| Harbor, data and reporting platform | `svc-harbor` | AWS data services | 99.5% |

### Baseline at month 0 and target at month 18

| Measure | Month 0 | Month 18 target |
| --- | --- | --- |
| Tickets per month | 38,000 | 26,000 |
| Tickets sent to the wrong team first | 23% | 7% |
| Mean time to restore, priority 1 | 3 h 10 min | 1 h 15 min |
| Change failure rate | 11.8% | 5% |
| Median lead time for a normal change | 6.5 business days | 1 business day |
| CMDB relationship accuracy | 71% | 92% |
| Pages per on-call engineer per week | 31 | 12 |
| Knowledge articles not reviewed in 18 months | 46% of 11,400 | 10% |

Chapter 18 reports the actual month 18 results. Some of them miss the target.

### Recurring cast

| Name | Role | Main chapters |
| --- | --- | --- |
| Priya Raman | Chief Information Officer | 1, 17, 18 |
| Marcus Oyelaran | VP, Service Management | 1, 2, 8, 17 |
| Elena Vogt | Director, SRE and Platform Engineering | 3, 10, 12, 18 |
| David Kwan | Chief Information Security Officer | 6, 16 |
| Sofia Lindqvist | Change Manager and CAB chair | 9, 11, 16 |
| Tomás Rivera | Lead Agent Engineer | 4, 5, 15 |
| Aisha Karimi | Head of Operational Resilience | 7, 18 |
| Hannah Brandt | Service Desk Manager | 4, 13, 14 |
| James Whitlock | Vendor and Contract Manager | 8, 13 |
| Grace Liu | Service owner, ApexPay | 8, 9, 11, 18 |

### Technology stack

| Layer | Products |
| --- | --- |
| Service management and CMDB | ServiceNow for the group, Jira Service Management for Northlake |
| On-call and collaboration | PagerDuty, Slack |
| Source control and delivery | GitHub Enterprise Cloud, GitHub Actions, Argo CD, Terraform |
| Developer platform | Backstage |
| Hosting | AWS (primary), Microsoft Azure (Northlake), IBM z/OS on premises |
| Observability | OpenTelemetry, Datadog, Splunk |
| Identity, secrets, and policy | Okta, HashiCorp Vault, Open Policy Agent |
| Agent runtime | Python 3.12 or later, LangGraph, PostgreSQL for state, pgvector for retrieval |
| Tool boundary | Model Context Protocol servers behind a gateway |
| Model access | A provider-neutral model gateway, so that no chapter depends on one vendor |
| Testing and chaos | pytest, Playwright, k6, LitmusChaos |

Python is the main language of the book. TypeScript appears for the Slack approval app in Chapter 15.

### The anchor incident

On March 14 a connection limit change to an Aurora parameter group was approved as routine. It collided with a planned failover test on the same database cluster. ApexPay was down for 3 hours and 52 minutes, and 412,000 payments were delayed. The CMDB did not show that the fraud scoring service used the same cluster, so responders spent the first 90 minutes on the wrong service.

The records keep the same numbers throughout the book: incident `INC0048213`, changes `CHG0031877` (parameter change) and `CHG0031902` (failover test), and problem `PRB0004102`.

### Story arc

1. **Month 0:** the outage, the board’s question, and the baseline (Chapters 1 to 3).
2. **Months 1 to 6, crawl:** triage, knowledge, and governance in shadow mode (Chapters 4 to 6).
3. **Months 7 to 12, walk:** Part III agents act with approval, and one is demoted after a mistake (Chapters 7 to 12).
4. **Months 13 to 18, run:** external communication, team redesign, and standard changes without manual approval (Chapters 13 to 17).
5. **Month 18:** the same failure pattern returns (Chapter 18). The roadmap in Chapter 17 looks ahead to month 24.

## Glossary

Each term has one meaning across all chapters. The chapter listed is where the term is defined in full.

### Service management

| Term | Meaning in this book | Ch. |
| --- | --- | --- |
| Service | A means of enabling value co-creation by helping customers reach outcomes without managing specific costs and risks | 2 |
| ITIL Value System | The model of how guiding principles, governance, the value chain, practices, and continual improvement work together to create value. ITIL 4 called it the Service Value System | 2 |
| Product and Service Lifecycle | The eight ITIL activities: Discover, Design, Acquire, Build, Transition, Operate, Deliver, and Support. They are not a fixed sequence | 2 |
| AI Capability Model | ITIL’s six types of AI capability: creation, curation, clarification, cognition, communication, and coordination | 2 |
| Practice | A set of organizational resources for performing work. The book never calls a practice a process | 2 |
| Incident | An unplanned interruption to a service or reduction in its quality | 1 |
| Major incident | An incident that needs an incident commander and a separate procedure | 11 |
| Problem | A cause, or potential cause, of one or more incidents | 4 |
| Change | The addition, modification, or removal of anything that could affect a service | 9 |
| Standard change | A pre-authorized, low-risk, documented change | 9 |
| Normal change | A change that is assessed and authorized case by case | 9 |
| Emergency change | A change that must be made as soon as possible, usually to restore service | 9 |
| CAB | Change Advisory Board. It advises on high-risk changes and does not approve every change | 9 |
| Configuration item (CI) | Any component that must be managed to deliver a service | 11 |
| CMDB | The configuration management database, held in ServiceNow at Apex | 11 |
| SLA | Service level agreement between a provider and a customer | 8 |
| OLA | Operational level agreement between internal teams | 8 |
| XLA | Experience level agreement, which measures what users perceive | 8 |
| RTO and RPO | Recovery time objective, and recovery point objective for acceptable data loss | 7 |

### Engineering

| Term | Meaning in this book | Ch. |
| --- | --- | --- |
| SLI and SLO | Service level indicator (a measurement) and objective (the internal target for it) | 3 |
| Error budget | The unreliability an SLO allows in a period | 3 |
| Burn rate | How fast the error budget is being used, relative to an even rate | 8 |
| Toil | Manual, repetitive, automatable work that grows with the service and has no lasting value | 3 |
| GitOps | Operating a system from desired state held in Git, with automatic reconciliation | 3 |
| Golden path | A supported, documented default way to build and run a service | 3 |
| Service graph | The reconciled dependency graph built from the CMDB, catalog, infrastructure state, and traces | 11 |
| Blast radius | The services, customers, and obligations that a change or failure could affect | 11 |

### Agents

| Term | Meaning in this book | Ch. |
| --- | --- | --- |
| LLM | Large language model. “Model” alone means an LLM unless the text says statistical model | 4 |
| Agent | Software in which a model chooses the next step and calls tools, within a policy, to reach a goal | 5 |
| Agentic workflow | A defined flow in which one or more steps are carried out by a model or an agent | 5 |
| Agent manifest | The versioned file that declares an agent’s owner, model, tools, autonomy, and limits | 5 |
| Tool | A typed function that an agent may call | 5 |
| Model Context Protocol (MCP) | The open protocol that agents use to reach tools and data | 5 |
| Decision envelope | The structured record of one agent decision, shared by all agents | 5 |
| ReAct | A pattern that alternates reasoning steps and tool calls | 5 |
| Plan-and-Execute | A pattern that produces a full plan before any step runs | 5 |
| Reflection | A pattern in which a draft is critiqued and revised before use | 5 |
| Human-in-the-loop (HITL) checkpoint | A named point where work stops until a person decides | 5 |
| Shadow mode | Running an agent on live inputs without showing or applying its output | 6 |
| RAG | Retrieval-Augmented Generation: answering from retrieved, cited sources | 4 |
| Groundedness | The share of claims in an output that its cited evidence supports | 4 |
| Prompt injection | Text in an input that tries to change what an agent does | 6 |
| Agent drift | A measurable change in agent behavior without an intended change to the agent | 6 |
| AgentOps | Evaluating, releasing, monitoring, and retiring agents | 6 |
| AIOps | Statistical and machine learning methods applied to operations telemetry | 4 |

The acronym DORA has two meanings. The book writes “DORA metrics” for software delivery measures and “the EU’s DORA regulation” for the Digital Operational Resilience Act.

## Architectural conventions

### Autonomy ladder

| Level | Name | What the agent may do |
| --- | --- | --- |
| A0 | Observe | Run in shadow mode. Output is logged and evaluated only |
| A1 | Recommend | Show a recommendation. A person does the work |
| A2 | Act with approval | Prepare the action and carry it out after a named person approves |
| A3 | Act and notify | Act, tell people at once, and offer an undo |
| A4 | Act within policy | Act without notifying each time. A sample is reviewed later |

### Tool classes and the highest autonomy allowed

| Class | Effect | Example | Highest level |
| --- | --- | --- | --- |
| T0 | Reads only | Query the service graph | A4 |
| T1 | Writes an internal record | Update an incident work note | A4 |
| T2 | Changes production and can be reversed | Scale a node group | A3, or A4 for a pre-authorized standard change |
| T3 | Cannot be reversed, or leaves the company | Fail over a database, email customers | A2 |

Policy as code enforces this table. A prompt can never raise an agent’s level.

### Reference architecture

```mermaid
flowchart TB
  E[Events: ServiceNow, PagerDuty, GitHub, Slack] --> O[Orchestrator]
  O --> A[Domain agents]
  A --> M[Model gateway]
  A --> P{Policy check: OPA}
  P -->|allowed| G[MCP tool gateway]
  P -->|needs approval| H[HITL checkpoint in Slack]
  H -->|approved| G
  H -->|rejected| O
  P -->|denied| L[Audit log]
  G --> S[ServiceNow, Jira, GitHub, AWS, PagerDuty]
  A --> D[(State and memory: PostgreSQL)]
  G --> L
  H --> L
```

### Agent roster

| Agent | Chapter | Highest level reached |
| --- | --- | --- |
| `triage-agent` | 4 | A3 |
| `knowledge-agent` | 4 | A1 |
| `rca-agent` | 4 | A1 |
| `orchestrator` | 5 | A3 |
| `continuity-agent` | 7 | A3 for scans, A2 for failover |
| `service-level-agent` | 8 | A3 for warnings, A1 for agreements |
| `change-agent` | 9 | A4 standard, A2 normal, A1 emergency |
| `capacity-agent` | 10 | A3 within limits, A2 beyond |
| `impact-agent` | 11 | A3 for analysis, A2 for CMDB corrections |
| `release-quality-agent` | 12 | A3 in test, A2 in production |
| `comms-agent` | 13 | A3 internal, A2 external |
| `workforce-agent` | 14 | A1 |

### Agents in the ITIL lifecycle

ITIL (Version 5) names the eight activities. The placement of agents is this book’s own mapping, and Chapter 2 explains it.

| Lifecycle activity | Agents with a main role |
| --- | --- |
| Discover | `service-level-agent`, `capacity-agent` |
| Design | `service-level-agent`, `continuity-agent` |
| Acquire | `comms-agent` for vendors, `service-level-agent` for contracts |
| Build | `release-quality-agent`, coding agents in GitHub |
| Transition | `change-agent`, `impact-agent`, `release-quality-agent` |
| Operate | `capacity-agent`, `continuity-agent`, `impact-agent` |
| Deliver | `service-level-agent`, `comms-agent` |
| Support | `triage-agent`, `knowledge-agent`, `rca-agent`, `comms-agent` |

The `orchestrator` and `workforce-agent` work across all eight.

### Naming

| Item | Pattern | Example |
| --- | --- | --- |
| Agent | `<domain>-agent` | `change-agent` |
| Workload identity | `agent-<domain>-<environment>` | `agent-change-prod` |
| Tool | `<system>.<verb>_<object>` | `servicenow.create_change` |
| HITL checkpoint | `HITL-<domain>-<number>` | `HITL-CHG-01` |
| Service | `svc-<name>` | `svc-apexpay` |
| Schema | `<object>.v<major>.json` | `agent-decision.v1.json` |
| Prompt | `agents/<domain>/prompts/<task>.v<n>.md` | `agents/change/prompts/cab-brief.v1.md` |

### Decision envelope

Every agent emits this structure for every decision. Chapter 5 defines the full schema and Chapter 18 replays a complete chain of them.

```json
{
  "schema": "agent-decision.v1",
  "decision_id": "dec_01HV8Q",
  "correlation_id": "INC0048213",
  "agent": "change-agent",
  "agent_version": "1.4.0",
  "autonomy_level": "A2",
  "tool_class": "T2",
  "recommendation": "Roll back CHG0031877",
  "confidence": 0.86,
  "evidence": [{"source": "github", "ref": "pull/2217"}],
  "checkpoint": {"id": "HITL-CHG-01", "approver": "grace.liu", "decision": "approved"},
  "outcome": "executed"
}
```

### Repository

The chapters build one companion codebase. It lives in the ITSM-Book GitHub repository under apex-agentic-itsm/, next to the chapter text in manuscript/. Each file has one chapter that creates it, and later chapters change it by showing the difference only.

```text
apex-agentic-itsm/
├── .github/        workflows, CODEOWNERS, issue forms       Ch. 16
├── AGENTS.md       instructions for coding agents           Ch. 15
├── agents/         one folder per agent, with prompts       Ch. 4 to 14
├── platform/       runtime, tools, graph, integrations, MCP Ch. 5, 11, 15
├── workflows/      cross-agent flows                        Ch. 18
├── policy/         OPA rules and people data policy         Ch. 3, 6, 9, 14
├── schemas/        versioned JSON Schemas                   Ch. 4 onward
├── services/       SLOs, SLAs, plans per service            Ch. 3, 7, 8, 10
├── runbooks/       executable recovery runbooks             Ch. 7
├── chaos/          chaos experiments                        Ch. 12
├── comms/          voice guide and templates                Ch. 13
├── governance/     crosswalk, RACI, gates, ROI model        Ch. 6, 14, 17
├── specs/          feature specifications                   Ch. 15
├── evals/          evaluation sets and thresholds           Ch. 4 onward
├── tests/          unit and contract tests                  Ch. 15
└── examples/       capstone data and replay                 Ch. 18
```

### Writing and code rules

- Spell out an acronym at first use in each chapter.
- Use “agent” only where a model chooses the next step. Otherwise say “workflow” or “script”.
- Python is typed, targets 3.12 or later, and uses Pydantic for data models.
- No secrets appear in examples. Code reads them from Vault or from OIDC federation.
- Model names never appear in code. Code asks the model gateway for a role such as `reasoning` or `fast`.
- Every claim about a product or standard is checked when the chapter is written, and dated if it is likely to change.
- Apex figures are labelled as fictional. Industry statistics always carry a source.
- Cross-references use the form “see Chapter 9, section 9.5”.

## Current facts that shaped the outline

Checked on December 30, 2026. Each will be checked again when its chapter is written.

| Fact | Effect on the book | Source |
| --- | --- | --- |
| ITIL (Version 5) arrived in early 2026. It keeps the 34 practice names, seven principles, and four dimensions, and renames the Service Value System the ITIL Value System, and replaces the six-activity value chain with eight lifecycle activities. ITIL 4 remains available in parallel | Version 5 is the base throughout. Section 2.8 helps readers who come from ITIL 4 | [InvGate](https://blog.invgate.com/itil-5-what-changes), [PeopleCert](https://www.peoplecert.org/Global/FAQs-Redesign/FAQ-DROPDOWN/ITIL-FAQ-Old) |
| Microsoft no longer maintains AutoGen and points users to Microsoft Agent Framework, which reached 1.0 in April 2026 | Section 15.4 compares the successor and covers migration from AutoGen | [AutoGen repository](https://github.com/microsoft/autogen), [Microsoft](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-version-1-0/) |
| GitHub Agentic Workflows became generally available on October 28, 2026 | Section 16.6 treats it as a production option | [GitHub](https://blog.github.com/changelog/2026-10-28-github-agentic-workflows-generally-available/) |
| The 2026-07-28 MCP specification made the protocol core stateless | Chapters 5 and 15 use this version | [MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/) |
| OWASP published its Top 10 for Agentic Applications in December 2025 | It is the threat model in section 6.3 | [OWASP](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) |
| Regulation (EU) 2026/1744 moved the EU AI Act’s Annex III high-risk obligations to December 2, 2027 | Section 6.7 uses the new dates | [ActuIA](https://www.actuia.com/en/news/ai-act-obligations-in-force-and-delays-under-omnibus-2026-1744/) |

The ITIL AI Capability Model comes from PeopleCert’s [AI governance white paper](https://www.itil.com/-/media/itilsite/site-assets/documents/itil-ai-governance/itil-ai-governance-white-paper-2025.pdf). The individual ITIL practice guides are still being updated for Version 5, and sources disagree on whether that finishes in [2026](https://itsm.tools/itil-version-5-explained-key-changes-lifecycle-ai-governance/) or [2027](https://www.itoc360.com/itil-5-incident-management/). Where a guide has not been updated, the chapter uses the ITIL 4 edition and says so.
