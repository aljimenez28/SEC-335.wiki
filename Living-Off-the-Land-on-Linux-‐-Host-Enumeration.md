# Learning Objectives

After completing this assignment, you will be able to:

1. Identify native Linux binaries and utilities usable for host enumeration (the Linux equivalents of LOLBins)
2. Execute enumeration commands on a Linux host and redirect their output to files
3. Interpret command output and explain what each data field reveals to an attacker
4. Document additional LOLBin-style commands in a structured research format
5. Compress collected data using multiple Linux-native compression tools
6. Record a repeatable enumeration workflow in a shell script

# Lab Environment Setup

Use your container VM on 192.168.3.205. You need a standard (non-root) lab user account AND a sudo user account and access to your GitHub repository for submissions.

## Compression Tools

Your lab environment provides some compression tools. You can use **either** of them in this assignment:

* tar - creates .tar archives (optionally compressed with gzip, bzip2, or xz)
* gzip - creates .gz archives for single files
* zip (Info-ZIP) - creates .zip archives
* 7z (p7zip) - creates .7z archives

### 🌟 Prerequisites- Complete before starting Task 1

1. Read the documentation (man pages) for the selected compression tool above
2. Verify the tool is installed (which tar gzip zip 7z) and install it if is missing
3. Read how to decompress the archive format you will create

> **NOTE:** Run each command as your standard lab user first. Some commands (for example, firewall rules or full details of other users' processes) require root - use sudo only where needed and record which commands required elevation. If a command is not installed on your distribution, install it or document the alternative command you used.








# Task 1: Enumeration

**Objective**: Use Linux LOLBins to enumerate host information. Save the output of each command to a separate file

Find the native Linux command to run each item below; some are likely tools you have already used in earlier labs. Run each command as your standard lab user. Redirect output to files in /tmp/enumeration/ (create this folder if it doesn't exist). Save all the commands to a shell script (bash).


### 1. Current user, groups, and privileges

* Command: ``id``
* Screenshot:

<img width="903" height="70" alt="image" src="https://github.com/user-attachments/assets/2f89ed05-b0f9-4972-afe8-a070d6956de0" />

* What output reveals to attacker: 

   * `id` commands are useful because they reveal all active users on the target system system.
   * Using `id; sudo -l` would reveal the current user, the groups they're in and the privileges they have.

* MITRE ATT&CK technique ID:  
   * **T1033** (System Owner/User Discovery)
   * **T1087.001** (Account Discovery: Local Account)


---

### 2. Running Processes

* Command: ``ps aux``
* Screenshot: 

<img width="791" height="221" alt="image" src="https://github.com/user-attachments/assets/af306d50-1db0-465e-849f-76e174d25b0e" />

* What output reveals to attacker:
   * Running `ps aux` displays every running process and who the process is run by. An attacker could use this list to scan for vulnerabilities and use their knowledge/skills to pinpoint processes they already know how to exploit.

* MITRE ATT&CK technique ID:
   * **T1057** (Process Discovery)

---

### 3. Open network sockets and connections

* Command: ``sudo ss -tupna``
* Screenshot:

<img width="891" height="186" alt="image" src="https://github.com/user-attachments/assets/c71c2080-f0cf-4564-9890-1ff548772d31" />

* What output reveals to attacker:

   * `ss -tupna` lists all network sockets (connections and listening ports) along with which program owns each one. 
   * ``ss`` stands for "socket statistics". It's the modern replacement for netstat
   * Function of each flag:
      * `-t`: show TCP sockets
      * `-u`: show UDP sockets
      * `-p`: show the process (name and PID) using each socket
      * `-n`: show raw numbers instead of names. Example: you see `22` instead of `ssh` and IP addresses instead of hostnames.
      * `-a`: show all sockets, both listening ones and established connections
   * Run `ss -tupna` with `sudo`, otherwise the Process column will be blank for anything you don't own.

* MITRE ATT&CK technique ID:
   * **T1049** (System Network Connections Discovery)

---

### 4. Running Services

* Command: ``systemctl list-units --type=service --state=running``

* Screenshot:

<img width="784" height="477" alt="image" src="https://github.com/user-attachments/assets/0496144d-3312-42f2-a08a-082d36d799d0" />

* What output reveals to attacker:

   * Shows an attacker what the box does, what software might be outdated or misconfigured, which services run as root, what security tools are watching, and where they might pivot or hide persistence.
   * Doesn't need `sudo`
   * systemctl: the tool for controlling systemd
   * list-units: lists the "units" systemd knows about
   * --type=service: only shows services, skip the other unit types
   * --state=running: only shows ones that are actively running

* MITRE ATT&CK technique ID:
   * **T1007** (System Service Discovery)

---

### 5. All local user accounts

* Command: ``cat /etc/passwd``

* Screenshot: 

<img width="422" height="258" alt="image" src="https://github.com/user-attachments/assets/fe3011aa-1f9f-49b9-bd4e-08cbb49eba8f" />

* What output reveals to attacker:

   * Usernames, which useful for password guessing and brute forcing
   * UIDs, so they can spot accounts with UID 0 (root-level) or regular human users (usually 1000+)
   * Home directories, which tell them where to look for SSH keys, config files, and history files
   * Login shells, so they can tell real login accounts (`/bin/bash`) from service accounts (`/usr/sbin/nologin`)
   * Service accounts like `mysql` or `www-data`, which hint at what’s installed
   * It doesn't contain password hashes on modern systems but if a hash ever shows up instead of an `x`, that could potentially be decrypted
* MITRE ATT&CK technique ID:
   * ``1087.001`` (Account Discovery)

---

### 6. All local groups

* Command: ``cat /etc/group``

* Screenshot:

<img width="237" height="335" alt="image" src="https://github.com/user-attachments/assets/f1f9f64b-49a3-467d-9b57-90ae19ab9f11" />


* What output reveals to attacker:
   * Shows every local group and who it belongs to. That lets them spot users in privileged groups like `sudo` or `wheel` (prime targets since they can run commands as root), find members of groups like `docker`, `lxd`, or `disk` that can often be abused for privilege escalation, and get hints about installed software from service-related groups.


* MITRE ATT&CK technique ID:
   * **T1069.001** (Permission Group Discovery)

---

### 7. Users in the sudo (administrators) group

* Command: ``members sudo``

* Screenshot:

<img width="233" height="71" alt="image" src="https://github.com/user-attachments/assets/3bef203e-a029-481d-8cf3-d615ffe3b8fa" />

* What output reveals to attacker:
   * Lists every user in the `sudo` group which tells an attacker exactly which accounts can run commands as root. That gives them a short list of high-value targets to go after through password guessing, stolen SSH keys, or credentials found in files, since compromising any one of those users is basically a path to full root access.


* MITRE ATT&CK technique ID:
   * **T1069.001**

---

### 8. Network configuration (IP, gateway,DNS

* Command: ``ip address show``

* Screenshot:

<img width="805" height="233" alt="image" src="https://github.com/user-attachments/assets/34079ff7-3715-467b-93fd-6b2cf320cb43" />

* What output reveals to attacker:
   * Lists the machine’s network interfaces and their IP addresses, which helps an attacker figure out where they are on the network. They can see the internal IP and subnet (useful for scanning nearby hosts and planning lateral movement), whether the box has multiple interfaces connecting it to different networks (a great pivot point), MAC addresses that can hint at the hardware or whether it’s a VM, and interfaces like `docker0` or VPN tunnels that reveal containers or remote connections.


* MITRE ATT&CK technique ID:
   * **T1016**: System Network Configuration Discovery

---

### 9. Firewall Policies

* Command: ``sudo ufw status verbose; sudo iptables -L -n -v``

* Screenshot:

<img width="657" height="225" alt="image" src="https://github.com/user-attachments/assets/de99bd6b-b3fa-4a48-947b-8e2475a95398" />


* What output reveals to attacker:

   * `sudo ufw status verbose` and `sudo iptables -L -n -v` both show the machine’s firewall rules, just at different levels. UFW gives a simplified view of whether the firewall is active, its default policies for incoming and outgoing traffic, and which ports or services are allowed, while iptables shows the raw rules underneath, including every chain, the policy for each, specific IPs or ports being allowed or dropped, and packet counters showing which rules actually get traffic. Together they tell an attacker which ports they can use for a reverse shell or backdoor, whether outbound traffic is restricted (important for exfiltration or command and control), which source IPs are trusted, and how much effort it would take to slip past or modify the rules, which they could do since both commands need sudo.

* MITRE ATT&CK technique ID:
   * **T1518.001** (Software Discovery: Security Software Discovery)

---

### 10. ARP Table

* Command: ``ip neigh show``

* Screenshot:

<img width="435" height="92" alt="image" src="https://github.com/user-attachments/assets/298e2e50-6529-454c-98ca-fcc3baa615d5" />

* What output reveals to attacker:
   * Displays the machine’s neighbor table (basically the ARP cache), which lists other devices on the local network that this machine has recently talked to, along with their IP and MAC addresses. For an attacker, that’s a quiet way to find nearby hosts without running a noisy network scan, since it just reads what the system already knows. It can reveal the default gateway, other servers or workstations worth targeting for lateral movement, and MAC addresses that hint at device vendors or whether hosts are VMs. The entry states (like REACHABLE or STALE) also show which hosts were contacted recently.

* MITRE ATT&CK technique ID:
   * **T1018** (Remote System Discovery)

---

### 11. SMB Sessions

* Command: ``sudo smbstatus``

* Screenshot:

<img width="915" height="256" alt="image" src="https://github.com/user-attachments/assets/85c1a762-6a56-472d-9662-84836a30242b" />

* What output reveals to attacker:

   * Shows the current activity on a Samba server, including which users are connected, the IP addresses and hostnames they’re connecting from, which shares they’re accessing, files that are currently open or locked, and the SMB protocol version plus whether signing and encryption are in use. For an attacker, that reveals active usernames worth targeting, other machines on the network to pivot to, which shares hold files people actually care about, and whether the connections are weak enough (like old SMB versions or no signing) to attack with relay or downgrade techniques.

* MITRE ATT&CK technique ID:
   * **T1049** (System Network Connections Discovery)
   * **T1135** (Network Share Discovery)

---

### 12. System Information

* Command: ``uname -a``

* Screenshot:

<img width="824" height="67" alt="image" src="https://github.com/user-attachments/assets/c2943d58-3791-484d-b490-61ec1b65a97a" />

* What output reveals to attacker:
   * Prints basic system info, including the kernel name and version, the hostname, the kernel build date, the CPU architecture (like x86_64 or arm64), and the operating system. For an attacker, the kernel version is the big one, since they can check it against known kernel exploits (like Dirty COW or Dirty Pipe) to find a privilege escalation path. The architecture tells them which compiled exploits or payloads will actually run, the hostname can hint at the machine’s role (like db-prod-01), and the build date gives a rough idea of how outdated or unpatched the system is.

* MITRE ATT&CK technique ID:
   * **T1082** (System Information Discovery)

---
















# Commands to Discover (Threat Actor Tradecraft)

The 12 commands above are the baseline. Real threat actors enumerating a Linux host, from commodity web-shell operators to state-sponsored groups, go further, hunting for escalation paths, stolen credentials, persistence mechanisms, and the defenses in their way. For each item below, research and find the Linux command (or system file / proc path) an attacker would use, run it, and save its output to its own file in /tmp/enumeration/ using the same naming scheme as the first 12.


### 13. Sudo privileges granted to the currrent account, including NOPASSWD entries

* Command: ``sudo -l``

* Screenshot:

* What output reveals to attacker:

* MITRE ATT&CK technique ID:

---

### 14. Logged-in users, active sessions, and login history

* Command: ``w``

* Screenshot:

* What output reveals to attacker:

* MITRE ATT&CK technique ID:

---

### 15. Shell command history left behind by local users

* Command: ``cat ~/.bash_history``

* Screenshot:

* What output reveals to attacker:

* MITRE ATT&CK technique ID:

---

### 16. Environment variables of the current shell and running processes

* Command: ``env``

* Screenshot:

* What output reveals to attacker:

* MITRE ATT&CK technique ID:

---

### 17. SUID and SGID binaries on the filesystem

* Command: ``find / -perm -4000 -type f 2>/dev/null``

* Screenshot:

<img width="364" height="174" alt="image" src="https://github.com/user-attachments/assets/4a76d60c-152b-4502-96d9-4944ca591b63" />

* What output reveals to attacker:
    * Searches the whole filesystem for SUID binaries, which are programs that run with the permissions of their owner (usually root) no matter who launches them. The 2>/dev/null part just hides the permission denied errors. For an attacker, this is one of the most common privilege escalation checks, because if any SUID binary can be abused to run commands, read files, or spawn a shell, it becomes a path to root. They’ll compare the list against known abusable binaries on sites like GTFOBins and look for anything unusual or custom, outdated versions with known exploits, or SUID set on tools that shouldn’t have it.


* MITRE ATT&CK technique ID:
   * **T1083** (File and Directory Discovery)

---

### 18. File capabilities assigned to installed binaries

* Command: ``getcap -r / 2>/dev/null``

* Screenshot:

<img width="915" height="129" alt="image" src="https://github.com/user-attachments/assets/a0984cbf-348a-40be-91e4-ddea3a926bf6" />

* What output reveals to an attacker:
   * Recursively searches the whole filesystem for files with Linux capabilities set, which are like a more granular version of SUID that give a program specific root-level powers without full root. The `2>/dev/null` hides permission errors. For an attacker, it’s another privilege escalation check alongside the SUID search, since some capabilities are basically root in disguise.

* MITRE ATT&CK technique ID:
   * **T1083** (File and Directory Discovery)
   * **T1548** (Abuse Elevation Control Mechanism)

---

### 19. Scheduled tasks: cron jobs and systemd timers

* Command: ``systemctl list-timers --all``

* Screenshot:

<img width="907" height="261" alt="image" src="https://github.com/user-attachments/assets/6ce03967-6efe-4cbc-b832-38329b54683e" />

* What output reveals to an attacker:
   * Lists every systemd timer on the system, including inactive ones, along with when each one last ran, when it’ll run next, and which service it triggers. Timers are basically systemd’s version of cron jobs, so for an attacker this shows what automated tasks run on the box and when. That’s useful for privilege escalation, since if a timer runs a service as root and that service’s unit file or the script it calls is writable by a regular user, they can modify it and wait for it to execute their code as root. It also reveals things like backup jobs, cleanup scripts, or log rotation that hint at where interesting files live, and gives them ideas for blending in persistence by adding their own timer with a normal-looking name.

* MITRE ATT&CK technique ID:
   * **T1007** (System Service Discovery)
   * **T1053.006** (Scheduled Task/Job: Systemd Timers)

---

### 20. Installed security tools and EDR agents, and whether they are running

* Command: ``systemctl list-units --type=service --state=running``

* Screenshot:

<img width="798" height="484" alt="image" src="https://github.com/user-attachments/assets/eaa1c1a5-d11e-452b-99da-b1c21b5bdf65" />

* What output reveals to an attacker:
   * Lists every service currently running on the system, which gives an attacker a map of what the machine does and where its weak spots might be.

* MITRE ATT&CK technique ID:
   * **T1007** (System Service Discovery)

---

### 21. Installed software package inventory

* Command: ``dpkg -l``

* Screenshot:

<img width="929" height="539" alt="image" src="https://github.com/user-attachments/assets/9dbdb77e-45b5-4e8f-bd92-974250b19436" />

* What output reveals to an attacker:
   * Lists every package installed along with each package's version, architecture and a short description. For an attacker, it’s a full inventory of the software on the box, so they can compare versions against known CVEs to find vulnerable software for privilege escalation or further exploitation. It also shows whether useful tools like `gcc`, `python`, `nc`, or `wget` are available for compiling exploits or transferring files, reveals security software like antivirus, EDR, or monitoring agents they’d want to avoid, and hints at the machine’s purpose based on what’s installed.

* MITRE ATT&CK technique ID:
   * **T1518** (Software Discovery)

---

### 22. Kernel version and build information

* Command: ``uname -a``

* Screenshot:

<img width="830" height="71" alt="image" src="https://github.com/user-attachments/assets/52cfb014-0af0-4885-89aa-65442c7631d7" />

* What output reveals to an attacker:
   * Prints basic system info, including the kernel name and version, hostname, kernel build date, CPU architecture, and operating system. The kernel version is the big one for an attacker, since they can check it against known kernel exploits (like Dirty COW or Dirty Pipe) for privilege escalation. The architecture tells them which compiled exploits or payloads will run, the hostname can hint at the machine’s role, and the build date suggests how outdated or unpatched the system might be.

* MITRE ATT&CK technique ID:
   * **T1082** (System Information Discovery)

---

### 23. Mounted filesystems and free disk space

* Command: ``df -h``

* Screenshot:

<img width="655" height="191" alt="image" src="https://github.com/user-attachments/assets/6b9a6f5b-ae55-4523-95e0-dabfff04c44e" />

* What output reveals to an attacker:
   * shows all mounted filesystems along with their size, how much space is used and free, and where each one is mounted, in human-readable units. For an attacker, it reveals mounted network shares (like NFS or SMB mounts) that could hold sensitive data or lead to other machines, extra drives or partitions like `/backup` or `/data` that are worth digging through, and temporary filesystems like `/dev/shm` or `/tmp` that they might use to stage tools. Free space also tells them how much room they have for dropping files or staging data before exfiltration.

* MITRE ATT&CK technique ID:
   * **T1082** (System Information Discovery)

---

### 24. SSH keys, authorized_key files, and SSH client/server configuration

* Command: ``cat ~/.ssh/authorized_keys``

* Screenshot:

<img width="590" height="60" alt="image" src="https://github.com/user-attachments/assets/592adfa8-5524-42ac-9f90-4b74daa64118" />

* What output reveals to an attacker:
   * Shows an attacker which keys can log into accounts on the host.

* MITRE ATT&CK technique ID:
   * **T1552.004** (Unsecured Credentials)

---

### 25. Password hash store - permissions and readability

* Command: ``ls -l /etc/shadow``

* Screenshot:

<img width="462" height="62" alt="image" src="https://github.com/user-attachments/assets/af55d7c0-bdd3-4648-adcf-7dfd07a96528" />

* What output reveals to an attacker:
   *

* MITRE ATT&CK technique ID:
   * **T1003.008** (OS Credential Dumping)

---

### 26. Authentication events and failed login attempts recorded in system logs

* Command: ``cat /var/log/auth.log``

* Screenshot:


* What output reveals to an attacker:
   *

* MITRE ATT&CK technique ID:
   *

---

### 27. Running containers and container runtime socket permissions

* Command: 

* Screenshot:


* What output reveals to an attacker:
   *

* MITRE ATT&CK technique ID:
   *

---

### 28. SELinux or AppArmor status

* Command: 

* Screenshot:


* What output reveals to an attacker:
   *

* MITRE ATT&CK technique ID:
   *

---

### 29. Exported NFS / network file shares

* Command: 

* Screenshot:


* What output reveals to an attacker:
   *

* MITRE ATT&CK technique ID:
   *

---

### 30. Hostname, FQDN, and configured domain membership

* Command: 

* Screenshot:


* What output reveals to an attacker:
   *

* MITRE ATT&CK technique ID:
   *

---

### 31. World-writable files and directories in system locations

* Command: 

* Screenshot:


* What output reveals to an attacker:
   *

* MITRE ATT&CK technique ID:
   *

---

### 32. Files opened by running processes, including deleted-but-still-open files

* Command: 

* Screenshot:


* What output reveals to an attacker:
   *

* MITRE ATT&CK technique ID:
   *

---