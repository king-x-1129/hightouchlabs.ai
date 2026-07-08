# HIGHTOUCH WEBSITE ARCHITECTURE
> **Primary Endpoint:** [hightouchlabs.ai](https://hightouchlabs.ai)  
> **Document Type:** Landing Page Content Architecture & Component Wireframe  
> **Classification:** Internal Design Directive — Build-Ready Specification  
> **Target Stack:** HTML5 / Vanilla JS / CSS3 (Obsidian Black · Titanium Silver · Cyber Cyan)

---

## 0. Design System Tokens

```css
/* ─── COLOR PALETTE ──────────────────────────────────── */
--obsidian-base:      #0B0C10;   /* Primary canvas / deep background */
--obsidian-surface:   #0F1117;   /* Elevated panels / card bodies */
--titanium-border:    #1F2833;   /* Structural grid lines / dividers */
--titanium-muted:     #45A29E;   /* Secondary labels / muted telemetry */
--titanium-text:      #C5C6C7;   /* Body copy / secondary type */
--cyan-primary:       #66FCF1;   /* Active telemetry / CTA accents */
--white-primary:      #E8EAED;   /* Headings / high-contrast type */
--status-green:       #00E676;   /* System online / health indicators */
--status-amber:       #FFB300;   /* Warning / degraded state */
--status-red:         #FF1744;   /* Critical / breach alert */

/* ─── TYPOGRAPHY ─────────────────────────────────────── */
--font-display:       'Neue Haas Grotesk', 'Inter', sans-serif;
--font-mono:          'JetBrains Mono', 'Fira Code', monospace;

/* ─── SIZING SCALE (rem) ─────────────────────────────── */
--text-xs:    0.72rem;
--text-sm:    0.875rem;
--text-base:  1rem;
--text-lg:    1.125rem;
--text-xl:    1.35rem;
--text-2xl:   1.75rem;
--text-3xl:   2.5rem;
--text-4xl:   3.5rem;
--text-hero:  5.5rem;

/* ─── SPACING & BORDER RADIUS ───────────────────────── */
--radius-card:   6px;
--radius-badge:  3px;
--gap-grid:      1.5rem;
--section-pad:   6rem 8rem;
```

---

## 1. Site Information Architecture (IA Map)

```mermaid
graph TD
    LANDING["🌐 hightouchlabs.ai (Root)"]

    LANDING --> HERO["§1 · HERO SECTION"]
    LANDING --> STATS["§2 · OPERATIONAL STATUS RIBBON"]
    LANDING --> GBUS["§3 · GBU GRID CARDS (4-Col)"]
    LANDING --> CONSOLE["§4 · INTERACTIVE CONSOLE BLOCK"]
    LANDING --> COMPLIANCE["§5 · COMPLIANCE & CERTIFICATION STRIP"]
    LANDING --> PARTNERS["§6 · GLOBAL OPERATIONS MAP"]
    LANDING --> FORM["§7 · SECURE OPERATIONS BRIEFING INGESTION"]
    LANDING --> FOOTER["§8 · FOOTER (Cryptographic Seal + Legal Nav)"]
```

---

## 2. §1 · HERO SECTION

### Visual Layout Wireframe
```
┌─────────────────────────────────────────────────────────────────────┐
│  [NAVBAR]  HIGH TOUCH                    [hubs] [GBUs] [SOC Audit] [Ingestion →]  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│         ████████████████████████████████████████████               │
│         ██                                          ██              │
│         ██   PRECISION ENGINEERING.                 ██              │
│         ██   HARDENED SECURITY.                     ██              │
│         ██   ABSOLUTE PERFORMANCE.                  ██              │
│         ██                                          ██              │
│         █████████████████████████████████████████████              │
│                                                                     │
│     Defense-grade systems integration for entities where            │
│     failure is not an option. Deployed from Zurich and             │
│     Singapore. 99.999% infrastructure SLA guaranteed.              │
│                                                                     │
│     [ REQUEST ENTERPRISE BRIEFING → ]   [ VIEW GBU FRAMEWORK ]     │
│                                                                     │
│  ┌──────────────────── LIVE TELEMETRY CONSOLE ───────────────────┐  │
│  │  > SYS::HIGHTOUCH-NOC-01  [ONLINE] ████████████░░░░░  78% CPU │  │
│  │  > PING ZURICH-HUB    ... 12ms   [●] OPERATIONAL              │  │
│  │  > PING SINGAPORE-HUB ... 18ms   [●] OPERATIONAL              │  │
│  │  > ADVERSARIAL-SCAN :: EMULATION-MODE-STANDBY                 │  │
│  │  > TLS-LAYER: v1.3   CIPHER: AES-256-GCM   STATUS: HARDENED   │  │
│  │  > AGENTIC-PIPELINE: 847 TASKS/MIN  QUEUE-DEPTH: 0            │  │
│  │  > UPTIME: 99.9994%  INCIDENT-COUNT[30D]: 0                   │  │
│  │  _  [ SYSTEM NOMINAL — AWAITING ENGAGEMENT VECTOR ]_          │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### Component Specification: Hero Telemetry Console

```html
<!-- HERO TELEMETRY CONSOLE — Component ID: htl-console-hero -->
<div class="htl-console" id="htl-console-hero" role="region" aria-label="Live System Telemetry">
  <div class="console-header">
    <span class="console-dot red"></span>
    <span class="console-dot amber"></span>
    <span class="console-dot green"></span>
    <span class="console-title">SYS::HIGHTOUCH-NOC-01 · hightouchlabs.ai</span>
    <span class="console-status-badge">LIVE</span>
  </div>
  <div class="console-body" id="console-stream">
    <!-- Lines injected via JS interval — see §4 for full implementation -->
    <p class="line"><span class="prompt">&gt;</span> <span class="cyan">PING</span> ZURICH-HUB ... <span class="metric">12ms</span> <span class="badge-online">● OPERATIONAL</span></p>
    <p class="line"><span class="prompt">&gt;</span> <span class="cyan">PING</span> SINGAPORE-HUB ... <span class="metric">18ms</span> <span class="badge-online">● OPERATIONAL</span></p>
    <p class="line"><span class="prompt">&gt;</span> TLS-LAYER: <span class="metric">v1.3</span>  CIPHER: <span class="metric">AES-256-GCM</span>  STATUS: <span class="cyan">HARDENED</span></p>
    <p class="line"><span class="prompt">&gt;</span> AGENTIC-PIPELINE: <span class="metric">847 TASKS/MIN</span>  QUEUE-DEPTH: <span class="cyan">0</span></p>
    <p class="line"><span class="prompt">&gt;</span> UPTIME[30D]: <span class="metric">99.9994%</span>  INCIDENTS: <span class="cyan">0</span></p>
    <p class="line cursor">_</p>
  </div>
</div>
```

### Copy Block
| Field | Content |
| :--- | :--- |
| **Primary H1** | `PRECISION ENGINEERING. HARDENED SECURITY. ABSOLUTE PERFORMANCE.` |
| **Sub-Headline** | Defense-grade systems integration for entities where failure is not an option. Deployed from Zurich and Singapore. 99.999% infrastructure SLA guaranteed. |
| **Primary CTA** | `REQUEST ENTERPRISE BRIEFING →` (links to §7 form, `#htl-ingestion-form`) |
| **Secondary CTA** | `VIEW GBU FRAMEWORK` (soft-scroll to §3) |

---

## 3. §2 · OPERATIONAL STATUS RIBBON

A fixed-position horizontal ticker immediately below the navbar displaying live operational metrics.

```
┌──────────────────────────────────────────────────────────────────────┐
│ ● ZURICH-HUB ONLINE   ● SINGAPORE-HUB ONLINE   SOC2✓  ISO27001✓    │
│ UPTIME: 99.9994%  │  ACTIVE ENGAGEMENTS: 14  │  THREAT LEVEL: LOW   │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 4. §3 · GLOBAL BUSINESS UNIT GRID CARDS (4-Column)

### Layout Wireframe
```
┌──────────────┬──────────────┬──────────────┬──────────────┐
│   GBU · I    │   GBU · II   │   GBU · III  │   GBU · IV   │
│              │              │              │              │
│  [DX ICON]   │  [AI ICON]   │  [SHIELD]    │  [CHIP]      │
│              │              │              │              │
│ Bespoke      │ Agentic AI   │ Adversarial  │ Firmware     │
│ Software     │ Ecosystems & │ Emulation &  │ Diagnostics, │
│ Architecture │ Business     │ Zero-Trust   │ Forensics &  │
│ & DX Systems │ Hyper-Auto   │ Architecture │ HW Eng. Labs │
│              │              │              │              │
│ ─────────── │ ─────────── │ ─────────── │ ─────────── │
│ • µSVC mesh  │ • LLMOps     │ • APT sim    │ • Chip-off   │
│ • GraphQL    │ • RAG pipln  │ • ZTNA impl  │   forensics  │
│ • <60ms TTI  │ • 40-70% OpEx│ • IAM mgmt   │ • NV storage │
│              │   reduction  │              │   recovery   │
│ [ SCOPE → ]  │ [ SCOPE → ]  │ [ SCOPE → ]  │ [ SCOPE → ]  │
└──────────────┴──────────────┴──────────────┴──────────────┘
```

### Card Specifications (Dense Technical Copy)

**GBU I — Bespoke Software Architecture & Digital Experience (DX) Systems**
```yaml
id: gbu-card-1
icon: "</>" # or SVG symbol
headline: "Bespoke Software Architecture & DX Systems"
tagline: "Resilient. Sub-60ms. Multi-tenant. Zero-downtime by design."
bullets:
  - "Reactive microservices architecture: Go, Rust, TypeScript"
  - "Global GraphQL mesh + WebSockets, sub-millisecond edge routing"
  - "High-density NOC-grade DX interfaces: obsidian black / cyan telemetry grids"
  - "End-to-end CI/CD pipelines with zero-downtime blue/green deployments"
cta: "Scope DX Architecture →"
accent_color: "#66FCF1"
```

**GBU II — Agentic AI Ecosystems & Business Process Hyper-Automation**
```yaml
id: gbu-card-2
icon: "⬡" # or SVG hex symbol
headline: "Agentic AI Ecosystems & Hyper-Automation"
tagline: "Orchestrator-worker autonomy. 40–70% OpEx reduction. Guaranteed."
bullets:
  - "Multi-agent coordination: orchestrator + sub-agent worker mesh"
  - "LLMOps pipeline: RAG, pgvector, Pinecone — prompt-injection hardened"
  - "Predictive operations intelligence: supply chain + cluster utilization modeling"
  - "RPA integration with compliance audit automation and reporting loops"
cta: "Scope AI Pipeline →"
accent_color: "#66FCF1"
```

**GBU III — Adversarial Emulation, Zero-Trust Architecture & IAM**
```yaml
id: gbu-card-3
icon: "⬢" # or shield SVG
headline: "Adversarial Emulation & Zero-Trust Architecture"
tagline: "APT simulation. Micro-segmentation. Identity hardening. No gaps tolerated."
bullets:
  - "Full-spectrum red team ops: physical, network, application, supply chain"
  - "ZTNA design: SDP micro-segmentation across multi-cloud environments"
  - "Decentralized IAM: biometrics MFA, RBAC, JIT access provisioning"
  - "Compliance-mapped: NIST SP 800-53, ISO 27001, SOC 2 Type II"
cta: "Scope Perimeter Assessment →"
accent_color: "#66FCF1"
```

**GBU IV — Critical Firmware Diagnostics, Forensics Recovery & Cellular HW Labs**
```yaml
id: gbu-card-4
icon: "⬡" # or chip SVG
headline: "Firmware Diagnostics & Forensics Recovery Labs"
tagline: "Military-grade forensic standards. Corporate recovery assets. Zero data loss target."
bullets:
  - "Component-level diagnostics: baseband chips, RF front-ends, transceiver modules"
  - "Chip-off NV forensics: encrypted sector extraction from failed flash arrays"
  - "AOSP hardened custom builds + kernel-level hardening for secure comms"
  - "Legal chain-of-custody forensics for judicial or corporate data recovery"
cta: "Scope Forensics Lab →"
accent_color: "#66FCF1"
```

---

## 5. §4 · INTERACTIVE CONSOLE BLOCK (Full-Width)

### Visual Layout Wireframe
```
┌─────────────────────────────────────────────────────────────────────┐
│  ┌─── HIGHTOUCH GLOBAL NETWORK OPERATIONS CENTER ──────────────┐   │
│  │                                                              │   │
│  │   OPERATIONAL HUBS                                           │   │
│  │   ┌────────────────┐    ┌────────────────┐                  │   │
│  │   │ 🏢 ZURICH      │    │ 🌏 SINGAPORE   │                  │   │
│  │   │ ● ONLINE       │    │ ● ONLINE       │                  │   │
│  │   │ Latency: 12ms  │    │ Latency: 18ms  │                  │   │
│  │   │ Load: 34%      │    │ Load: 47%      │                  │   │
│  │   └────────────────┘    └────────────────┘                  │   │
│  │                                                              │   │
│  │   ACTIVE TELEMETRY STREAM                                    │   │
│  │   > [08:47:22] THREAT-SCAN ZURICH :: NO ANOMALY DETECTED     │   │
│  │   > [08:47:35] AGENTIC-TASK-847 :: COMPLETED IN 0.34s        │   │
│  │   > [08:47:41] TLS-HANDSHAKE SGP-NODE-03 :: AES-256 ✓        │   │
│  │   > [08:47:53] UPTIME-DAEMON :: 99.9994% [30D WINDOW]        │   │
│  │   > [08:48:01] ADVERSARIAL-SCAN :: STANDBY — AWAITING RoE    │   │
│  │   _                                                          │   │
│  │                                                              │   │
│  │   COMPLIANCE BADGE STRIP                                     │   │
│  │   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │   │
│  │   │ SOC 2    │  │ISO 27001 │  │ NIST     │  │  GDPR    │   │   │
│  │   │ TYPE II  │  │  :2022   │  │ 800-53   │  │ COMPLIANT│   │   │
│  │   │  ✓ CERT  │  │  ✓ CERT  │  │  ✓ IMPL  │  │  ✓ DPA   │   │   │
│  │   └──────────┘  └──────────┘  └──────────┘  └──────────┘   │   │
│  └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

### JavaScript Telemetry Stream Engine (Pseudocode Spec)
```javascript
// Component: ConsoleStreamEngine
// ID: htl-console-noc-main
// Behavior: Appends auto-generated telemetry lines every 2.5 seconds

const TELEMETRY_MESSAGES = [
  "[{TIME}] THREAT-SCAN ZURICH :: NO ANOMALY DETECTED",
  "[{TIME}] AGENTIC-TASK-{TASK_ID} :: COMPLETED IN {DURATION}s",
  "[{TIME}] TLS-HANDSHAKE SGP-NODE-{NODE} :: AES-256-GCM ✓",
  "[{TIME}] UPTIME-DAEMON :: 99.999{DIGIT}% [30D WINDOW]",
  "[{TIME}] ADVERSARIAL-SCAN :: STANDBY — AWAITING RoE PARAMETERS",
  "[{TIME}] IAM-DAEMON :: RBAC SNAPSHOT COMPLETE — 0 POLICY VIOLATIONS",
  "[{TIME}] FIRMWARE-LAB :: SECTOR RECOVERY PROGRESS 78% — CHAIN OF CUSTODY ✓",
];

function injectTelemetryLine(consoleEl, messageTemplate) {
  const line = document.createElement("p");
  line.className = "console-line animate-in";
  line.innerHTML = renderTemplate(messageTemplate, getCurrentTimestamp());
  consoleEl.appendChild(line);
  // Keep max 12 lines visible — trim oldest
  while (consoleEl.children.length > 12) {
    consoleEl.removeChild(consoleEl.firstChild);
  }
  consoleEl.scrollTop = consoleEl.scrollHeight;
}
```

### Compliance Badge Data Specifications
| Badge Label | Sub-Label | Status |
| :--- | :--- | :--- |
| **SOC 2 TYPE II** | Trust Services Criteria | ✓ CERTIFIED — CONTINUOUS AUDITING |
| **ISO/IEC 27001:2022** | Information Security MGMT | ✓ CERTIFIED — AUDITED ANNUALLY |
| **NIST SP 800-53** | Federal Systems Control | ✓ IMPLEMENTED — GOV/DEFENSE |
| **GDPR / DPA** | Data Processing Addendum | ✓ SCCs ACTIVE — CROSS-BORDER |

---

## 6. §5 · GLOBAL OPERATIONS TYPOGRAPHY STRIP

A minimal dark-mode strip presenting key operational numerics.

```
┌──────────────────────────────────────────────────────────────────────┐
│   99.999%          15 MIN         40–70%          2 LABS             │
│   SLA Uptime       Sev-1 Response OpEx Reduction  Forensic Labs      │
│   Guarantee        Protocol       via Agentic AI   Zurich · SG        │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 7. §6 · GLOBAL OPERATIONS MAP

A minimal dark SVG world map with animated node pulses at Zurich and Singapore.

### Spec
```yaml
component_id: htl-ops-map
type: SVG world map (dark base)
animations:
  - pulse_node: Zurich (lat: 47.3769, lon: 8.5417) — cyan pulse ring
  - pulse_node: Singapore (lat: 1.3521, lon: 103.8198) — cyan pulse ring
labels:
  - "EMEA HQ · Zurich, CH — Systems Integration & Cybersecurity"
  - "APAC OPS · Singapore — Firmware Labs & Hardware Forensics"
hover_behavior: Expand node card showing hub status, latency, active engagements
```

---

## 8. §7 · SECURE OPERATIONS BRIEFING INGESTION FORM

### Visual Wireframe
```
┌─────────────────────────────────────────────────────────────────────┐
│  ══════════════════════════════════════════════════════════════════  │
│           SECURE OPERATIONS BRIEFING INGESTION                      │
│  ══════════════════════════════════════════════════════════════════  │
│                                                                     │
│  Initiate an encrypted ingestion with HIGH TOUCH Principal          │
│  Systems Architects. All briefings are governed by NDA and          │
│  subject to the HIGH TOUCH MSA framework.                           │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ CORPORATE EMAIL *          [________________________]        │   │
│  │ COMPANY NAME *             [________________________]        │   │
│  │ CONTACT TITLE              [________________________]        │   │
│  │                                                             │   │
│  │ REQUIRED GBU DIVISION *    [ SELECT ▼ ]                     │   │
│  │   ○ GBU I  · Bespoke DX Architecture                        │   │
│  │   ○ GBU II · Agentic AI & Hyper-Automation                  │   │
│  │   ○ GBU III· Adversarial Emulation & Zero-Trust             │   │
│  │   ○ GBU IV · Firmware Forensics & Hardware Labs             │   │
│  │   ○ MULTI-GBU — Enterprise-wide engagement                  │   │
│  │                                                             │   │
│  │ TECHNICAL SCOPE PARAMETERS                                  │   │
│  │ [Describe current environment, primary pain-point,          │   │
│  │  technology stack, compliance constraints (500 char)]       │   │
│  │                                                             │   │
│  │ ENGAGEMENT MODEL PREFERENCE                                 │   │
│  │   □ Joint Venture / Co-Innovation Lab                       │   │
│  │   □ Managed Enterprise Services (SLA-Driven)                │   │
│  │   □ Tactical Taskforce Deployment (Emergency)               │   │
│  │                                                             │   │
│  │ ESTIMATED ANNUAL BUDGET RANGE *                             │   │
│  │   ○ $25K–$100K    ○ $100K–$500K    ○ $500K+  ○ Undisclosed  │   │
│  │                                                             │   │
│  │ [  SUBMIT INGESTION REQUEST — ENCRYPTED →  ]                │   │
│  │                                                             │   │
│  │ ⚡ All submissions encrypted via TLS 1.3 · AES-256-GCM.    │   │
│  │ 🔒 Governed by HIGH TOUCH MSA NDA covenants.               │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

### Form Field Schema
```json
{
  "form_id": "htl-ingestion-form",
  "action": "https://hightouchlabs.ai/api/v1/ingestion",
  "method": "POST",
  "encryption": "TLS 1.3 / AES-256-GCM",
  "fields": [
    { "id": "corporate_email",   "type": "email",    "label": "Corporate Email",         "required": true },
    { "id": "company_name",      "type": "text",     "label": "Company Name",            "required": true },
    { "id": "contact_title",     "type": "text",     "label": "Contact Title",           "required": false },
    { "id": "gbu_division",      "type": "select",   "label": "Required GBU Division",   "required": true,
      "options": ["GBU I · Bespoke DX", "GBU II · Agentic AI", "GBU III · Adversarial Emulation", "GBU IV · Firmware Forensics", "Multi-GBU"] },
    { "id": "technical_scope",   "type": "textarea", "label": "Technical Scope Parameters", "maxlength": 500, "required": true },
    { "id": "engagement_model",  "type": "checkbox", "label": "Engagement Model",        "required": false,
      "options": ["Joint Venture / Co-Innovation Lab", "Managed Enterprise Services", "Tactical Taskforce Deployment"] },
    { "id": "budget_range",      "type": "radio",    "label": "Estimated Budget Range",  "required": true,
      "options": ["$25K–$100K", "$100K–$500K", "$500K+", "Undisclosed"] }
  ]
}
```

---

## 9. §8 · FOOTER

### Layout Wireframe
```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  HIGH TOUCH                     GBU DIVISIONS                       │
│  hightouchlabs.ai               • GBU I · Bespoke DX               │
│  ops@hightouchlabs.ai           • GBU II · Agentic AI               │
│                                 • GBU III · Adversarial Emulation   │
│  GLOBAL OPERATIONS              • GBU IV · Firmware Forensics       │
│  • Zurich, Switzerland                                              │
│  • Singapore, APAC              LEGAL & COMPLIANCE                  │
│                                 • MSA / SLA Framework               │
│                                 • Privacy Policy (GDPR)             │
│                                 • Whistleblower Channel             │
│                                                                     │
│ ─────────────────────────────────────────────────────────────────  │
│  © HIGH TOUCH Labs Group · All Rights Reserved                      │
│  Precision Engineering. Hardened Security. Absolute Performance.    │
│  SHA-256: 8f9b23c4a1e5f6d7b8c9a0b1c2d3e4f5a6b7c8d9e0f1...         │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 10. Page-Level Performance & Technical Constraints

| Metric | Target | Method |
| :--- | :--- | :--- |
| **Time-to-Interactive (TTI)** | < 1.2 seconds | Inline critical CSS, deferred JS |
| **Cumulative Layout Shift (CLS)** | < 0.05 | Reserved aspect-ratio containers |
| **First Contentful Paint (FCP)** | < 0.8 seconds | Font preload, hero image lazy |
| **Console Animation CPU** | < 2% avg | requestAnimationFrame throttled |
| **Form Submission Latency** | < 300ms | Edge-function API endpoint |
| **Lighthouse Score** | > 95 (all categories) | SSG + CDN edge caching |

---

> **[ BUILD DIRECTIVE ]**  
> This document is the canonical source of truth for the `hightouchlabs.ai` landing page.  
> All component IDs prefixed `htl-` are binding references for DOM interaction and QA testing.  
> **Secure Ingestion:** `ops@hightouchlabs.ai` | **Primary Endpoint:** [hightouchlabs.ai](https://hightouchlabs.ai)
