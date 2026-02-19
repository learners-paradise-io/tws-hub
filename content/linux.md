# 🐧 Linux Quick Reference for TWS Operations

<div class="section-banner">
  <span class="banner-icon">🖥️</span>
  <span class="banner-text">Essential Linux commands every TWS team member needs. Focused on process management, debugging, and daily operations on maestro servers.</span>
</div>

---

## 🔑 Connecting & Switching Users

### SSH to a TWS Server

```bash
ssh <server_or_agent>
```

### Find the TWS User on a Server

```bash
cat /etc/passwd | grep -i tws
```

> This tells you the maestro/TWS user name (e.g., `maestro`, `tws420`, `twsadmin`).

### Switch to the TWS User

```bash
sudo su - <tws_user_name>
```

> The `-` ensures you load the user's full login environment (`.profile`, `.bashrc`, etc.). This is critical — TWS environment variables won't be set without it.

### Check Who You Are

```bash
whoami       # Current user
id           # User ID, group ID, and group memberships
hostname     # Current server name
```

---

## ⚙️ Checking TWS/IWS Processes

### Check if Core Processes Are Running

```bash
ps -ef | grep -i "netman\|batchman\|mailman\|jobman\|writer"
```

> This is the single most important command. A healthy agent should show at least **netman**, **batchman**, **mailman**, and **jobman**.

### What Each Process Means

| Process | Role | If Missing |
|---------|------|-----------|
| `netman` | Network daemon — first to start, last to stop | TWS is completely down; run `./StartUp` |
| `batchman` | Production control — updates Symphony file | Run `conman start` |
| `jobman` | Launches and tracks jobs | Run `conman start` |
| `mailman` | Routes messages between workstations | Run `conman start` |
| `writer` | Handles stdlist (job output logs) | Usually starts with batchman |
| `appservman` | Manages WebSphere/app server | Run `conman startappserver` |

### Filter for a Specific Process

```bash
ps -ef | grep netman           # Check if netman is running
ps -ef | grep -i batchman      # Case-insensitive search
ps -ef | grep -v grep          # Exclude the grep command itself from results
```

### Full Process Check — Clean Output

```bash
ps -ef | egrep -i "netman|batchman|mailman|jobman|writer" | grep -v grep
```

### Check by Process ID (PID)

```bash
ps -ef | grep <PID>            # Find details about a specific PID
```

---

## 🔄 Starting & Stopping TWS

### Start TWS (Full Startup)

```bash
cd /opt/software/tws/TWS       # Navigate to TWS install directory
./StartUp                       # Starts netman + WebSphere Application Server
conman                          # Enter conman
start                           # Start batchman, jobman, mailman, appservman
```

### Stop TWS (Graceful Shutdown)

```bash
conman
stop                            # Stops batchman, jobman, mailman (production processes)
shut;wait                       # Stops netman (network daemon) — wait for completion
exit
```

> **Always `stop` before `shut`!** Stop halts production processes; shut halts the network daemon.

### Verify Shutdown is Complete

```bash
ps -ef | grep netman            # Should return nothing
ps -ef | grep batchman          # Should return nothing
```

### Start/Stop Dynamic Agent (LWA)

```bash
./StartupLwa                    # Start dynamic agent
./ShutdownLwa                   # Shut down dynamic agent
```

---

## 📂 Key Directories & Files

### Common TWS Paths

| Path | Contents |
|------|----------|
| `/opt/software/tws/TWS/` or `$TWS_HOME` | TWS installation directory |
| `$TWS_HOME/stdlist/` | Job output logs (stdlists) organized by date |
| `$TWS_HOME/stdlist/YYYY.MM.DD/` | Stdlists for a specific day |
| `$TWS_HOME/Symphony` | The production plan file |
| `$TWS_HOME/Sinfonia` | Symphony backup/companion |
| `$TWS_HOME/pobox/` | Pending messages for offline agents |
| `$TWS_HOME/mozart/` | Database definitions |
| `$TWS_HOME/schedlog/` | Schedule and audit logs |
| `$TWS_HOME/tmp/` | Temporary files |
| `/etc/TWS/` | TWS configuration files |

### Find a Job's Stdlist Output

```bash
jobstdl -name <JOBNAME> -day 1
```

> Returns the file paths to the stdlist for that job from the last day. Example output:

```
/opt/tws/twsadmin/TWS/stdlist/2020.06.09/O10100.0920
```

### Read the Stdlist Log

```bash
cat /opt/tws/twsadmin/TWS/stdlist/2020.06.09/O10100.0920
# Or use less for scrolling:
less /opt/tws/twsadmin/TWS/stdlist/2020.06.09/O10100.0920
```

### Find Today's Stdlist Files

```bash
ls -lt $TWS_HOME/stdlist/$(date +%Y.%m.%d)/
```

---

## 🐛 Debugging & Troubleshooting

### Check If a Port Is in Use

```bash
netstat -tlnp | grep <port>     # Check if a specific port is listening
ss -tlnp | grep <port>          # Modern alternative to netstat
```

### Check Disk Space

```bash
df -h                           # Show all mounted filesystems, human-readable
df -h /opt/software/tws/        # Check space on TWS partition specifically
du -sh /opt/software/tws/TWS/stdlist/  # Size of stdlist directory
```

> ⚠️ Full disks are a common cause of TWS failures — especially the stdlist directory growing too large.

### Check Memory Usage

```bash
free -h                         # Human-readable memory overview
top                             # Real-time process monitor (press 'q' to exit)
```

### Find Large Files (Disk Cleanup)

```bash
find /opt/software/tws/TWS/stdlist/ -type f -size +100M -exec ls -lh {} \;
```

### Check System Logs

```bash
tail -100 /var/log/messages     # Last 100 lines of system log
tail -f /var/log/messages       # Follow log in real-time (Ctrl+C to stop)
dmesg | tail -50                # Kernel messages (hardware/driver issues)
```

### Check TWS Logs

```bash
tail -200 $TWS_HOME/stdlist/logs/TWS_current.log
tail -f $TWS_HOME/stdlist/logs/TWS_current.log   # Live follow
```

### Check Network Connectivity

```bash
ping <server>                   # Basic connectivity test
telnet <server> <port>          # Test if a specific port is reachable
nslookup <hostname>             # DNS resolution check
traceroute <server>             # Trace network path
```

> Use these when an agent won't link — the problem could be a firewall or DNS issue.

### Check Listening Ports for TWS

```bash
netstat -tlnp | grep -i tws
# or
ss -tlnp | grep maestro
```

---

## 📋 File Operations for TWS

### View Log Files

```bash
cat <file>                      # Print entire file
head -50 <file>                 # First 50 lines
tail -50 <file>                 # Last 50 lines
tail -f <file>                  # Follow (live stream) — great for watching running jobs
less <file>                     # Scroll through (q to quit, / to search)
grep "ERROR" <file>             # Search for errors in a file
grep -i "error\|fail\|abend" <file>  # Search for multiple patterns, case-insensitive
```

### Search Across Multiple Stdlist Files

```bash
grep -rl "ERROR" $TWS_HOME/stdlist/$(date +%Y.%m.%d)/
```

> The `-r` flag searches recursively, `-l` only shows file names.

### Find Files Modified Recently

```bash
find $TWS_HOME/ -mmin -30 -type f    # Files modified in the last 30 minutes
find $TWS_HOME/ -mtime -1 -type f    # Files modified in the last 24 hours
```

### Compare Files

```bash
diff file1 file2                # Show differences between two files
```

### Copy / Backup a File

```bash
cp -p <source> <destination>    # Copy preserving permissions and timestamps
```

> The `-p` flag is important when copying TWS configuration files — it preserves ownership and permissions.

---

## 🔒 Permissions & Ownership

### Check File Permissions

```bash
ls -la <file_or_directory>
```

### Common Permission Issues

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Job FAIL: "permission denied" | Script not executable | `chmod +x script.sh` |
| Job FAIL: "no such file" | Wrong path or wrong user | Check path with `ls -la` |
| Job ABEND: can't write output | Stdlist directory full or wrong perms | Check `df -h` and `ls -la` |

### Fix Script Permissions

```bash
chmod +x /path/to/script.sh    # Make executable
chmod 755 /path/to/script.sh   # rwx for owner, rx for group/others
chown maestro:maestro /path/to/script.sh  # Change ownership
```

---

## 🧹 Process Management

### Kill a Stuck Process

```bash
kill <PID>                      # Graceful termination (SIGTERM)
kill -9 <PID>                   # Force kill (SIGKILL) — use as last resort
```

> From TWS, you can also submit a remote kill via conman:
> ```bash
> conman sbd 'SERVER#"kill -9 <pid>"'
> ```

### Find a Process by Name

```bash
ps -ef | grep <process_name>
pgrep -a <process_name>         # Simpler alternative
```

### Check What a Process Is Doing

```bash
strace -p <PID>                 # Trace system calls (Ctrl+C to stop)
lsof -p <PID>                   # List open files for a process
```

---

## 📡 Crontab & Scheduled Tasks

### View Cron Jobs for the TWS User

```bash
crontab -l                      # List current user's cron jobs
crontab -l -u maestro           # List maestro's cron jobs (as root)
```

### Check if Cron Is Running

```bash
ps -ef | grep cron
systemctl status crond          # On systemd systems
```

> TWS itself handles scheduling, but some maintenance tasks (log cleanup, backups) may use cron.

---

## 🧰 Handy One-Liners for TWS

### Quick Health Check

```bash
echo "=== USER ===" && whoami && echo "=== HOSTNAME ===" && hostname && echo "=== TWS PROCESSES ===" && ps -ef | egrep -i "netman|batchman|mailman|jobman" | grep -v grep && echo "=== DISK ===" && df -h /opt/software/tws/ 2>/dev/null || echo "N/A"
```

### Count Running TWS Processes

```bash
ps -ef | egrep -i "netman|batchman|mailman|jobman" | grep -v grep | wc -l
```

> Should return 4 on a healthy agent (netman + batchman + mailman + jobman).

### Watch Processes in Real-Time

```bash
watch -n 5 'ps -ef | egrep -i "netman|batchman|mailman|jobman" | grep -v grep'
```

> Refreshes every 5 seconds. Use `Ctrl+C` to stop. Great for watching during a restart.

### Find Which IDs Are Running Jobs

```bash
ps -ef | grep jobman | awk '{print $1}' | sort -u
```

### Check Stdlist Disk Usage by Day

```bash
du -sh $TWS_HOME/stdlist/*/     # Size per day
```

---

## 📖 Essential Linux Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Cancel/stop a running command |
| `Ctrl+Z` | Suspend a process (resume with `fg` or `bg`) |
| `Ctrl+D` | Exit/logout |
| `Ctrl+R` | Reverse search command history |
| `Tab` | Autocomplete file/command names |
| `!!` | Repeat last command |
| `!$` | Last argument of previous command |
| `Ctrl+L` | Clear screen |
| `Ctrl+A` / `Ctrl+E` | Jump to start/end of line |

### Command History

```bash
history                         # View recent commands
history | grep conman            # Search history for a specific command
!123                            # Re-run command #123 from history
```

---

## 🔗 Quick Reference Card

| Task | Command |
|------|---------|
| **Connect to server** | `ssh <server>` |
| **Switch to TWS user** | `sudo su - maestro` |
| **Check TWS processes** | `ps -ef \| egrep "netman\|batchman\|mailman\|jobman"` |
| **Start TWS** | `./StartUp && conman && start` |
| **Stop TWS** | `conman → stop → shut;wait` |
| **Find job log** | `jobstdl -name <JOBNAME> -day 1` |
| **Read job log** | `tail -200 <stdlist_path>` |
| **Check disk space** | `df -h` |
| **Check memory** | `free -h` |
| **Kill process** | `kill -9 <PID>` |
| **Search for errors** | `grep -i "error\|fail" <logfile>` |
| **Follow log live** | `tail -f <logfile>` |
| **Find large files** | `find <path> -size +100M` |
| **Test connectivity** | `ping <server>` / `telnet <server> <port>` |

---

<p style="text-align: center; color: #94a3b8; margin-top: 2rem; font-size: 0.85rem;">🐧 Master these Linux basics and you'll never be stuck on the command line again!</p>
