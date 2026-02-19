# 🌐 TWS Agent Types & Architecture

<div class="section-banner">
  <span class="banner-icon">🏗️</span>
  <span class="banner-text">Understanding the different agent types is fundamental to TWS. Know what each one does, when to use it, and how they communicate — this is core interview material.</span>
</div>

---

## 🏛️ The Big Picture — How TWS Is Organized

TWS uses a hierarchical network of workstations. Not all workstations are equal — they have different roles and capabilities.

```mermaid
graph TD
    MDM["🧠 Master Domain Manager\n(MDM)\nGenerates Symphony · Runs JnextPlan"]

    MDM --> DM1["📡 Domain Manager\nDomain 1"]
    MDM --> DM2["📡 Domain Manager\nDomain 2"]
    MDM --> BDM["🛡️ Backup DM"]

    DM1 --> FTA1["💪 FTA-1"]
    DM1 --> FTA2["💪 FTA-2"]
    DM1 --> SA1["⚡ S-Agent"]

    DM2 --> FTA3["💪 FTA-3"]
    DM2 --> DA1["🚀 Dynamic Agent"]
    DM2 --> XA1["🔌 X-Agent\n(SAP)"]

    style MDM fill:#dbeafe,stroke:#3b82f6,stroke-width:2px,color:#1e293b
    style DM1 fill:#d1fae5,stroke:#10b981,stroke-width:2px,color:#1e293b
    style DM2 fill:#d1fae5,stroke:#10b981,stroke-width:2px,color:#1e293b
    style BDM fill:#fef3c7,stroke:#f59e0b,stroke-width:2px,color:#1e293b
    style FTA1 fill:#fef9c3,stroke:#eab308,color:#1e293b
    style FTA2 fill:#fef9c3,stroke:#eab308,color:#1e293b
    style FTA3 fill:#fef9c3,stroke:#eab308,color:#1e293b
    style SA1 fill:#fee2e2,stroke:#ef4444,color:#1e293b
    style DA1 fill:#ede9fe,stroke:#8b5cf6,color:#1e293b
    style XA1 fill:#f1f5f9,stroke:#64748b,color:#1e293b
```

---

## 📋 Agent Types at a Glance

| Type | Code | Offline Capable | Symphony Copy | Key Feature |
|------|------|:-:|:-:|-------------|
| **Master Domain Manager** | M | ✅ | ✅ (source) | Generates the production plan |
| **Domain Manager** | D | ✅ | ✅ | Manages agents in its domain |
| **Backup Domain Manager** | D | ✅ | ✅ | Takes over if DM fails |
| **Fault-Tolerant Agent** | T | ✅ | ✅ (local copy) | Runs jobs independently even when disconnected |
| **Standard Agent** | S | ❌ | ❌ | Requires constant connection to DM |
| **Dynamic Agent** | — | ❌ | ❌ | Connects via Broker, modern plug-in support |
| **Extended Agent** | X | ❌ | ❌ | Extends scheduling to 3rd-party systems |

> In `showcpus` output, the **CPUS** column shows: `MASTER`, `MANAGER`, `FTA`, `S-AGENT`, `X-AGENT`, `AGENT`, `POOL`, or `D-POOL`.

---

## 🔵 Master Domain Manager (MDM)

The MDM is the **central brain** of the entire TWS network.

<div class="tip-card">
  <div class="tip-header">🧠 What It Does</div>
  <div class="tip-body">
    <ul>
      <li><strong>Generates the production plan</strong> — runs <code>JnextPlan</code> to create the Symphony file</li>
      <li><strong>Distributes the Symphony file</strong> to all Domain Managers and agents at the start of each production period</li>
      <li><strong>Central database</strong> — stores all job definitions, schedules, calendars, and user objects (via Composer)</li>
      <li><strong>Top of the hierarchy</strong> — can link, start, and stop any workstation in the network</li>
    </ul>
  </div>
</div>

**Key commands from MDM:**
```bash
conman switchmgr DOMAIN;BDM      # Switch DM to the backup
conman link <any_workstation>     # Can link any agent in any domain
conman sc @                       # See all workstations
```

> There is always **exactly one** active MDM in a TWS network.

---

## 🟢 Domain Manager (DM)

A Domain Manager manages a group of agents within its **domain**.

<div class="tip-card">
  <div class="tip-header">📡 What It Does</div>
  <div class="tip-body">
    <ul>
      <li><strong>Relays commands</strong> between the MDM and the agents in its domain</li>
      <li><strong>Stores a copy of the Symphony file</strong> for its domain</li>
      <li><strong>Can link and manage</strong> all agents within its own domain</li>
      <li><strong>Cascading architecture:</strong> MDM → DM → Agent (commands flow downward)</li>
    </ul>
  </div>
</div>

**Backup Domain Manager (BDM):**
- A designated FTA with `full-status` and `resolve-dependencies` set
- Takes over if the primary DM fails (via `switchmgr`)
- The old DM becomes an FTA after the switch
- Running `JnextPlan` on the old DM automatically reclaims the DM role

---

## 🟡 Fault-Tolerant Agent (FTA)

The FTA is the **workhorse** of TWS — the most common agent type in production.

<div class="tip-card">
  <div class="tip-header">💪 What Makes It Fault-Tolerant</div>
  <div class="tip-body">
    <ul>
      <li><strong>Keeps a local copy of the Symphony file</strong> — so it knows what jobs to run</li>
      <li><strong>Continues running jobs</strong> even when disconnected from its Domain Manager</li>
      <li><strong>Queues status updates</strong> — when reconnected, it sends all queued messages back to the DM</li>
      <li><strong>Runs its own batchman, jobman, and mailman</strong> processes independently</li>
      <li><strong>Can host Extended Agents</strong> (acts as the "host" workstation for XA definitions)</li>
    </ul>
  </div>
</div>

**Healthy FTA state flags:** `L T I J`

| Flag | Meaning |
|------|---------|
| L | Linked to DM |
| T | TCP/IP connection (directly linked to this DM) |
| I | Jobman/agent correctly initialized |
| J | Jobman is running |

**If an FTA is unlinked:**
```bash
conman link <FTA_name>           # Re-establish connection
conman start <FTA_name>          # Start batchman/jobman/mailman
conman sbd '<FTA>#"hostname";logon=<user>;alias=test'  # Test with ad-hoc job
```

**Recovering a corrupt Symphony on an FTA:**
```bash
conman resetFTA <cpu>
```

> ⚠️ `resetFTA` causes loss of queued events, job status, and mailbox messages. Jobs that were in those queues will be rerun.

**When the FTA can't be fixed remotely:**
1. SSH to the FTA server
2. Remove the Symphony and Sinfonia files:
   ```bash
   rm Symphony Sinfonia
   ```
3. Restart TWS locally:
   ```bash
   conman
   stop;wait
   shut;wait
   ./StartUp
   ```
4. Then from the DM: `link` → `start`

---

## 🔴 Standard Agent (S-Agent)

The Standard Agent is the **simplest** agent type — and the least resilient.

<div class="tip-card">
  <div class="tip-header">⚠️ Important Limitations</div>
  <div class="tip-body">
    <ul>
      <li><strong>No local Symphony copy</strong> — completely dependent on its DM</li>
      <li><strong>Cannot run jobs when disconnected</strong> — if the link goes down, jobs stop</li>
      <li><strong>No local batchman</strong> — the DM's batchman manages job scheduling for this agent</li>
      <li><strong>Simpler to set up</strong> — less overhead, fewer resources needed</li>
      <li><strong>Suitable for</strong> non-critical workloads where continuous connectivity is guaranteed</li>
    </ul>
  </div>
</div>

**FTA vs. Standard — The Key Difference:**

| Feature | FTA | Standard Agent |
|---------|-----|----------------|
| Local Symphony file | ✅ Yes | ❌ No |
| Runs without DM | ✅ Yes — continues with local plan | ❌ No — jobs stop |
| Own batchman | ✅ Yes | ❌ No (DM manages) |
| Status queuing | ✅ Queues until reconnected | ❌ Lost if disconnected |
| Complexity | Higher | Lower |
| Type code | T | S |

> 🎤 **Interview tip:** "The main difference is fault tolerance. An FTA keeps a local copy of the Symphony file and can continue running jobs independently if the connection to the DM is lost. A Standard Agent depends entirely on the DM — if the link drops, it can't process jobs."

---

## 🟣 Dynamic Agent (DA)

Dynamic Agents are the **modern, flexible** agent type — IBM's recommended approach for new deployments.

<div class="tip-card">
  <div class="tip-header">🚀 Key Features</div>
  <div class="tip-body">
    <ul>
      <li><strong>Connects via a Broker</strong> instead of direct Symphony distribution</li>
      <li><strong>No local Symphony file</strong> — receives jobs on-demand from the Broker</li>
      <li><strong>Advanced job types</strong> — supports modern plug-ins (file transfer, database, REST API, cloud)</li>
      <li><strong>Dynamic scheduling</strong> — automatic resource matching and load balancing</li>
      <li><strong>Agent pools</strong> — group DAs with similar capabilities; if one goes down, jobs shift to another</li>
      <li><strong>Simpler deployment</strong> — lighter footprint than FTAs</li>
    </ul>
  </div>
</div>

**Start / stop dynamic agent:**
```bash
./StartupLwa                     # Start the dynamic agent (LWA = Lightweight Agent)
./ShutdownLwa                    # Stop the dynamic agent
```

**Dynamic Agent Pools:**

| Pool Type | Description |
|-----------|-------------|
| **Pool** | Named group of DAs with similar capabilities. Jobs assigned to the pool run on any available member. |
| **Dynamic Pool** | Automatically updated with qualified DAs as they register. |

> In `showcpus`, pools show as `POOL` or `D-POOL` in the CPUS column.

**FTA vs. Dynamic Agent:**

| Feature | FTA | Dynamic Agent |
|---------|-----|---------------|
| Connection | Direct to DM | Via Broker |
| Symphony file | Local copy | None (on-demand) |
| Offline jobs | ✅ Yes | ❌ No |
| Plug-in support | Basic | Advanced (file transfer, REST, DB, cloud) |
| Load balancing | Manual | Automatic (via pools) |
| Startup command | `./StartUp` | `./StartupLwa` |
| Recommended for | Legacy/critical jobs needing offline resilience | New deployments, dynamic workloads |

---

## ⚫ Extended Agent (XA / X-Agent)

Extended Agents let TWS **schedule jobs on systems that don't have a native TWS agent**.

<div class="tip-card">
  <div class="tip-header">🔌 How It Works</div>
  <div class="tip-body">
    <ul>
      <li><strong>Not a software agent</strong> — it's a definition that lives on a "host" workstation (usually an FTA)</li>
      <li><strong>Uses access methods</strong> — custom plug-ins that know how to talk to the external system</li>
      <li><strong>Extends TWS reach</strong> to SAP, PeopleSoft, Oracle, z/OS, and other platforms</li>
      <li><strong>Jobs run via the host</strong> — the FTA launches the access method, which communicates with the external system</li>
    </ul>
  </div>
</div>

**CPU state flags for XA:**

| Flag | Meaning |
|------|---------|
| X | Linked as extended agent |
| H | Linked through host workstation |

**WAIT job state:** Only extended agents can show the `WAIT` state — meaning the job is in a wait state specific to the external system.

**Common use cases for Extended Agents:**
- SAP job scheduling
- PeopleSoft process scheduler integration
- IBM Tivoli Storage Manager (TSM) backup scheduling
- z/OS mainframe job scheduling
- Oracle database jobs

---

## 🖥️ Dynamic Workload Console (DWC)

The DWC is the **web-based graphical interface** for managing and monitoring the entire TWS environment. Think of it as the "control tower" — it connects to the MDM and lets you do everything you'd do in conman, but through a browser.

<div class="tip-card">
  <div class="tip-header">🌐 What DWC Provides</div>
  <div class="tip-body">
    <ul>
      <li><strong>Workload Monitoring</strong> — graphical dashboards showing all jobs, schedules, and workstations in real-time</li>
      <li><strong>Workload Designer</strong> — create and modify jobs, job streams, calendars, and event rules through a visual editor</li>
      <li><strong>Plan Management</strong> — view the current production plan, submit ad-hoc jobs, release dependencies</li>
      <li><strong>REST APIs</strong> — integrate TWS with external applications, automation tools, and CI/CD pipelines</li>
      <li><strong>Mobile Access</strong> — monitor workloads from a mobile device</li>
      <li><strong>Version Control</strong> — compare and restore previous versions of scheduling objects</li>
      <li><strong>Multi-engine Support</strong> — manage both distributed (IWS) and mainframe (z/OS) scheduling from one console</li>
    </ul>
  </div>
</div>

**Key facts for interviews:**

| Detail | Answer |
|--------|--------|
| What is DWC? | Web-based GUI for managing TWS |
| What runs it? | WebSphere Application Server Liberty |
| Where to access? | `https://<DWC_host>:9443/tdwc` (default) |
| Can it replace conman? | Yes for most tasks — monitoring, submit, rerun, release, hold |
| Does it replace Composer? | Partially — the Workload Designer handles job/schedule definitions |
| Can it manage multiple engines? | Yes — both distributed IWS and z/OS engines |
| Does it support REST APIs? | Yes — for automation and external integration |
| Deployment options | On-prem, Docker, or Kubernetes/OpenShift |

**Common DWC navigation paths (interview reference):**

| Task | DWC Path |
|------|----------|
| Monitor all jobs | Monitoring → Workload Monitoring → Monitor Workload |
| View job log (stdlist) | Select job → Job Log |
| Rerun a failed job | Select job → More Actions → Rerun |
| Submit an ad-hoc job | Monitoring → Submit → Submit Job |
| View workstation status | Monitoring → Workload Monitoring → Monitor Workstations |
| Create a new job | Workload Designer → Design → New → Job Definition |
| Switch MDM | Select MDM workstation → More Actions → Become Master Domain Manager |
| Run JnextPlan | Monitoring → Plan Management → Generate Plan |

> 🎤 **Interview tip:** "The Dynamic Workload Console is the web-based management interface for TWS. It runs on WebSphere Liberty and provides graphical monitoring, a workload designer for creating jobs and schedules, and REST APIs for automation. It can manage both distributed and mainframe scheduling engines from a single console."

---

## 🗺️ How They All Connect — Communication Flow

```mermaid
graph TD
    DWC["🖥️ DWC\nWeb Console"]
    MDM2["🧠 MDM\nSymphony · Composer DB · Broker"]

    DWC -.->|"HTTPS / REST"| MDM2

    MDM2 -->|"mailman\nmessages"| DM_A["📡 Domain Manager A"]
    MDM2 -->|"mailman\nmessages"| DM_B["📡 Domain Manager B"]
    MDM2 -->|"Broker"| DDM["🌐 Dynamic Domain Manager"]

    DM_A --> FTA_A1["💪 FTA"]
    DM_A --> FTA_A2["💪 FTA"]
    DM_A --> SA_A["⚡ S-Agent"]

    DM_B --> FTA_B["💪 FTA"]

    DDM --> DA_1["🚀 DA"]
    DDM --> DA_2["🚀 DA"]
    DDM --> POOL["🔄 Agent Pool"]

    FTA_A1 --> XA_SAP["🔌 XA — SAP"]
    FTA_B --> XA_TSM["🔌 XA — TSM"]

    style DWC fill:#ecfeff,stroke:#06b6d4,stroke-width:2px,color:#1e293b
    style MDM2 fill:#dbeafe,stroke:#3b82f6,stroke-width:2px,color:#1e293b
    style DM_A fill:#d1fae5,stroke:#10b981,stroke-width:2px,color:#1e293b
    style DM_B fill:#d1fae5,stroke:#10b981,stroke-width:2px,color:#1e293b
    style DDM fill:#e0e7ff,stroke:#6366f1,stroke-width:2px,color:#1e293b
    style FTA_A1 fill:#fef9c3,stroke:#eab308,color:#1e293b
    style FTA_A2 fill:#fef9c3,stroke:#eab308,color:#1e293b
    style FTA_B fill:#fef9c3,stroke:#eab308,color:#1e293b
    style SA_A fill:#fee2e2,stroke:#ef4444,color:#1e293b
    style DA_1 fill:#ede9fe,stroke:#8b5cf6,color:#1e293b
    style DA_2 fill:#ede9fe,stroke:#8b5cf6,color:#1e293b
    style POOL fill:#ede9fe,stroke:#8b5cf6,stroke-dasharray:5 5,color:#1e293b
    style XA_SAP fill:#f1f5f9,stroke:#64748b,color:#1e293b
    style XA_TSM fill:#f1f5f9,stroke:#64748b,color:#1e293b
```

**Message flow:**
1. **MDM → DM → Agent** — commands cascade downward via mailman
2. **Agent → DM → MDM** — job status reports flow upward
3. **Dynamic Agent → Broker** — connects directly for job instructions
4. **XA → Host FTA → DM** — extended agent communicates through its host
5. **DWC → MDM** — web console connects via HTTPS/REST API

---

## 🎤 How to Explain This in an Interview

<details class="scenario-step">
  <summary>📋 "What types of agents does TWS have?"</summary>
  <div class="step-content">
    <div class="model-answer">
      "TWS has four main agent types. <strong>Fault-Tolerant Agents</strong> are the most common — they keep a local copy of the Symphony file and can continue running jobs even when disconnected from the Domain Manager. <strong>Standard Agents</strong> are simpler but fully dependent on the DM — if the link goes down, they can't run jobs. <strong>Dynamic Agents</strong> are the modern approach — they connect via a Broker, support advanced plug-ins and automatic load balancing through agent pools. And <strong>Extended Agents</strong> aren't actually software agents — they're definitions that let TWS schedule jobs on external systems like SAP or z/OS through access methods running on a host FTA."
    </div>
  </div>
</details>

<details class="scenario-step">
  <summary>📋 "When would you choose one agent type over another?"</summary>
  <div class="step-content">
    <div class="model-answer">
      "For critical production batch that <em>must</em> continue even during network outages, I'd use an <strong>FTA</strong>. For new deployments where we need advanced job types, REST API calls, or automatic load balancing across servers, I'd use <strong>Dynamic Agents</strong>. Standard Agents are rarely used now — they're only appropriate for non-critical workloads on a very stable network. Extended Agents are specialized — used only when we need to schedule jobs on systems that don't have a native TWS agent, like SAP."
    </div>
  </div>
</details>

---

## ⚡ Quick Reference

| Question | Answer |
|----------|--------|
| Which agent keeps a local Symphony? | FTA |
| Which agent can't run jobs offline? | Standard Agent, Dynamic Agent |
| What connects Dynamic Agents? | Broker |
| What hosts an Extended Agent? | An FTA |
| What type code is an FTA? | T |
| What type code is a Standard Agent? | S |
| What type code is Master DM? | M |
| What starts a Dynamic Agent? | `./StartupLwa` |
| How to recover a corrupt FTA? | `conman resetFTA <cpu>` |
| How to switch DM to backup? | `conman switchmgr DOMAIN;BDM` |

---

<p style="text-align: center; color: #94a3b8; margin-top: 2rem; font-size: 0.85rem;">🌐 Understanding agent architecture is the backbone of every TWS interview question!</p>
