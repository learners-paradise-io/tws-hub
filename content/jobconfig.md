# 🔧 Job & Job Stream Configuration Guide

<div class="section-banner">
  <span class="banner-icon">📦</span>
  <span class="banner-text">Everything you need to know about creating, modifying, and managing jobs and job streams in TWS using Composer. Essential knowledge for L2 support.</span>
</div>

---

## 📖 Two Tools, Two Purposes

<div class="tip-card">
  <div class="tip-header">🎯 Composer vs Conman</div>
  <div class="tip-body">
    <table>
      <tr>
        <th>Tool</th>
        <th>Purpose</th>
        <th>Affects</th>
        <th>When to Use</th>
      </tr>
      <tr>
        <td><strong>Composer</strong></td>
        <td>Define & modify scheduling objects</td>
        <td>Database (permanent)</td>
        <td>Creating jobs, streams, calendars, users — changes appear after next <code>JnextPlan</code></td>
      </tr>
      <tr>
        <td><strong>Conman</strong></td>
        <td>Operate & monitor the current plan</td>
        <td>Current Symphony (today only)</td>
        <td>Running, stopping, rerunning, submitting ad-hoc jobs — changes are temporary</td>
      </tr>
    </table>
  </div>
</div>

> 🎤 **Interview tip:** "Composer is for long-term definitions stored in the database. Conman is for day-to-day operations on the production plan. Changes in Composer don't take effect until the next JnextPlan."

---

## 🏗️ Creating a Job Definition

A **job definition** tells TWS *what* to run and *how* to run it.

### Step-by-Step: `composer`

```
composer                                    # Start the composer CLI
new j=WORKSTATION#JOB_NAME                  # Create a new job definition
```

### Job Properties Reference

| Property | Syntax | Description | Example |
|----------|--------|-------------|---------|
| **Script Name** | `scriptname "/path/to/script.sh"` | The script or command the job will execute | `scriptname "/opt/batch/etl_load.sh"` |
| **Do Command** | `docommand "command"` | Alternative — runs a command directly (no script file) | `docommand "df -h > /tmp/disk_report.txt"` |
| **Logon** | `logon batchuser` | User account under which the job runs | `logon twsuser` |
| **Stream Logon** | `streamlogon batchuser` | Default logon for all jobs in a stream | `streamlogon svcaccount` |
| **Recovery** | `recovery stop\|continue\|rerun` | What happens if the job ABENDs | `recovery rerun` |
| **Recovery Job** | `recoveryjob "WORKSTATION#CLEANUP_JOB"` | Job to run if recovery is triggered | — |
| **Recovery Prompt** | `recoveryprompt "Check logs and confirm rerun"` | Prompt displayed on ABEND | — |
| **Interactive** | `interactive` | Marks job as interactive (requires user session) | — |
| **Description** | `description "Nightly ETL data load"` | Human-readable description | — |

### Recovery Options Explained

<div class="tip-card">
  <div class="tip-header">🔄 Recovery Actions</div>
  <div class="tip-body">
    <table>
      <tr><th>Option</th><th>Behavior</th><th>When to Use</th></tr>
      <tr>
        <td><strong>STOP</strong> (default)</td>
        <td>Job ABENDs → the entire job stream stops. No successor jobs run.</td>
        <td>Critical jobs where downstream jobs depend on this one's data</td>
      </tr>
      <tr>
        <td><strong>CONTINUE</strong></td>
        <td>Job ABENDs → the stream continues. The ABEND is logged but doesn't block successors.</td>
        <td>Non-critical jobs (e.g., cleanup, reporting) where failure is tolerable</td>
      </tr>
      <tr>
        <td><strong>RERUN</strong></td>
        <td>Job ABENDs → TWS automatically reruns it (once). If it ABENDs again, it stops.</td>
        <td>Jobs that fail due to transient issues (network timeouts, locks)</td>
      </tr>
    </table>
  </div>
</div>

### Complete Job Definition Example

```
composer
new j=PROD_SERVER#NIGHTLY_DATA_LOAD

scriptname "/opt/batch/scripts/load_data.sh"
logon batchuser
description "Loads nightly data from staging to production warehouse"
recovery rerun
recoveryprompt "Data load failed. Check /opt/batch/logs/load_data.log before rerunning."

save
```

---

## 📋 Creating a Job Stream

A **job stream** (also called a **schedule**) groups jobs together with timing, dependencies, and sequencing.

### Step-by-Step: `composer`

```
composer
new js=WORKSTATION#STREAM_NAME              # Create a new job stream
```

### Job Stream Properties Reference

| Property | Syntax | Description | Example |
|----------|--------|-------------|---------|
| **At** | `at 0200` | Time to start the stream (24h format) | `at 2300` (11 PM) |
| **On** | `on runcycle RC_DAILY` | Days to run (uses a run cycle or calendar) | `on runcycle RC_WEEKDAYS` |
| **Priority** | `priority 10` | Scheduling priority (0=lowest, 101=GO=highest) | `priority GO` |
| **Limit** | `limit 2` | Max concurrent jobs from this stream | `limit 5` |
| **Carry Forward** | `carryforward` | If stream doesn't complete, carry remaining jobs to next day | — |
| **Time Zone** | `timezone US/Eastern` | Time zone for the "at" time | — |
| **Until** | `until 0600` | Deadline — if not complete by this time, alert | `until 0500` |

### Dependency Types in Job Streams

These are your **dependency keywords** — the most important part of stream configuration:

<div class="tip-card">
  <div class="tip-header">🔗 Dependency Types</div>
  <div class="tip-body">
    <table>
      <tr><th>Keyword</th><th>Meaning</th><th>Example</th></tr>
      <tr>
        <td><strong>follows</strong></td>
        <td>This job waits for another job or stream to complete successfully</td>
        <td><code>JOB_B follows JOB_A</code></td>
      </tr>
      <tr>
        <td><strong>opens</strong></td>
        <td>This job waits for a file to exist (with optional read/write permissions)</td>
        <td><code>opens "/data/input.csv" r</code></td>
      </tr>
      <tr>
        <td><strong>needs</strong></td>
        <td>This job requires a shared resource (with a quantity limit)</td>
        <td><code>needs 2 of DB_CONNECTIONS</code></td>
      </tr>
      <tr>
        <td><strong>prompt</strong></td>
        <td>This job waits for an operator to reply "yes" to a prompt</td>
        <td><code>prompt "Confirm backup completed?"</code></td>
      </tr>
      <tr>
        <td><strong>at</strong></td>
        <td>This job doesn't start before a specific time</td>
        <td><code>at 0300</code></td>
      </tr>
    </table>
  </div>
</div>

### Complete Job Stream Example

```
composer
new js=PROD_SERVER#NIGHTLY_ETL

at 2200
on runcycle RC_WEEKDAYS
priority 50
carryforward
until 0600
streamlogon batchuser
description "Nightly ETL processing — Extract, Transform, Load"

:                                          # Colon starts the job list

EXTRACT_DATA
  scriptname "/opt/etl/extract.sh"
  logon batchuser
  recovery stop
end

TRANSFORM_DATA
  scriptname "/opt/etl/transform.sh"
  logon batchuser
  follows EXTRACT_DATA
  recovery rerun
end

LOAD_WAREHOUSE
  scriptname "/opt/etl/load.sh"
  logon batchuser
  follows TRANSFORM_DATA
  opens "/data/staging/transform_complete.flag" r
  recovery stop
  recoveryprompt "Load failed. Check DB locks and disk space."
end

GENERATE_REPORT
  scriptname "/opt/etl/report.sh"
  logon reportuser
  follows LOAD_WAREHOUSE
  recovery continue
end

save
```

### Visual Flow of the Example

```mermaid
graph LR
    A["📥 EXTRACT_DATA"] --> B["🔄 TRANSFORM_DATA"]
    B --> C["📤 LOAD_WAREHOUSE"]
    C --> D["📊 GENERATE_REPORT"]
    
    F["📄 transform_complete.flag"] -.->|"opens (file dep)"| C
    
    style A fill:#dbeafe,stroke:#3b82f6,color:#1e293b
    style B fill:#fef9c3,stroke:#eab308,color:#1e293b
    style C fill:#d1fae5,stroke:#10b981,color:#1e293b
    style D fill:#ede9fe,stroke:#8b5cf6,color:#1e293b
    style F fill:#f1f5f9,stroke:#94a3b8,color:#64748b
```

---

## ✏️ Modifying Existing Definitions

| Action | Command | Notes |
|--------|---------|-------|
| **Display** a job | `composer dis j=WS#JOB_NAME` | View the current definition |
| **Modify** a job | `composer mod j=WS#JOB_NAME` | Opens in editor, save to apply |
| **Display** a stream | `composer dis js=WS#STREAM_NAME` | View stream definition |
| **Display** stream with jobs | `composer dis js=WS#STREAM_NAME;full` | Shows all embedded job definitions |
| **Modify** a stream | `composer mod js=WS#STREAM_NAME` | Opens in editor, save to apply |
| **Extract** a definition | `composer ext j=WS#JOB_NAME > backup.txt` | Export for backup or transfer |
| **Delete** a job | `composer del j=WS#JOB_NAME` | ⚠️ Permanent — removes from DB |
| **Delete** a stream | `composer del js=WS#STREAM_NAME` | ⚠️ Permanent — removes stream and all jobs in it |

> ⚠️ **Important:** `composer mod` changes the **database** only. The change won't affect the current production plan until the next `JnextPlan`. To affect today's plan, use `conman addsched` or `conman sbd`.

---

## 📅 Run Cycles & Calendars

Run cycles define *when* a job stream runs.

| Type | Example | Meaning |
|------|---------|---------|
| **Daily** | `on runcycle RC_DAILY` | Every day |
| **Weekdays** | `on runcycle RC_WEEKDAYS` | Mon–Fri |
| **Specific days** | `on tu th` | Only Tuesday and Thursday |
| **Monthly** | `on d1` | 1st of every month |
| **Last day** | `on freedays 31` | Last business day of month |
| **Calendar** | `on cal MY_PAYROLL_CAL` | Custom calendar (defined in Composer) |

### Creating a Custom Calendar

```
composer
new cal=PAYROLL_DATES

# Add specific dates
validfrom 01/01/2024
validto 12/31/2024
dates 01/15/2024 01/31/2024 02/15/2024 02/29/2024

save
```

---

## 🛠️ Common Configuration Patterns

### Pattern 1: Job with File Dependency + Timeout

```
WAIT_FOR_FILE
  docommand "echo 'File received, proceeding'"
  opens "/data/incoming/feed.csv" r
  at 0100
  until 0400
  recovery stop
end
```

### Pattern 2: Parallel Jobs with a Sync Point

```mermaid
graph TD
    START["🚀 START_JOB"] --> A["📥 EXTRACT_REGION_1"]
    START --> B["📥 EXTRACT_REGION_2"]
    START --> C["📥 EXTRACT_REGION_3"]
    A --> MERGE["🔄 MERGE_ALL"]
    B --> MERGE
    C --> MERGE
    MERGE --> LOAD["📤 LOAD_DB"]
    
    style START fill:#dbeafe,stroke:#3b82f6,color:#1e293b
    style A fill:#fef9c3,stroke:#eab308,color:#1e293b
    style B fill:#fef9c3,stroke:#eab308,color:#1e293b
    style C fill:#fef9c3,stroke:#eab308,color:#1e293b
    style MERGE fill:#d1fae5,stroke:#10b981,color:#1e293b
    style LOAD fill:#ede9fe,stroke:#8b5cf6,color:#1e293b
```

```
MERGE_ALL
  follows EXTRACT_REGION_1
  follows EXTRACT_REGION_2
  follows EXTRACT_REGION_3
  scriptname "/opt/batch/merge.sh"
end
```

### Pattern 3: Cross-Workstation Dependency

```
# Job on SERVER_B depends on a job finishing on SERVER_A
PROCESS_DATA
  follows SERVER_A#NIGHTLY_BATCH.EXPORT_DATA
  scriptname "/opt/batch/process.sh"
end
```

---

## ⚡ Quick Reference — Composer Cheat Sheet

| Task | Command |
|------|---------|
| Start Composer | `composer` |
| Create new job | `new j=WS#JOB_NAME` |
| Create new job stream | `new js=WS#STREAM_NAME` |
| Display a job | `dis j=WS#JOB_NAME` |
| Display stream with jobs | `dis js=WS#STREAM_NAME;full` |
| Modify a job | `mod j=WS#JOB_NAME` |
| Modify a stream | `mod js=WS#STREAM_NAME` |
| Extract (export) | `ext j=WS#JOB_NAME` |
| Delete a job | `del j=WS#JOB_NAME` |
| Create a calendar | `new cal=CAL_NAME` |
| Modify a user | `mod user=USERNAME` |
| List all jobs on a WS | `dis j=WS#@` |
| List all streams on a WS | `dis js=WS#@` |
| Save changes | `save` |
| Exit Composer | `exit` |

---

<p style="text-align: center; color: #94a3b8; margin-top: 2rem; font-size: 0.85rem;">📦 Master this page and you'll be able to explain job & stream configuration fluently in any interview.</p>
