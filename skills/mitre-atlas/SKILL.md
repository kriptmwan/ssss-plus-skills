---
name: mitre-atlas
description: MITRE ATLAS AI attack matrix reference for hunting AI/LLM apps and agents. Use to map a target's AI surface to tactics/techniques, pick test cases, and name findings in reports.
---

# MITRE ATLAS — AI Attack Reference

Source: https://atlas.mitre.org/ (saved 2026-12-13 at user direction).
ATLAS is the AI counterpart of ATT&CK: 16 tactics, ~150 techniques for attacks on AI systems, agents, and RAG pipelines. Use it as a checklist when a bounty/hunt target has an AI feature (chatbot, agent with tools, RAG, model API). Scope gate first: only test AI surfaces explicitly in scope; program rules on prompt injection / jailbreak / scanner use still bind.

## How to use in a hunt

1. Identify the AI surface: bare model API, chatbot, agent with tools, RAG over docs, multimodal input, fine-tuning/feedback loop.
2. Map surface to tactics below; pick 3-5 techniques with money/data impact (tool invocation, credential harvesting, exfiltration, cost harvesting) over content-policy jailbreaks (usually out of scope / no payout).
3. Prove impact manually with minimal requests; scanner output (garak etc.) is a lead, not a finding.
4. Name the ATLAS technique in the draft report; stop at draft, never auto-submit.

## Tactics and hunt-relevant techniques

- **Reconnaissance**: Search Open AI Vulnerability Analysis, Search Application Repositories, Gather RAG-Indexed Targets, Active Scanning.
- **Resource Development**: Acquire Public AI Artifacts, Publish Poisoned AI Artifacts, Publish Hallucinated Entities (package hallucination → supply chain), Replicate AI Model Behavior.
- **AI Attack Adaptation**: LLM Prompt Crafting, Retrieval Content Crafting, Craft Adversarial Data, Verify Attack.
- **Initial Access**: Prompt Infiltration via Public-Facing Application, Misconfigured or Publicly Exposed AI Services, Exploit Public-Facing Application, Crafted AI Assistant Links, Supply Chain Compromise.
- **AI Model Access**: AI Model Inference API Access, AI-Enabled Product or Service, Full AI Model Access.
- **Execution**: LLM Prompt Injection, AI Agent Tool Invocation, AI Agent Clickbait, Deploy AI Agent.
- **Persistence**: AI Agent Context Poisoning, AI Agent Tool Poisoning, RAG Poisoning, Training Data Poisoning, LLM Prompt Self-Replication, Modify AI Agent Configuration, Prompt Infiltration via Public-Facing Application.
- **Privilege Escalation**: LLM Jailbreak, AI Agent Tool Invocation, Escape to Host, Valid Accounts.
- **Defense Evasion**: LLM Prompt Obfuscation, LLM Jailbreak, False RAG Entry Injection, Manipulate User LLM Chat History, AI Targeted Cloaking, Corrupt AI Model Files to Impair Scanning.
- **Credential Access**: AI Agent Tool Credential Harvesting, Credentials from AI Agent Configuration, RAG Credential Harvesting, Unsecured Credentials.
- **Discovery**: Discover AI Agent Configuration, Discover AI Agent Runtime Capabilities, Discover LLM System Information, Discover AI Model Family/Ontology, Discover LLM Hallucinations.
- **Lateral Movement**: LLM Prompt Propagation, AI Agent Tool Invocation, Valid Accounts.
- **Collection**: Data from AI Services, Training Data Information from AI Models, Recover AI Model Internals, AI Artifact Collection.
- **Command and Control**: AI Agent, AI Service API, AI Artifact Repository.
- **Exfiltration**: Exfiltration via AI Agent Tool Invocation, Exfiltration via AI Inference API, Exfiltration via AI User Interface, LLM Response Rendering (markdown/image exfil).
- **Impact**: Cost Harvesting (token/compute abuse), Denial of AI Service, Data Destruction via AI Agent Tool Invocation, Erode AI Model/Dataset Integrity, AI Agent Response Biasing, Spamming AI System with Chaff Data.

## Kill-switch (do not report)

- Pure jailbreak / offensive content with no data, tool, or cost impact — almost always out of scope.
- System-prompt extraction alone unless program pays for it or it leaks secrets/keys.
- Hallucination/misinformation without a downstream action.
- Anything requiring privileged role, other users' accounts beyond approved test accounts, or breaking program rate limits.
- Scanner-only hits without manual proof of impact.

## Pairing

- garak (NVIDIA) probes map to ATLAS techniques; use for coverage, verify manually. Install pending PyPI access from VM.
- finding-handler skill for triage/report drafting; agent-fingerprint for staying within program rules.
