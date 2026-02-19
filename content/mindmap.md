# 🧠 TWS Mind Map & Memory Aids

<div class="section-banner">
  <span class="banner-icon">🎯</span>
  <span class="banner-text">Visual maps and memory tricks to help you remember key TWS concepts during your interview. Hover over nodes to explore!</span>
</div>

---

## 🏗️ TWS Architecture Hierarchy

How workstations are organized — from the Master down to individual agents.

<div class="arch-tree">
  <div class="arch-node mdm">👑 Master Domain Manager (MDM)</div>
  <div class="arch-connector"></div>
  <div class="arch-branch">
    <div class="arch-branch-item">
      <div class="arch-connector"></div>
      <div class="arch-node dm">🏢 Domain Manager (DM)</div>
      <div class="arch-connector"></div>
      <div class="arch-branch">
        <div class="arch-branch-item">
          <div class="arch-connector"></div>
          <div class="arch-node fta">💻 FTA Agent 1</div>
        </div>
        <div class="arch-branch-item">
          <div class="arch-connector"></div>
          <div class="arch-node fta">💻 FTA Agent 2</div>
        </div>
      </div>
    </div>
    <div class="arch-branch-item">
      <div class="arch-connector"></div>
      <div class="arch-node dm">🏢 Backup DM (BDM)</div>
      <div class="arch-connector"></div>
      <div class="arch-branch">
        <div class="arch-branch-item">
          <div class="arch-connector"></div>
          <div class="arch-node fta">💻 FTA Agent 3</div>
        </div>
        <div class="arch-branch-item">
          <div class="arch-connector"></div>
          <div class="arch-node fta">📡 X-Agent</div>
        </div>
      </div>
    </div>
  </div>
</div>

> **Interview tip:** MDM sits at the top and owns the master Symphony file. DMs manage their own domain of agents. BDMs can take over if the MDM fails using `switchmgr`.

---

## ⚙️ Process Flow — How TWS Works

When TWS starts up, these processes launch in sequence. Each has a specific role.

<div class="flow-row">
  <div class="flow-node highlight">🌐 netman</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node info">📬 mailman</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node warning">📋 batchman</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node success">🚀 jobman</div>
</div>

| Process | Role | Remember As |
|---------|------|-------------|
| **netman** | Network daemon — starts everything, listens for connections | "The Network Guard" |
| **mailman** | Routes messages between workstations | "The Postman" |
| **batchman** | Controls production — reads & updates the **Symphony** file | "The Conductor" 🎵 |
| **jobman** | Launches and tracks individual jobs | "The Worker" |
| **monman** | Event monitoring engine | "The Watchman" |
| **appservman** | Manages WebSphere Application Server | "The App Boss" |

### Startup vs Shutdown

<div class="flow-row">
  <div class="flow-node highlight">StartUp</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node">starts netman</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node info">conman start</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node">starts batchman + jobman + mailman</div>
</div>

<div class="flow-row">
  <div class="flow-node warning">conman stop</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node">stops batchman + jobman + mailman</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node danger">conman shut</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node">stops netman</div>
</div>

---

## 🔄 Job Lifecycle — State Machine

Every job goes through these states. The most common interview question: **"Explain the TWS job states."**

### Happy Path

<div class="flow-row">
  <div class="flow-node s-hold" style="background:#faf5ff;color:#7e22ce;border-color:rgba(168,85,247,0.2);">SCHED</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node s-hold" style="background:#faf5ff;color:#7e22ce;border-color:rgba(168,85,247,0.2);">HOLD</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node" style="background:#f0f9ff;color:#0369a1;border-color:rgba(14,165,233,0.2);">READY</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node" style="background:#eff6ff;color:#1e40af;border-color:rgba(59,130,246,0.2);">INTRO</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node" style="background:#fefce8;color:#a16207;border-color:rgba(234,179,8,0.25);">EXEC</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node" style="background:#f0fdf4;color:#166534;border-color:rgba(22,163,74,0.2);">SUCC ✅</div>
</div>

### All Possible States

<div class="state-grid">
  <div class="state-card s-other">
    <div class="state-name">SCHED</div>
    <div class="state-desc">Scheduled time hasn't arrived yet</div>
  </div>
  <div class="state-card s-hold">
    <div class="state-name">HOLD</div>
    <div class="state-desc">Waiting for dependencies to resolve</div>
  </div>
  <div class="state-card s-ready">
    <div class="state-name">READY</div>
    <div class="state-desc">All deps met, ready to launch</div>
  </div>
  <div class="state-card s-other">
    <div class="state-name">INTRO</div>
    <div class="state-desc">Being introduced to system for launch</div>
  </div>
  <div class="state-card s-exec">
    <div class="state-name">EXEC</div>
    <div class="state-desc">Currently running</div>
  </div>
  <div class="state-card s-succ">
    <div class="state-name">SUCC</div>
    <div class="state-desc">Completed with exit code 0</div>
  </div>
  <div class="state-card s-abend">
    <div class="state-name">ABEND</div>
    <div class="state-desc">Ended with non-zero exit code</div>
  </div>
  <div class="state-card s-fail">
    <div class="state-name">FAIL</div>
    <div class="state-desc">Unable to start at all</div>
  </div>
  <div class="state-card s-other">
    <div class="state-name">PEND</div>
    <div class="state-desc">Done, awaiting confirmation</div>
  </div>
  <div class="state-card s-other">
    <div class="state-name">FENCE</div>
    <div class="state-desc">Priority below the fence</div>
  </div>
  <div class="state-card s-other">
    <div class="state-name">STUCK</div>
    <div class="state-desc">Stream interrupted, needs operator help</div>
  </div>
  <div class="state-card s-other">
    <div class="state-name">CANCL</div>
    <div class="state-desc">Cancelled by operator</div>
  </div>
</div>

> 🔑 **Key difference:** **FAIL** = job never started (e.g., bad credentials, missing script). **ABEND** = job started but crashed (non-zero exit code).

---

## 🧭 Command Map — Composer vs Conman

Knowing which tool does what is critical for interviews.

| | **Composer** | **Conman** |
|---|---|---|
| **Purpose** | Manage **definitions** in the database | Manage the **live production plan** |
| **Works on** | Job definitions, schedules, workstations, calendars | Running jobs, live schedules, agents |
| **When** | Before production (planning time) | During production (runtime) |
| **Symphony?** | No — it writes to the TWS database | Yes — through batchman |

### Top Composer Commands

<div class="flow-row">
  <div class="flow-node info">dis (display)</div>
  <div class="flow-node info">l (list)</div>
  <div class="flow-node info">m (modify)</div>
  <div class="flow-node info">a (add)</div>
  <div class="flow-node info">ext (extract)</div>
  <div class="flow-node info">de (delete)</div>
</div>

### Top Conman Commands

<div class="flow-row">
  <div class="flow-node warning">sj (showjobs)</div>
  <div class="flow-node warning">sc (showcpus)</div>
  <div class="flow-node warning">rr (rerun)</div>
  <div class="flow-node warning">cj (cancel)</div>
  <div class="flow-node warning">k (kill)</div>
  <div class="flow-node warning">sbd (submit)</div>
</div>

---

## 🔧 Troubleshooting Decision Tree

When something goes wrong, follow this mental flow:

### Job ABEND

<div class="flow-row">
  <div class="flow-node danger">Job ABEND</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node">Check stdlist log</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node info">Check Internal-SOP</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node warning">Rerun or Escalate</div>
</div>

### Job FAIL

<div class="flow-row">
  <div class="flow-node danger">Job FAIL</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node">Rerun at least once</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node info">Run ad-hoc test job</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node warning">Check ID / credentials</div>
</div>

### Agent UNLINK

<div class="flow-row">
  <div class="flow-node danger">Agent UNLINK</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node">Check limit (if 0, ignore)</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node info">link → start</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node">Run test job</div>
  <span class="flow-arrow">→</span>
  <div class="flow-node warning">Open ticket if still broken</div>
</div>

---

## 🎓 CPU State Flags — Visual Guide

When you run `showcpus` (`sc`), these flags appear in the State column:

<div class="state-grid">
  <div class="state-card s-succ">
    <div class="state-name">L</div>
    <div class="state-desc">Linked to DM</div>
  </div>
  <div class="state-card s-succ">
    <div class="state-name">F</div>
    <div class="state-desc">Fully linked (DM + backups)</div>
  </div>
  <div class="state-card s-ready">
    <div class="state-name">T</div>
    <div class="state-desc">FTA directly linked to this DM</div>
  </div>
  <div class="state-card s-ready">
    <div class="state-name">I</div>
    <div class="state-desc">Jobman initialized</div>
  </div>
  <div class="state-card s-exec">
    <div class="state-name">J</div>
    <div class="state-desc">Jobman running</div>
  </div>
  <div class="state-card s-exec">
    <div class="state-name">M</div>
    <div class="state-desc">Monman running</div>
  </div>
  <div class="state-card s-hold">
    <div class="state-name">E / e</div>
    <div class="state-desc">Event server running (E) / not (e)</div>
  </div>
  <div class="state-card s-hold">
    <div class="state-name">D</div>
    <div class="state-desc">Event rules deployed</div>
  </div>
  <div class="state-card s-other">
    <div class="state-name">A / R</div>
    <div class="state-desc">WebSphere running (A) / restarting (R)</div>
  </div>
</div>

> A healthy, fully-linked FTA typically shows: **`L T I J`** — Linked, TCP, Initialized, Jobman running.

---

## 💡 Memory Tricks & Mnemonics

<div class="mnemonic-grid">
  <div class="mnemonic-card">
    <div class="mnemonic-title">🔤 Core Processes (M-B-J)</div>
    <div class="mnemonic-phrase">"Mail the Batch to the Job"</div>
    <div class="mnemonic-explain"><strong>Mailman</strong> routes messages → <strong>Batchman</strong> controls production → <strong>Jobman</strong> launches jobs</div>
  </div>
  <div class="mnemonic-card">
    <div class="mnemonic-title">🎵 Symphony File</div>
    <div class="mnemonic-phrase">"Only Batchman conducts the Symphony"</div>
    <div class="mnemonic-explain">Batchman is the ONLY process that can update the Symphony file. No exceptions!</div>
  </div>
  <div class="mnemonic-card">
    <div class="mnemonic-title">🔼 Startup Order</div>
    <div class="mnemonic-phrase">"Network first, Start second"</div>
    <div class="mnemonic-explain"><code>StartUp</code> (launches netman) → <code>conman start</code> (launches batchman, jobman, mailman)</div>
  </div>
  <div class="mnemonic-card">
    <div class="mnemonic-title">🔽 Shutdown Order</div>
    <div class="mnemonic-phrase">"Stop the workers, Shut the network"</div>
    <div class="mnemonic-explain"><code>conman stop</code> (stops workers) → <code>conman shut</code> (stops netman)</div>
  </div>
  <div class="mnemonic-card">
    <div class="mnemonic-title">💥 FAIL vs ABEND</div>
    <div class="mnemonic-phrase">"FAIL = never started. ABEND = started but crashed."</div>
    <div class="mnemonic-explain">FAIL → check credentials/script path. ABEND → check the job log (stdlist).</div>
  </div>
  <div class="mnemonic-card">
    <div class="mnemonic-title">🔑 Password Change (H-C-M-A-T-R)</div>
    <div class="mnemonic-phrase">"Hold, Change, Mod, AltPass, Test, Release"</div>
    <div class="mnemonic-explain">Hold jobs → AD changes password → <code>composer mod user</code> → <code>altpass</code> in plan → test with <code>sbd</code> → release limits</div>
  </div>
  <div class="mnemonic-card">
    <div class="mnemonic-title">🔗 Unlink Fix</div>
    <div class="mnemonic-phrase">"Link it, Start it, Test it"</div>
    <div class="mnemonic-explain"><code>link &lt;ws&gt;</code> → <code>start &lt;ws&gt;</code> → run a test ad-hoc job with <code>sbd</code></div>
  </div>
  <div class="mnemonic-card">
    <div class="mnemonic-title">🛑 Kill vs Cancel</div>
    <div class="mnemonic-phrase">"Kill stops. Cancel releases."</div>
    <div class="mnemonic-explain"><strong>Kill</strong> = stop a running job. <strong>Cancel</strong> = release successor dependencies (running jobs keep running!).</div>
  </div>
</div>

---

## 📊 Proactive Alert Progression

How alerts escalate based on time:

| | ⏰ Before Start | ▶️ After Start | ⚠️ After Worry Time | ❌ After Deadline |
|---|:---:|:---:|:---:|:---:|
| **On Hold** | Waiting | Waiting | **Delayed** | **Expired** |
| **Running** | — | — | **Slow** | **Overdue** |
| **Finished** | OK | OK | OK | OK |

> **Interview tip:** "Worry time" is a threshold set by administration. When it passes without the job starting or finishing, alerts fire.

---

<p style="text-align: center; color: #94a3b8; margin-top: 2rem; font-size: 0.85rem;">🧠 Review these visuals before your interview — they stick in memory!</p>
