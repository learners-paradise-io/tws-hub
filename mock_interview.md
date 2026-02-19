# 🎤 Mock Interview Practice

Test your knowledge of IBM Workload Scheduler (TWS). Try to answer the question in your head before clicking to reveal the answer.

## 🧠 Core Architecture & Processes

<details>
<summary><strong>Q1: What are the three main processes in TWS and what is the specific function of 'Batchman'?</strong></summary>

**Answer:**
The three core processes are:
1.  **Mailman:** Routes messages to local or remote workstations.
2.  **Batchman:** The Production Control process. It is the **only** process that can update the Symphony file (the production plan). It distributes the plan and updates it based on job status.
3.  **Jobman:** Launches jobs under the direction of Batchman and reports status back.

[🔗 Reference: Core Processes](content/learn.md?id=core-processes)
</details>

<details>
<summary><strong>Q2: You need to restart the TWS agent on a Unix server. What is the standard sequence of commands?</strong></summary>

**Answer:**
1.  Log in as the TWS user (e.g., `maestro` or via `sudo`).
2.  Run `conman "stop;wait"` to stop processing.
3.  Run `conman "shut;wait"` to stop the network management process (netman).
4.  Verify processes are down with `ps -ef | grep ...`.
5.  Run `./StartUp` (or `StartUpLwa`) to start services again.

[🔗 Reference: Server Restart Procedure](content/learn.md?id=server-restart-procedure)
</details>

<details>
<summary><strong>Q11: What is the purpose of the 'Netman' process?</strong></summary>

**Answer:**
`netman` is the Network Management process. It is the persistent daemon that listens for connection requests from other workstations and spawns the `mailman` or `batchman` processes to handle them. It is started/stopped via `StartUp`/`shut`.

[🔗 Reference: Core Processes](content/learn.md?id=core-processes)
</details>

<details>
<summary><strong>Q12: Which process is responsible for setting the job environment from '.jobmanrc'?</strong></summary>

**Answer:**
`jobman`. It is responsible for tracking job states and setting the environment as defined in `jobmanrc` and `.jobmanrc` scripts when launching jobs.

[🔗 Reference: Core Processes](content/learn.md?id=jobman)
</details>

<details>
<summary><strong>Q37: What is 'Monman' and how do you start it?</strong></summary>

**Answer:**
`monman` is the **Monitoring Agent**. It runs the event monitoring engine (for Event Rules). You start it with `conman startmon` and stop it with `conman stopmon`.

[🔗 Reference: Startup and Shutdown Commands](content/learn.md?id=startup-and-shutdown-commands)
</details>

---

## ⌨️ Command Line (Conman & Composer)

<details>
<summary><strong>Q3: How would you link a Fault-Tolerant Agent (FTA) named 'AGENT01' that is currently unlinked?</strong></summary>

**Answer:**
Use the `conman` tool:
```bash
conman link AGENT01
```
If it doesn't link immediately, you might need to check if the `batchman` process is running on the agent. If not, you might need to run `conman start AGENT01`.

[🔗 Reference: Linking and Starting](content/learn.md?id=linking-and-starting)
</details>

<details>
<summary><strong>Q4: What is the difference between 'conman stop' and 'conman shut'?</strong></summary>

**Answer:**
*   **`conman stop`**: Stops the production processes like `batchman`, `jobman`, and `mailman`. The agent stays linked to the network (netman remains up).
*   **`conman shut`**: Stops the network management process (`netman`) and the WebSphere Application Server (on Unix). This effectively cuts the agent off from the TWS network.

[🔗 Reference: Startup and Shutdown Commands](content/learn.md?id=startup-and-shutdown-commands)
</details>

<details>
<summary><strong>Q5: How do you display the definition of a job named 'job1' on workstation 'ws1' using Composer?</strong></summary>

**Answer:**
Use the `display` (or `dis`) command:
```bash
composer dis j=ws1#job1
```
(Note: `j` is the shortcut for `job definition`).

[🔗 Reference: Composer Display Commands](content/learn.md?id=display-commands)
</details>

<details>
<summary><strong>Q13: How can you check the event size of the 'MDM.msg' mailbox file on the Backup Domain Manager?</strong></summary>

**Answer:**
Use the `evtsize` command:
```bash
evtsize -show 'MDM'.msg
```

[🔗 Reference: Domain Manager Operations](content/learn.md?id=domain-manager-operations)
</details>

<details>
<summary><strong>Q14: What command would you use to find all jobs matching the name 'BACKUP' on *any* workstation?</strong></summary>

**Answer:**
```bash
conman sj @#BACKUP
```
The `@` symbol acts as a wildcard for the workstation name.

[🔗 Reference: Useful Commands](content/learn.md?id=find-jobs-by-name)
</details>

<details>
<summary><strong>Q15: How do you modify a user definition in the database using Composer?</strong></summary>

**Answer:**
Use the `modify` command:
```bash
composer mod user=workstation#username
```
This locks the object, opens it in a temporary file for editing, and replaces it upon saving.

[🔗 Reference: Password Change Process](content/learn.md?id=password-change-process)
</details>

<details>
<summary><strong>Q16: Which command shows the path to a job's 'stdlist' (log file) for a specific date?</strong></summary>

**Answer:**
```bash
jobstdl -name jobstream.jobname -day 1
```
(Where `-day 1` refers to yesterday, or use a specific date).

[🔗 Reference: Useful Commands](content/learn.md?id=show-path-to-stdlist)
</details>

<details>
<summary><strong>Q17: How do you switch the Domain Manager role to a new workstation named 'BDM'?</strong></summary>

**Answer:**
```bash
conman "switchmgr MASTERDM;'BDM'"
```
The new DM must be in the same domain and have full status.

[🔗 Reference: Domain Manager Operations](content/learn.md?id=domain-manager-operations)
</details>

<details>
<summary><strong>Q18: What is the syntax to kill a process (e.g., PID 1234) on a remote agent via conman?</strong></summary>

**Answer:**
```bash
conman sbd 'agentname#"kill -9 1234"'
```
Note the use of single quotes to wrap the command string.

[🔗 Reference: Useful Commands](content/learn.md?id=submit-command-to-kill-process)
</details>

<details>
<summary><strong>Q31: What is the 'conman recall' command used for?</strong></summary>

**Answer:**
It displays **Prompt** messages that are currently waiting for a response (e.g., "Insert tape", "Confirm backup").
```bash
conman recall (or rc)
```

[🔗 Reference: Conman Command Reference](content/learn.md?id=jobplan-changes)
</details>

<details>
<summary><strong>Q32: How do you verify the integrity of the Symphony file and Mailman connection?</strong></summary>

**Answer:**
Use the **Check Health Status** command:
```bash
conman checkhealthstatus (or chs)
```

[🔗 Reference: Conman Command Reference](content/learn.md?id=lookupquery-commands)
</details>

<details>
<summary><strong>Q33: What is the difference between 'sbd' and 'sbs' in Conman?</strong></summary>

**Answer:**
*   **`sbd` (Submit Docacommand):** Submits a specific OS command (like `ls`, `mkdir`) to run immediately.
*   **`sbs` (Submit Schedule):** Submits a pre-defined Job Stream from the database into the plan.

[🔗 Reference: Conman Command Reference](content/learn.md?id=jobplan-changes)
</details>

<details>
<summary><strong>Q34: How do you list the history of previous Symphony plans (logs)?</strong></summary>

**Answer:**
```bash
conman listsym
```
This shows the file numbers available for the `setsym` command.

[🔗 Reference: Conman Command Reference](content/learn.md?id=lookupquery-commands)
</details>

<details>
<summary><strong>Q35: What does 'composer val' do?</strong></summary>

**Answer:**
**Validate.** It checks the syntax, semantics, and data integrity of an object definition file *without* adding it to the database.

[🔗 Reference: Composer - Commands/Syntax](content/learn.md?id=composer-commandssyntax)
</details>

<details>
<summary><strong>Q36: You want to use 'conman' to view the plan from 3 days ago. What command do you run first?</strong></summary>

**Answer:**
```bash
conman setsym 3
```
(You can verify the number with `listsym`).

[🔗 Reference: Useful Commands](content/learn.md?id=conman-history)
</details>

---

## 🚦 Troubleshooting & Job States

<details>
<summary><strong>Q6: A job is in the 'FENCE' state. Why is it not running?</strong></summary>

**Answer:**
The job's priority is lower than the workstation's "Fence" value. To fix this, you either need to increase the job's priority or lower the workstation's fence using `conman fence workstation;0`.

[🔗 Reference: Job States](content/learn.md?id=job-states)
</details>

<details>
<summary><strong>Q7: What does the 'STUCK' state indicate for a Job Stream?</strong></summary>

**Answer:**
It means the execution of the job stream has been interrupted and requires operator intervention. This is different from a HOLD or ABEND; it usually implies a structural issue or a dependency logic break.

[🔗 Reference: Job States](content/learn.md?id=job-states)
</details>

<details>
<summary><strong>Q8: A job failed with status 'FAIL' (Start Failed). There is no job log. What is your first troubleshooting step?</strong></summary>

**Answer:**
1.  **Rerun** the job at least once.
2.  Run a **test ad-hoc job** (like `ls` or `dir`) on that workstation using the same user ID to verify connectivity and authentication.
    *   Example: `conman sbd workstation#"ls";logon=jobuser`
3.  If the ad-hoc job fails, it's likely an ID/Password or permissions issue.

[🔗 Reference: Status Error/FAILED](content/learn.md?id=_2-status-errorfailed)
</details>

<details>
<summary><strong>Q9: You receive an 'Unlink' alert for a workstation. What is the first thing you should check before trying to relink it?</strong></summary>

**Answer:**
Check the **Server Limit** in the JS Console (or via `conman status`).
*   If the limit is **0**, it may have been intentionally set to 0 for maintenance. In this case, acknowledge the alert and take no action.
*   If the limit is normal, proceed with `conman link` and `conman start`.

[🔗 Reference: Unlinks](content/learn.md?id=unlinks)
</details>

<details>
<summary><strong>Q10: What does the 'E' flag mean in a workstation's status (e.g., CPUS state)?</strong></summary>

**Answer:**
The 'E' flag indicates that the **Event Processing Server** is installed and running. If it shows 'e' (lowercase), the event server is not running.

[🔗 Reference: CPU States](content/learn.md?id=cpu-states)
</details>

<details>
<summary><strong>Q19: What does the 'L' CPU state signify?</strong></summary>

**Answer:**
'L' means the workstation is **Linked** to its Domain Manager. It is a healthy connection state.

[🔗 Reference: CPU States](content/learn.md?id=cpu-states)
</details>

<details>
<summary><strong>Q20: A job is 'DELAYED'. What does this mean?</strong></summary>

**Answer:**
It means the job has not started and its scheduled "worry time" has passed. This is a proactive monitoring state, distinct from 'EXPIRED' (deadline passed).

[🔗 Reference: Basic Terminology](content/learn.md?id=job-status-definitions)
</details>

<details>
<summary><strong>Q21: You suspect Jobman is hung on a server. How do you confirm and fix this?</strong></summary>

**Answer:**
1.  Issue `conman start` for that workstation.
2.  If you **do not** see "Jobman is already started", it was hung.
3.  Issue `conman start` a second time; now you should see the "already started" message, confirming it is reset.

[🔗 Reference: Jobman Hung](content/learn.md?id=jobman-hung)
</details>

<details>
<summary><strong>Q22: What is the difference between 'ABEND' and 'FAIL'?</strong></summary>

**Answer:**
*   **ABEND**: The job started but ended with a non-zero exit code (crashed/failed logic).
*   **FAIL**: The job **failed to start** entirely (e.g., bad user, missing script, permissions).

[🔗 Reference: Job Status Definitions](content/learn.md?id=job-status-definitions)
</details>

<details>
<summary><strong>Q23: If a running job is 'Cancelled', what happens to it?</strong></summary>

**Answer:**
It **continues to run**. TWS stops tracking it and releases its successors. To actually stop the process, you must **Kill** it first.

[🔗 Reference: Job Status Definitions](content/learn.md?id=job-status-definitions)
</details>

<details>
<summary><strong>Q24: What does the 'I' flag indicate in 'conman sc' output?</strong></summary>

**Answer:**
It means **Jobman is initialized**. This is a prerequisite for a healthy agent state (usually followed by 'J' for running).

[🔗 Reference: Status Flags](content/learn.md?id=agent-status-flags)
</details>

<details>
<summary><strong>Q38: What does 'SUCCP' mean?</strong></summary>

**Answer:**
**Success Pending.** The job has sent a success signal, but the process has not yet fully completed or detached.

[🔗 Reference: Job States](content/learn.md?id=job-states)
</details>

<details>
<summary><strong>Q39: What is the 'ABENP' state?</strong></summary>

**Answer:**
**Abend Pending.** Similar to SUCCP, the job has sent an abend (error) signal, but the process is still wrapping up.

[🔗 Reference: Job States](content/learn.md?id=job-states)
</details>

<details>
<summary><strong>Q40: What does the 'resetFTA' command do?</strong></summary>

**Answer:**
It recovers a corrupt Symphony file on an FTA. It moves the current `.msg`, Symphony, and Sinfonia files to a temp directory, forcing a fresh start. It creates a loss of local event history.

[🔗 Reference: Agent Changes](content/learn.md?id=agent-changes)
</details>

<details>
<summary><strong>Q41: A job is 'EXPIRED'. How is this different from 'OVERDUE'?</strong></summary>

**Answer:**
*   **EXPIRED:** The deadline passed *before* the job could even start.
*   **OVERDUE:** The job *is currently running*, but the deadline has passed.

[🔗 Reference: Basic Terminology](content/learn.md?id=job-status-definitions)
</details>

---

## 🔒 Security & Administration

<details>
<summary><strong>Q25: What is the correct procedure to change a Batch User's password in TWS?</strong></summary>

**Answer:**
1.  Hold the batch/limit to 0.
2.  Update the password in the OS/AD.
3.  Update the TWS database: `composer mod user=ws#user`
4.  Push the change to the current plan: `altpass ws#user;"password"`
5.  Submit a test job to verify.

[🔗 Reference: Password Change Process](content/learn.md?id=password-change-process)
</details>

<details>
<summary><strong>Q26: What happens if you forget to use 'altpass' after changing a user definition in Composer?</strong></summary>

**Answer:**
The change will only apply to the **future** plan (after the next Final/JnextPlan). The current production day will still try to use the old password, likely causing jobs to FAIL until the plan renews.

[🔗 Reference: Password Change Process](content/learn.md?id=password-change-process)
</details>

<details>
<summary><strong>Q42: What command checks the DB2 connection from TWS?</strong></summary>

**Answer:**
`optman ls`
(While primarily for listing options, if this fails, the DB connection is likely down).

[🔗 Reference: Useful Commands](content/learn.md?id=check-db2-connection-from-tws)
</details>

---

## 📅 Plan & Scheduling

<details>
<summary><strong>Q27: How can you check when the current plan was generated?</strong></summary>

**Answer:**
Use the `planman showinfo` command.

[🔗 Reference: Useful Commands](content/learn.md?id=show-plan-generation-time)
</details>

<details>
<summary><strong>Q28: What does the 'Carryforward' option do for a Job Stream?</strong></summary>

**Answer:**
It ensures that if the job stream does not complete before the end of the production day (FINAL), it is carried over into the next day's plan rather than being dropped or marked as expired.

[🔗 Reference: Conman Qualifiers](content/learn.md?id=conman-qualifiers)
</details>

<details>
<summary><strong>Q29: How do you submit a job into a specific job stream alias?</strong></summary>

**Answer:**
Use `conman sbd` (Submit Docacommand) or `sbs` (Submit Schedule) with the `;alias=` qualifier.
Example: `sbd ws#"cmd";alias=MYJOB_ALIAS`

[🔗 Reference: Submitting Jobs Using an Alias](content/learn.md?id=submitting-jobs-using-an-alias-or-resubmitting-a-job-in-jobs-schedule)
</details>

<details>
<summary><strong>Q30: What is a 'Dependency Loop' and which tool detects it?</strong></summary>

**Answer:**
A dependency loop is when Job A waits for Job B, and Job B waits for Job A (circular reference). **Composer** checks for these loops *within* a job stream when you `add` or `replace` a definition. It does not check between different streams.

[🔗 Reference: Composer - Commands/Syntax](content/learn.md?id=composer-commandssyntax)
</details>

<details>
<summary><strong>Q43: What is the 'opens' dependency?</strong></summary>

**Answer:**
It is a **File Dependency**. The job will not start until the specified file exists on the workstation.
Syntax: `opens workstation#"/path/to/file"`

[🔗 Reference: Conman Qualifiers](content/learn.md?id=conman-qualifiers)
</details>

<details>
<summary><strong>Q44: What does the 'limit' keyword define in a Job Stream?</strong></summary>

**Answer:**
The **Job Limit**. It defines the maximum number of jobs within that specific job stream that can execute simultaneously (0-1024).

[🔗 Reference: Conman Qualifiers](content/learn.md?id=conman-qualifiers)
</details>

<details>
<summary><strong>Q45: What is the 'until' keyword?</strong></summary>

**Answer:**
It defines the **Scheduled End Time**. The job or stream must complete by this time.

[🔗 Reference: Conman Qualifiers](content/learn.md?id=conman-qualifiers)
</details>

<details>
<summary><strong>Q46: What does the 'priority' value 'hi' correspond to numerically?</strong></summary>

**Answer:**
**100**. (And `go` is 101).

[🔗 Reference: Conman Qualifiers](content/learn.md?id=conman-qualifiers)
</details>

<details>
<summary><strong>Q47: What does the 'confirmed' qualifier mean for a job?</strong></summary>

**Answer:**
The job is scheduled to stop and wait for manual confirmation after completion. It enters the `PEND` state until an operator runs `confirm` (or `conf`).

[🔗 Reference: Conman Qualifiers](content/learn.md?id=conman-qualifiers)
</details>

<details>
<summary><strong>Q48: How do you release a job that is waiting on a resource (needs)?</strong></summary>

**Answer:**
```bash
conman release jobname;needs=resource
```
This forces the dependency to be satisfied, even if the resource is not actually available.

[🔗 Reference: Job/Plan Changes](content/learn.md?id=jobplan-changes)
</details>

<details>
<summary><strong>Q49: What does the ';showid' option display?</strong></summary>

**Answer:**
It displays the unique, auto-generated **alphanumeric ID** of a Job Stream (e.g., `0AAAAAAAAAAAA7KY`).

[🔗 Reference: Useful Commands](content/learn.md?id=show-job-stream-by-id)
</details>

<details>
<summary><strong>Q50: What is 'autolink'?</strong></summary>

**Answer:**
It is a workstation property (Status Flag **A**). If turned on, the workstation attempts to automatically link to its Domain Manager when TWS starts up.

[🔗 Reference: Status Flags](content/learn.md?id=link-status-flags)
</details>
