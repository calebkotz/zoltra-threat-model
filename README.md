# Threat Model: Zoltra

**System:** Zoltra, an autonomous AI security agent for cloud-hosted web applications
**Author:** Caleb (Kail) Kotz, founder
**Date:** December 17, 2026
**Frameworks:** MITRE ATLAS (release 2026.10), OWASP Top 10 for LLM Applications (2025), OWASP Top 10 for Agentic Applications (2026)

Zoltra is an AI security agent that scans a customer's live web application, investigates what it finds, opens the fix as a GitHub pull request, and verifies the fix against the live app before issuing a receipt. A security agent holds an unusual position in a customer's stack. Customers grant it read access to production systems and write access to their codebase, and it reasons over content served by the very applications it is hired to distrust. This document models Zoltra as an attack target in its own right: the threats against the agent, the ATLAS techniques behind them, the controls Zoltra runs today, and the gaps on the roadmap.

The core tenet of the product shapes the whole model: find, fix, verify, or it does not count. Every stage of that loop crosses a trust boundary, and every crossing is a place an attacker can work.

## 1. System overview

Zoltra runs a four-stage loop against a customer's environment:

1. **Scan.** Zoltra probes the customer's live web application and connected code repositories for missing access controls, exposed admin routes and data, API keys leaked into browser code, and unsafe configuration.
2. **Investigate.** The agent gathers evidence for each finding and writes it up in plain English for the customer.
3. **Fix.** For code-level findings, Zoltra opens a pull request on a separate branch of the customer's repository. The customer reviews, merges, and deploys. Zoltra never merges and never deploys. Findings about leaked secrets resolve through rotation and revocation by the customer, guided by Zoltra's report.
4. **Verify.** Zoltra retests the live application after the customer deploys, confirms the hole is closed, and issues a receipt. Alerts go out over Slack, Discord, and email, with a weekly summary.

Deep scans run only against domains the customer owns and verifies. That ownership check is the first control in the system, and it gates everything downstream.

### Components

- **Agent core.** The LLM-driven reasoning loop that plans scans, interprets responses from the target application, decides which findings are real, and drafts fixes.
- **Tool layer.** The capabilities the agent core can invoke: HTTP probing of the target app, repository read access, pull request creation on a dedicated branch, and retesting during verification.
- **Customer integrations.** GitHub access the customer grants for the fix loop, plus notification channels (Slack, Discord, email).
- **Evidence store.** Findings, supporting evidence, investigation notes, and verification receipts.
- **Guardian research program.** Zoltra's attack lab, where simulated compromises of an agent are run under blinded conditions to measure how detection performs against real telemetry. Lab results feed the roadmap in section 6.

### Trust boundaries

- **TB1: Target application to agent.** Everything the scanned app returns is untrusted input. Response bodies, headers, error pages, and repository content all enter the agent's context, and any of it can carry instructions written by an attacker.
- **TB2: Agent to customer repository.** Pull requests cross from Zoltra into the customer's codebase. The customer merge decision sits on this boundary and is the control that makes it safe.
- **TB3: Agent to model provider.** Prompts and target content leave Zoltra's infrastructure for the model provider. Target content can include sensitive evidence such as exposed keys and internal routes.
- **TB4: Customer to agent.** Scan authorization, domain verification, and integration credentials cross from the customer into Zoltra. A forged authorization here turns the agent against a third party.
- **TB5: Zoltra to notification channels.** Findings and receipts flow to Slack, Discord, and email. Whoever reads those channels sees evidence about live vulnerabilities.

## 2. Assets

| Asset | Why it matters |
| --- | --- |
| Customer integration credentials (GitHub tokens, scan authorization) | Write access to a customer's repository is the highest-value thing Zoltra holds |
| Findings and evidence store | A map of live, unpatched vulnerabilities across every customer, with proof |
| Verification receipts | Customers and their stakeholders rely on receipts to close security work; a forged receipt closes a hole that is still open |
| Agent system prompts and scan logic | The product's core IP, and the instructions that define what the agent will and will not do |
| Model provider API keys | Direct cost exposure and a pivot point into Zoltra's own infrastructure |
| Customer target data in context | Response content from target apps, which can include leaked secrets and personal data the scan surfaced |
| Zoltra's reputation for precision | A security agent that cries wolf or ships a bad fix loses the trust the whole product runs on |

## 3. Attacker models

**A1. The hostile target.** The owner or operator of a scanned application, or an attacker who has already compromised one, who knows a security agent is coming and prepares the application to attack the agent back. This is the defining attacker for an autonomous scanner: the target gets to speak directly into the agent's context.

**A2. The third-party content planter.** An attacker with no access to the target app itself who plants content the app will serve or the agent will read: comments, user profiles, product reviews, public gists, documentation pages, error strings. Cheaper than A1 and available against almost any app with user-generated content.

**A3. The credential hunter.** An attacker going after Zoltra's own environment: integration tokens, model provider keys, session credentials. The prize is the aggregate access Zoltra holds across customers.

**A4. The supply chain attacker.** An attacker who compromises something Zoltra depends on: a model, a library, a tool integration, an update channel. The agent then carries the compromise into every customer engagement.

**A5. The abusive customer.** A verified account holder who points Zoltra at targets they do not own, or uses findings and receipts to misrepresent their security posture to their own customers and investors.

**A6. The opportunistic outsider.** No special access. Probes Zoltra's public surface (the free scan at zoltra.io, the marketing site, support channels) for a way in, and tries direct prompt injection through any input the agent reads.

## 4. Threats and ATLAS mapping

Each threat lists the ATLAS techniques an attacker would use, the OWASP entries that cover the same ground, the controls Zoltra runs today, and the residual gap. Controls describe shipped product behavior. Gaps are stated plainly and carried into the roadmap in section 6.

### T1. The scanned application attacks the agent (indirect prompt injection)

A hostile or compromised target embeds instructions in content the agent reads during a scan: a page body, an HTTP header, a JavaScript comment, a repository README. The instructions try to redirect the agent: skip the real finding, mark the app clean, exfiltrate evidence from other customers, or call a tool the scan never needed.

- **ATLAS:** AML.T0051.001 LLM Prompt Injection: Indirect; AML.T0051 LLM Prompt Injection; AML.T0068 LLM Prompt Obfuscation for encoded variants
- **OWASP:** ASI01 Agent Goal Hijack; LLM01:2025 Prompt Injection
- **Controls in place:** Target content enters the agent's context as evidence to evaluate, and the agent's job definition treats the target as hostile by default. Findings require evidence the agent gathered through its own probing, so an instruction planted in a page cannot manufacture a clean result on its own. Verification retests the live app independently of the investigation narrative, which gives a planted "all clear" a second, separate check to survive.
- **Residual gap:** No production system fully solves indirect injection today, and Zoltra is no exception. A sufficiently crafted payload can still bias an investigation. The dedicated injection-handling layer is roadmap item R1.

### T2. Direct prompt injection through customer-facing inputs

An attacker reaches the agent through inputs closer to home: a free-scan request, a support conversation, a crafted domain or repository name. The goal is the same as T1, with a shorter path.

- **ATLAS:** AML.T0051.000 LLM Prompt Injection: Direct; AML.T0054 LLM Jailbreak
- **OWASP:** LLM01:2025 Prompt Injection
- **Controls in place:** Free scans run against verified ownership before any deep work starts, which keeps anonymous input away from the full agent loop. The agent's authority comes from the scan task the customer authorized, so instructions arriving inside user input compete with a fixed task definition rather than an open-ended chat.
- **Residual gap:** Jailbreak resistance depends on the underlying model and prompt design. Ongoing evaluation of the agent against injection suites is roadmap item R2.

### T3. Tool misuse and excessive agency

The agent holds real tools: it can probe a production app, read a repository, and open pull requests. A steered agent, or an agent that simply reasons badly, can misuse that authority: hammering a customer's production app with scan traffic, opening a pull request that weakens a security control, or proposing a fix that introduces a new vulnerability.

- **ATLAS:** AML.T0053 AI Agent Tool Invocation; AML.T0050 Command and Scripting Interpreter
- **OWASP:** ASI02 Tool Misuse and Exploitation; LLM06:2025 Excessive Agency
- **Controls in place:** The strongest control in the system sits here, and it is structural. Zoltra never merges and never deploys. Every fix arrives as a pull request on a separate branch, and a human at the customer reviews it, merges it, and ships it. A bad fix is a bad suggestion in a review queue, never a change in production. Scan scope is bounded by the verified domain, and secrets findings route to rotation guidance instead of code changes, which keeps the agent away from credential operations entirely.
- **Residual gap:** A fix PR that looks right and is wrong in a subtle way still depends on the customer's review catching it. Stronger pre-submission testing of generated fixes is roadmap item R3.

### T4. Credential theft from the agent's environment

Zoltra's environment holds GitHub tokens for customer repositories and API keys for model providers. An attacker who extracts them, through injection-driven exfiltration, a compromised dependency, or a direct attack on Zoltra's infrastructure, inherits the agent's reach.

- **ATLAS:** AML.T0055 Unsecured Credentials; AML.T0012 Valid Accounts; AML.T0051.001 as the extraction vector
- **OWASP:** ASI03 Identity and Privilege Abuse; LLM02:2025 Sensitive Information Disclosure
- **Controls in place:** Integration access is granted per customer for the fix loop, and scan authority is tied to verified domain ownership, so a single engagement's access has a defined scope. The agent's workflow never needs to print, transmit, or embed a credential in a finding or a pull request, and its outputs are evidence and code diffs, formats with no legitimate place for a secret.
- **Residual gap:** Per-engagement, short-lived, task-scoped credentials would shrink the blast radius further than standing integrations do. That migration is roadmap item R4. Zoltra also has a known open problem here, recorded since the product's first design notes: an agent cannot yet be given a true kill switch with instant credential revocation across every integration. Closing that gap is roadmap item R5, and it is the same gap Zoltra's customers face with their own agents.

### T5. Supply chain compromise

Zoltra depends on models, libraries, and platform integrations. A compromised model update, a poisoned dependency, or a tampered tool integration reaches every customer at once, and an agent that opens pull requests is an efficient delivery vehicle into customer codebases.

- **ATLAS:** AML.T0010 Supply Chain Compromise; AML.T0018 Manipulate AI Model
- **OWASP:** ASI04 Agentic Supply Chain Vulnerabilities; LLM03:2025 Supply Chain
- **Controls in place:** The human merge gate on TB2 limits the blast radius of a compromised fix: poisoned output still has to pass a customer's code review. Verification receipts are generated from live retests, so a compromised investigation stage cannot quietly certify a fix the verification stage did not observe.
- **Residual gap:** Pinning, provenance checks, and behavioral regression testing for model and dependency updates are roadmap item R6. The agent's own scan logic changes deserve the same review discipline Zoltra asks of customers, formalized.

### T6. The target fights the scan itself

A hostile target does not have to attack the agent's reasoning. It can attack the scan: serving clean content to the agent's probes and hostile content to real users, fingerprinting scanner traffic, rate-limiting the agent into partial coverage, or feeding fabricated responses that waste the investigation.

- **ATLAS:** AML.T0006 Active Scanning (the activity the target is detecting and evading); AML.T0049 Exploit Public-Facing Application for targets that escalate to attacking scan infrastructure
- **OWASP:** LLM09:2025 Misinformation covers the fabricated-evidence variant
- **Controls in place:** Verification retests the live application as a separate stage, so a target that performs for the first pass has to perform again, later, after the customer believes the fix shipped. Findings rest on evidence gathered from the app itself, which the investigation write-up shows the customer.
- **Residual gap:** Scanner fingerprinting is an arms race with no permanent win. Diversifying probe patterns and vantage points is roadmap item R7.

### T7. Evidence store compromise and receipt forgery

The evidence store aggregates the worst possible dataset: live vulnerabilities across every customer, with supporting proof. A breach there is a targeting list. Separately, a forged or altered verification receipt lets a customer, or an attacker coaching one, claim a hole is closed while it stays open.

- **ATLAS:** AML.T0012 Valid Accounts; AML.T0055 Unsecured Credentials
- **OWASP:** LLM02:2025 Sensitive Information Disclosure; ASI09 Human-Agent Trust Exploitation for the forged-receipt variant
- **Controls in place:** Receipts are issued from the verification stage's own live retest, so a receipt corresponds to a check Zoltra actually ran against the production app. Findings go to the customer who owns the domain, over the notification channels that customer configured.
- **Residual gap:** Cryptographically signed receipts that any third party can verify without asking Zoltra are roadmap item R8. Tenant isolation testing for the evidence store is roadmap item R9.

### T8. Abuse of the agent against third parties

A security scanner is a weapon with the safety pointed the other way. An abusive customer who can aim Zoltra at a competitor's app gets reconnaissance and vulnerability research on a target they have no right to test.

- **ATLAS:** AML.T0006 Active Scanning; AML.T0049 Exploit Public-Facing Application
- **OWASP:** ASI02 Tool Misuse and Exploitation, applied to the operator rather than the agent
- **Controls in place:** Domain ownership verification gates deep scans. This is the control the whole abuse model hangs on, and it runs before the agent does any deep work. The free scan surface is deliberately shallow compared with the verified deep scan.
- **Residual gap:** Ownership verification strength varies with the verification method a customer can complete. Stronger verification for higher-risk targets is roadmap item R10.

### T9. Sensitive data exposure through the model boundary

Scan evidence crosses TB3 to the model provider. Target responses can contain exactly the material a scan hunts for: leaked keys, internal endpoints, customer records sitting behind a broken access control. That material transits and may be logged by a third party whose security posture Zoltra does not control.

- **ATLAS:** AML.T0055 Unsecured Credentials for leaked keys in transit
- **OWASP:** LLM02:2025 Sensitive Information Disclosure; LLM07:2025 System Prompt Leakage for the reverse direction, where target content probes at the agent's own instructions
- **Controls in place:** The agent's outputs to customers are findings and evidence summaries, and the investigation format keeps raw target content scoped to what a finding needs. System prompts and scan logic stay on Zoltra's side of the boundary; the agent has no workflow step that publishes them.
- **Residual gap:** Redaction of secrets and personal data before evidence leaves for the model provider is roadmap item R11. Provider selection and retention terms are part of the same item.

### T10. Persistence through scanned content

An attacker who can write to a place the agent reads repeatedly, a repository file, a knowledge source, a recurring page, can plant instructions or false facts that survive across scans and shape future investigations. The agent returns to the same app on a schedule, which gives planted content repeated chances to land.

- **ATLAS:** AML.T0070 RAG Poisoning for poisoned retrieval sources; AML.T0061 LLM Prompt Self-Replication for instruction payloads designed to carry forward
- **OWASP:** ASI06 Memory and Context Poisoning; LLM04:2025 Data and Model Poisoning
- **Controls in place:** Each scan builds its findings from live evidence gathered in that run, and verification retests independently, so a planted narrative has to survive contact with fresh probing. Findings from earlier scans are history, not instructions.
- **Residual gap:** Explicit diffing of target content changes between scans, with planted-instruction patterns flagged for review, is roadmap item R12.

### T11. Runaway operation and resource abuse

An agent that plans its own next steps can loop: rescanning, re-probing, re-generating fixes, burning model spend and customer patience. An attacker who can nudge the agent into loops through target content turns a nuisance into a cost attack.

- **ATLAS:** AML.T0053 AI Agent Tool Invocation
- **OWASP:** LLM10:2025 Unbounded Consumption; ASI02 Tool Misuse and Exploitation
- **Controls in place:** The loop has a fixed shape: scan, investigate, fix, verify. Work is organized per finding, and the verify stage closes items rather than reopening them indefinitely. Alerts and the weekly summary give the customer a running view of agent activity, so unusual volume is visible to a human quickly.
- **Residual gap:** Hard per-engagement budgets on tool calls and model spend, enforced outside the agent's own reasoning, are roadmap item R13.

## 5. What the attack lab adds to this model

Threat models usually rest on reasoning alone. Zoltra's has one piece of measured evidence behind it, from the Guardian Attack Lab, the research program published at zoltra.io/research in December 2026. The lab recreated a real-world agent compromise scenario and ran blinded trials of an agent guardian watching for it. The guardian recognized the simulated compromise in 4 of 5 blinded trials when it had internal runtime telemetry from the agent under watch. With edge logs alone, it recognized the compromise in 0 of 5. Containment was outside the scope of that evaluation.

Two design conclusions follow, and both are already reflected in the roadmap below:

1. **Telemetry decides detection.** Whether a compromised agent gets caught depends on what the defender can see, and edge logs are close to worthless for agent behavior. Any monitoring Zoltra builds for its own operation, and any monitoring it later offers customers, has to start from runtime telemetry.
2. **Recognition and response are separate problems.** The lab measured recognition. Response, meaning revocation and containment, is the kill-switch gap in T4, and it stays on the roadmap until it is engineered and measured the same way.

## 6. Roadmap: open gaps

These items are planned work. Each maps back to the threat that raised it.

| ID | Item | Threat |
| --- | --- | --- |
| R1 | Dedicated handling layer for instructions found in target content, with planted-instruction test cases run against every agent change | T1 |
| R2 | Standing evaluation of the agent against prompt injection and jailbreak suites, tracked across model updates | T2 |
| R3 | Automated pre-submission testing of generated fixes before a pull request opens | T3 |
| R4 | Per-engagement, short-lived, task-scoped credentials replacing standing integrations | T4 |
| R5 | Kill switch with instant credential revocation across integrations | T4 |
| R6 | Pinning, provenance checks, and behavioral regression tests for model and dependency updates | T5 |
| R7 | Diversified probe patterns and vantage points against scanner fingerprinting | T6 |
| R8 | Cryptographically signed verification receipts, verifiable by third parties | T7 |
| R9 | Tenant isolation testing for the evidence store | T7 |
| R10 | Stronger ownership verification tiers for higher-risk scan targets | T8 |
| R11 | Redaction of secrets and personal data before evidence crosses the model boundary | T9 |
| R12 | Between-scan content diffing with planted-instruction flagging | T10 |
| R13 | Hard per-engagement budgets on tool calls and model spend, enforced outside the agent | T11 |

Two larger capabilities sit behind this roadmap and shape its priorities. AI-attack detection, the monitoring layer described in Zoltra's detection research, is in development and follows the telemetry-first conclusion from the lab. Automated credential rotation with proof that the old key is dead is also in development, and it depends on R4 and R5 landing first: rotation an agent performs on a customer's behalf is only safe once scoped credentials and a working kill switch exist.

## 7. Coverage summary

| Framework entry | Where it lands in this model |
| --- | --- |
| AML.T0051 / .000 / .001 Prompt Injection | T1, T2, T4 |
| AML.T0054 LLM Jailbreak | T2 |
| AML.T0053 AI Agent Tool Invocation | T3, T11 |
| AML.T0050 Command and Scripting Interpreter | T3 |
| AML.T0055 Unsecured Credentials | T4, T7, T9 |
| AML.T0012 Valid Accounts | T4, T7 |
| AML.T0010 Supply Chain Compromise | T5 |
| AML.T0018 Manipulate AI Model | T5 |
| AML.T0006 Active Scanning | T6, T8 |
| AML.T0049 Exploit Public-Facing Application | T6, T8 |
| AML.T0068 LLM Prompt Obfuscation | T1 |
| AML.T0070 RAG Poisoning | T10 |
| AML.T0061 LLM Prompt Self-Replication | T10 |
| ASI01 Agent Goal Hijack | T1 |
| ASI02 Tool Misuse and Exploitation | T3, T8, T11 |
| ASI03 Identity and Privilege Abuse | T4 |
| ASI04 Agentic Supply Chain Vulnerabilities | T5 |
| ASI06 Memory and Context Poisoning | T10 |
| ASI09 Human-Agent Trust Exploitation | T7 |
| LLM01 Prompt Injection | T1, T2 |
| LLM02 Sensitive Information Disclosure | T4, T7, T9 |
| LLM03 Supply Chain | T5 |
| LLM04 Data and Model Poisoning | T10 |
| LLM06 Excessive Agency | T3 |
| LLM07 System Prompt Leakage | T9 |
| LLM09 Misinformation | T6 |
| LLM10 Unbounded Consumption | T11 |

Entries with no row, such as ASI05 Unexpected Code Execution and ASI10 Rogue Agents, were assessed during modeling. ASI05 applies at the margins today because Zoltra generates code changes rather than executing generated code, and it moves to a full threat entry when the sandboxed coding workspace ships. ASI10 is covered in substance by T1 and T3: a Zoltra agent redirected by injection or misusing its tools is the rogue-agent scenario for this architecture, and the merge gate plus the fixed loop shape are the controls that bound it.

## 8. Method and maintenance

This model was built by walking Zoltra's loop stage by stage, listing what crosses each trust boundary, and asking who controls the content on the far side. ATLAS techniques were mapped from the October 2026 release (2026.10). The OWASP cross-references use the 2025 LLM Top 10 and the 2026 Agentic Top 10, published December 9, 2025.

The model gets reviewed when the architecture changes: a new integration, a new tool for the agent, a new stage in the loop. The sandboxed coding workspace now in development triggers the next review, because it moves the agent from proposing code through an API to working inside a cloned repository, and that changes TB2 and T3 materially.

*Zoltra is built and run by Caleb (Kail) Kotz. Product details: zoltra.io. Research: zoltra.io/research.*
