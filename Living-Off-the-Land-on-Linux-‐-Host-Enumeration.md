# Learning Objectives

After completing this assignment, you will be able to:

1. Identify native Linux binaries and utilities usable for host enumeration (the Linux equivalents of LOLBins)
2. Execute enumeration commands on a Linux host and redirect their output to files
3. Interpret command output and explain what each data field reveals to an attacker
4. Document additional LOLBin-style commands in a structured research format
5. Compress collected data using multiple Linux-native compression tools
6. Record a repeatable enumeration workflow in a shell script

<img width="622" height="157" alt="image" src="https://github.com/user-attachments/assets/0e5e8473-bab8-4e20-8513-0e68835f91fa" />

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
















# Task 2: Commands to Discover (Threat Actor Tradecraft)

The 12 commands above are the baseline. Real threat actors enumerating a Linux host, from commodity web-shell operators to state-sponsored groups, go further, hunting for escalation paths, stolen credentials, persistence mechanisms, and the defenses in their way. For each item below, research and find the Linux command (or system file / proc path) an attacker would use, run it, and save its output to its own file in /tmp/enumeration/ using the same naming scheme as the first 12.


### 13. Sudo privileges granted to the currrent account, including NOPASSWD entries

* Command: ``sudo -l``

* Screenshot:

<img width="943" height="159" alt="image" src="https://github.com/user-attachments/assets/eac728a5-93e3-42fe-9bd5-215582b03122" />

* What output reveals to attacker:
   * Lists exactly which commands the current user is allowed to run with sudo, and as which users. For an attacker, it’s one of the most valuable privilege escalation checks, because it shows the clearest path to root.

* MITRE ATT&CK technique ID:
   * **T1069.001** (Permission Groups Discovery: Local Groups)
   * **T1548.003** (Abuse Elevation Control Mechanism: Sudo and Sudo Caching)

---

### 14. Logged-in users, active sessions, and login history

* Command: ``w``

* Screenshot:

<img width="765" height="101" alt="image" src="https://github.com/user-attachments/assets/2057ec12-cfd7-43ad-b1e9-a03d4405b8f0" />

* What output reveals to attacker:
   * Shows who’s currently logged into the system and what they’re doing, along with the system uptime and load average. For each user, it lists their username, terminal, the IP address they connected from, login time, how long they’ve been idle, and the command they’re currently running. For an attacker, that reveals whether an admin is actively on the box (so they might want to lay low and avoid noisy activity), other machines on the network that users are connecting from (possible pivot targets), and what users are working on, which could expose sensitive commands or scripts. The uptime also hints at how long it’s been since the last reboot, which can suggest missing kernel patches

* MITRE ATT&CK technique ID:
   * **T1033** (System Owner/User Discovery)

---

### 15. Shell command history left behind by local users

* Command: ``history``

* Screenshot:

<img width="401" height="219" alt="image" src="https://github.com/user-attachments/assets/738ea099-ad6d-4423-a1d5-b6cc5348ffe4" />

* What output reveals to attacker:
   * Shows the list of commands the current user has previously run in their shell, which can be a goldmine for an attacker. People often type passwords, API keys, or tokens right into commands (like `mysql -u root -pPassword123` or `curl` with an auth header), so credentials can show up in plain text. It also reveals other servers the user connects to over SSH, file paths to interesting scripts, configs, or backups, how the user administers the system, and which tools they normally use, which helps the attacker blend in. They’ll often also check the history files directly (like `~/.bash_history` or `~/.zsh_history`) for other users if they have access

* MITRE ATT&CK technique ID:
   * **T1552.003** (Unsecured Credentials: Shell History)

---

### 16. Environment variables of the current shell and running processes

* Command: ``env``

* Screenshot:

<img width="410" height="272" alt="image" src="https://github.com/user-attachments/assets/5a11ece1-418e-416f-bd6a-6914de183c26" />

* What output reveals to attacker:
   * Prints all the environment variables for the current session, which tells an attacker a lot about how the user and system are set up. The big prize is secrets, since developers and apps often store passwords, API keys, database connection strings, or cloud credentials (like `AWS_SECRET_ACCESS_KEY`) in environment variables. It also shows the `PATH` variable, which can reveal writable directories they could abuse for PATH hijacking privilege escalation, plus things like the current user, home directory, shell, and hints about installed software or whether they’re inside a container or CI/CD pipeline.

* MITRE ATT&CK technique ID:
   * **T1082** (System Information Discovery)
   * **T1552** (Unsecured Credentials)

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
   * Doesn’t show the password hashes themselves, just the file’s permissions, owner, group, size, and last modified time. For an attacker, the point is checking for misconfigurations.

* MITRE ATT&CK technique ID:
   * **T1003.008** (OS Credential Dumping)

---

### 26. Authentication events and failed login attempts recorded in system logs

* Command: ``cat /var/log/auth.log``

* Screenshot:

<img width="422" height="63" alt="image" src="https://github.com/user-attachments/assets/cfa30b71-92a9-4caa-8e35-7034b4b0c152" />

* What output reveals to an attacker:
   * Reveals valid usernames, which accounts log in and from which IP addresses (pointing to other machines to pivot to), when admins are usually active, and the exact sudo commands users have run, which can expose scripts, file paths, or bad habits.

* MITRE ATT&CK technique ID:
   * **T1654** (Log Enumeration)
   * **T1070.002** (Indication Removal: Clear Linux or Mac System Logs)

---

### 27. Running containers and container runtime socket permissions

* Command: `sudo docker ps`

* Screenshot:

<img width="460" height="67" alt="image" src="https://github.com/user-attachments/assets/b93ba796-1652-41f8-8c3b-24be001ef204" />

* What output reveals to an attacker:
   * Lists all the currently running Docker containers, showing each one’s container ID, image name and version, the command it’s running, how long it’s been up, its status, exposed and mapped ports, and its name. For an attacker, that reveals what apps and services are running inside containers (like databases or web apps), image versions they can check for known vulnerabilities, ports that expose services to the host or network, and containers worth breaking into for credentials or data.

* MITRE ATT&CK technique ID:
   * **T1613** (Container and Resource Discovery)

---

### 28. SELinux or AppArmor status

* Command: `sestatus`

* Screenshot:

<img width="337" height="67" alt="image" src="https://github.com/user-attachments/assets/9266444d-4b78-43b2-a5b3-c78a1611f7ca" />

* What output reveals to an attacker:
   * Shows the status of SELinux, a security module that restricts what programs and users can do even if they have normal permissions. It reveals whether SELinux is enabled or disabled, whether it’s in enforcing mode (actively blocking), permissive mode (only logging, not blocking), the loaded policy type (like targeted), and a few other config details. For an attacker, this tells them how much SELinux will get in their way.

* MITRE ATT&CK technique ID:
   * **T1518.001** (Software Discovery: Security Software Discovery)

---

### 29. Exported NFS / network file shares

* Command: `showmount -e localhost`

* Screenshot:

<img width="245" height="63" alt="image" src="https://github.com/user-attachments/assets/60bf1a0d-8b9f-414d-a6cb-b04b1fb65aef" />

* What output reveals to an attacker:
   * Lists the NFS shares (exports) that the machine is sharing over the network, along with which hosts or IP ranges are allowed to mount each one. For an attacker, that reveals shared directories that might hold sensitive files, backups, or home directories, and shows whether shares are open to everyone (`*`) or a wide subnet, meaning they could mount them from another machine they control. If a share is misconfigured with `no_root_squash` (which they’d confirm in `/etc/exports`), they can mount it from a box where they’re root, drop a SUID root binary into it, and then run it on the target to get root. It also hints at other hosts that rely on these shares, which are possible lateral movement targets.

* MITRE ATT&CK technique ID:
   * **T1135** (Network Share Discovery)

---

### 30. Hostname, FQDN, and configured domain membership

* Command: `hostnamectl`

* Screenshot:

<img width="511" height="282" alt="image" src="https://github.com/user-attachments/assets/33db98e0-adda-49b2-954d-373f26e3fb82" />

* What output reveals to an attacker:
   * Shows the machine’s hostname along with details like the operating system and version, kernel version, CPU architecture, hardware vendor and model, machine ID, and the virtualization type if it’s running in a VM or container (like kvm, vmware, or docker). For an attacker, the OS and kernel versions point to known exploits for privilege escalation, the architecture tells them which payloads will run, and the hostname can hint at the machine’s role

* MITRE ATT&CK technique ID:
   * **T1082** (System Information Discovery)

---

### 31. World-writable files and directories in system locations

* Command: `find / -xdev -type f -perm -0002 2>/dev/null`

* Screenshot:

<img width="406" height="50" alt="image" src="https://github.com/user-attachments/assets/64e72376-32f5-48f9-82e2-a6b8cf60d7b9" />

* What output reveals to an attacker:
   * Searches for world-writable files, meaning files that any user on the system can modify. For an attacker, this is a big privilege escalation check, because if a world-writable file is a script run by root (through cron, a systemd service, or a timer), they can add their own commands and wait for root to execute them.

* MITRE ATT&CK technique ID:
   * **T1083** (File and Directory and Discovery)
   * **T1053** (Scheduled Task/Job)
   * **T1574** (Hijack Execution Flow)

---

### 32. Files opened by running processes, including deleted-but-still-open files

* Command: `lsof`

* Screenshot:

<img width="939" height="279" alt="image" src="https://github.com/user-attachments/assets/40858743-ac27-44a5-aa4d-8ac08b708937" />

* What output reveals to an attacker:
   * Lists all open files on the system and which processes have them open, and since Linux treats almost everything as a file, that includes regular files, directories, libraries, devices, pipes, and network sockets. Run as a regular user it mostly shows that user’s processes, but with sudo it shows everything. For an attacker, it reveals which processes are running and what they’re touching, so they can find sensitive files currently in use (like databases, config files, or logs), spot credentials or keys being read by apps, see which programs have network connections open and to where (with `lsof -i`), and identify deleted files that are still held open by a process, which can sometimes be recovered. It also helps them spot security tools or monitoring processes.

* MITRE ATT&CK technique ID:
   * **T1057** (Process Discovery)




















# Task 3: Additional Research

Research and document 5 additional Linux LOLBin commands useful for host enumeration. For each, provide:

* The command and its flags
* What information it gathers
* Why an attacker would want that information

--- 

* The command and its flags: `pstree`
   * `-a` shows the full command line arguments for each process
   * `-u` shows when a process runs as a different user
   * `-p` shows process IDs

* What information it gathers:
   * All running processes displayed as a tree so you can see which process started which.

* Why an attacker would want that information:
   * The tree shows how services are launched and which ones run as root, making it easy to spot root processes that call scripts they might be able to modify. Command line arguments can leak passwords, API keys, or config file paths, and the tree also exposes security tools, monitoring agents, and whether they’re inside a container.* Screenshot:

<img width="774" height="461" alt="image" src="https://github.com/user-attachments/assets/a8f113c4-5f38-4689-8067-936b26c5e744" />

---

* The command and its flags: `getent passwd`
   * `getent` queries a system database and `passwd` tells it to pull the user account database

* What information it gathers:
   * All user accounts the system knows about, with usernames, UIDs, home directories, and shells.

* Why an attacker would want that information:
   * It pulls from every source the system is configured to use, including LDAP, Active Directory, or NIS. So it can reveal domain or network accounts that never show up in the local file, giving the attacker a bigger list of targets and hinting that the box is joined to a larger directory they could pivot into.

* Screenshot:

<img width="456" height="242" alt="image" src="https://github.com/user-attachments/assets/77f6c8ff-bb76-4697-8077-009512acf0a2" />

---

* The command and its flags: `lscpu`
   * No Flags: summary view with architecture, cores, hypervisor, and vulnerabilities

* What information it gathers:
   * CPU architecture, vendor and model, number of cores and threads, hypervisor vendor and virtualization type, and a list of CPU vulnerabilities with their mitigation status.

* Why an attacker would want that information:
   * The architecture tells them which compiled exploits and payloads will run. The hypervisor field reveals whether they’re on a VM, which can hint at a sandbox or honeypot. The vulnerability section shows whether hardware flaws like Spectre or Meltdown are unmitigated, and the core count tells them how much load they can add (like a cryptominer) before it gets noticed.

* Screenshot:

<img width="930" height="507" alt="image" src="https://github.com/user-attachments/assets/9a26c345-2688-4cb7-96cd-380c20b7be5b" />

---

* The command and its flags: `cat /etc/hosts`
   * `cat` prints the file, which maps hostnames to IP addresses before DNS is checked

* What information it gathers:
   * Static hostname to IP mappings set on the machine

* Why an attacker would want that information:
   * Admins often add internal servers here, so it can reveal hostnames and IPs of databases, file servers, or dev environments that aren’t public. That gives the attacker lateral movement targets without scanning. It’s also a target for tampering, since editing it (with root) can redirect traffic to an attacker-controlled host.

* Screenshot:

<img width="520" height="157" alt="image" src="https://github.com/user-attachments/assets/fc3aa84e-e039-4ce5-a0ac-5647599b6003" />

---

* The command and its flags: `arp -a`
   * `-a` shows all entries in the ARP cache
   * `-n` shows raw IPs instead of resolving hostnames, which is faster and avoids DNS lookups.

* What information it gathers:
   * The ARP cache, meaning other devices on the local network this machine recently talked to, with their IP and MAC addresses.

* Why an attacker would want that information:
   * It quietly reveals nearby hosts without a noisy network scan, including the default gateway and other machines worth targeting. MAC addresses can hint at device vendors or VMs, and knowing the gateway and neighbors sets up attacks like ARP spoofing.

* Screenshot:

<img width="437" height="99" alt="image" src="https://github.com/user-attachments/assets/d40809f8-5070-4922-86ce-f0cc1d0a37b8" />





















# Task 4: Compression

After completing all enumeration commands, compress all output files into one archive using each of these compression tools from the "Lab Environment Setup."


### 1. Create a file

```
vim enumeration_discovery.sh
```

### 2. Write the script with all 32 commands

[enumeration_discovery.sh](https://github.com/aljimenez28/SEC-335/blob/main/enumeration_discovery.sh)

### 3. Run script and verify output


<img width="367" height="112" alt="image" src="https://github.com/user-attachments/assets/4a871461-4eec-43f1-8eb8-fe014a7f3647" />

<img width="933" height="239" alt="image" src="https://github.com/user-attachments/assets/faea591b-783d-4681-b6f7-53bd4d7da601" />



### 4. Create archiving 

```
rm -rf /tmp/submit
mkdir -p /tmp/submit && cp /tmp/enumeration/*.txt /tmp/submit/
tar -czvf ~/command_output.tar.gz -C /tmp submit
```

<img width="556" height="275" alt="image" src="https://github.com/user-attachments/assets/459f64a5-cd58-412d-b47c-dca72e02788c" />


### 5. Archiving the directory directly

### 6. Verifying the archive

<img width="309" height="73" alt="image" src="https://github.com/user-attachments/assets/5085a57b-d8c6-439f-8600-511db5084584" />
