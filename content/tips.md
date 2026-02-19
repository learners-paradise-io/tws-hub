# 💬 Interview Tips & Answer Frameworks

<div class="section-banner">
  <span class="banner-icon">🎯</span>
  <span class="banner-text">Practical strategies for answering TWS interview questions with confidence. Study the frameworks, practice the model answers, and avoid the red flags.</span>
</div>

---

## 🌟 The STAR Framework — Structure Every Answer

Most interviewers evaluate how you think, not just what you know. Use STAR to structure operational and troubleshooting answers:

<div class="star-box">
  <div class="star-step star-s">
    <div class="star-letter">S</div>
    <div class="star-label">Situation</div>
    <div class="star-desc">Describe the context — which environment, what was running</div>
  </div>
  <div class="star-step star-t">
    <div class="star-letter">T</div>
    <div class="star-label">Task</div>
    <div class="star-desc">What was the problem? What needed to be resolved?</div>
  </div>
  <div class="star-step star-a">
    <div class="star-letter">A</div>
    <div class="star-label">Action</div>
    <div class="star-desc">The specific steps and commands you executed</div>
  </div>
  <div class="star-step star-r">
    <div class="star-letter">R</div>
    <div class="star-label">Result</div>
    <div class="star-desc">The outcome — was it resolved? What did you learn?</div>
  </div>
</div>

### Example: "Tell me about a time you resolved a batch failure."

<div class="model-answer">
  <strong>S:</strong> "During an overnight batch run, our monitoring console showed a critical data load job had ABEND'd on one of our production servers."<br>
  <strong>T:</strong> "I needed to diagnose the failure and get the job running again before the morning reports deadline."<br>
  <strong>A:</strong> "First, I checked the stdlist log using <code>sj</code> with the <code>;stdlist</code> option to find the error details. The log showed a database connection timeout. I checked our Internal-SOP documentation which said to rerun once. I issued <code>conman rr</code> on the job, monitored it with <code>sj</code>, and it completed successfully on the second run."<br>
  <strong>R:</strong> "The job completed before the deadline. I documented the intermittent DB timeout and opened a ticket for the DBA team to investigate."
</div>

---

## 🎯 Top 10 Most-Asked Questions + How to Answer Them

### 1. "What are the core TWS processes and what do they do?"

<div class="model-answer">
  <strong>Keep it simple and use analogies:</strong><br>
  "There are three core processes. <strong>Mailman</strong> routes messages between workstations — think of it as the postal service. <strong>Batchman</strong> is the conductor — it controls production by reading and updating the Symphony file. It's the <em>only</em> process that can update the Symphony file. <strong>Jobman</strong> is the worker — it launches individual jobs under batchman's direction and tracks their status."
</div>

### 2. "What is the Symphony file?"

<div class="model-answer">
  "The Symphony file is the production plan. It gets distributed to all workstations at the start of the production period. It contains all the jobs and schedules that need to run. Only batchman can update it."
</div>

### 3. "Explain the difference between ABEND and FAIL."

<div class="model-answer">
  "This is a critical difference. <strong>ABEND</strong> means the job <em>did run</em> but terminated with a non-zero exit code — so there will be a job log to check. <strong>FAIL</strong> means the job never started at all — common causes are wrong credentials, a missing script, or a locked user ID. There is no job log for a FAIL."
</div>

### 4. "Walk me through the password change process."

<div class="model-answer">
  "I remember this as <strong>H-C-M-A-T-R</strong>: First, <strong>Hold</strong> the batch by setting limits to zero. Let running jobs complete, then confirm the AD team can <strong>Change</strong> the password. Next, <strong>Modify</strong> the user in the database with <code>composer mod user</code>. Then push to the live plan with <strong>AltPass</strong>. <strong>Test</strong> with an ad-hoc <code>sbd</code> job. Finally, <strong>Release</strong> the limits back to default."
</div>

### 5. "What happens when an agent goes unlinked?"

<div class="model-answer">
  "First, I check the workstation with <code>showcpus</code>. If the limit is zero, it was intentionally taken offline — I note it and move on. Otherwise, I issue <code>link</code> then <code>start</code> in that order, run a <code>hostname</code> test job with <code>sbd</code> to verify, and escalate if it's still broken. Important: I never Acknowledge unlink alerts — I use Close instead, because Acking prevents re-alerting."
</div>

### 6. "What is the difference between Composer and Conman?"

<div class="model-answer">
  "<strong>Composer</strong> manages definitions in the TWS database — think of it as design time. You use it to add, modify, or extract job definitions, schedules, workstations, and calendars. <strong>Conman</strong> manages the live production plan — think of it as runtime. You use it to monitor running jobs, rerun failed jobs, link agents, and submit ad-hoc commands."
</div>

### 7. "How do you troubleshoot a job in HOLD?"

<div class="model-answer">
  "I use <code>dj</code> (display job) to see what dependencies are blocking it — could be a predecessor job, a file dependency, a time window, a prompt, or the fence. If a predecessor is abended, I fix that first. If it's a file, I check with <code>showfiles</code>. I also check if the entire job stream is on hold, not just the individual job."
</div>

### 8. "How would you switch the Domain Manager?"

<div class="model-answer">
  "I'd use <code>switchmgr domain;newDM</code>. The backup DM must have full-status set to on. After the switch, the old DM becomes an FTA. On the new DM, I'd increase <code>evtsize</code> for the old DM's mailbox during maintenance. To switch back, the simplest method is running <strong>JnextPlan</strong> on the old DM — it automatically reclaims the DM role."
</div>

### 9. "What is an FTA and why is it important?"

<div class="model-answer">
  "A <strong>Fault-Tolerant Agent</strong> can continue running jobs even when disconnected from its Domain Manager. It keeps a local copy of the Symphony file and queues up status updates. When it reconnects, it sends all queued messages back to the DM. This makes the architecture resilient — a network blip doesn't stop production."
</div>

### 10. "What proactive alerts does TWS have and what do they mean?"

<div class="model-answer">
  "TWS has four alert types based on timing. <strong>Delayed</strong>: the job hasn't started and the worry time has passed. <strong>Slow</strong>: the job is running longer than expected past the worry time. <strong>Expired</strong>: the deadline passed and the job never started. <strong>Overdue</strong>: the deadline passed and the job is still running. All proactive alerts should be treated like abends from an escalation standpoint."
</div>

---

## 🚩 Red Flags — What NOT to Do

<div class="red-flag">❌ <strong>Don't guess commands.</strong> If you're unsure, say "I'd look it up in the documentation" rather than making up syntax. Interviewers spot fake commands instantly.</div>

<div class="red-flag">❌ <strong>Don't confuse Composer and Conman.</strong> Composer = database definitions (design time). Conman = live plan (runtime). Mixing them up is an instant red flag.</div>

<div class="red-flag">❌ <strong>Don't say "I'd just rerun it" without checking the log first.</strong> Always say you'd check the stdlist or error log BEFORE attempting a rerun.</div>

<div class="red-flag">❌ <strong>Don't say ABEND and FAIL are the same thing.</strong> ABEND = ran but failed (check log). FAIL = never started (check credentials/script).</div>

<div class="red-flag">❌ <strong>Don't forget the shutdown order.</strong> Always <code>stop</code> before <code>shut</code>. Saying it backwards shows you haven't operated TWS in production.</div>

<div class="red-flag">❌ <strong>Don't say "I'd kill the job" when asked about cancel.</strong> Kill and cancel have different behaviors — know the difference.</div>

---

## ✅ Confidence Boosters — What TO Do

<div class="green-flag">✅ <strong>Use command shorthand naturally.</strong> Saying "I'd run <code>sj</code>" sounds more experienced than "I'd run <code>showjobs</code>." Use both — "I'd check with <code>showjobs</code> — or <code>sj</code> for short."</div>

<div class="green-flag">✅ <strong>Mention the Symphony file by name.</strong> It shows you understand TWS internals, not just the UI.</div>

<div class="green-flag">✅ <strong>Reference mnemonics.</strong> Saying "I remember the password change process as H-C-M-A-T-R" shows you've structured your knowledge.</div>

<div class="green-flag">✅ <strong>Say "I don't know, but here's how I'd find out."</strong> Much better than guessing. Example: "I'm not sure of the exact syntax, but I'd use <code>conman help</code> or check the IBM documentation."</div>

<div class="green-flag">✅ <strong>Walk through your thought process.</strong> Interviewers want to see HOW you think, not just the right answer. Narrate: "First I'd check X, then Y, then decide whether to Z."</div>

<div class="green-flag">✅ <strong>Mention severity levels.</strong> When discussing escalation, specify: "If there's active batch remaining, I'd open a Sev 2C. If only maintenance jobs, a Sev 3." This shows production awareness.</div>

---

## 🗣️ Power Phrases — Templates You Can Reuse

| Situation | Template |
|-----------|----------|
| **Explaining a process** | "In simple terms, [process] is responsible for [one-liner]. Think of it as [analogy]." |
| **Describing troubleshooting** | "My first step would always be to [check X]. Based on what I find, I'd then [action Y]." |
| **Handling unknowns** | "I haven't encountered that specific scenario, but based on my understanding of [related concept], I would approach it by [logical step]." |
| **Showing experience** | "In my experience working with TWS, the most common cause of [problem] is [cause], so I'd check that first." |
| **Escalation** | "If the issue isn't resolved after [first steps], I'd escalate by opening a [severity level] ticket with [details included]." |

---

## 📋 Pre-Interview Checklist

- [ ] Can you name and explain the 3 core processes?
- [ ] Do you know the difference between ABEND and FAIL?
- [ ] Can you walk through the password change process?
- [ ] Do you know what to do for an unlinked agent?
- [ ] Can you explain Composer vs Conman?
- [ ] Do you know the startup and shutdown order?
- [ ] Can you explain the 4 proactive alert types?
- [ ] Do you know what `altpass` vs `composer mod user` does?
- [ ] Can you describe the switchmgr process?
- [ ] Are you comfortable with conman command shortcuts?

> If you can check off all 10, you're ready. 💪

---

<p style="text-align: center; color: #94a3b8; margin-top: 2rem; font-size: 0.85rem;">🎤 Practice saying these answers out loud — that's how you build real interview confidence!</p>
