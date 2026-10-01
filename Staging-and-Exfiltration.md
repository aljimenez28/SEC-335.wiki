# Task 1: Enumeration
<img width="550" height="150" alt="image" src="https://github.com/user-attachments/assets/af5b413b-4d7a-4987-ac49-72b49ce5d91d" />

### **LOLbin Command #1:**
```
wmic os get caption
wmic os get osarchitecture
wmic os get version
```

<img width="278" height="162" alt="image" src="https://github.com/user-attachments/assets/02774022-bbb8-4808-90f9-399ec21348af" />


**What it gathers:**

Lists the event logs configured on the Windows system such as Security, System, and Application logs.

**Why an attacker wants it:**

Event logs can contain information about user activity, system activity, authentication events, errors, and other activity that can help and attacker understand what has happened on a compromised system

### **LOLbin Command #2**
```
cmd /c set
```

<img width="1006" height="560" alt="image" src="https://github.com/user-attachments/assets/27528d2e-8746-403a-a205-193d6ce47fca" />


**What it gathers:**



**Why an attacker wants it**



### LOLbin command #3
```
netsh interfact show interface
```

<img width="520" height="82" alt="image" src="https://github.com/user-attachments/assets/43d02aff-b7bb-4a27-8d83-df0af683d3c0" />


**What it gathers:**

Shows the network interfaces on the Windows system and their administrative/connection status


**Why an attacker wants it:**

It can reveal which network interfaces are present and which ones are currently connected, helping an attacker understand the host's network environment.

### LOLbin Command #4
```
qwinsta
```

<img width="526" height="64" alt="image" src="https://github.com/user-attachments/assets/3a6b60f8-b941-429d-bf67-9f0cc9b8991a" />


**What it gathers:**

Information about the user sessions currently present on the Windows system, including session names, IDs and their status.


**Why an attacker wants it:**

It can show whether other users are currently logged in or connected to the system, which provides information about active sessions.


### LOLbin Command #5:
```
hostname
```

<img width="200" height="50" alt="image" src="https://github.com/user-attachments/assets/7d2b93e1-e2e3-4cd0-b7e5-af76969f6ae9" />


**What it gathers:**

The computer's hostname


**Why an attacker wants it:**

It identifies the specific host they're operating on which can help distinguish the compromised machine from other systems in the environment.