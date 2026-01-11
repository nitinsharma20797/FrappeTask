# POC to up the frappe-helpdesk API with help of Docker 
This POC demonstrates how to deploy the Frappe-Helpdesk application using Docker containers, ensuring environment isolation and easy scalability.
---

## Author Information


| Created by | Created on | Version | Last updated ON |
|------------|------------|---------|-----------------|
| Nitin Sharma    | 16-07-2025 | V 1.0   | 11-01-2026      | 

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Prerequisite](#2-prerequisite)
3. [Procedure](#3-procedure)
4. [FAQs](#FAQs)
5. [Contact Information](#5-contact-information)
6. [References](#6-references)

---

## 1. Introduction

This document outlines the standardized procedure for deploying Frappe Helpdesk using Docker Compose. By utilizing containerization, we ensure that the MariaDB database, Redis cache, and the Frappe application interact seamlessly within a dedicated virtual network, minimizing host-level configuration conflicts.


---

## 2. Prerequisite

- **Administrative Privileges:** Sudo access to run Docker commands.

- **Docker Engine:** Version 20.10+ installed.

- **Docker Compose:** Version 1.29+ or Docker Compose V2.

- **System Specs:** Minimum 4GB RAM recommended (Verified on Dell Vostro 3558).

- **Network:** Port 8000 (App) and 9000 (Socket) must be available.

---

## 3. Procedure

### 3.1 Environment Setup

Create a dedicated project directory and navigate into it:

```
mkdir -p ~/DockerTest/frappe-helpdesk
cd ~/DockerTest/frappe-helpdesk

```

### 3.2 Configuration (Docker Compose)

Create a docker-compose.yml file and paste the optimized configuration:

```
Image: ghcr.io/frappe/helpdesk:stable

Network: frappe_bridge (Custom bridge for DNS resolution).

Database: MariaDB 10.8 with UTF8mb4 support.

```
### 3.3 Deployment
Execute the following command to pull images and start the services in the background:

```Bash

docker compose up -d

```

### 3.4 Verification
Check Container Status:

```Bash

docker ps

```

Ensure frappe-helpdesk-frappe-1, mariadb, and redis are all "Up".


Access Web UI: Open a browser and go to http://localhost:8000.

Application Login: Use default credentials (User: Administrator / Pass: admin) to verify dashboard access.



---

## 4. FAQs

|Question | Answer|
|-----|------|
|**Why use frappe_bridge instead of the default bridge?** | Custom bridge networks provide automatic DNS resolution between containers, allowing the app to find the database using the hostname mariadb instead of a volatile IP address.|
|**Why use the :stable image instead of :latest?**|  The :stable image is a pre-built Helpdesk environment, ensuring that the POC is consistent and not broken by daily development updates in the main Frappe repository.|
| **How do I persist data if the container is deleted?** | The configuration uses a named volume mariadb-data, which stores the database files on the host system independently of the container lifecycle.|


---

## 5. Contact Information

| Name           | Email address                                                         |
| -------------- | --------------------------------------------------------------------- |
| Nitin Sharma | [nitin.sharma.snaatak@mygurukulam.co](mailto:nitin.sharma.snaatak@mygurukulam.co) |

---

## 6. References 

- [Frappe Helpdesk Github Repo ](https://github.com/frappe/helpdesk/tree/develop)
- [For Remove or purge software](https://phoenixnap.com/kb/uninstall-packages-programs-ubuntu)

---
