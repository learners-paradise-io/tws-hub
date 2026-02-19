# 🃏 Quick Recall Cards

<div class="section-banner">
  <span class="banner-icon">⚡</span>
  <span class="banner-text">Test yourself! Click each card to reveal the answer. Try to recall before peeking. These cover the most commonly asked TWS interview topics.</span>
</div>

---

## 🔧 Core Processes — "What does it do?"

<div class="recall-grid">
  <details class="recall-card">
    <summary><strong>What does mailman do?</strong></summary>
    <div class="recall-answer">
      <strong>Mail Management process.</strong> Routes messages between local and remote workstations. On a DM, additional mailman processes can be created to divide the load.
    </div>
  </details>
  <details class="recall-card">
    <summary><strong>What does batchman do?</strong></summary>
    <div class="recall-answer">
      <strong>Production Control process.</strong> Interacts directly with the Symphony file and updates it. Batchman is the <strong>only</strong> process that can update the Symphony file.
    </div>
  </details>
  <details class="recall-card">
    <summary><strong>What does jobman do?</strong></summary>
    <div class="recall-answer">
      <strong>Job Management process.</strong> Launches jobs under batchman's direction, tracks job states, and sets the environment via jobmanrc scripts.
    </div>
  </details>
  <details class="recall-card">
    <summary><strong>What does netman do?</strong></summary>
    <div class="recall-answer">
      <strong>Network Management daemon.</strong> First process to start. Listens for incoming connections and spawns mailman. Stopped only by <code>shut</code> command.
    </div>
  </details>
  <details class="recall-card">
    <summary><strong>What is the Symphony file?</strong></summary>
    <div class="recall-answer">
      The <strong>production plan file</strong> distributed to all workstations at the start of the production period. Contains all jobs and schedules for execution. Only batchman can update it.
    </div>
  </details>
  <details class="recall-card">
    <summary><strong>What is a Fault-Tolerant Agent (FTA)?</strong></summary>
    <div class="recall-answer">
      A workstation that can <strong>continue running jobs even if disconnected</strong> from its Domain Manager. It keeps a local copy of the Symphony file and queues status updates until reconnected.
    </div>
  </details>
</div>

---

## 🚦 Job States — "What does this state mean?"

<div class="recall-grid">
  <details class="recall-card">
    <summary><strong>HOLD</strong></summary>
    <div class="recall-answer">Awaiting dependency resolution. Job can't run until all its predecessors, time, file, or resource dependencies are resolved.</div>
  </details>
  <details class="recall-card">
    <summary><strong>READY</strong></summary>
    <div class="recall-answer">All dependencies met. Job is ready to launch. Waiting for jobman to pick it up (subject to fence and limits).</div>
  </details>
  <details class="recall-card">
    <summary><strong>INTRO</strong></summary>
    <div class="recall-answer">Job has been introduced to the system for launching. INTRO+ means batchman is managing it.</div>
  </details>
  <details class="recall-card">
    <summary><strong>EXEC</strong></summary>
    <div class="recall-answer">Job is currently running. EXEC+ means batchman is managing the execution.</div>
  </details>
  <details class="recall-card">
    <summary><strong>SUCC</strong></summary>
    <div class="recall-answer">Job ended with exit code 0 (success). Successor dependencies are released.</div>
  </details>
  <details class="recall-card">
    <summary><strong>ABEND</strong></summary>
    <div class="recall-answer">Job ended with a <strong>non-zero exit code</strong>. The job <em>did run</em> but failed. Check the stdlist log for details.</div>
  </details>
  <details class="recall-card">
    <summary><strong>FAIL</strong></summary>
    <div class="recall-answer">Job <strong>failed to start entirely</strong>. Common causes: wrong credentials, missing script, locked user ID. No job log exists.</div>
  </details>
  <details class="recall-card">
    <summary><strong>STUCK</strong></summary>
    <div class="recall-answer">Job stream execution is interrupted and needs operator intervention. Check for abended or held jobs blocking the stream.</div>
  </details>
  <details class="recall-card">
    <summary><strong>FENCE</strong></summary>
    <div class="recall-answer">Job priority is <strong>below the fence</strong> value set on the workstation. Raise job priority or lower the fence with <code>fence &lt;ws&gt; ;&lt;pri&gt;</code>.</div>
  </details>
  <details class="recall-card">
    <summary><strong>PEND</strong></summary>
    <div class="recall-answer">Job completed but waiting for operator <strong>confirmation</strong> before being marked final. Use <code>confirm</code> command.</div>
  </details>
</div>

---

## 🏷️ CPU State Flags — "What does this flag mean?"

<div class="recall-grid">
  <details class="recall-card">
    <summary><strong>L</strong> flag</summary>
    <div class="recall-answer">Linked to the Domain Manager or workload broker.</div>
  </details>
  <details class="recall-card">
    <summary><strong>F</strong> flag</summary>
    <div class="recall-answer">Fully linked — connected to DM AND backup DMs.</div>
  </details>
  <details class="recall-card">
    <summary><strong>T</strong> flag</summary>
    <div class="recall-answer">FTA is directly linked to this DM via TCP/IP.</div>
  </details>
  <details class="recall-card">
    <summary><strong>I</strong> flag</summary>
    <div class="recall-answer">Jobman has been initialized on this workstation.</div>
  </details>
  <details class="recall-card">
    <summary><strong>J</strong> flag</summary>
    <div class="recall-answer">Jobman is currently running on this workstation.</div>
  </details>
  <details class="recall-card">
    <summary><strong>M</strong> flag</summary>
    <div class="recall-answer">Monman (event monitoring engine) is running.</div>
  </details>
  <details class="recall-card">
    <summary><strong>E vs e</strong> flags</summary>
    <div class="recall-answer"><strong>E</strong> = Event processing server installed AND running. <strong>e</strong> = installed but NOT running.</div>
  </details>
  <details class="recall-card">
    <summary><strong>A vs R</strong> flags</summary>
    <div class="recall-answer"><strong>A</strong> = WebSphere Application Server running. <strong>R</strong> = WebSphere is restarting.</div>
  </details>
</div>

---

## ⌨️ Commands — "What's the command for…?"

<div class="recall-grid">
  <details class="recall-card">
    <summary><strong>Show all jobs?</strong></summary>
    <div class="recall-answer"><code>conman sj @#@</code> — shows all jobs on all workstations. Add filters: <code>+state=exec</code>, <code>+state=abend</code></div>
  </details>
  <details class="recall-card">
    <summary><strong>Show workstation status?</strong></summary>
    <div class="recall-answer"><code>conman sc &lt;workstation&gt;</code> — shows link status, CPU state flags, and run number.</div>
  </details>
  <details class="recall-card">
    <summary><strong>Rerun a failed job?</strong></summary>
    <div class="recall-answer"><code>conman rr &lt;stream&gt;.&lt;job&gt;</code> — reruns the job. Can rerun SUCC, FAIL, or ABEND jobs.</div>
  </details>
  <details class="recall-card">
    <summary><strong>Kill a running job?</strong></summary>
    <div class="recall-answer"><code>conman k &lt;stream&gt;.&lt;job&gt;</code> — stops the running job. Killed jobs can be rerun.</div>
  </details>
  <details class="recall-card">
    <summary><strong>Submit an ad-hoc command?</strong></summary>
    <div class="recall-answer"><code>conman sbd &lt;ws&gt;#"command";logon=user;alias=test</code> — runs a command on a remote workstation.</div>
  </details>
  <details class="recall-card">
    <summary><strong>Link an agent?</strong></summary>
    <div class="recall-answer"><code>conman link &lt;ws&gt;</code> then <code>conman start &lt;ws&gt;</code> — link first, then start batchman/jobman.</div>
  </details>
  <details class="recall-card">
    <summary><strong>Switch Domain Manager?</strong></summary>
    <div class="recall-answer"><code>conman switchmgr &lt;domain&gt;;&lt;newDM&gt;</code> — switches DM role. Old DM becomes FTA.</div>
  </details>
  <details class="recall-card">
    <summary><strong>Change password in plan?</strong></summary>
    <div class="recall-answer"><code>conman altpass &lt;ws&gt;#&lt;user&gt;;"password"</code> — only changes in the current plan (not the database).</div>
  </details>
  <details class="recall-card">
    <summary><strong>Display job definition?</strong></summary>
    <div class="recall-answer"><code>composer dis jd=&lt;ws&gt;#&lt;jobname&gt;</code> — shows the job definition from the database.</div>
  </details>
  <details class="recall-card">
    <summary><strong>Check plan generation time?</strong></summary>
    <div class="recall-answer"><code>planman showinfo</code> — shows when the current plan was generated.</div>
  </details>
  <details class="recall-card">
    <summary><strong>Set conman to view historical data?</strong></summary>
    <div class="recall-answer"><code>conman setsym &lt;days&gt;\&</code> — switches to a Symphony file from N days ago.</div>
  </details>
  <details class="recall-card">
    <summary><strong>Reset a corrupt FTA?</strong></summary>
    <div class="recall-answer"><code>conman resetFTA &lt;ws&gt;</code> — recovers a corrupt Symphony. ⚠️ Causes loss of queued events/status.</div>
  </details>
</div>

---

## ⚖️ Key Differences — "What's the difference between…?"

<div class="recall-grid">
  <details class="recall-card">
    <summary><strong>ABEND vs FAIL</strong></summary>
    <div class="recall-answer"><strong>ABEND</strong> = job ran but exited with non-zero (check log). <strong>FAIL</strong> = job never started at all (no log exists — check credentials/script path).</div>
  </details>
  <details class="recall-card">
    <summary><strong>stop vs shut</strong></summary>
    <div class="recall-answer"><strong>stop</strong> = stops batchman, jobman, mailman (production processes). <strong>shut</strong> = stops netman (the network daemon). Always <code>stop</code> before <code>shut</code>.</div>
  </details>
  <details class="recall-card">
    <summary><strong>kill vs cancel</strong></summary>
    <div class="recall-answer"><strong>kill</strong> = forcefully stop a running job (it doesn't release successors). <strong>cancel</strong> = mark job as cancelled and release successor dependencies (but running jobs keep running!).</div>
  </details>
  <details class="recall-card">
    <summary><strong>Composer vs Conman</strong></summary>
    <div class="recall-answer"><strong>Composer</strong> = manage definitions in the database (design time). <strong>Conman</strong> = manage the live production plan (runtime).</div>
  </details>
  <details class="recall-card">
    <summary><strong>MDM vs DM vs FTA</strong></summary>
    <div class="recall-answer"><strong>MDM</strong> = top-level master. <strong>DM</strong> = manages a domain of agents. <strong>FTA</strong> = runs jobs, can survive disconnection from DM.</div>
  </details>
  <details class="recall-card">
    <summary><strong>link vs start</strong></summary>
    <div class="recall-answer"><strong>link</strong> = establish network connection to the workstation. <strong>start</strong> = start production processes (batchman, jobman, mailman) on it. Link first, then start.</div>
  </details>
  <details class="recall-card">
    <summary><strong>EXPIRED vs OVERDUE</strong></summary>
    <div class="recall-answer"><strong>Expired</strong> = deadline passed and job hasn't <em>started</em>. <strong>Overdue</strong> = deadline passed and job is still <em>running</em>.</div>
  </details>
  <details class="recall-card">
    <summary><strong>SLOW vs DELAYED</strong></summary>
    <div class="recall-answer"><strong>Slow</strong> = job is running longer than expected (past worry time). <strong>Delayed</strong> = job hasn't started yet and worry time has passed.</div>
  </details>
</div>

---

## 📝 Composer Return Codes — Quick Reference

<div class="recall-grid">
  <details class="recall-card">
    <summary><strong>Return code 0</strong></summary>
    <div class="recall-answer">✅ <strong>Success</strong> — command completed without issues.</div>
  </details>
  <details class="recall-card">
    <summary><strong>Return code 4</strong></summary>
    <div class="recall-answer">⚠️ <strong>Warning</strong> — command completed but with warnings.</div>
  </details>
  <details class="recall-card">
    <summary><strong>Return code 8</strong></summary>
    <div class="recall-answer">❌ <strong>Error</strong> — command encountered an error.</div>
  </details>
  <details class="recall-card">
    <summary><strong>Return code 16</strong></summary>
    <div class="recall-answer">💥 <strong>Failed</strong> — command failed entirely.</div>
  </details>
  <details class="recall-card">
    <summary><strong>Return code 32</strong></summary>
    <div class="recall-answer">🚫 <strong>Syntax error</strong> — invalid command syntax.</div>
  </details>
</div>

---

<p style="text-align: center; color: #94a3b8; margin-top: 2rem; font-size: 0.85rem;">💪 Practice until you can answer every card without peeking!</p>
