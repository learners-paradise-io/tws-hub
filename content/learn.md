# IBM Workload Scheduler (TWS) - Workstation Process Documentation

## Table of Contents
- [Core Processes](#core-processes)
- [Installation Instructions](#installation-instructions)
- [Basic Commands](#basic-commands)
- [Composer Commands](#composer-commands)
- [Conman Commands](#conman-commands)
- [Job States](#job-states)
- [CPU States](#cpu-states)
- [Basic Terminology](#basic-terminology)
- [Monitoring and Operating Instructions](#monitoring-and-operating-instructions)

---

## Core Processes

### mailman
Mailman is the Mail Management process. It routes messages to either local or remote workstations. On a domain manager, additional mailman processes can be created to divide the load on mailman.

### batchman
Batchman is the Production Control process. It interacts directly with the copy of the Symphony file distributed to the workstations at the beginning of the production period and updates it. Batchman is the only process that can update the Symphony file.

### jobman
Jobman is the Job Management process. It launches jobs under the direction of batchman and reports job status back to mailman. It is responsible for tracking job states and for setting the environment as defined in the jobmanrc and .jobmanrc scripts when requesting to launch jobs.

---

## Example Schedule Outputs

### MDM_NONPROD #FINAL
```
MDM_NONPROD    #FINAL              2359 02/12 **************************************** HOLD  0(02/12)                  [Carry]
                                        STARTAPPSERVER                          READY 10
                                        MAKEPLAN                                HOLD  10(02/12)                  STARTAPPSERVER
                                        SWITCHPLAN                              HOLD  10(02/12)                  MAKEPLAN
```

### MDM_NONPROD #FINALPOSTREPORTS
```
MDM_NONPROD    #FINALPOSTREPORTS 2359 02/12 **************************************** HOLD  10(02/12)                  [Carry]
                                                                                                                   FINAL(2359 02/12/20).SWITCHPLAN
                                        CHECKSYNC                               HOLD  10(02/12)
                                        CREATEPOSTREPORTS                       HOLD  10(02/12)
                                        UPDATESTATS                             HOLD  10(02/12)                  CHECKSYNC
```

---

## Installation Instructions

### Installing Agent in PPRD

As maestro:
```bash
[maestro2@srv-aix-01 tws]$ conman
%stop;wait
Command forwarded to batchman for DB_PROD_POOL
%shut;wait
ps-ef|egrep -i "netman|batchman|mailman|jobman|writer"
```

No process should be running. Switch to root:
```bash
/<ENV>/var/TWS_FP02/
./twsinst -update -uname maestro -acceptlicense yes
```

Start the service:
```bash
cd /opt/software/tws/TWS
./StartUp
conman
start
```

---

## Basic Commands

### Server Restart Procedure

If server is going to be restarted:
```bash
*ssh <server or agent> 
->cat /etc/passwd | grep -i tws 
->sudo su - <TWS agent name> 
->password 
->conman 
->stop 
->shut;wait 
->exit
->ps -ef | grep -i <tws> 
```

### Linking and Starting

```bash
conman 
    link <FTA name> 
    start <FTA> ----> Starts batchman process
    sc | grep -i <agent>
```

### If Link Doesn't Work

To establish connection between master and FTA:

**Step 1: In the master**
```bash
=conman link FTA 
=conman start FTA 
```

**Step 2: In particular FTA**
```bash
ls 
=rm symphony 
=rm sifonia
```

**Step 3: In particular FTA**
```bash
=conman 
=stop;wait 
=shut;wait 
=./StartUp  # and do step (1)
```

---

## Composer Display Commands

### Display Commands
```bash
composer dis js=SRV_APP_01#@
```

- CPU definition: `composer dis ws=agent name`
- Job definition: `composer dis j=<agent>#@AIXPLOG@`
- Display job stream: `composer dis js=<agent>#TWS-AIX-PLOG-001`
- User definition: `composer dis user=<agent>#@`

### Domain Manager Operations

Switch to 'BDM':
```bash
conman
%switchmgr MASTERDM;'BDM'
```

Check domain manager:
```bash
conman
%showdomain
```

Stop TWS on 'MDM':
```bash
conman unlink cpu='MDM'
conman stop
conman "shut;wait"
ps -ef |grep netman
ps -ef |grep batchman
```

On 'BDM' add evtsize for 'MDM'.msg to 100MB:
```bash
evtsize 'MDM'.msg 100000000
```

Check on 'BDM' evtsize of mail for 'MDM' during change:
```bash
evtsize -show 'MDM'.msg
```

---

## Password Change Process

### Process for Changing Password for Batch User (Functional ID)

1. Hold batch running as the ID (Limits to Zero in Workstations where we have this User)
2. Let current batch runs complete and confirm AD team to change password 
3. AD team to change password and share password to the owner
4. Update the same Changed password in maestro user db: `composer mod user=wtsbatch`
5. Push password into plan: `altpass Workstation#wtsbatch;"password"`
6. Submit test jobs: `sbd Workstation#"dir";logon=wtsbatch;alias=test;priority=GO`
7. Release batch Jobs (Limits to Default)

---

## DWC Master Switchback

In DWC, these are the steps to switch back the BKM to master:

1. In the navigation bar at the top, click **Monitoring and Reporting > Workload Monitoring > Monitor Workload**
2. Select an engine
3. In Object Type, select **Workstation**
4. From the Query drop-down list, select a query to monitor workstations
5. Click **Run** to run the monitoring task
6. From the table containing the list of workstations, select a workstation and click **More Actions > Become Master Domain Manager**
7. Select the master and click the **More Actions > Become Event Processor**

---

## Status Flags

### Link Status Flags
- **A** = Autolink is turned on
- **F** = Full Status mode is turned on
- **T** = The link is defined as TCP/IP

### Agent Status Flags
- **I** = jobman initialized
- **J** = Jobman is running
- **M** = Monman is running
- **D** = Events deployed
- **E** = Event Server
- **e** = Event server is not running
- **A** = WebSphere Application Server is running
- **R** = WebSphere Application Server is restarting

---

## Startup and Shutdown Commands

### Startup
Starts the network management process netman and the Websphere Application Server

### Shutdown.cmd
Stops the network management process netman and the Websphere Application Server on Windows

### conman shut
Stops the network management process netman and the Websphere Application Server on Unix

### conman start
Starts appservman, batchman, jobman and mailman

### conman startmon
Starts the event monitoring engine

### conman stop
Stops appservman, batchman, jobman and mailman

### conman stopmon
Stops the event monitoring engine

### conman startappserver
Starts the Websphere Application Server

### conman stopappserver
Stops the Websphere Application Server

### StartupLwa
Starts up the dynamic agent

### ShutdownLwa
Shuts down the dynamic agent

---

## Useful Commands

### Show Plan Generation Time
```bash
planman showinfo
```

### Jobs for Unix
```bash
%sbd srv-unix-01#"pwd";logon=root;alias=test
%sbd srv-unix-01#"pwd";logon=tws420;alias=test
%sbd srv-linux-01#"pwd";logon=twslinux;alias=test
```

### Check DB2 Connection from TWS
```bash
optman ls
```

### Conman History
```bash
conman setsym 5\& # set conman to use history from 5 days ago
```
Using & will have conman prompt you for another command. (Escaping with \& prevents linux from treating it as a background job)

### Find Jobs by Name
```bash
conman sj @#<JOBNAME> # find jobs matching the name on any workstation
```

### Find Workstations on Different Domains
```bash
conman sc @\!<workstation>
```

### Submit Command to Kill Process
```bash
conman sbd 'D4_SCHD#"kill -9 <pid>"'
```

### Submit Complex Command - Include All Arguments in Single Quotes
```bash
conman sbd 'cd3_schd#"cp -p /tmp/ltpa.jceks /opt/tws/twsadmin/eWAS/profiles/twaprofile/config/cells/DefaultNode/nodes/DefaultNode/ltpa.jceks";logon=root;alias=TTWS_MVKEY'
```

### Show Path to stdlist
```bash
jobstdl -name ttws_cf_waittest.AUTOMATION_TEST_SLEEP -day 1
```

Example output:
```
/opt/tws/twsadmin/TWS/stdlist/2020.06.09/O10100.0920
/opt/tws/twsadmin/TWS/stdlist/2020.06.09/O13360.2009
/opt/tws/twsadmin/TWS/stdlist/2020.06.09/O13782.2149
/opt/tws/twsadmin/TWS/stdlist/2020.06.09/O9234.0740
/opt/tws/twsadmin/TWS/stdlist/2020.06.09/O9302.0600
```

### Show Job Status by Job Number
```bash
conman setsym 3\&sj srv-agent-01#9663\;single
```

### Show Job Stream by ID
```bash
conman sj LAB_UP#TTWS_FILETRIGGER\;showid
```

Example output:
```
LAB_UP         #TTWS_FILETRIGGER 1459 06/11 **************************************** READY 10 15:00           {0AAAAAAAAAAAA7KY}
```

Then query by schedule ID:
```bash
conman sj LAB_UP#0AAAAAAAAAAAA7KY\;schedid
```

### Filter by Execution State
```bash
conman sj @#JOBS.@+state=succ,exec
```

---

## Composer - Commands/Syntax

| Command | Shortcut | Function | Example(s) & Notes |
|---------|----------|----------|-------------------|
| add | a | add scheduling object definition from a file | `add <file>` - Supposed to validate file, also prompt to replace if object exists. Checks dependency loops within a jobstream, but not between streams |
| authenticate | au | change credentials | `au username=<u> password=<p>` |
| continue | c | ignore the next error | Not needed for interactive mode |
| create | cr | synonym of extract | -- |
| delete | de | delete scheduling object | `de <objtype>=<arg>` - if no arguments, deletes ALL objects of that type |
| display | di/dis | display details of an object | `dis <objtype>=<arg>` |
| edit | ed | edit a file | `edit <file>` |
| exit | e | exit composer | -- |
| extract | ext | extract definition from DB & write to file | `ext <file> from <objtype>=<arg>` |
| help | h | invoke command help | `h <command>` \| `h SPECIALCHAR` \| `h RUNCOMPOSER` \| `h COMMANDS` |
| list | l | list scheduling objects | `l <objtype>=<arg>` |
| lock | lo | lock access to DB objects | `lo <objtype>=<arg>` |
| modify | m | modify scheduling objects | `m <objtype>=<arg>` - locks obj in DB, copies definition to temp file, edits, replaces, unlocks. If a step fails, will prompt to re-edit before continuing |
| new | - | create scheduling object | `new <objtype>` - opens predefined template from *templates* subfolder |
| print | p | synonym of display, but with ';offline' option | -- |
| redo | red | edit & re-run previous command | -- |
| rename | rn | change object name | `rn <objtype>=<oldarg> <newarg>` |
| replace | rep | replace object | `rep <file>` |
| unlock | u | release lock on object | `u <objtype>=<arg>` |
| update | up | update attributes of an object | `up <objtype>=<arg> set ignore=<on \| off>` \| `set <attribute>=<value>` - only applied to DB |
| validate | val | validate syntax, semantic & data integrity of object | `val <file>` |
| version | v | show composer version banner text | -- |

### Composer Return Codes

| Return Code ($? or %ERRORLEVEL%) | Meaning |
|-----------------------------------|---------|
| 0 | success |
| 4 | warning |
| 8 | error |
| 16 | failed |
| 32 | syntax error |

---

## Composer Symbols

| Symbols | Function |
|---------|----------|
| @ and ? | wildcards - @ for 1+ characters, ? for single character |
| # and . | host/type delimiters - `<workstation>#<jobstream>.<jobdefinition>` |
| & | command delimiter (\escape if using in shell) |
| ; | argument/option delimiter - `js=<arg>; filter jd=<arg>` (UG p280 for filter info) |
| : and ! | command prefix (!ls) - also passed through if unknown command to composer |
| << >> | Comment section within a single line |
| * | Comment prefix - until end of line |
| \|\| | pipe to system command - only if there is output |

---

## Composer Object Types

| Object Types ( <object>=<criteria> ) | Shortcut |
|--------------------------------------|----------|
| Domain | dom |
| Workstation | ws |
| Workstation class | wscl |
| dom/ws/wscl (for lock/unlock) | cpu |
| Job definition | jd |
| Job stream - supports '+valid from/to mm/dd/yyyy' (or '+valid in <date> - <date>' - one date can be a wildcard). Append ;full to also get its job definitions on dis/ext/mod | js / sched |
| Calendar | cal |
| Users | user |
| Resource | res |
| Prompt | prom |
| Variable (supports <table>.<var> syntax) | parms / parm / vb |
| Variable table | vt |
| Event rule | er |
| Access control list | acl |
| Security domain | sdom |
| Security role | srol |

---

## Conman - Commands/Syntax

### Job States

| Job State | Meaning (* - also applies to job streams) | Job State | Meaning (* - also applies to job streams) |
|-----------|------------------------------------------|-----------|------------------------------------------|
| ABEND* | Ended with non-zero exit | HOLD* | Awaiting dependency resolution |
| ABENP | Received abend but job hasn't completed | INTRO | Introduced by system for launching, INTRO+ if batchman manages |
| ADD* | Job is being submitted | PEND | Completed, waiting confirmation |
| CANCL | Internetwork only - job/stream cancelled | READY* | Ready to launch, all dependencies resolved |
| DONE | Completed in unknown state | SCHED | at time has not arrived |
| ERROR | Internetwork only - can't check job status | STUCK | Only jobstream - execution interrupted, needs operator intervention |
| EXEC* | Job running, EXEC+ if batchman manages | SUCC* | Ended with zero exit code |
| EXTRN* | Internetwork - unknown or doesn't exist | SUCCP | Received succ but job hasn't completed |
| FAIL | Unable to launch job | WAIT | In wait state - only extended agents |
| FENCE | Priority is below the fence | | |

### Conman Qualifiers

| Qualifiers | Function & Parameters |
|------------|----------------------|
| | **<<uses_date>>** used below means this format: *hhmm* [+ days\|date] [tz:EDT\|America/New_York][,hightime - same format, sets a range] |
| at | Time specified in *at* dependency: <<uses_date>> |
| carriedforward | jobstream - whether stream was carried forward from a previous day |
| carryforward | jobstream - scheduled with carryforward keyword |
| confirm | jobs - scheduled with confirm keyword |
| critical | jobs - flagged with critical |
| critnet | jobs - criticals & predecessors (start time is deadline - est. duration) |
| deadline | jobs - Time within which it must complete: <<uses_date>> |
| every | jobs - Whether a job has a repetition rate: *hhmm* [,*hhmm* - sets a range] |
| finished | Whether jobs have finished. For exact time: <<uses_date>> |
| follows | Whether job has a dependency. Optionally add ws#js.[job\|jobid\|@] |
| limit | jobstream - has job limit: 0-1024. Add [,highvalue] to set a range |
| logon | Specify a username, allows wildcards, use quotes for special characters |
| needs | Has resource dependency: `<ws>#<resourcename>` |
| opens | File dependency, allows wildcards, quote path: `<ws>#<file>[(qualifier)]` |
| priority | Priority value - 0-99, hi, go. Add [,highvalue] to set a range |
| prompt | Has prompt dep. Can specify global prompt name w/wildcards or local # |
| recovery | jobs - recovery option: stop, continue, rerun |
| scriptname | jobs - allows wildcards, specify a script name/path - quote special chars |
| started | Whether job has started: <<uses_date>> |
| state | See *Job States* section |
| until | Scheduled end time: <<uses_date>> |

### CPU States

| CPU State | Meaning |
|-----------|---------|
| L | Linked to DM/workload broker |
| F | Fully linked to DM & backups |
| T | FTA directly linked to this DM |
| H | Linked through host |
| X | Linked as extended agent |
| B | Communicates via broker |
| I | Jobman/agent correctly init'ed |
| J | FTA/MDM/X-Agent - jobman running |
| W | Linked to writer |
| M | Monman running |
| E/e | Event proc. server installed & (E)running or (e)not |
| D | Event rules have been deployed |
| A/R | WebSphere was started/is restarting |

### Conman Symbols

| Symbols | Function |
|---------|----------|
| @ and ? | wildcards - @ for 1+ characters, ? for single character |
| # and . | host/type delimiters - `<workstation>#<jobstream>.<jobdefinition>` |
| & | command delimiter (\escape if using in shell) |
| = | Qualifier - a required attribute (like a filter) |
| + | Selection qualifier prefix - add a required attribute ( +state=<value> ) |
| ~ | Negative qualifier prefix - attribute must not exist ( ~priority=0 ) |
| , | Repetition/range delimiter ( state=hold,sked,pend or priority=9,20 ) |
| > and >> | Redirect to file, same as shell |
| ; | argument/option delimiter - `js=<arg>; filter jd=<arg>` (UG p280 for filter info) |
| : and ! | command prefix (!ls) - also passed through if unknown command to composer |
| * | Comment prefix - until end of line, must be first character or follow a command |
| \|\| | pipe to system command - only if there is output |

### Conman Arguments

| Arguments | Meaning |
|-----------|---------|
| workstation | where job/stream runs, wildcards allowed unless using *schedid* |
| jobstream | Jobstream name, wildcards |
| [hhmm [mm/dd]] | optional suffix for jobstream - time & optional date in preprod. plan |
| jobstream_id | unique alphanum ID, autogenerated by planner. Add ';schedid' |
| job or jobname | Job name, wildcards |
| jobnumber | Job number |
| jobqualifier | See *Qualifiers* section |
| netagent | TWS agent that connects to a remote network (agentname:: prefix) |

### Type Codes and Return Codes

| Type Code | Meaning | Return Code | Meaning |
|-----------|---------|-------------|---------|
| D | Dynamic DMs & Backup DMs | 0 | success |
| T | Fault-Tolerant Agent | 10 | submit sched error |
| M | Master DM & Backup DMs | 11 | submit job error |
| F | DMs & FTAs | | |
| S | Standard agents | | |

---

## Conman Command Reference

**Syntax:** `<command> <workstation>#<jobstreamname>.<jobname> +|~|=<jobqualifier>`

### Lookup/Query Commands

| Command | Shortcut | Type | Function | Example(s) & Notes |
|---------|----------|------|----------|-------------------|
| checkhealthstatus | chs | MFS | Verify DM connectivity, symphony uncorrupt, mailman can read inbox/not full | `chs <workstation>` - if no workstation specified, chkhltst service is launched locally |
| console | cons | FS | Assign TWS console | `cons [sess\|sys] [;level]` - sess outputs to stdout, sys halts that. No options displays current state. Levels: -1(everything) / 0(nothing;FTA default) / 1(exceptions) / 2(1+js succ) / 3(2+jd succ; MDM default) / 4(3+launches) |
| continue | cont | FS | Ignore the next error | `cont&cancel=175&rerun job=<stream>.<job>` - only used for non-interactive commands |
| display file/job/sched | df / dj / ds | FS | Display files/jobs/streams | `df <filename>` or `dj <stream>.<job>` or `ds <stream>` |
| exit | e | FS | Exit conman | -- |
| help | h | FS | Display command information | `h <command>` \| `h COMMANDS` \| `h RUNCONMAN` \| `h JOBSELECT` \| `h JOBSTATES` \| `h JSSELECT` \| `h JSSTATES` |
| listsym | lis | F | Display a list of Symphony log files already processed | `lis [trial\|forecast]` - displays dates/times, run#, size, log#, and filename |
| redo | red | FS | Edit the previous command | `red` - use space to navigate, and add [d]elete char/[i]insert/[r]eplace (default)/>(append text)/>(replace last # of characters) - >rabc replaces last 3 chars |
| setsym | set | F | Select a symphony log file (by number of days prior to the current day) | `set [trial\|forecast] <filenum>` - Can get file number with listsyn |
| showcpus | sc | FS | Display workstation and link information | `sc <workstation>` - only updated while batchman is running on workstation (batchman lives/down) ;getmon shows list of event rules for monitor. ;info will show versions/OS Type/TZ. Node: UNIX/WNT/OTHER/ZOS. CPUS: MASTER/MANAGER/FTA/S-AGENT/X-AGENT/AGENT/POOL/D-POOL. See *CPU State* table for State column. **Run**# is symphony file - mismatched # is likely an unlinked agent. |
| showdomain | sd | FS | Display domain information | `sd <domain>` or `sd 0` to list all member workstations |
| showfiles | sf | F | Info about file dependencies | `sf <workstation>#<file> [;state(y/n/?)] [;keys] [;deps]` - ;keys is single-column list. ;deps shows each followed by its dependent jobs/streams |
| showjobs | sj | F | Info about jobs | `sj <stream>.<job> [;short - for recur&every, only show 1st/diff state/exact match] [;single - only parent job, use jobnumber] [;stdlist - shows output log] [;props - detailed info] [;showid - display job stream ID] [;keys ;retcode - job return code w/ both]` OC is output conditions - true for satisfied, false if not |
| showprompts | sp | F | Info about prompts | `sp <promptname>\|<workstation#msgid> [;<state>]` - States are YES/NO/ASKED/INACT |
| showresources | sr | F | Info about resources | `sr <resourcename>` |
| showschedules | ss | F | Info about schedules | `ss <stream> [;showid]` |
| *system command* | -- | FS | Send a command to the system | Default if a command isn't recognized by conman |
| version | v | FS | Display conman version banner text | -- |

### Job/Plan Changes

| Command | Shortcut | Type | Function | Example(s) & Notes |
|---------|----------|------|----------|-------------------|
| adddep job/sched | adj/ads | F | Add job/stream dependencies | `adj <job> ; [at\|every\|confirmed\|deadline\|every\|follows\|maxdur\|mindur\|needs\|opens\|prompt\|until]` `ads <js> ; [at\|carryforward\|deadline\|follows\|limit\|needs\|opens\|prompt\|until]` Duplicate job dependencies are both evaluated - duplicate stream dependencies only consider one. Not specifying a priority reverts job/stream to original. Limit defaults to 0, resources/prompts must exist in prod plan |
| deldep job/stream | ddj / dds | F | Delete job/stream dependencies | `ddj <job> [; <dep>]` or `dds <stream> [; <dep>]` - see adddep for dependency types |
| altpass | -- | F | Alter user object password | `altpass <ws>#<user>;"<pw>"` - omit the password & conman will prompt/confirm. Change is only made to current plan |
| altpri | ap | F | Alter job/stream priority | `ap <stream[.job]> ;50` |
| cancel job/stream | cj / cs | F | Cancel job/stream | `cj <stream[.job]> [;pend]` - Running jobs keep running but won't attempt recovery on abend. pend only cancels after deps resolve. If no pend, its successors will be immediately released from dep. |
| confirm | conf | F | Confirm job completion | `conf <job> [;succ\|abend] [;IF <output condition>]` - if running job is confirmed, overrides normal evaluation. Affects EXEC / PEND / DONE / ABEND / ABENDP(only succ) / SUPPR (only succ) / ERROR / external jobstream jobs |
| fence | f | F | Set job fence | `f <workstation> ;<pri>` - defaults to zero. Setting carries over to next day's plan. Use 'status' command to get current value |
| kill | k | F | Stop an executing job | `k <stream>.<job\|jobnum>` - not run directly by conman. Killed jobs can be rerun, killed job dependencies aren't released |
| limit cpu/sched | lc / ls | F | Change workstation limit or jobstream limit | `lc <workstation> ;<0-1024\|system>` - if 0, only hi/go priority jobs can launch. Carried forward. `ls <stream> ;10` |
| recall | rc | F | Display prompt messages waiting for a response | `rc <workstation>` |
| release job/sched | rj / rs | F | Release job/stream dependencies | `rj <stream>.<job> [;<dep>]` or `rs <stream> [;dep]` - see adddep. Only applies to jobs on HOLD & only current run. Releasing 'needs' gives it required # even if not available, may make showresources display a negative # |
| reply | rep | F | Reply to a prompt message | `rep <prompt\|cpu#msgnum> ;<Y\|N>` - prompt is a global prompt. Prompts can be replied to before being issued |
| rerun | rr | F | Rerun a job | `rr <stream>.<job> [;from=] [;at=] [;pri] [;step]` - from specifies job in DB to run instead of selected job. Can rerun SUCC/FAIL/ABEND jobs, inherits original deps. ;step can be used to run a script differently each iteration |
| resource | res | F | Change the number of resource units | `res <resource> <0-1024>` |
| submit docommand | sbd | FS | Submit a command | `sbd <workstation>#"<command>" [;alias=] [;info=<jobstream>] [;<qualifier>]` - needs credentials in useropts to if not running from MDM. Alias is unique name, autogenerated if blank. If no jobstream, job is added to 'JOBS' stream. Can use local parameters as values in cmd/opens/logon/prompt/abendprompt |
| submit file/job/sched | sbf / sbj / sbs | FS | Submit a file, job, or jobstream | `sbf <filename> [;alias=] [into=] [;<qualifier>] [;vartable (not for files)]` - filename up to 255 characters. Jobs submitted via conman aren't in preprod plan, can't be used for external dependency predecessors. Dependencies are internal if only specified by job name. External is `<jobstream>.<jobname>` |

### Agent Changes

| Command | Shortcut | Type | Function | Example(s) & Notes |
|---------|----------|------|----------|-------------------|
| deployconf | deploy | FS | Get latest monitoring config for workstation's event monitoring engine | `deploy <workstation>` - no effect if already up-to-date |
| link | lk | FS | Open workstation links | `lk <workstation>` - requires another workstation as well as MDM. MDM can link any, DM can link its own, agent links itself |
| unlink | -- | FS | Closes workstation links | `unlink <domain>!<workstation>` - requires domain unless workstation is not in master domain |
| resetFTA | -- | T | Recover a corrupt Symphony file on a specified FTA | `resetFTA <cpu>` - causes loss of events of job status, mailbox message & tomaster message queues. If job state was in those queues, it will be rerun. Moves .msg files & Symphony/Sinfonia files to a temp directory. Won't run if one of the files is in use |
| start | -- | FS | Start TWS production processes | `start <workstation> [;mgr - starts local CPU as the new DM, current one becomes FTA - switchmgr preferred]` - doesn't start event monitoring or WS. Used at start of production period to restart TWS, causes auto-linked FTAs & agents to init/start. Like link, access cascades down from MDM->DM->agent |
| startmon | startm | FS | Start monman (turns on event monitoring engine) | `startm <workstation>[;wait]` |
| status | stat | FS | Display TWS production status | -- |
| shutdown | shut | FS | Stop TWS production processes | `shutdown [;wait]` Stops batchman/jobman/writer/etc, but not WebSphere. On Windows, also doesn't stop tokensrv. Must unlink before shutdown. |
| stop | -- | FS | Stop TWS production processes (;progressive to stop hierarchically) | `stop <workstation>[;wait]` - to stop netman, use shutdown. If it can't be applied to a workstation, command is stored in pobox file & sent when linked. ;progressive is if at least one workstation is BEHINDFIREWALL, runs at each level of the network from DM it is run on & cascades down. |
| stopmon | stopm | FS | Stop the agent's event monitoring engine | `stopm <workstation>[;wait]` - monitoring engine is automatically restarted when prodplan is activated & when Windows TWS restarts |
| switchmgr | switchm | F | Switch the domain manager | `switchm <domain>;<newDM>` - must be workstation in the same domain, FTA w/ resolve-dependencies & full-status set. Old DM becomes FTA. If/when JnextPlan is run on old DM, it switches back to being a DM. |
| tellop | to | FS | Send a message to the console | `to [message up 900 chars]` - sends to all agents/DMs downstream. If non-DM, only sent to its linked parent DM. Only if console > 0. End message with '//' or '.' |

### Master/DM-only Commands

| Command | Shortcut | Type | Function | Example(s) & Notes |
|---------|----------|------|----------|-------------------|
| starteventprocessor | startevtp | M* | *includes backup masters used as regular DMs. Start event processing server | `startevtp <workstation>[;wait]` |
| switcheventprocessor | switchevtp | M | Switch event processing server from MDM to backup - or vice versa | `switchevtp <workstation>` - backup masters must have 'full-status' attribute set to on. Switching loses pending correlation rules & cached received events. Use 'planman deploy' beforehand. Master & backup clocks should be synced. |
| stopeventprocessor | stopevtp | M* | Stop event processing server *includes backup masters used as regular DMs | `stopevtp <workstation>[;wait]` - if running from another workstation than where it's configured, it uses CLI so credentials must be set |
| startappserver | -- | DM | Start WebSphere Application Server | `startappserver <workstation> [;wait]` - wait argument for start/stop jobs doesn't prompt for another command until start/stop has completed |
| startbrokerapp | -- | DM | Start dynamic workload broker | `startbrokerapp <workstation>[;wait]` |
| stopappserver | stopapps | DM | Stop WebSphere Application Server | `stopapps <workstation>[;wait]` - On Windows, use this or 'stopWas' instead of stopping via Windows Services. Needs credentials in useropts |
| stopbrokerapp | -- | DM | Stop dynamic workload broker | `stopbrokerapp <workstation>[;wait]` |

---

## Basic Terminology and Concepts

### Job Status Definitions

- **Abend** - A job terminates in an unsuccessful status.
- **Fail** - A job fails to start.
- **Kill** - Stop a currently running job.
- **Cancel** - A job is canceled before running or after failure, kill or abend. Once canceled, successor dependencies will be released (successor jobs will run assuming all their other conditions have been met). **Note: if a running job is canceled, it will continue to run. If a job needs to be stopped, it must be killed. Once killed, it can be canceled if necessary.**
- **Success** - Completed jobs show "successful" status. Killed or abended jobs may also be confirmed successful. This is effectively the same as canceling a job however it can be different, in particular on jobs that repeat ("run every"). Cancelling will stop the repeat, marking successful will allow it to continue if it does not already continue after an abend.
- **Slow** - A job or stream is running longer than normal. The scheduled "worry" time has passed.
- **Delayed** - A job or stream has not started and the scheduled "worry" time has passed.
- **Expired** - The deadline time for a job or stream has passed without the job or stream starting.
- **Overdue** - The deadline time has passed for a currently executing job or stream.

---

## Basic Maestro Monitoring and Operating Instructions

### 1. Status Error/ABEND

- **Upon receiving an Abend message on the Monitoring-Console console Operations-Team must call out or e-mail based on the Internal-SOP document for the job.**
- **If there is no documentation for the job open a Bug, close the abend and take no further action.**

### 2. Status Error/FAILED

FYI, there'll be no job log. Follow these steps:

- Rerun at least once.
- Run a test ad-hoc job:
  - Use the ID of the Failed job. This will test if the ID is working.
  - Use a command that tests whether the command being called is installed. For example, here is a real command that a job runs: "d:\perl\bin\perl d:\pmacs\prod\cycle\perl_cmd.pl cimpbcs.pl"; so on Windows we would run this command: "dir d:\perl\bin\perl" and on Unix it would be "ls d:\perl\bin\perl".
  - If the ad-hoc command fails, there is an issue with the ID authentication; if it abends the command file is missing.
- Multiple on a server? -- could be a locked ID; ask Ops to unlock or else you may call Helpdesk to check ID found in "Properties".
- Contact Internal-SOP contacts or possibly DAS Admin with the info collected in the previous steps if still unresolved.

### 3. Status Held/HOLD Escalation

- If user calls requesting information on a Held job or if it comes up in other Operations-Team investigation i.e. researching a STUCK message
- Look in the Operations-DB for a request to have the job Held
- If a request is sent to remove the job from Hold it generally can be done
- See also "why is my job not running?"

### 4. Status Waiting/HOLD Instructions

- If user calls or comes up in other Operations-Team investigation.. i.e. researching a STUCK message
- Check if the job is waiting on a normal constraint i.e. file or time.
- Check to see if the schedule is on hold or waiting for anything else. If it isn't then...
- Go to "Status of All Workstations" and check the server the jobs run on. If it is Unlinked follow that procedure: Maestro unlink. Additionally, sometimes Jobman/Workstations view appears OK for a server however "Jobman is hung" so what you may have to do is issue the start command.. see Jobman Hung

### 5. Status SLOW Instructions

- This means that the job is running longer than expected based on some historic reference time.
- Investigate
- Callout per Abend/Internal-SOP instructions

### 6. Status Expired Instructions

- Expired alerts are when the pro-active alert deadline has passed, and is unrelated to the JS Console Deadline that may be defined on some jobs or job streams.
- Investigate
- Callout per Abend/Internal-SOP instructions

### 7. Status DELAYED Proactive Monitoring

- Maestro's proactive monitoring system has been represented to the AD community as a notification method for jobs that are critical to batch processing. Every job on the proactive monitoring list was placed there at the specific request of the support personnel responsible for it.
- All proactive monitoring alerts should be escalated in the same fashion as job abends, from a notification standpoint. The specific escalation procedures documented in Internal-SOP should be followed (telephone/cellular phone call, page, e-mail) on all alerts.
- Since this system is designed for notification, the obvious exceptions regarding Internal-SOP documentation are rerun and resubmit instructions. Do not kill, cancel, restart, etc. any alerting jobs unless the documentation specifically indicates this should be done in the event of a proactive monitoring alert.
- In the event that you notify someone of a proactive monitoring alert and they report that the situation "isn't ever a problem", please create a Bug to report the situation, as it indicates that the job or schedule doesn't belong in proactive monitoring in the first place. Only critical trails should be in this system.
- See also Proactive Alerts

### 8. Status Blocked/STUCK Job Stream Instructions

When we get a stuck alert Operations-Team should:

- Pull up that schedule in the schedule view to see what that schedule impacts, i.e. successors to that schedule.
- Check that schedule on the job view to see what jobs are left to run.
- Contact the appropriate persons to let them know of the abend and/or held jobs that are causing the stuck state of that schedule
- Contact the appropriate person for the next job waiting to run per Abend/Internal-SOP instructions

---

## Submitting Jobs Using an Alias or Resubmitting a Job in JOBS Schedule

- If an alias is not requested and the job was not previously submitted, do not use an alias. This will prevent any potential confusion when the requester or anyone else attempts to search for it. The requester may not have the same level of JS Console expertise as we do.
- If an alias is requested for any job, use it. Again, the requester will be looking for the job using the alias they have given, so this will facilitate searches and help them find their work.

---

## Proactive Alerts

- It is important to understand the different types of proactive alerts. See the basic terminology section above for definitions. The chart below shows the progression of these alerts.
- When one of these proactive monitors generates an alert, it should be given the same level of attention as an abend.

---

## Unlinks

Upon receiving an Monitoring-Console Unlink event, Operations-Teams will need to:

- Check the workstation in JS Console
- If the server limit is zero: make a note in BMC Monitoring-Console and acknowledge the alert - no further action is necessary.
- Otherwise: issue link and start commands in that order. It does not hurt to try to link an already linked workstation or to try to start an already started workstation.
- Run a test "ad-hoc" job on the workstation. Unless the alert has cleared on its own, it is possible that the workstation shows Linked but is not working properly.
- Find an ID that is defined on that server by checking what IDs are used by existing jobs on that workstation.
- Use the command **hostname**, as it works on both Windows and Unix and has a low overhead to run. If the test job abends, fails, or completes successfully then the workstation is linked and working. A *fail* may indicate there is a separate ID issue.
- If the workstation does not relink, **or** jobman does not start, **or** the test job does not work, escalate as follows:
  - If there is **no** batch scheduled, **no** batch remaining for the day, or if the batch is easily identifiable as maintenance work only (e.g. only CLEANUP or TSM* scheduled):
    - Open a **Sev 3** ticket to Batch Operations, note the work you have done so far in the work log, and reassign to Distributed and Web Operations
  - Otherwise:
    - Open a **Sev 2C** ticket to Batch Operations, note the work you have done so far in the work log, and reassign to Distributed and Web Operations
- **Do not acknowledge the Unlink alert**. If the workstation is relinked and the alert is Acked, then it will not re-alert upon a subsequent unlink. We have had issues with this in the past. If you must clear out an alert before it closes on its own, use the **Close** action.

See also the Distributed Operations unlink procedure.

---

## Jobman Hung

From time to time Jobman gets hung. This is normally detected by jobs in a mysterious wait state, no known prerequisites etc.

From "Status of All Workstations":

- Issue the start command for Jobman
- If you don't get an error message that "Jobman is already started" that means that Jobman was hung, so issue the start command a second time and now you should get the "Jobman is already started" message.

Again, now Jobman should be working properly and jobs will kick right off.

---

## Proactive Alert Progression Table

| | **Before Start Time** | **After Start Time** | **After Worry Time** | **After "Drop-dead" Time** |
|---|---|---|---|---|
| **Hold** | waiting | waiting | delayed | expired |
| **Running** | | | slow | overdue |
| **End** | ok | ok | ok | ok / dead / cancelled |

---

*Document Reference: Wednesday, July 3, 2019 2:18 PM*

