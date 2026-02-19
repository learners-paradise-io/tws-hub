# 🎯 L2 Support Interview Prep

<div class="section-banner">
  <span class="banner-icon">🏅</span>
  <span class="banner-text">Interview questions and answers calibrated for L2 / L2+ TWS Support level. Go beyond basic operations — show deep troubleshooting, architecture knowledge, and decision-making.</span>
</div>

---

## 📊 What L2 Interviewers Expect

<div class="tip-card">
  <div class="tip-header">🎯 L1 vs L2 vs L2+ — Know the Difference</div>
  <div class="tip-body">
    <table>
      <tr><th>Level</th><th>Scope</th><th>Expected Skills</th></tr>
      <tr>
        <td><strong>L1</strong></td>
        <td>Follow runbooks, acknowledge alerts</td>
        <td>Basic conman commands, rerun/release jobs, escalate</td>
      </tr>
      <tr>
        <td><strong>L2</strong></td>
        <td>Troubleshoot root causes, fix complex issues</td>
        <td>Composer, JnextPlan troubleshooting, agent rebuilds, DWC, log analysis, scripting</td>
      </tr>
      <tr>
        <td><strong>L2+</strong></td>
        <td>Architecture decisions, performance tuning, DR</td>
        <td>Multi-domain design, capacity planning, automation, migration, security</td>
      </tr>
    </table>
  </div>
</div>

---

## 🧠 Core L2 Interview Questions

### Architecture & Components

<details class="scenario-step">
  <summary>📋 Q1: "Explain the TWS architecture and the role of each component."</summary>
  <div class="step-content">
    <strong>Model Answer:</strong><br><br>
    TWS uses a hierarchical architecture with three layers:<br><br>
    <strong>1. Master Domain Manager (MDM)</strong> — The brain. It holds the Composer database (all job/stream definitions), generates the daily production plan (Symphony file) via JnextPlan, and coordinates all domains.<br><br>
    <strong>2. Domain Managers (DMs)</strong> — Each DM manages a group of agents in its domain. It relays commands from the MDM and collects job status updates. A Backup DM (BDM) can take over if the DM fails.<br><br>
    <strong>3. Agents</strong> — The workers that actually run jobs:
    <ul>
      <li><strong>FTA</strong> (Fault-Tolerant Agent) — keeps a local Symphony copy, can continue running jobs if disconnected from the DM</li>
      <li><strong>Standard Agent</strong> — no local plan, requires constant DM connection</li>
      <li><strong>Dynamic Agent</strong> — connects via Broker, supports on-demand workload</li>
      <li><strong>Extended Agent</strong> — runs on a host FTA, integrates external systems (SAP, Oracle, z/OS)</li>
    </ul>
    <strong>Additionally:</strong>
    <ul>
      <li><strong>DWC</strong> (Dynamic Workload Console) — web-based GUI on WebSphere Liberty for monitoring and management</li>
      <li><strong>Broker</strong> — connection point for dynamic agents</li>
    </ul>
  </div>
</details>

<details class="scenario-step">
  <summary>📋 Q2: "What is the Symphony file and how does it flow through the network?"</summary>
  <div class="step-content">
    <strong>Model Answer:</strong><br><br>
    The Symphony file <strong>is</strong> the production plan — it contains every job, schedule, dependency, and workstation state for the current production period.<br><br>
    <strong>Lifecycle:</strong>
    <ol>
      <li><strong>JnextPlan</strong> runs on the MDM → reads Composer DB → generates a new Symphony file</li>
      <li>MDM distributes Symphony to each Domain Manager via <strong>mailman</strong></li>
      <li>Each DM distributes Symphony to its FTAs</li>
      <li>FTAs store a <strong>local copy</strong> — this is what makes them fault-tolerant</li>
      <li>Standard Agents do NOT get a copy — they depend on the DM</li>
    </ol>
    <strong>Key diagnostic:</strong> Use <code>conman sc @</code> to check Run# on all agents. If an FTA has a different Run# than the MDM, it's running an <strong>old Symphony</strong> — use <code>resetFTA</code> to push a fresh copy.
  </div>
</details>

<details class="scenario-step">
  <summary>📋 Q3: "What's the difference between Composer and Conman? When do you use each?"</summary>
  <div class="step-content">
    <strong>Model Answer:</strong><br><br>
    <table>
      <tr><th>Aspect</th><th>Composer</th><th>Conman</th></tr>
      <tr><td>Purpose</td><td>Define scheduling objects</td><td>Operate the running plan</td></tr>
      <tr><td>Affects</td><td>Database (permanent)</td><td>Current Symphony (today only)</td></tr>
      <tr><td>Creates</td><td>Jobs, streams, calendars, users, resources</td><td>Ad-hoc jobs (<code>sbd</code>), ad-hoc schedules (<code>addsched</code>)</td></tr>
      <tr><td>Changes visible</td><td>After next <code>JnextPlan</code></td><td>Immediately</td></tr>
      <tr><td>Used for</td><td>Long-term setup and maintenance</td><td>Day-to-day operations and troubleshooting</td></tr>
    </table>
    <br>
    <strong>Example:</strong> If a user needs a new job created permanently → use Composer. If a job needs to be rerun today → use Conman.
  </div>
</details>

---

### Troubleshooting & Root Cause Analysis

<details class="scenario-step">
  <summary>📋 Q4: "A critical job has ABEND'd. Walk me through your troubleshooting process."</summary>
  <div class="step-content">
    <strong>Model Answer (structured):</strong><br><br>
    <strong>1. Check the job log</strong><br>
    <code>conman sj WORKSTATION#STREAM.JOB;stdlist</code><br>
    Read the error message and exit code. Common codes:<br>
    • Exit 126 = can't execute (permissions)<br>
    • Exit 127 = command not found (path issue)<br>
    • Exit 1 = generic failure (application error)<br><br>
    <strong>2. Check the Internal-SOP</strong><br>
    Look up the job in the operations documentation. Some jobs have specific recovery procedures.<br><br>
    <strong>3. Check system resources</strong><br>
    SSH to the agent: <code>df -h</code> (disk), <code>free -h</code> (memory), <code>ps -ef | grep netman</code> (TWS processes)<br><br>
    <strong>4. Decision point</strong><br>
    • If SOP says rerun → <code>conman rr WORKSTATION#STREAM.JOB</code><br>
    • If SOP says escalate → open a ticket<br>
    • If no SOP → rerun once, then escalate if it fails again<br><br>
    <strong>5. Document</strong><br>
    Record: job name, ABEND time, exit code, actions taken, outcome.
  </div>
</details>

<details class="scenario-step">
  <summary>📋 Q5: "JnextPlan has failed. What do you do?"</summary>
  <div class="step-content">
    <strong>Model Answer:</strong><br><br>
    <strong>Impact assessment:</strong> This is Sev 1 — no new production plan means yesterday's plan stays in effect. Jobs may re-run or not appear.<br><br>
    <strong>Diagnosis:</strong>
    <ol>
      <li>Check the JnextPlan log: <code>$TWS_HOME/stdlist/logs/JNEXTPLAN_*.log</code></li>
      <li>Common causes:
        <ul>
          <li><strong>Disk full</strong> — can't write new Symphony → <code>df -h</code></li>
          <li><strong>Agents still running</strong> — JnextPlan waits for end-of-day → check <code>conman sj @#@+state=exec</code></li>
          <li><strong>Preproduction errors</strong> — invalid Composer definitions → fix in Composer</li>
          <li><strong>Database corruption</strong> — rare, may need DB recovery</li>
        </ul>
      </li>
      <li>Fix root cause → coordinate with TWS admin to rerun JnextPlan</li>
      <li>Verify: <code>conman sc @</code> — all agents should show same Run#</li>
    </ol>
  </div>
</details>

<details class="scenario-step">
  <summary>📋 Q6: "An FTA keeps unlinking. How do you investigate?"</summary>
  <div class="step-content">
    <strong>Model Answer:</strong><br><br>
    <strong>Check the agent state:</strong> <code>conman sc AGENT_NAME</code><br>
    • <strong>LT IJ</strong> = healthy (Linked, TCP, Initialized, Jobman)<br>
    • <strong>LT</strong> only = network OK but production processes not started → <code>conman start</code><br>
    • No L flag = fully unlinked<br><br>
    <strong>Systematic investigation:</strong>
    <ol>
      <li><strong>Network:</strong> Can the DM reach the FTA? <code>ping</code>, <code>telnet &lt;host&gt; &lt;port&gt;</code></li>
      <li><strong>Processes:</strong> SSH to agent → <code>ps -ef | egrep "netman|batchman|jobman"</code></li>
      <li><strong>Logs:</strong> Check for CURL errors in <code>$TWS_HOME/stdlist/logs/TWS_current.log</code>
        <ul>
          <li>CURL 35 = certificate issue</li>
          <li>CURL 7 = connection refused (firewall)</li>
          <li>CURL 52 = empty reply (agent crashed)</li>
        </ul>
      </li>
      <li><strong>Config:</strong> Check <code>ita.ini</code> — correct MDM hostname and port?</li>
      <li><strong>Certificates:</strong> Verify <code>TWSClientKeyStore.kdb</code> exists and has correct permissions</li>
    </ol>
    <strong>If persistent:</strong> Consider <code>resetFTA</code> or agent reinstall.
  </div>
</details>

<details class="scenario-step">
  <summary>📋 Q7: "When would you use resetFTA? What are the risks?"</summary>
  <div class="step-content">
    <strong>Model Answer:</strong><br><br>
    <strong>When to use:</strong>
    <ul>
      <li>FTA has a corrupted Symphony file (Run# mismatch, garbled job states)</li>
      <li>Agent is linked but jobs won't execute despite correct configuration</li>
      <li>Mailbox overflow —messages queued and can't be processed</li>
    </ul>
    <strong>What it does:</strong><br>
    Deletes the FTA's local Symphony, mailbox, and event queue files. The DM then sends a fresh Symphony copy.<br><br>
    <strong>Risks:</strong>
    <ul>
      <li>Any <strong>queued messages</strong> (job status updates) are lost — the DM may not know the final state of jobs that ran</li>
      <li>Any <strong>running jobs</strong> continue but their status may be lost</li>
      <li>If mailman was locked, resetFTA may fail — need to stop mailman first</li>
    </ul>
    <strong>Best practice:</strong> Before resetFTA, run <code>conman sj AGENT#@+state=exec</code> to check for running jobs. Wait for them to complete or document them.
  </div>
</details>

---

### Operations & Day-to-Day Tasks

<details class="scenario-step">
  <summary>📋 Q8: "How do you create a new job and add it to the production plan?"</summary>
  <div class="step-content">
    <strong>Model Answer:</strong><br><br>
    <strong>Step 1 — Define in Composer (permanent):</strong><br>
    <code>composer</code> → <code>new j=WORKSTATION#JOB_NAME</code><br>
    Set scriptname, logon, recovery options → <code>save</code><br><br>
    <strong>Step 2 — Add to a job stream:</strong><br>
    <code>composer mod js=WORKSTATION#STREAM_NAME</code><br>
    Add the job with <code>follows</code> dependencies → <code>save</code><br><br>
    <strong>Step 3 — Activate in the current plan (if needed today):</strong><br>
    <code>conman addsched WORKSTATION#STREAM_NAME</code><br>
    Or submit ad-hoc: <code>conman sbd 'WORKSTATION#"script.sh";logon=user;alias=TEST'</code><br><br>
    <strong>Step 4 — Verify:</strong><br>
    <code>conman sj WORKSTATION#STREAM.JOB</code> — confirm it appears<br>
    <code>conman dj WORKSTATION#STREAM.JOB</code> — verify dependencies<br><br>
    <strong>Key point:</strong> Composer changes only become active after the next <code>JnextPlan</code> unless you use <code>addsched</code>.
  </div>
</details>

<details class="scenario-step">
  <summary>📋 Q9: "Walk me through a password change procedure for a batch user."</summary>
  <div class="step-content">
    <strong>Model Answer (H-C-M-A-T-R mnemonic):</strong><br><br>
    <strong>H — HOLD:</strong> Set workstation limit to 0 → <code>conman lc WORKSTATION ;0</code><br>
    Wait for running jobs to finish: <code>conman sj WORKSTATION#@+state=exec+logon=USERNAME</code><br><br>
    <strong>C — CHANGE:</strong> AD team changes the password<br><br>
    <strong>M — MOD:</strong> Update Composer database → <code>composer mod user=USERNAME</code><br><br>
    <strong>A — ALTPASS:</strong> Update the current plan → <code>conman altpass WORKSTATION#USERNAME;"newpassword"</code><br><br>
    <strong>T — TEST:</strong> Submit a test job → <code>conman sbd WORKSTATION#"hostname";logon=USERNAME;alias=PWTEST</code><br><br>
    <strong>R — RELEASE:</strong> Restore limits → <code>conman lc WORKSTATION ;system</code><br><br>
    <strong>Key point:</strong> <code>composer mod user</code> updates the DB for future plans. <code>altpass</code> updates the current plan. You need <strong>both</strong>.
  </div>
</details>

<details class="scenario-step">
  <summary>📋 Q10: "How do you perform a DM switchover for maintenance?"</summary>
  <div class="step-content">
    <strong>Model Answer:</strong><br><br>
    <strong>Step 1 — Switch to BDM:</strong><br>
    <code>conman switchmgr DOMAIN_NAME;BDM_SERVER</code><br>
    The BDM must have <code>full-status=on</code><br><br>
    <strong>Step 2 — Verify:</strong><br>
    <code>conman showdomain</code> — confirm BDM is now the DM<br><br>
    <strong>Step 3 — Manage mailbox:</strong><br>
    <code>evtsize OLD_MDM.msg 100000000</code> — increase mailbox size to prevent overflow<br><br>
    <strong>Step 4 — Maintenance on old MDM:</strong><br>
    <code>conman unlink cpu=OLD_MDM</code><br>
    <code>conman stop</code><br>
    <code>conman "shut;wait"</code><br>
    Verify: <code>ps -ef | grep netman</code> — should show no TWS processes<br><br>
    <strong>Step 5 — Switch back:</strong><br>
    Start TWS on old MDM. It auto-switches back to MDM during next <code>JnextPlan</code>.<br>
    Or via DWC: Monitoring → Workload Monitoring → select MDM → More Actions → Become Master Domain Manager.
  </div>
</details>

---

### Advanced / L2+ Questions

<details class="scenario-step">
  <summary>📋 Q11: "How do you approach performance issues in TWS?"</summary>
  <div class="step-content">
    <strong>Model Answer:</strong><br><br>
    <strong>Common bottlenecks and diagnosis:</strong><br><br>
    <strong>1. Slow JnextPlan:</strong>
    <ul>
      <li>Check plan size (too many jobs/streams)</li>
      <li>Check database performance (slow queries)</li>
      <li>Check disk I/O on the MDM</li>
    </ul>
    <strong>2. Slow conman/composerlogin:</strong>
    <ul>
      <li>Often caused by large Symphony file or network latency to MDM</li>
      <li>Check <code>netstat</code> for connection issues</li>
    </ul>
    <strong>3. Jobs taking long to dispatch:</strong>
    <ul>
      <li>Check agent limits (<code>conman sc AGENT</code>)</li>
      <li>Check mailbox sizes (<code>evtsize -show</code>)</li>
      <li>Check if mailman is overwhelmed with messages</li>
    </ul>
    <strong>4. Agent CPU spikes:</strong>
    <ul>
      <li>Check for job storms (too many jobs launching simultaneously)</li>
      <li>Use staggered start times with <code>at</code> and <code>every</code></li>
      <li>Increase agent limit gradually, don't remove limits</li>
    </ul>
  </div>
</details>

<details class="scenario-step">
  <summary>📋 Q12: "How does TWS handle high availability and disaster recovery?"</summary>
  <div class="step-content">
    <strong>Model Answer:</strong><br><br>
    <strong>Built-in HA mechanisms:</strong>
    <ul>
      <li><strong>FTA fault tolerance</strong> — FTAs keep a local Symphony copy, continue running jobs if DM is down</li>
      <li><strong>Backup Domain Manager (BDM)</strong> — takes over DM role with <code>switchmgr</code></li>
      <li><strong>Mailbox queuing</strong> — messages queue when agents are disconnected, replay when reconnected</li>
      <li><strong>DWC clustering</strong> — multiple DWC instances can share a DB2 database for load balancing</li>
    </ul>
    <strong>DR considerations:</strong>
    <ul>
      <li><strong>Composer database backup</strong> — regular backups of the TWS database (contains all definitions)</li>
      <li><strong>Symphony is regenerable</strong> — even if lost, JnextPlan regenerates it from the database</li>
      <li><strong>Cross-site DM deployment</strong> — deploy BDM at a different site for geo-redundancy</li>
      <li><strong>resetFTA</strong> for agent recovery — pushes fresh Symphony to recovered agents</li>
    </ul>
  </div>
</details>

<details class="scenario-step">
  <summary>📋 Q13: "What automation have you implemented to improve TWS operations?"</summary>
  <div class="step-content">
    <strong>Model Answer (adapt to your experience):</strong><br><br>
    <strong>Examples of L2-level automation:</strong>
    <ul>
      <li><strong>Auto-rerun scripts:</strong> Monitor for ABENDs on specific jobs and auto-rerun if the failure matches known transient patterns</li>
      <li><strong>Health check scripts:</strong> Periodic checks of agent link status, disk space on stdlist directories, and TWS process health</li>
      <li><strong>Log rotation automation:</strong> Clean up old stdlist files to prevent disk-full issues (the #1 cause of mass ABENDs)</li>
      <li><strong>Alert enrichment:</strong> Scripts that pull job logs and recent events when an alert triggers, attaching context to the ticket automatically</li>
      <li><strong>Capacity reporting:</strong> Track job counts per agent over time to predict when new agents are needed</li>
    </ul>
    <strong>Key scripting tools:</strong> Bash, <code>conman</code> CLI in scripts, REST APIs via DWC, crontab for scheduling checks.
  </div>
</details>

<details class="scenario-step">
  <summary>📋 Q14: "Describe a difficult production issue you resolved."</summary>
  <div class="step-content">
    <strong>Framework (use the STAR method):</strong><br><br>
    <strong>Situation:</strong> What was happening? (e.g., "Multiple agents started unlinking during a busy batch window")<br><br>
    <strong>Task:</strong> What was your role? (e.g., "I was the L2 on-call and needed to restore batch processing before the morning deadline")<br><br>
    <strong>Action:</strong> What did you do? (Be specific with commands and decisions)<br>
    <ul>
      <li>"Checked <code>conman sc @</code> — found 5 agents unlinked"</li>
      <li>"SSHed to agents, found netman had crashed due to certificate expiry"</li>
      <li>"Renewed the certificates, restarted TWS with <code>./StartUp</code>"</li>
      <li>"Issued <code>conman link</code> and <code>start</code> for each agent"</li>
      <li>"Verified with test jobs via <code>sbd</code>"</li>
    </ul>
    <strong>Result:</strong> What was the outcome? (e.g., "All agents recovered, batch completed 30 minutes before the morning SLA")
  </div>
</details>

---

## 🏆 L2 Interview Checklist

Use this to self-assess your readiness:

| Topic | Can You Explain It? | Can You Troubleshoot It? | Can You Automate It? |
|-------|:---:|:---:|:---:|
| Agent types (FTA, SA, DA, XA) | ☐ | ☐ | — |
| Symphony file lifecycle | ☐ | ☐ | — |
| JnextPlan process & failures | ☐ | ☐ | ☐ |
| Composer job/stream creation | ☐ | ☐ | ☐ |
| Dependency types (follows, opens, needs) | ☐ | ☐ | — |
| Recovery options (stop, continue, rerun) | ☐ | ☐ | — |
| Password change procedure | ☐ | ☐ | ☐ |
| DM switchover | ☐ | ☐ | — |
| FTA unlink diagnosis | ☐ | ☐ | ☐ |
| resetFTA (when, risks, steps) | ☐ | ☐ | — |
| DWC navigation & features | ☐ | — | — |
| Linux commands for TWS ops | ☐ | ☐ | ☐ |
| Log analysis (stdlist, CURL errors) | ☐ | ☐ | ☐ |
| Performance tuning | ☐ | ☐ | ☐ |
| HA/DR strategy | ☐ | — | — |

---

<p style="text-align: center; color: #94a3b8; margin-top: 2rem; font-size: 0.85rem;">🏅 L2 is about understanding WHY things break, not just HOW to fix them. Practice explaining your reasoning.</p>
