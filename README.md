<img width="1902" height="911" alt="Screenshot 2026-12-03 141421" src="https://github.com/user-attachments/assets/116f4ce1-53aa-47a8-8b01-3cc5833940e8" />
<img width="1917" height="912" alt="Screenshot 2026-12-03 141028" src="https://github.com/user-attachments/assets/71a7f2c9-c6aa-416e-b8a1-fd0572dc58cb" />
# AgentGuard 🛡️
### Self-Hosted Pre-Execution Security & Action Gateway for Autonomous AI Agents

[![Security: Pre-Execution](https://img.shields.io/badge/Security-Pre--Execution%20Gateway-0F172A.svg?style=flat-square&logo=shield)](https://github.com/)
[![Latency: < 2ms](https://img.shields.io/badge/Latency-%3C%202ms-10B981.svg?style=flat-square)](https://github.com/)
[![Ecosystem: n8n | Make | LLMs](https://img.shields.io/badge/Integrations-n8n%20%7C%20Make%20%7C%20OpenAI%20%7C%20Anthropic-0284C7.svg?style=flat-square)](https://github.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate.svg?style=flat-square)](LICENSE)

**AgentGuard** intercepts autonomous AI agent tool calls **before execution** to scrub sensitive PII, neutralize prompt injection attacks, and hold destructive or bulk actions (>50 records, high-risk financial transfers) for 1-click human verification.

---

## 📸 Platform Previews

### 1. Enterprise Widescreen Security Command Center
![AgentGuard Live Security Gateway](<img width="1902" height="911" alt="image" src="https://github.com/user-attachments/assets/2fb6e531-e13b-46cb-ad17-469cb31372fd" />
)

### 2. Multi-Tenant Super Admin Command Portal
![Super Admin Portal](<img width="1917" height="912" alt="image" src="https://github.com/user-attachments/assets/2e663b0f-df22-4f10-aeaa-f6705fc10774" />)



---

## ⚡ The Problem Solved

Modern AI agents orchestrated via **n8n, Make.com, or custom LLM frameworks** run autonomously with broad API access. Without pre-execution protection:
1. **Unvetted Bulk Exports**: A compromised agent can dump thousands of customer records from internal CRMs.
2. **PII Leakage**: Customer SSNs, credit card numbers, and banking details get piped directly into public model training logs.
3. **Indirect Prompt Injections**: Malicious instructions embedded in incoming emails, PDFs, or user inputs hijack agent execution paths.
4. **Unauthorized Financial Actions**: Autonomous tools execute unauthorized refunds or fund transfers without manager oversight.

**AgentGuard acts as an inline, zero-trust gateway** that inspects the deterministic payload *between* the agent's reasoning loop and the actual API execution.

---

## 🛡️ Core Capabilities

* **⚡ Ultra-Low Latency Pre-Execution Check (< 2ms)**: Inspects tool-call payloads inline without adding perceptible overhead to agent execution times.
* **🔒 Deterministic PII Scrubbing**: Automatically detects and redacts SSNs, credit card numbers, banking PINs, and sensitive credentials with high-entropy regex masking before data leaves your boundary.
* **🚫 Fast-Fail Prompt Injection Defense**: Evaluates incoming context and action payloads against heuristic jailbreak signatures, instantly blocking unauthorized privilege escalations.
* **✉️ 1-Click Human-in-the-Loop Quarantine**: Automatically intercepts high-impact actions (e.g., bulk exports over 50 records, refunds exceeding $100) and dispatches a 1-click OTP approval ticket to management.
* **🏢 Dynamic Multi-Tenant Isolation**: Supports dynamic tenant switching with isolated policy thresholds, API key discovery, and audit trails per organization.
* **🔌 Zero Code Changes Required**: Works as a drop-in proxy for modern workflow engines: **n8n, Make.com, OpenAI Assistants, Anthropic, and custom webhooks**.

---

## 🏗️ Architecture & Execution Flow

```mermaid
sequenceDiagram
    autonumber
    actor User as User / Inbound Webhook
    participant Agent as Autonomous Agent (n8n / Make / LLM)
    participant Guard as AgentGuard Pre-Execution Gateway
    actor Admin as Security Admin / Manager
    participant Target as External API (CRM / Database / Stripe)

    User->>Agent: Prompt / Trigger Event
    Agent->>Guard: Propose Tool Call Action (e.g. Bulk Export, Refund)
    
    rect rgb(240, 253, 244)
    Note over Guard: Real-Time Policy Inspection (< 2ms)
    Guard->>Guard: 1. Scan for Prompt Injections<br/>2. Redact & Mask PII<br/>3. Evaluate Threshold Rules
    end

    alt Malicious Injection Detected
        Guard-->>Agent: 403 FORBIDDEN: Injection signature neutralized
    else High-Risk Action (Threshold Exceeded)
        Guard->>Admin: Dispatch 1-Click OTP Approval Request
        Note over Guard: Action Quarantined (Held in Pending State)
        Admin-->>Guard: One-Click Authorization (Approve / Reject)
        Guard->>Target: Forward Authorized Action
        Target-->>Agent: Action Response Delivered
    else Safe Action Verified
        Guard->>Target: Forward Sanitized Tool Call
        Target-->>Agent: Action Response Delivered
    end
```

---

## ⚙️ Tech Stack & Implementation

- **Gateway Engine**: Node.js / PowerShell Core dynamic REST daemon with streaming event listeners.
- **Frontend Architecture**: Modern Glassmorphic dashboard built with Tailwind CSS, Lucide Icons, and responsive 1440px widescreen typography.
- **Security Scanners**: Fast-fail regex heuristics for PII identification (SSN, PCI-DSS tokens, API keys) and prompt injection neutralization.
- **Telemetry & Logging**: In-memory state tracking, audit trail generator, and per-tenant policy enforcement.

---

## 🚀 Quick Start (Running Locally)

### 1. Clone the Repository
```bash
git clone https://github.com/alaihanadeem/agentguard-security-gateway.git
cd agentguard-security-gateway
```

### 2. Start the Gateway Server
Run the lightweight backend daemon:
```powershell
powershell -ExecutionPolicy Bypass -File .\server.ps1
```

### 3. Open the Security Dashboard
Open your browser to:
- **Client Security Gateway**: `http://localhost:4000/index.html`
- **Super Admin Command Center**: `http://localhost:4000/admin.html`

---

## 📋 Security Policy Configuration Example

```json
{
  "tenant_id": "tenant-agents-3374",
  "master_shield": true,
  "policy": {
    "shield_mode": "active",
    "scan_outputs": true,
    "block_attacks": true,
    "mask_pii": true,
    "max_records": 50,
    "max_financial": 100,
    "alert_email": "security@yourdomain.com"
  }
}
```

---

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
