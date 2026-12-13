# AI Security

A practical, blue-team-focused knowledge base for securing AI systems across the model, application, data, infrastructure, and user layers.

This repository is intended to help security analysts, detection engineers, and defenders understand how AI-enabled applications can be attacked, how those attacks appear in telemetry, and how to prevent, detect, investigate, and respond to them.

## What this repository covers

### 1. AI and LLM security fundamentals
- How LLM-powered applications, agents, RAG pipelines, and model APIs work
- AI system architecture, trust boundaries, data flows, and attack surfaces
- Security risks across prompts, models, plugins/tools, vector databases, APIs, and infrastructure

### 2. Threats and attack techniques
- Prompt injection: direct and indirect
- Jailbreak attempts and safety-control bypass
- Sensitive information disclosure and data leakage
- Insecure output handling and downstream command or code execution risks
- Excessive agency and unsafe tool/function execution
- Retrieval-Augmented Generation (RAG) poisoning and retrieval manipulation
- Training-data, model, and supply-chain risks
- Model denial of service, resource abuse, and adversarial inputs
- AI-enabled phishing, social engineering, and malicious automation

### 3. Blue-team detection and monitoring
- Security telemetry to collect from AI applications and supporting infrastructure
- Logging of prompts, model responses, tool calls, identity, sessions, and API activity, with privacy-aware data handling
- Detection ideas for prompt injection, unusual tool use, data exfiltration, abuse, and anomalous API consumption
- SIEM use cases, alert logic, triage questions, and investigation pivots
- Correlation across identity, endpoint, network, cloud, application, and AI service logs

### 4. Incident response and threat hunting
- AI security alert triage and investigation workflows
- Evidence collection and incident scoping
- Hunting hypotheses and queries
- Containment, recovery, and lessons-learned guidance
- Practical playbooks for suspected prompt injection, data exposure, compromised credentials, and unsafe agent actions

### 5. Governance and secure engineering
- Threat modeling for AI applications
- Least privilege for agents, tools, plugins, and service identities
- Input/output validation and content-safety controls
- Secrets management, access control, and data minimization
- Secure RAG design and retrieval-source validation
- Red teaming, security testing, and continuous monitoring
- Risk assessment and security requirements for AI deployments

## Frameworks and references

The material will map relevant concepts to established security guidance where applicable, including:
- OWASP Top 10 for LLM Applications
- MITRE ATLAS
- NIST AI Risk Management Framework (AI RMF)
- NIST Cybersecurity Framework (CSF)
- MITRE ATT&CK, where enterprise techniques and infrastructure overlap

Framework mappings are intended as references for analysis and coverage, not as claims of formal certification or compliance.

## Repository approach

This is a practical learning and research repository with a defensive focus. Content may include:
- Concept notes and architecture explanations
- Attack scenarios and controlled lab exercises
- Detection engineering ideas and sample SIEM queries
- Investigation checklists and incident-response playbooks
- Threat-hunting hypotheses
- Secure configuration and mitigation guidance
- Research notes, diagrams, and curated references

Examples and lab exercises should be performed only in systems you own or are explicitly authorized to test. Do not use this material to access, disrupt, or extract data from systems without permission.

## Suggested repository structure

As the project grows, content can be organized into folders such as:

```text
AI-Security/
├── README.md
├── fundamentals/
├── ai-threat-landscape/
├── llm-application-security/
├── prompt-injection/
├── rag-security/
├── agent-and-tool-security/
├── detection-engineering/
├── threat-hunting/
├── incident-response/
├── threat-modeling/
├── labs/
└── references/
```

The folders above describe the intended organization; they do not imply that all sections or materials are already available.

## Who this is for

- SOC analysts and security operations teams
- Blue-team and threat-hunting practitioners
- Detection engineers and incident responders
- Cloud and application security engineers
- Security learners exploring AI and LLM security

## Project status

This repository is a work in progress. Topics, practical examples, detections, and playbooks will be added and refined over time. Contributions, corrections, and responsible knowledge sharing are welcome.

---

**Focus:** AI Security | LLM Security | Blue Teaming | Detection Engineering | Threat Hunting | Incident Response
