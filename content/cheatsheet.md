# 📝 TWS Cheat Sheet

<div class="section-banner">
  <span class="banner-icon">⚡</span>
  <span class="banner-text">Everything you need in one glance. Review this 10 minutes before your interview!</span>
</div>

---

## Conman Commands — Top 15

<div class="cheat-section">
  <div class="cheat-title">🕹️ Conman Quick Reference</div>

| Command | Short | What it does |
|---------|-------|-------------|
| `showjobs` | `sj` | Show job info, status, dependencies |
| `showcpus` | `sc` | Show workstation status and link info |
| `showschedules` | `ss` | Show job stream info |
| `showfiles` | `sf` | Show file dependency info |
| `showprompts` | `sp` | Show prompt info |
| `rerun` | `rr` | Rerun a completed/failed job |
| `kill` | `k` | Stop a running job |
| `cancel job` | `cj` | Cancel job, release successors |
| `release job` | `rj` | Release job dependencies |
| `submit docommand` | `sbd` | Run an ad-hoc command on a workstation |
| `altpri` | `ap` | Change job/stream priority |
| `altpass` | — | Change user password in current plan |
| `link` | `lk` | Open workstation link |
| `start` | — | Start batchman/jobman/mailman |
| `switchmgr` | — | Switch Domain Manager |

</div>

---

## Composer Commands — Top 10

<div class="cheat-section">
  <div class="cheat-title">🎼 Composer Quick Reference</div>

| Command | Short | What it does |
|---------|-------|-------------|
| `display` | `dis` | Show object details |
| `list` | `l` | List objects (wildcards OK) |
| `modify` | `m` | Edit an object (locks → edit → save → unlock) |
| `add` | `a` | Add object from file |
| `extract` | `ext` | Export object definition to file |
| `delete` | `de` | Delete an object |
| `replace` | `rep` | Replace object from file |
| `new` | — | Create from template |
| `validate` | `val` | Check syntax & integrity |
| `rename` | `rn` | Rename an object |

**Return Codes:** `0` = success, `4` = warning, `8` = error, `16` = failed, `32` = syntax error

</div>

---

## All Job States

<div class="cheat-grid">
<div class="cheat-section">
  <div class="cheat-title">🟢 Normal Flow</div>

| State | Meaning |
|-------|---------|
| **SCHED** | Scheduled time not arrived |
| **HOLD** | Waiting for dependencies |
| **READY** | All deps met, ready to launch |
| **INTRO** | Being introduced for launch |
| **EXEC** | Currently running |
| **SUCC** | Completed OK (exit 0) |

</div>
<div class="cheat-section">
  <div class="cheat-title">🔴 Problem States</div>

| State | Meaning |
|-------|---------|
| **ABEND** | Ran but failed (non-zero exit) |
| **FAIL** | Never started at all |
| **STUCK** | Stream interrupted, needs help |
| **FENCE** | Priority below workstation fence |
| **PEND** | Done, awaiting confirmation |
| **CANCL** | Cancelled by operator |

</div>
</div>

---

## CPU State Flags

<div class="cheat-section">
  <div class="cheat-title">🖥️ showcpus State Column</div>

| Flag | Meaning | Flag | Meaning |
|------|---------|------|---------|
| **L** | Linked to DM | **I** | Jobman initialized |
| **F** | Fully linked (DM + backups) | **J** | Jobman running |
| **T** | FTA directly linked (TCP) | **M** | Monman running |
| **H** | Linked through host | **E/e** | Event server on/off |
| **X** | Extended agent | **D** | Events deployed |
| **B** | Broker connection | **A/R** | WebSphere running/restarting |

**Healthy FTA:** `L T I J` — Linked, TCP, Initialized, Jobman running

</div>

---

## Startup & Shutdown

<div class="cheat-grid">
<div class="cheat-section">
  <div class="cheat-title">🔼 Startup Sequence</div>
  <div class="cheat-steps">
    <ol>
      <li><code>./StartUp</code> — starts netman</li>
      <li><code>conman start</code> — starts batchman, jobman, mailman</li>
      <li><code>conman startmon</code> — starts event monitoring (optional)</li>
      <li><code>conman startappserver</code> — starts WebSphere (optional)</li>
    </ol>
  </div>
</div>
<div class="cheat-section">
  <div class="cheat-title">🔽 Shutdown Sequence</div>
  <div class="cheat-steps">
    <ol>
      <li><code>conman stop;wait</code> — stops batchman, jobman, mailman</li>
      <li><code>conman shut;wait</code> — stops netman</li>
      <li>Verify: <code>ps -ef | grep netman</code></li>
    </ol>
  </div>
</div>
</div>

---

## Common Procedures

<div class="cheat-grid">
<div class="cheat-section">
  <div class="cheat-title">🔑 Password Change (H-C-M-A-T-R)</div>
  <div class="cheat-steps">
    <ol>
      <li><strong>Hold</strong> — <code>lc &lt;ws&gt; ;0</code></li>
      <li><strong>Change</strong> — AD team changes password</li>
      <li><strong>Mod</strong> — <code>composer mod user=&lt;user&gt;</code></li>
      <li><strong>AltPass</strong> — <code>altpass &lt;ws&gt;#&lt;user&gt;;"pw"</code></li>
      <li><strong>Test</strong> — <code>sbd &lt;ws&gt;#"hostname";logon=&lt;user&gt;</code></li>
      <li><strong>Release</strong> — <code>lc &lt;ws&gt; ;system</code></li>
    </ol>
  </div>
</div>
<div class="cheat-section">
  <div class="cheat-title">🔗 Unlink Recovery</div>
  <div class="cheat-steps">
    <ol>
      <li>Check status: <code>sc &lt;ws&gt;</code> (limit 0 = ignore)</li>
      <li>Link: <code>link &lt;ws&gt;</code></li>
      <li>Start: <code>start &lt;ws&gt;</code></li>
      <li>Test: <code>sbd &lt;ws&gt;#"hostname"</code></li>
      <li>If broken → Sev 2C (active batch) or Sev 3 (no batch)</li>
    </ol>
  </div>
</div>
</div>

---

## Key Differences — Quick Fire

| vs | Left | Right |
|----|------|-------|
| **ABEND vs FAIL** | Ran but crashed (check log) | Never started (no log) |
| **stop vs shut** | Stops workers (batchman/jobman) | Stops network (netman) |
| **kill vs cancel** | Stops running job | Releases successors |
| **Composer vs Conman** | Database definitions | Live production plan |
| **link vs start** | Network connection | Production processes |
| **EXPIRED vs OVERDUE** | Deadline passed, not started | Deadline passed, still running |
| **SLOW vs DELAYED** | Running too long | Not started, worry time passed |

---

## Proactive Alert Progression

| | Before Start | After Start | After Worry | After Deadline |
|---|:---:|:---:|:---:|:---:|
| **On Hold** | Waiting | Waiting | **Delayed** | **Expired** |
| **Running** | — | — | **Slow** | **Overdue** |
| **Finished** | OK | OK | OK | OK |

---

<p style="text-align: center; color: #94a3b8; margin-top: 2rem; font-size: 0.85rem;">📝 Bookmark this page for a quick pre-interview refresher!</p>
