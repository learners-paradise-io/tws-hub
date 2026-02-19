# 🏆 Timed Quiz

<div class="section-banner">
  <span class="banner-icon">⏱️</span>
  <span class="banner-text">20 questions. 10 minutes. Test yourself under real interview pressure. Click an answer to see if you're right!</span>
</div>

---

<div class="quiz-header" id="quizHeader">
  <div class="quiz-timer" id="quizTimer">⏱️ <span id="timerDisplay">10:00</span></div>
  <div class="quiz-score" id="quizScore">Score: 0 / 20</div>
  <div class="quiz-progress"><div class="quiz-progress-bar" id="quizProgressBar" style="width:0%"></div></div>
</div>

<div id="quizContainer">

  <div class="quiz-question" id="q1">
    <div class="quiz-q-num">Question 1 of 20</div>
    <div class="quiz-q-text">What is the primary role of batchman?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(1,this,'b')"><span class="opt-letter">A</span> Routes messages between workstations</div>
      <div class="quiz-opt" onclick="answer(1,this,'b')"><span class="opt-letter">B</span> Interacts with and updates the Symphony file</div>
      <div class="quiz-opt" onclick="answer(1,this,'b')"><span class="opt-letter">C</span> Launches individual jobs</div>
      <div class="quiz-opt" onclick="answer(1,this,'b')"><span class="opt-letter">D</span> Listens for network connections</div>
    </div>
    <div class="quiz-explain">Batchman is the Production Control process — it interacts directly with the Symphony file and is the <strong>only</strong> process that can update it.</div>
  </div>

  <div class="quiz-question" id="q2">
    <div class="quiz-q-num">Question 2 of 20</div>
    <div class="quiz-q-text">What does FAIL mean as a job state?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(2,this,'a')"><span class="opt-letter">A</span> The job was unable to launch at all</div>
      <div class="quiz-opt" onclick="answer(2,this,'a')"><span class="opt-letter">B</span> The job ran but exited with a non-zero code</div>
      <div class="quiz-opt" onclick="answer(2,this,'a')"><span class="opt-letter">C</span> The job was cancelled by an operator</div>
      <div class="quiz-opt" onclick="answer(2,this,'a')"><span class="opt-letter">D</span> The job is below the fence priority</div>
    </div>
    <div class="quiz-explain">FAIL means the job was unable to launch. Common causes: wrong credentials, missing script, locked user ID. There is no job log for a FAIL.</div>
  </div>

  <div class="quiz-question" id="q3">
    <div class="quiz-q-num">Question 3 of 20</div>
    <div class="quiz-q-text">Which command shows when the current production plan was generated?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(3,this,'c')"><span class="opt-letter">A</span> conman showplan</div>
      <div class="quiz-opt" onclick="answer(3,this,'c')"><span class="opt-letter">B</span> composer dis plan</div>
      <div class="quiz-opt" onclick="answer(3,this,'c')"><span class="opt-letter">C</span> planman showinfo</div>
      <div class="quiz-opt" onclick="answer(3,this,'c')"><span class="opt-letter">D</span> conman listsym</div>
    </div>
    <div class="quiz-explain"><code>planman showinfo</code> displays information about when the current plan was generated.</div>
  </div>

  <div class="quiz-question" id="q4">
    <div class="quiz-q-num">Question 4 of 20</div>
    <div class="quiz-q-text">What does `conman start` actually start?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(4,this,'d')"><span class="opt-letter">A</span> Only netman</div>
      <div class="quiz-opt" onclick="answer(4,this,'d')"><span class="opt-letter">B</span> Netman and batchman</div>
      <div class="quiz-opt" onclick="answer(4,this,'d')"><span class="opt-letter">C</span> Only batchman and jobman</div>
      <div class="quiz-opt" onclick="answer(4,this,'d')"><span class="opt-letter">D</span> Appservman, batchman, jobman, and mailman</div>
    </div>
    <div class="quiz-explain"><code>conman start</code> starts appservman, batchman, jobman, and mailman. Netman is started by the <code>StartUp</code> command.</div>
  </div>

  <div class="quiz-question" id="q5">
    <div class="quiz-q-num">Question 5 of 20</div>
    <div class="quiz-q-text">What is the correct order for shutting down TWS?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(5,this,'b')"><span class="opt-letter">A</span> shut → stop</div>
      <div class="quiz-opt" onclick="answer(5,this,'b')"><span class="opt-letter">B</span> stop → shut</div>
      <div class="quiz-opt" onclick="answer(5,this,'b')"><span class="opt-letter">C</span> stop → kill → shut</div>
      <div class="quiz-opt" onclick="answer(5,this,'b')"><span class="opt-letter">D</span> They can be run in any order</div>
    </div>
    <div class="quiz-explain"><code>stop</code> halts batchman/jobman/mailman first, then <code>shut</code> stops netman. Always stop production processes before shutting down the network.</div>
  </div>

  <div class="quiz-question" id="q6">
    <div class="quiz-q-num">Question 6 of 20</div>
    <div class="quiz-q-text">Which composer return code means "syntax error"?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(6,this,'d')"><span class="opt-letter">A</span> 4</div>
      <div class="quiz-opt" onclick="answer(6,this,'d')"><span class="opt-letter">B</span> 8</div>
      <div class="quiz-opt" onclick="answer(6,this,'d')"><span class="opt-letter">C</span> 16</div>
      <div class="quiz-opt" onclick="answer(6,this,'d')"><span class="opt-letter">D</span> 32</div>
    </div>
    <div class="quiz-explain">Composer return codes: 0=success, 4=warning, 8=error, 16=failed, <strong>32=syntax error</strong>.</div>
  </div>

  <div class="quiz-question" id="q7">
    <div class="quiz-q-num">Question 7 of 20</div>
    <div class="quiz-q-text">What happens when you cancel a running job?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(7,this,'c')"><span class="opt-letter">A</span> The job stops immediately</div>
      <div class="quiz-opt" onclick="answer(7,this,'c')"><span class="opt-letter">B</span> The job is killed and successors are released</div>
      <div class="quiz-opt" onclick="answer(7,this,'c')"><span class="opt-letter">C</span> The job keeps running but successor dependencies are released</div>
      <div class="quiz-opt" onclick="answer(7,this,'c')"><span class="opt-letter">D</span> The job and all successors are stopped</div>
    </div>
    <div class="quiz-explain">If a running job is cancelled, it will <strong>continue to run</strong>. To stop it, you must <strong>kill</strong> it. Cancelling releases successor dependencies.</div>
  </div>

  <div class="quiz-question" id="q8">
    <div class="quiz-q-num">Question 8 of 20</div>
    <div class="quiz-q-text">CPU state flag "T" means…?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(8,this,'b')"><span class="opt-letter">A</span> TWS is running</div>
      <div class="quiz-opt" onclick="answer(8,this,'b')"><span class="opt-letter">B</span> FTA directly linked to this DM via TCP/IP</div>
      <div class="quiz-opt" onclick="answer(8,this,'b')"><span class="opt-letter">C</span> Timer is active</div>
      <div class="quiz-opt" onclick="answer(8,this,'b')"><span class="opt-letter">D</span> Monman is running</div>
    </div>
    <div class="quiz-explain">The <strong>T</strong> flag means the link is defined as TCP/IP — the FTA is directly linked to this DM.</div>
  </div>

  <div class="quiz-question" id="q9">
    <div class="quiz-q-num">Question 9 of 20</div>
    <div class="quiz-q-text">What is the correct procedure after changing a batch user's password in AD?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(9,this,'a')"><span class="opt-letter">A</span> composer mod user → altpass → test with sbd → release limits</div>
      <div class="quiz-opt" onclick="answer(9,this,'a')"><span class="opt-letter">B</span> altpass → composer mod user → release limits</div>
      <div class="quiz-opt" onclick="answer(9,this,'a')"><span class="opt-letter">C</span> Only altpass is needed</div>
      <div class="quiz-opt" onclick="answer(9,this,'a')"><span class="opt-letter">D</span> Only composer mod user is needed</div>
    </div>
    <div class="quiz-explain">After AD changes the password: <code>composer mod user</code> updates the database, <code>altpass</code> pushes it to the live plan, then test with <code>sbd</code> before releasing limits.</div>
  </div>

  <div class="quiz-question" id="q10">
    <div class="quiz-q-num">Question 10 of 20</div>
    <div class="quiz-q-text">What does `conman setsym 5\&` do?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(10,this,'b')"><span class="opt-letter">A</span> Sets the Symphony file version to 5</div>
      <div class="quiz-opt" onclick="answer(10,this,'b')"><span class="opt-letter">B</span> Switches conman to use the Symphony log from 5 days ago</div>
      <div class="quiz-opt" onclick="answer(10,this,'b')"><span class="opt-letter">C</span> Shows the 5th entry in the Symphony log</div>
      <div class="quiz-opt" onclick="answer(10,this,'b')"><span class="opt-letter">D</span> Sets the Symphony file limit to 5</div>
    </div>
    <div class="quiz-explain"><code>setsym</code> selects a Symphony log file by number of days prior. The <code>\&</code> causes conman to prompt for another command after switching.</div>
  </div>

  <div class="quiz-question" id="q11">
    <div class="quiz-q-num">Question 11 of 20</div>
    <div class="quiz-q-text">Which process is responsible for launching jobs?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(11,this,'c')"><span class="opt-letter">A</span> batchman</div>
      <div class="quiz-opt" onclick="answer(11,this,'c')"><span class="opt-letter">B</span> mailman</div>
      <div class="quiz-opt" onclick="answer(11,this,'c')"><span class="opt-letter">C</span> jobman</div>
      <div class="quiz-opt" onclick="answer(11,this,'c')"><span class="opt-letter">D</span> netman</div>
    </div>
    <div class="quiz-explain">Jobman launches jobs under batchman's direction and reports status back to mailman. It also sets the environment as defined in jobmanrc scripts.</div>
  </div>

  <div class="quiz-question" id="q12">
    <div class="quiz-q-num">Question 12 of 20</div>
    <div class="quiz-q-text">What should you NOT do when an Unlink alert fires?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(12,this,'c')"><span class="opt-letter">A</span> Check the workstation status</div>
      <div class="quiz-opt" onclick="answer(12,this,'c')"><span class="opt-letter">B</span> Issue link and start commands</div>
      <div class="quiz-opt" onclick="answer(12,this,'c')"><span class="opt-letter">C</span> Acknowledge (Ack) the alert</div>
      <div class="quiz-opt" onclick="answer(12,this,'c')"><span class="opt-letter">D</span> Run a test ad-hoc job</div>
    </div>
    <div class="quiz-explain">Never Ack an Unlink alert — if the workstation re-unlinks, it won't re-alert. Use <strong>Close</strong> instead.</div>
  </div>

  <div class="quiz-question" id="q13">
    <div class="quiz-q-num">Question 13 of 20</div>
    <div class="quiz-q-text">What does the STUCK state mean in TWS?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(13,this,'d')"><span class="opt-letter">A</span> A job is running too slowly</div>
      <div class="quiz-opt" onclick="answer(13,this,'d')"><span class="opt-letter">B</span> A job has exceeded its deadline</div>
      <div class="quiz-opt" onclick="answer(13,this,'d')"><span class="opt-letter">C</span> A job can't find its script file</div>
      <div class="quiz-opt" onclick="answer(13,this,'d')"><span class="opt-letter">D</span> A job stream's execution is interrupted and needs operator intervention</div>
    </div>
    <div class="quiz-explain">STUCK applies only to job streams — it means execution is interrupted and requires operator intervention. Check for abended or held jobs.</div>
  </div>

  <div class="quiz-question" id="q14">
    <div class="quiz-q-num">Question 14 of 20</div>
    <div class="quiz-q-text">How do you detect and fix a "hung jobman"?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(14,this,'a')"><span class="opt-letter">A</span> Issue start command — if it doesn't say "already started", jobman was hung</div>
      <div class="quiz-opt" onclick="answer(14,this,'a')"><span class="opt-letter">B</span> Run resetFTA on the workstation</div>
      <div class="quiz-opt" onclick="answer(14,this,'a')"><span class="opt-letter">C</span> Kill all running jobs and restart</div>
      <div class="quiz-opt" onclick="answer(14,this,'a')"><span class="opt-letter">D</span> Check netman logs for errors</div>
    </div>
    <div class="quiz-explain">Issue the <code>start</code> command. If you <strong>don't</strong> get "Jobman is already started", it was hung. Issue start a second time to confirm it's now working.</div>
  </div>

  <div class="quiz-question" id="q15">
    <div class="quiz-q-num">Question 15 of 20</div>
    <div class="quiz-q-text">What happens to the old DM after a `switchmgr` command?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(15,this,'b')"><span class="opt-letter">A</span> It shuts down completely</div>
      <div class="quiz-opt" onclick="answer(15,this,'b')"><span class="opt-letter">B</span> It becomes an FTA</div>
      <div class="quiz-opt" onclick="answer(15,this,'b')"><span class="opt-letter">C</span> It becomes a Backup DM</div>
      <div class="quiz-opt" onclick="answer(15,this,'b')"><span class="opt-letter">D</span> It goes into maintenance mode</div>
    </div>
    <div class="quiz-explain">After <code>switchmgr</code>, the old DM becomes an FTA. When <strong>JnextPlan</strong> is run on the old DM, it automatically switches back to being the DM.</div>
  </div>

  <div class="quiz-question" id="q16">
    <div class="quiz-q-num">Question 16 of 20</div>
    <div class="quiz-q-text">What does the `altpass` command do?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(16,this,'c')"><span class="opt-letter">A</span> Changes the password in the TWS database permanently</div>
      <div class="quiz-opt" onclick="answer(16,this,'c')"><span class="opt-letter">B</span> Changes the AD password for a user</div>
      <div class="quiz-opt" onclick="answer(16,this,'c')"><span class="opt-letter">C</span> Changes the password only in the current production plan</div>
      <div class="quiz-opt" onclick="answer(16,this,'c')"><span class="opt-letter">D</span> Resets the password to default</div>
    </div>
    <div class="quiz-explain"><code>altpass</code> alters the user password in the <strong>current plan only</strong>. Use <code>composer mod user</code> to update the database for future plans.</div>
  </div>

  <div class="quiz-question" id="q17">
    <div class="quiz-q-num">Question 17 of 20</div>
    <div class="quiz-q-text">If a workstation limit is set to zero, which jobs can still launch?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(17,this,'b')"><span class="opt-letter">A</span> No jobs at all</div>
      <div class="quiz-opt" onclick="answer(17,this,'b')"><span class="opt-letter">B</span> Only jobs with hi or go priority</div>
      <div class="quiz-opt" onclick="answer(17,this,'b')"><span class="opt-letter">C</span> Only ad-hoc jobs submitted via sbd</div>
      <div class="quiz-opt" onclick="answer(17,this,'b')"><span class="opt-letter">D</span> Only jobs that have already been introduced</div>
    </div>
    <div class="quiz-explain">When limit is 0, only <strong>hi</strong> or <strong>go</strong> priority jobs can launch. This is used to effectively hold batch on a workstation.</div>
  </div>

  <div class="quiz-question" id="q18">
    <div class="quiz-q-num">Question 18 of 20</div>
    <div class="quiz-q-text">What is the "DELAYED" proactive alert status?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(18,this,'a')"><span class="opt-letter">A</span> Job has not started and the scheduled worry time has passed</div>
      <div class="quiz-opt" onclick="answer(18,this,'a')"><span class="opt-letter">B</span> Job is running longer than expected</div>
      <div class="quiz-opt" onclick="answer(18,this,'a')"><span class="opt-letter">C</span> Job's deadline has passed without starting</div>
      <div class="quiz-opt" onclick="answer(18,this,'a')"><span class="opt-letter">D</span> Job has completed past its deadline</div>
    </div>
    <div class="quiz-explain"><strong>Delayed</strong> = job hasn't started and worry time has passed. <strong>Slow</strong> = running past worry time. <strong>Expired</strong> = deadline passed, not started. <strong>Overdue</strong> = deadline passed, still running.</div>
  </div>

  <div class="quiz-question" id="q19">
    <div class="quiz-q-num">Question 19 of 20</div>
    <div class="quiz-q-text">What does `resetFTA` do?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(19,this,'d')"><span class="opt-letter">A</span> Restarts all FTA processes</div>
      <div class="quiz-opt" onclick="answer(19,this,'d')"><span class="opt-letter">B</span> Relinks the FTA to its Domain Manager</div>
      <div class="quiz-opt" onclick="answer(19,this,'d')"><span class="opt-letter">C</span> Clears the FTA's job history</div>
      <div class="quiz-opt" onclick="answer(19,this,'d')"><span class="opt-letter">D</span> Recovers a corrupt Symphony file on the FTA, but loses queued events and status</div>
    </div>
    <div class="quiz-explain"><code>resetFTA</code> recovers a corrupt Symphony file but causes <strong>loss of events, job status, mailbox messages, and tomaster message queues</strong>.</div>
  </div>

  <div class="quiz-question" id="q20">
    <div class="quiz-q-num">Question 20 of 20</div>
    <div class="quiz-q-text">What is the difference between the `stop` and `shut` commands?</div>
    <div class="quiz-options">
      <div class="quiz-opt" onclick="answer(20,this,'a')"><span class="opt-letter">A</span> stop halts batchman/jobman/mailman; shut stops netman</div>
      <div class="quiz-opt" onclick="answer(20,this,'a')"><span class="opt-letter">B</span> stop halts netman; shut stops batchman</div>
      <div class="quiz-opt" onclick="answer(20,this,'a')"><span class="opt-letter">C</span> They do the same thing</div>
      <div class="quiz-opt" onclick="answer(20,this,'a')"><span class="opt-letter">D</span> stop pauses jobs; shut kills them</div>
    </div>
    <div class="quiz-explain"><code>stop</code> stops appservman, batchman, jobman, and mailman (production processes). <code>shut</code> stops netman (the network daemon). Always stop before shut.</div>
  </div>

</div>

<div class="quiz-results" id="quizResults">
  <div style="font-size: 2rem;">🏆</div>
  <div class="result-score" id="resultScore">0/20</div>
  <div class="result-grade" id="resultGrade"></div>
  <div class="result-msg" id="resultMsg"></div>
</div>



<p style="text-align: center; color: #94a3b8; margin-top: 2rem; font-size: 0.85rem;">⏱️ Beat the clock and aim for 18/20 or higher!</p>
