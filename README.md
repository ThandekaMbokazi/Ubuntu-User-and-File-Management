# Ubuntu-User-and-File-Management

## 📋 Project Overview
This repository contains the documentation and evidence for the **Individual Practical Task** in Operating Systems. The focus is on demonstrating foundational "Power User" skills within an Ubuntu Linux environment, specifically targeting user administration, package management, system internals, and file-level security.

## 🛠️ Focus Areas
* **Operating System Internals**: Monitoring kernel-managed resources and processes.
* **User and Group Management**: Creating identities and managing system access.
* **File Systems**: Navigating directory structures and enforcing permissions.
* **Package Management**: Using the CLI to maintain and expand system software.

---

## 🚀 Practical Task Implementation

### 1. User and Group Management
To demonstrate administrative control, I created a new standard user account.
* **Command**: `sudo adduser studentuser`
* **Action**: The system assigned **UID 1002** and created a primary group for the new user.
* **Configuration**: A home directory was established at `/home/studentuser`, and the user was successfully added to the supplemental `users` group.

**Evidence:**

<img width="939" height="736" alt="image" src="https://github.com/user-attachments/assets/0e3ce8ad-d567-4ba8-9e16-2eb8375dd1b6" />

*Figure 1: Successful creation of 'studentuser' via the terminal.*

---

### 2. Package Management (CLI)
I utilized the Advanced Package Tool (`apt`) to manage software lifecycle via the command line.
* **Update**: I synchronized the local package index using `sudo apt update`.
* **Upgrade Status**: The system identified **30 upgradable packages**.
* **Installation**: I installed the `htop` utility using `sudo apt install htop`.
* **Resources**: The installation fetched **171 kB** of data and utilized **434 kB** of disk space.

**Evidence:**

<img width="1162" height="697" alt="image" src="https://github.com/user-attachments/assets/9c545c18-43a4-49a6-ac9a-80913be91a51" />



*Figure 2: Synchronizing repositories with Ubuntu servers.*

<img width="949" height="698" alt="image" src="https://github.com/user-attachments/assets/5f6f7c17-0df5-4cc0-b573-26a660812cfa" />

*Figure 3: Installation of htop monitoring utility.*

---

### 3. Operating System Internals & Networking
Using both built-in and newly installed tools, I analyzed the OS's internal state and networking.
* **Internal Monitoring**: I launched `htop` to view real-time CPU/RAM utilization and task management.
* **System State**: The system was managing **114 tasks** with a memory footprint of **1.52 GB**.
* **Network Infrastructure**: I executed `ip addr` to retrieve the system's IP configuration.
* **Connectivity**: The interface `enp0s3` was confirmed with the IPv4 address **10.0.2.15/24**.



**Evidence:**
<img width="1066" height="706" alt="image" src="https://github.com/user-attachments/assets/9b70475d-7638-4428-9f28-59ec784b0135" />

*Figure 4: Real-time resource monitoring via htop.*

<img width="1267" height="794" alt="image" src="https://github.com/user-attachments/assets/7f32aa77-b837-4003-9505-06a518687082" />

*Figure 5: Networking stack details and IP assignment.*

---

### 4. File Systems and Permissions
I applied security protocols to a report file to ensure data isolation.
* **Security Protocol**: I used `ls -l` to inspect permissions for `my_report.txt`.
* **Permissions**: The file is set to `-rw-------`, granting **Read/Write** access only to the owner (`ubuntu`) and denying all access to others.
* **Visual Hierarchy**: I verified the file's presence in the `/home/ubuntu` directory using the Ubuntu file manager.



**Evidence:**
<img width="966" height="687" alt="image" src="https://github.com/user-attachments/assets/fb8d60c0-58e7-4eae-832f-9e59c99a4758" />

*Figure 6: Verifying the 'Principle of Least Privilege' via CLI.*

<img width="1251" height="796" alt="image" src="https://github.com/user-attachments/assets/7a69cff8-1b36-4a60-966b-322f3557b3ee" />

*Figure 7: Graphical representation of the filesystem home directory.*

---

## 🔍 Troubleshooting: Package Manager Conflicts
During administrative tasks, a common issue is the "dpkg lock" error.
* **Scenario**: If `apt` failed with a lock error, it indicates a background process (like an automatic update) is already using the database.
* **Resolution**: I would use `ps aux | grep apt` to identify the process and wait for it to finish, or use `sudo fuser -vki /var/lib/dpkg/lock-frontend` to clear the lock safely.

---

## 🏁 Conclusion
The tasks performed confirm a comprehensive understanding of Ubuntu Linux administration. By successfully managing users, software, resources, and file security, I have fulfilled the requirements for the this Practical Task.
