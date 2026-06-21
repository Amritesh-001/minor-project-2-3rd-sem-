# Infrastructure Deployment & Database Remediation: Metasploitable & Mutillidae II

A practical engineering project focused on deploying virtualized security testing environments, administering Linux systems, and troubleshooting relational database configuration errors within a web application stack.

---

## Project Overview
This project involves building a localized, sandboxed security laboratory using virtualization utilities and executing system administration and database engineering workflows. The primary core of the project was diagnosing, troubleshooting, and repairing a critical database connection error within **OWASP Mutillidae II** hosted on a **Metasploitable2** target platform, successfully restoring full application functionality.

## Objectives
* **Environment Virtualization:** Deploy and provision an isolated testing environment using VirtualBox on a bare-metal architecture.
* **Linux System Administration:** Perform identity and access management (IAM) tasks by creating accounts, configuring permissions, and managing snapshots on the target machine.
* **Database Infrastructure Repair:** Diagnose structural backend faults, initialize core database services, and rebuild relational data structures to remediate application runtime failures.

## Tools & Technologies
* **Host Environment:** Kali Linux (Bare-Metal)
* **Hypervisor:** Oracle VM VirtualBox
* **Target Environment:** Metasploitable2 (Linux-based vulnerable framework)
* **Database Stack:** MySQL Relational Database Management System (RDBMS)
* **Target Application:** OWASP Mutillidae II (Web Application Stack)

---

## System Architecture & Implementation Steps

### 1. Hypervisor & Environment Setup
* Provisioned and configured **VirtualBox** on a host Kali Linux architecture to serve as the local virtualization layer.
* Imported and optimized the **Metasploitable2** virtual machine template into an isolated network segment to prevent external exploit exposures.

### 2. Identity Management & System Baseline
* Authenticated into the target kernel and executed administrative commands to provision a secure local user profile (`amritesh`), setting rigid credentials to simulate environment onboarding.
* Generated a system state **snapshot** within VirtualBox to preserve the clean configuration baseline prior to structural engineering modifications.

### 3. Database Fault Diagnostics & Remediation
* Identified a critical database connectivity error preventing Mutillidae II from executing queries or rendering dynamic content.
* Initialized the relational data engine via system daemons, audited directory paths, and systematically rebuilt the target application schema inside the SQL database engine.

---

## Technical Commands Executed

```bash
# Provisioned a dedicated local system user and home directory
sudo useradd -m amritesh
sudo passwd amritesh

# Initialized the backend relational database service
sudo service mysql start

# Recalibrated directory permissions across the application root to ensure file system access
sudo chmod -R 777 /var/www/mutillidae

# Initialized the MySQL terminal utility as the administrative user
mysql -u root

# Executed SQL DDL command to rebuild the missing core application schema
CREATE DATABASE mutillidae;
