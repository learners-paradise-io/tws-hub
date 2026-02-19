# 🎭 Scenario Labs

<div class="section-banner">
  <span class="banner-icon">🔥</span>
  <span class="banner-text">Real-world troubleshooting scenarios. Walk through each step as if you're on the job. Try to think of the answer before revealing each step!</span>
</div>

---

<!-- Scenario 1 -->
<div class="scenario-box">
  <div class="scenario-header">
    <span class="scenario-num">1</span>
    <span class="scenario-title">Critical Job ABENDs at 2 AM</span>
  </div>
  <div class="scenario-body">
    <div class="scenario-alert alert-red">
      🚨 <strong>Alert:</strong> Job <code>PROD_SERVER#NIGHTLY_BATCH.DATA_LOAD</code> has ABEND'd. This is a critical overnight job that feeds the morning reports.
    </div>
    <details class="scenario-step">
      <summary>📋 Step 1: Check the job log</summary>
      <div class="step-content">
        First, look at the stdlist output to understand <em>why</em> it abended:<br><br>
        <code>conman sj PROD_SERVER#NIGHTLY_BATCH.DATA_LOAD;stdlist</code><br><br>
        Or find the log file path directly:<br>
        <code>jobstdl -name NIGHTLY_BATCH.DATA_LOAD -day 1</code><br><br>
        This gives you the error message and exit code. An ABEND means the job <strong>did run</strong> but terminated with a non-zero exit.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 2: Check Internal-SOP documentation</summary>
      <div class="step-content">
        Look up the job in the Internal-SOP document to see if there are specific instructions for this job's failure.<br><br>
        If there is <strong>no documentation</strong> for this job, open a Bug ticket, close the abend, and take no further action.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 3: Attempt a rerun</summary>
      <div class="step-content">
        If the SOP says to rerun (or there's no specific instruction):<br><br>
        <code>conman rr PROD_SERVER#NIGHTLY_BATCH.DATA_LOAD</code><br><br>
        Monitor the rerun: <code>conman sj PROD_SERVER#NIGHTLY_BATCH.DATA_LOAD</code><br><br>
        If it succeeds → document and close. If it ABENDs again → escalate.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 4: Escalate if needed</summary>
      <div class="step-content">
        Follow the Internal-SOP escalation path: phone call, email, or page depending on the documentation.<br><br>
        Open a ticket with: job name, ABEND time, exit code from the log, and the actions you've taken so far.
      </div>
    </details>
  </div>
  <div class="scenario-debrief">
    <div class="debrief-title">✅ Key Concepts Tested</div>
    <ul class="debrief-list">
      <li>ABEND = job ran but failed (non-zero exit) — always check the log first</li>
      <li><code>sj ;stdlist</code> and <code>jobstdl</code> for reading job output</li>
      <li><code>rr</code> to rerun, always rerun before escalating</li>
      <li>Internal-SOP determines the escalation path</li>
    </ul>
  </div>
</div>

<!-- Scenario 2 -->
<div class="scenario-box">
  <div class="scenario-header">
    <span class="scenario-num">2</span>
    <span class="scenario-title">Agent Goes Unlinked During Production</span>
  </div>
  <div class="scenario-body">
    <div class="scenario-alert alert-amber">
      ⚠️ <strong>Alert:</strong> Monitoring console shows workstation <code>SRV-APP-01</code> is UNLINKED. There are active batch jobs scheduled on this server.
    </div>
    <details class="scenario-step">
      <summary>📋 Step 1: Verify the workstation status</summary>
      <div class="step-content">
        Check the workstation in conman:<br><br>
        <code>conman sc SRV-APP-01</code><br><br>
        Look at the state flags. If it's unlinked, you won't see the <strong>L</strong> flag.<br><br>
        <strong>Important:</strong> If the server limit is <strong>zero</strong>, acknowledge the alert — no further action needed (it was intentionally taken offline).
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 2: Link and start the workstation</summary>
      <div class="step-content">
        Issue link and start commands <strong>in this order</strong>:<br><br>
        <code>conman link SRV-APP-01</code><br>
        <code>conman start SRV-APP-01</code><br><br>
        It doesn't hurt to try linking an already linked workstation or starting an already started one.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 3: Run a test ad-hoc job</summary>
      <div class="step-content">
        Even if the workstation shows linked, test it with an ad-hoc job:<br><br>
        <code>conman sbd 'SRV-APP-01#"hostname";logon=twsuser;alias=linktest'</code><br><br>
        <strong>hostname</strong> works on both Windows and Unix and has low overhead.<br><br>
        If it <strong>completes</strong> (SUCC or even ABEND/FAIL) → the workstation is working.<br>
        If the test job <strong>doesn't work</strong> at all → escalate.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 4: Escalate if still broken</summary>
      <div class="step-content">
        If the workstation won't relink, jobman won't start, or the test job doesn't work:<br><br>
        <strong>If there's active batch remaining:</strong> Open a <strong>Sev 2C</strong> ticket to Batch Operations.<br>
        <strong>If no batch remaining (or only maintenance):</strong> Open a <strong>Sev 3</strong> ticket.<br><br>
        ⚠️ <strong>Do NOT acknowledge the Unlink alert</strong> — if it's Acked and the workstation re-unlinks, it won't re-alert. Use <strong>Close</strong> instead.
      </div>
    </details>
  </div>
  <div class="scenario-debrief">
    <div class="debrief-title">✅ Key Concepts Tested</div>
    <ul class="debrief-list">
      <li><code>sc</code> to check workstation status, look for limit=0</li>
      <li>Always <code>link</code> before <code>start</code></li>
      <li>Test with <code>sbd hostname</code> to verify connectivity</li>
      <li>Never Ack an unlink alert — use Close instead</li>
    </ul>
  </div>
</div>

<!-- Scenario 3 -->
<div class="scenario-box">
  <div class="scenario-header">
    <span class="scenario-num">3</span>
    <span class="scenario-title">Job Stuck in HOLD — Won't Move to READY</span>
  </div>
  <div class="scenario-body">
    <div class="scenario-alert alert-amber">
      ⚠️ <strong>Alert:</strong> Job <code>DB_PROD#ETL_STREAM.TRANSFORM_DATA</code> has been in HOLD for 2 hours. The downstream reports are delayed.
    </div>
    <details class="scenario-step">
      <summary>📋 Step 1: Check what dependencies are blocking it</summary>
      <div class="step-content">
        Display the job details to see what it's waiting for:<br><br>
        <code>conman dj DB_PROD#ETL_STREAM.TRANSFORM_DATA</code><br><br>
        Look for unsatisfied dependencies: predecessor jobs (follows), time (at), files (opens), resources (needs), or prompts.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 2: Investigate the blocking dependency</summary>
      <div class="step-content">
        <strong>If predecessor is ABEND/FAIL:</strong> Check that job's log, rerun it, or cancel/confirm it.<br><br>
        <strong>If it's a file dependency:</strong> <code>conman sf DB_PROD#&lt;filename&gt;</code> to check file status.<br><br>
        <strong>If it's a prompt:</strong> <code>conman sp &lt;promptname&gt;</code> to see if it needs a reply.<br><br>
        <strong>If fence is blocking:</strong> <code>conman sj DB_PROD#ETL_STREAM.TRANSFORM_DATA</code> — check if state is FENCE, then raise the priority or lower the fence.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 3: Release if authorized</summary>
      <div class="step-content">
        If you have approval to release the dependency:<br><br>
        <code>conman rj DB_PROD#ETL_STREAM.TRANSFORM_DATA;follows=DB_PROD#ETL_STREAM.EXTRACT_DATA</code><br><br>
        This releases the specific predecessor dependency. Only do this with authorization!<br><br>
        To release all dependencies: <code>conman rj DB_PROD#ETL_STREAM.TRANSFORM_DATA</code>
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 4: Check the schedule isn't also on HOLD</summary>
      <div class="step-content">
        Sometimes the entire job stream is on hold, not just the job:<br><br>
        <code>conman ss DB_PROD#ETL_STREAM</code><br><br>
        If the schedule itself is on HOLD, check the Operations-DB for a request to hold it. Release the stream if authorized:<br>
        <code>conman rs DB_PROD#ETL_STREAM</code>
      </div>
    </details>
  </div>
  <div class="scenario-debrief">
    <div class="debrief-title">✅ Key Concepts Tested</div>
    <ul class="debrief-list">
      <li><code>dj</code> to display job details and see all dependencies</li>
      <li>Understanding different dependency types: follows, opens, needs, prompt, at</li>
      <li><code>rj</code> to release and <code>rs</code> to release a stream</li>
      <li>Always check if the stream itself is on hold, not just the job</li>
    </ul>
  </div>
</div>

<!-- Scenario 4 -->
<div class="scenario-box">
  <div class="scenario-header">
    <span class="scenario-num">4</span>
    <span class="scenario-title">Password Change for Batch User</span>
  </div>
  <div class="scenario-body">
    <div class="scenario-alert alert-blue">
      📋 <strong>Request:</strong> The batch user <code>wtsbatch</code> on workstation <code>PROD_WS</code> needs a password change. AD team is ready.
    </div>
    <details class="scenario-step">
      <summary>📋 Step 1: HOLD — Stop batch jobs using this ID</summary>
      <div class="step-content">
        Set the workstation limit to zero to prevent new jobs from launching:<br><br>
        <code>conman lc PROD_WS ;0</code><br><br>
        Wait for all currently running jobs using <code>wtsbatch</code> to complete. Verify with:<br>
        <code>conman sj PROD_WS#@+state=exec+logon=wtsbatch</code>
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 2: CHANGE — AD team changes the password</summary>
      <div class="step-content">
        Confirm with the AD team that they can proceed with the password change.<br><br>
        Once changed, the AD team shares the new password with the owner.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 3: MOD — Update in TWS database</summary>
      <div class="step-content">
        Update the password in the maestro user database:<br><br>
        <code>composer mod user=wtsbatch</code><br><br>
        This updates the password in the TWS database (for future plans).
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 4: ALTPASS — Push to current plan</summary>
      <div class="step-content">
        Update the password in the <strong>current running plan</strong>:<br><br>
        <code>conman altpass PROD_WS#wtsbatch;"newpassword"</code><br><br>
        This is critical — <code>composer mod</code> only updates the database, not the active plan.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 5: TEST — Submit a test job</summary>
      <div class="step-content">
        Verify the new password works:<br><br>
        <code>conman sbd PROD_WS#"dir";logon=wtsbatch;alias=pwtest;priority=GO</code><br><br>
        (Use <code>"pwd"</code> on Unix instead of <code>"dir"</code>)
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 6: RELEASE — Restore workstation limits</summary>
      <div class="step-content">
        Put the workstation limit back to its default:<br><br>
        <code>conman lc PROD_WS ;system</code><br><br>
        Batch jobs will resume running with the new password.
      </div>
    </details>
  </div>
  <div class="scenario-debrief">
    <div class="debrief-title">✅ Key Concepts Tested</div>
    <ul class="debrief-list">
      <li>Mnemonic: <strong>H-C-M-A-T-R</strong> (Hold, Change, Mod, AltPass, Test, Release)</li>
      <li><code>composer mod user</code> updates the DB; <code>altpass</code> updates the live plan</li>
      <li><code>lc ;0</code> to hold and <code>lc ;system</code> to release</li>
      <li>Always test with <code>sbd</code> before releasing</li>
    </ul>
  </div>
</div>

<!-- Scenario 5 -->
<div class="scenario-box">
  <div class="scenario-header">
    <span class="scenario-num">5</span>
    <span class="scenario-title">Jobman Appears to Be Hung</span>
  </div>
  <div class="scenario-body">
    <div class="scenario-alert alert-amber">
      ⚠️ <strong>Symptom:</strong> Multiple jobs on <code>SRV-UNIX-01</code> are stuck in a wait state with no known prerequisites. No errors in the log.
    </div>
    <details class="scenario-step">
      <summary>📋 Step 1: Check the workstation status flags</summary>
      <div class="step-content">
        <code>conman sc SRV-UNIX-01</code><br><br>
        Look at the state flags. You might see <strong>J</strong> (jobman running) but jobs still aren't launching — this is classic "jobman hung."
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 2: Issue the start command</summary>
      <div class="step-content">
        <code>conman start SRV-UNIX-01</code><br><br>
        If you get the message <strong>"Jobman is already started"</strong>, it means jobman was fine and the issue is elsewhere.<br><br>
        If you <strong>don't</strong> get that message, it means jobman <em>was</em> hung and your start command fixed it.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 3: Issue start a second time to confirm</summary>
      <div class="step-content">
        <code>conman start SRV-UNIX-01</code><br><br>
        This time you <strong>should</strong> get "Jobman is already started" — confirming it's now running properly.<br><br>
        Jobs that were stuck should begin executing immediately.
      </div>
    </details>
  </div>
  <div class="scenario-debrief">
    <div class="debrief-title">✅ Key Concepts Tested</div>
    <ul class="debrief-list">
      <li>Hung jobman = jobs stuck in wait with no prerequisites</li>
      <li><code>start</code> command both detects and fixes hung jobman</li>
      <li>If first <code>start</code> doesn't say "already started" → it was hung</li>
      <li>Issue <code>start</code> twice: first to fix, second to confirm</li>
    </ul>
  </div>
</div>

<!-- Scenario 6 -->
<div class="scenario-box">
  <div class="scenario-header">
    <span class="scenario-num">6</span>
    <span class="scenario-title">Domain Manager Switchover to Backup</span>
  </div>
  <div class="scenario-body">
    <div class="scenario-alert alert-blue">
      📋 <strong>Request:</strong> Maintenance window on the MDM. Need to switch Domain Manager role to <code>BDM_SERVER</code> and then switch back after maintenance.
    </div>
    <details class="scenario-step">
      <summary>📋 Step 1: Switch to the Backup DM</summary>
      <div class="step-content">
        From conman on the current MDM:<br><br>
        <code>conman switchmgr MASTERDM;BDM_SERVER</code><br><br>
        The BDM must be in the same domain and have <strong>full-status</strong> set to on. The old MDM becomes an FTA.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 2: Verify the switch</summary>
      <div class="step-content">
        <code>conman showdomain</code><br><br>
        Confirm that <code>BDM_SERVER</code> is now listed as the Domain Manager.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 3: Manage evtsize during maintenance</summary>
      <div class="step-content">
        On the BDM, increase the event size for the MDM's mailbox to prevent overflow:<br><br>
        <code>evtsize MDM_SERVER.msg 100000000</code><br><br>
        Monitor during maintenance: <code>evtsize -show MDM_SERVER.msg</code>
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 4: Perform maintenance on the old MDM</summary>
      <div class="step-content">
        On the old MDM, stop and shut down TWS:<br><br>
        <code>conman unlink cpu=MDM_SERVER</code><br>
        <code>conman stop</code><br>
        <code>conman "shut;wait"</code><br><br>
        Verify no processes running: <code>ps -ef | grep netman</code>
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 5: Switch back after maintenance</summary>
      <div class="step-content">
        Start TWS on the old MDM and let it rejoin as an FTA.<br><br>
        The simplest switchback method: when <strong>JnextPlan</strong> is run on the old MDM, it automatically switches back to being the DM.<br><br>
        Alternatively, use DWC: <strong>Monitoring → Workload Monitoring → Monitor Workload</strong> → select the MDM → <strong>More Actions → Become Master Domain Manager</strong>.
      </div>
    </details>
  </div>
  <div class="scenario-debrief">
    <div class="debrief-title">✅ Key Concepts Tested</div>
    <ul class="debrief-list">
      <li><code>switchmgr</code> for DM switchover, BDM needs full-status on</li>
      <li><code>evtsize</code> to manage mailbox during maintenance</li>
      <li>Proper shutdown: <code>unlink</code> → <code>stop</code> → <code>shut</code></li>
      <li>JnextPlan auto-switches back to original DM</li>
    </ul>
  </div>
</div>

<!-- Scenario 7 -->
<div class="scenario-box">
  <div class="scenario-header">
    <span class="scenario-num">7</span>
    <span class="scenario-title">Mass ABEND — 20 Jobs Fail Simultaneously on One Agent</span>
  </div>
  <div class="scenario-body">
    <div class="scenario-alert alert-red">
      🚨 <strong>Alert:</strong> 20 jobs on workstation <code>SRV-BATCH-04</code> have ABEND'd within the same 5-minute window. No previous history of issues.
    </div>
    <details class="scenario-step">
      <summary>📋 Step 1: Check the workstation — not the individual jobs</summary>
      <div class="step-content">
        When many jobs fail at once, the problem is systemic — not per-job. Check the workstation first:<br><br>
        <code>conman sc SRV-BATCH-04</code><br><br>
        Look for: <strong>unlinked</strong> (no L flag), <strong>limit = 0</strong>, or <strong>missing J flag</strong> (jobman not running).
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 2: Check system resources on the agent</summary>
      <div class="step-content">
        SSH to the agent and check:<br><br>
        <code>df -h</code> — full disk? Especially <code>stdlist/</code><br>
        <code>free -h</code> — out of memory?<br>
        <code>ps -ef | egrep "netman|batchman|jobman"</code> — are TWS processes running?<br><br>
        A <strong>full disk</strong> is the #1 cause of mass ABENDs — jobs can't write their output.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 3: Check a sample job log</summary>
      <div class="step-content">
        Pick one of the ABEND'd jobs and read its stdlist:<br><br>
        <code>conman sj SRV-BATCH-04#FIRST_FAILED_JOB;stdlist</code><br><br>
        Look for common error patterns: <strong>"Permission denied"</strong>, <strong>"No space left on device"</strong>, <strong>"Connection refused"</strong>, or exit codes 126/127.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 4: Fix the root cause, then rerun</summary>
      <div class="step-content">
        Fix the underlying issue (e.g., free disk space, restart TWS processes), then rerun the failed jobs:<br><br>
        <code>conman rr SRV-BATCH-04#@+state=abend</code><br><br>
        This reruns <strong>all ABEND'd jobs</strong> on that workstation. Monitor with <code>sj</code>.
      </div>
    </details>
  </div>
  <div class="scenario-debrief">
    <div class="debrief-title">✅ Key Concepts Tested</div>
    <ul class="debrief-list">
      <li>Multiple simultaneous failures → check the agent, not individual jobs</li>
      <li>Full disk is the most common cause of mass ABENDs</li>
      <li><code>rr @+state=abend</code> to bulk-rerun all failed jobs on a workstation</li>
      <li>Always check system resources: disk, memory, TWS processes</li>
    </ul>
  </div>
</div>

<!-- Scenario 8 -->
<div class="scenario-box">
  <div class="scenario-header">
    <span class="scenario-num">8</span>
    <span class="scenario-title">Job Stuck in EXEC — Possible Hung Process</span>
  </div>
  <div class="scenario-body">
    <div class="scenario-alert alert-amber">
      ⚠️ <strong>Alert:</strong> Job <code>DW_SERVER#NIGHTLY_ETL.LOAD_WAREHOUSE</code> has been in EXEC state for 4 hours. It normally completes in 45 minutes.
    </div>
    <details class="scenario-step">
      <summary>📋 Step 1: Verify the job is actually running</summary>
      <div class="step-content">
        Show the job details:<br><br>
        <code>conman sj DW_SERVER#NIGHTLY_ETL.LOAD_WAREHOUSE;single</code><br><br>
        Confirm it's in <strong>EXEC</strong> state. Note the <strong>start time</strong> — compare against normal run duration.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 2: Check the process on the server</summary>
      <div class="step-content">
        SSH to the agent server and find the underlying process:<br><br>
        <code>ps -ef | grep LOAD_WAREHOUSE</code><br><br>
        Check if the process is consuming CPU (<code>top</code>) or sitting idle. A process using 0% CPU for a long time is likely <strong>hung</strong> or <strong>waiting on a lock</strong>.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 3: Check for locks or database waits</summary>
      <div class="step-content">
        If it's a database job, the process may be waiting on a table lock or deadlock. Check with your DBA team or:<br><br>
        <code>lsof -p &lt;PID&gt;</code> — see what files/connections the process has open<br>
        <code>strace -p &lt;PID&gt;</code> — see what system call it's stuck on (Ctrl+C to stop)<br><br>
        If confirmed hung, document the evidence before taking action.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 4: Kill the process and handle in TWS</summary>
      <div class="step-content">
        If confirmed hung and approved to kill:<br><br>
        From conman: <code>conman kill DW_SERVER#NIGHTLY_ETL.LOAD_WAREHOUSE</code><br><br>
        If the conman kill doesn't work, SSH to the server and:<br>
        <code>kill &lt;PID&gt;</code> — try graceful first<br>
        <code>kill -9 &lt;PID&gt;</code> — force if needed<br><br>
        The job will go to ABEND. Then rerun: <code>conman rr DW_SERVER#NIGHTLY_ETL.LOAD_WAREHOUSE</code>
      </div>
    </details>
  </div>
  <div class="scenario-debrief">
    <div class="debrief-title">✅ Key Concepts Tested</div>
    <ul class="debrief-list">
      <li>EXEC for unusually long time → check the OS process, not just TWS</li>
      <li>Difference between <code>kill</code> (conman) vs <code>cancel</code> (cancel marks as FAIL, kill sends SIGTERM)</li>
      <li>Use <code>lsof</code> and <code>strace</code> to diagnose a hung process</li>
      <li>Always document evidence before killing a production process</li>
    </ul>
  </div>
</div>

<!-- Scenario 9 -->
<div class="scenario-box">
  <div class="scenario-header">
    <span class="scenario-num">9</span>
    <span class="scenario-title">JnextPlan Fails — No New Production Plan</span>
  </div>
  <div class="scenario-body">
    <div class="scenario-alert alert-red">
      🚨 <strong>Alert:</strong> The daily <code>JnextPlan</code> job on the MDM has failed. No new production plan was generated — yesterday's plan is still in effect.
    </div>
    <details class="scenario-step">
      <summary>📋 Step 1: Understand the impact</summary>
      <div class="step-content">
        <code>JnextPlan</code> generates the new Symphony file (production plan) for the next production period. <strong>If it fails, the old plan stays in effect.</strong><br><br>
        <strong>Impact:</strong>
        <ul>
          <li>Jobs from the previous day may re-run (carries forward)</li>
          <li>New jobs scheduled for today won't appear</li>
          <li>Schedule changes made in Composer won't take effect</li>
        </ul>
        This is a <strong>Sev 1</strong> situation.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 2: Check the JnextPlan log</summary>
      <div class="step-content">
        On the MDM, check the JnextPlan output:<br><br>
        <code>cat $TWS_HOME/stdlist/logs/JNEXTPLAN_*.log</code><br><br>
        Common failure reasons:
        <ul>
          <li><strong>Disk full</strong> — not enough space to write the new Symphony file</li>
          <li><strong>Database errors</strong> — corrupted scheduler objects</li>
          <li><strong>FTAs still running</strong> — JnextPlan waits for all agents to report end-of-day</li>
          <li><strong>Preproduction checks failed</strong> — invalid job or schedule definitions</li>
        </ul>
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 3: Address the root cause and rerun</summary>
      <div class="step-content">
        Fix the underlying issue based on the log:<br><br>
        <strong>If disk full:</strong> <code>df -h</code> → clean old stdlists or logs<br>
        <strong>If agents still running:</strong> Check remaining active jobs with <code>conman sj @#@+state=exec</code><br>
        <strong>If preproduction error:</strong> Fix the invalid object in Composer<br><br>
        Then rerun JnextPlan (coordinate with the TWS admin team — this impacts the entire environment).
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 4: Verify the new plan distributed</summary>
      <div class="step-content">
        After JnextPlan succeeds, verify agents received the new plan:<br><br>
        <code>conman sc @</code><br><br>
        Check the <strong>Run#</strong> column — all agents should show the <strong>same</strong> run number as the MDM. A mismatch means the agent didn't receive the new plan.
      </div>
    </details>
  </div>
  <div class="scenario-debrief">
    <div class="debrief-title">✅ Key Concepts Tested</div>
    <ul class="debrief-list">
      <li><code>JnextPlan</code> generates the daily production plan (Symphony file)</li>
      <li>Failed JnextPlan = old plan stays in effect → Sev 1</li>
      <li>Check the JnextPlan log for the specific failure reason</li>
      <li>After rerun, verify Run# matches across all agents via <code>sc @</code></li>
    </ul>
  </div>
</div>

<!-- Scenario 10 -->
<div class="scenario-box">
  <div class="scenario-header">
    <span class="scenario-num">10</span>
    <span class="scenario-title">Symphony Mismatch — Agent Has Old Run Number</span>
  </div>
  <div class="scenario-body">
    <div class="scenario-alert alert-amber">
      ⚠️ <strong>Symptom:</strong> <code>showcpus</code> shows workstation <code>FTA-PROD-07</code> with Run# <strong>1245</strong>, but the MDM is on Run# <strong>1246</strong>.
    </div>
    <details class="scenario-step">
      <summary>📋 Step 1: Understand what the mismatch means</summary>
      <div class="step-content">
        The <strong>Run#</strong> in <code>showcpus</code> tells you which Symphony file (production plan) each agent is running.<br><br>
        If an FTA's Run# is <strong>lower</strong> than the MDM's, it means the agent <strong>didn't receive the latest plan</strong> during JnextPlan. It's effectively running yesterday's schedule.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 2: Check the agent status</summary>
      <div class="step-content">
        <code>conman sc FTA-PROD-07;info</code><br><br>
        Check if the agent is <strong>linked</strong> (L flag). If unlinked, that's why it missed the new plan — fix the link first.<br><br>
        Also check: was the agent <strong>down</strong> during JnextPlan? Check uptime or logs.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 3: Reset the FTA</summary>
      <div class="step-content">
        If the agent is linked but still has the wrong Run#:<br><br>
        <code>conman resetFTA FTA-PROD-07</code><br><br>
        ⚠️ This wipes the agent's local Symphony, mailbox, and event queues. The agent will receive a fresh copy from the DM.<br><br>
        <strong>Alternative (less disruptive):</strong> Wait for the next JnextPlan — it will automatically distribute a new Symphony.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 4: Verify the fix</summary>
      <div class="step-content">
        After resetFTA or next JnextPlan:<br><br>
        <code>conman sc FTA-PROD-07</code><br><br>
        Confirm the <strong>Run#</strong> now matches the MDM. Also verify jobs are scheduling correctly: <code>conman sj FTA-PROD-07#@</code>
      </div>
    </details>
  </div>
  <div class="scenario-debrief">
    <div class="debrief-title">✅ Key Concepts Tested</div>
    <ul class="debrief-list">
      <li>Run# mismatch = agent is running an outdated Symphony file</li>
      <li><code>sc ;info</code> for detailed workstation info including version and timezone</li>
      <li><code>resetFTA</code> forces a fresh Symphony copy from the DM</li>
      <li>resetFTA is destructive — only use when necessary</li>
    </ul>
  </div>
</div>

<!-- Scenario 11 -->
<div class="scenario-box">
  <div class="scenario-header">
    <span class="scenario-num">11</span>
    <span class="scenario-title">Agent Shows LT State — One-Way Communication</span>
  </div>
  <div class="scenario-body">
    <div class="scenario-alert alert-amber">
      ⚠️ <strong>Symptom:</strong> Workstation <code>SRV-DATA-02</code> state flags show only <strong>LT</strong> instead of the healthy <strong>LT IJ</strong>. Jobs are submitted but never EXEC.
    </div>
    <details class="scenario-step">
      <summary>📋 Step 1: Understand LT vs LT IJ</summary>
      <div class="step-content">
        <table>
          <tr><th>State</th><th>Meaning</th></tr>
          <tr><td><strong>LT IJ</strong></td><td>Healthy — Linked, TCP, Initialized, Jobman running</td></tr>
          <tr><td><strong>LT</strong> only</td><td>Linked at network level, but batchman/jobman NOT started</td></tr>
          <tr><td><strong>L</strong> only</td><td>Linked via another path (possibly through a DM relay)</td></tr>
        </table><br>
        <strong>LT without IJ</strong> means the DM can reach the agent over the network, but the agent's production processes aren't running.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 2: Start the agent's production processes</summary>
      <div class="step-content">
        <code>conman start SRV-DATA-02</code><br><br>
        This tells the agent to start batchman, jobman, and mailman. After a successful start, the state should change to <strong>LT IJ</strong>.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 3: If start doesn't work — check processes on the server</summary>
      <div class="step-content">
        SSH to the agent:<br><br>
        <code>ps -ef | egrep "netman|batchman|jobman|mailman" | grep -v grep</code><br><br>
        If <strong>netman</strong> is not running, TWS is completely down — run <code>./StartUp</code><br>
        If netman is running but others are not — try <code>conman start</code> again from the DM<br>
        If processes are running but state is wrong — may need to stop/shut/restart the agent locally
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 4: Check for certificate or firewall issues</summary>
      <div class="step-content">
        If the link keeps dropping back to LT:<br><br>
        Check the agent logs for <strong>CURL errors</strong>:<br>
        <code>tail -200 $TWS_HOME/stdlist/logs/TWS_current.log | grep -i CURL</code><br><br>
        <strong>CURL error 35</strong> = SSL/TLS certificate problem<br>
        <strong>CURL error 7</strong> = Connection refused (firewall or port issue)<br>
        <strong>CURL error 52</strong> = Empty reply from server (agent process crashed)<br><br>
        Check the <code>ita.ini</code> file for correct MDM hostname and port settings.
      </div>
    </details>
  </div>
  <div class="scenario-debrief">
    <div class="debrief-title">✅ Key Concepts Tested</div>
    <ul class="debrief-list">
      <li>State flags: L = linked, T = TCP, I = initialized, J = jobman</li>
      <li>LT without IJ = network OK but production processes not started</li>
      <li>CURL errors in logs indicate certificate or network issues</li>
      <li><code>ita.ini</code> contains agent-to-MDM connection settings</li>
    </ul>
  </div>
</div>

<!-- Scenario 12 -->
<div class="scenario-box">
  <div class="scenario-header">
    <span class="scenario-num">12</span>
    <span class="scenario-title">Adding a New Job to the Production Plan</span>
  </div>
  <div class="scenario-body">
    <div class="scenario-alert alert-blue">
      📋 <strong>Request:</strong> A new nightly data sync job needs to be added to workstation <code>SRV-SYNC-01</code>. It should run after <code>ETL_EXTRACT</code> completes and before <code>REPORT_GEN</code>.
    </div>
    <details class="scenario-step">
      <summary>📋 Step 1: Define the job in Composer (database)</summary>
      <div class="step-content">
        Use <code>composer</code> to create the new job definition:<br><br>
        <code>composer</code><br>
        <code>new j=SRV-SYNC-01#DATA_SYNC_JOB</code><br><br>
        Set the script path, logon user, recovery options, and any other properties. Then:<br>
        <code>save</code><br><br>
        This adds the job to the <strong>database</strong> only — it won't appear in the current plan yet.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 2: Add or update the job stream</summary>
      <div class="step-content">
        Add the job to the appropriate job stream with dependencies:<br><br>
        <code>composer mod js=SRV-SYNC-01#NIGHTLY_SYNC_STREAM</code><br><br>
        Define the <strong>follows</strong> dependency: <code>DATA_SYNC_JOB follows ETL_EXTRACT</code><br>
        Make <code>REPORT_GEN</code> follow <code>DATA_SYNC_JOB</code><br><br>
        <code>save</code>
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 3: Add to the current plan with ad-doc</summary>
      <div class="step-content">
        If the new job needs to run <strong>today</strong> (before the next JnextPlan):<br><br>
        <code>conman addsched SRV-SYNC-01#NIGHTLY_SYNC_STREAM</code><br><br>
        Or add just the single job ad-hoc:<br>
        <code>conman sbd 'SRV-SYNC-01#"/path/to/sync.sh";logon=batchuser;alias=DATA_SYNC_TEST'</code><br><br>
        If it can wait until tomorrow, the next <code>JnextPlan</code> will automatically include it.
      </div>
    </details>
    <details class="scenario-step">
      <summary>📋 Step 4: Verify in the current plan</summary>
      <div class="step-content">
        After JnextPlan runs (or after using addsched):<br><br>
        <code>conman sj SRV-SYNC-01#NIGHTLY_SYNC_STREAM.DATA_SYNC_JOB</code><br><br>
        Verify:<br>
        ✅ Job appears in the plan<br>
        ✅ Dependencies are correct (<code>dj</code> to see follows)<br>
        ✅ Correct logon user and script path<br><br>
        <code>conman dj SRV-SYNC-01#NIGHTLY_SYNC_STREAM.DATA_SYNC_JOB</code>
      </div>
    </details>
  </div>
  <div class="scenario-debrief">
    <div class="debrief-title">✅ Key Concepts Tested</div>
    <ul class="debrief-list">
      <li>Composer = database (permanent). <code>conman</code> = current plan (today only)</li>
      <li>New definitions only appear after the next <code>JnextPlan</code> unless added via <code>addsched</code></li>
      <li><code>follows</code> keyword creates predecessor dependencies between jobs</li>
      <li><code>dj</code> to verify job dependencies in the current plan</li>
    </ul>
  </div>
</div>

---

<p style="text-align: center; color: #94a3b8; margin-top: 2rem; font-size: 0.85rem;">🎯 Practice talking through these scenarios out loud — that's how interviews work!</p>

