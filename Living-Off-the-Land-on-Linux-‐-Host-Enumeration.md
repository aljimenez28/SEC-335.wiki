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

Objective: Use Linux LOLBins to enumerate host information. Save the output of each command to a separate file

Find the native Linux command to run each item below; some are likely tools you have already used in earlier labs. Run each command as your standard lab user. Redirect output to files in /tmp/enumeration/ (create this folder if it doesn't exist). Save all the commands to a shell script (bash).


### 1. Current user, groups, and privileges

* Command run: ``id``
* Screenshot:

<img width="903" height="70" alt="image" src="https://github.com/user-attachments/assets/2f89ed05-b0f9-4972-afe8-a070d6956de0" />

* What output reveals to attacker: 
* MITRE ATT&CK technique ID:  

---

### 2. Running Processes

* Command run: ``ps aux``
* Screenshot: 


* What output reveals to attacker:
   * olo
      * hey

* MITRE ATT&CK technique ID:

---

### 3. Open network sockets and connections

* Command run: ``sudo ss -tupna``
* Screenshot:


* What output reveals to attacker:

* MITRE ATT&CK technique ID:

---

### 4. Running Services

* Command run: ``systemctl list-units --type=service --state=running``

* Screenshot:

* What output reveals to attacker:

* MITRE ATT&CK technique ID:

---

### 5. All local user accounts

* Command run: ``cat /etc/passwd``

* Screenshot: 

* What output reveals to attacker:

* MITRE ATT&CK technique ID:

---

### 6. All local groups

* Command run: ``cat /etc/group``

* Screenshot:

* What output reveals to attacker:

* MITRE ATT&CK technique ID:

---