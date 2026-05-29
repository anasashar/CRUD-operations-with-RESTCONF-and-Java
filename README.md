# Secure RESTCONF-Based Network Management System (NMS)

[![Java 17](https://img.shields.io/badge/Java-17--LTS-orange?logo=java&logoColor=white)](https://www.oracle.com/java/)
[![Spring Boot 3.2](https://img.shields.io/badge/Spring%20Boot-3.2.0-green?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Spring Security](https://img.shields.io/badge/Spring%20Security-6.2-blue?logo=springsecurity&logoColor=white)](https://spring.io/projects/spring-security)
[![Database](https://img.shields.io/badge/MySQL-8.0-blue?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![API Docs](https://img.shields.io/badge/OpenAPI-3.0-brightgreen?logo=openapi-initiative&logoColor=white)](https://swagger.io/)

An enterprise-grade, secure, and automated **Network Management System (NMS)** implementing **RESTCONF-compliant** configuration mechanisms. Built as part of the **Wipro NGA Program Capstone Project** by **Team-C**, this system addresses the security, automation, and transparency gaps in traditional network management by replacing error-prone manual CLI workflows with structured, role-based CRUD REST APIs, stateless JWT authentication, and an immutable audit logging trail.

---

## 📖 Table of Contents
1. [Project Overview](#-project-overview)
2. [Proposed vs. Existing System](#-proposed-vs-existing-system)
3. [Core Objectives](#-core-objectives)
4. [System Architecture](#-system-architecture)
5. [Technology Stack](#-technology-stack)
6. [Role-Based Access Control (RBAC)](#-role-based-access-control-rbac)
7. [Database Schema](#-database-schema)
8. [API Endpoints Reference](#-api-endpoints-reference)
9. [Security Mechanisms](#-security-mechanisms)
10. [RESTCONF Client Demo](#-restconf-client-demo)
11. [Installation & Getting Started](#-installation--getting-started)
12. [Future Roadmap](#-future-roadmap)
13. [Authors & Contributors](#-authors--contributors)

---

## 🔍 Project Overview

Traditional network management relies heavily on manual, text-based command-line interface (CLI) commands. While functional for single devices, this approach becomes a liability in modern enterprise environments:
* **Human Errors**: A typo in a routing table or VLAN assignment can cause severe, widespread outages.
* **No Authentication & Access Control**: Traditional device consoles lack robust, centralized authorization and role segregation, granting anyone with physical/remote terminal access full control.
* **No Audit Trail**: Network modifications are rarely tracked in a centralized, immutable database, making troubleshooting and compliance reporting highly difficult.

### The Solution: Secure RESTCONF NMS
This project delivers a **RESTCONF-inspired** API-driven platform where:
1. **Network Device Configurations** are represented as structured, typed resources (`NetworkConfig`).
2. **Operations** are mapped directly to standard HTTP methods (**GET** for Read, **POST** for Create, **PUT** for Update, and **DELETE** for Delete) in alignment with **RFC 8040 (RESTCONF)**.
3. **Multi-Tenant Security** is enforced at the API layer using stateless **HMAC-SHA256 (HS256) JSON Web Tokens (JWT)**.
4. **Operations Log** tracks every single create, read, update, or delete attempt in an immutable MySQL audit log database for comprehensive compliance.
5. **Interactive UI** provides a premium, responsive glassmorphism dark-theme dashboard showcasing network stats, real-time logging, and interactive configuration panels.

---

## 🔄 Proposed vs. Existing System

| Metric | ❌ Traditional CLI-based System | ✅ Proposed RESTCONF NMS |
| :--- | :--- | :--- |
| **Configuration Style** | Manual CLI text input per device; highly tedious | Structured JSON/RESTCONF resources over HTTP |
| **Authentication** | Basic local passwords or unencrypted Telnet | Centralized stateless JWT token authorization |
| **Access Control** | Binary (All or Nothing); no granular roles | Granular RBAC (Admin, Operator, Viewer) |
| **Change Management** | Disconnected scripts; manual execution | Unified, interactive Dashboard UI & Java Client |
| **Logging & Compliance** | Absent or easily tampered local syslogs | Immutable audit logging stored in central MySQL |
| **Error Handling** | No validation; command fails mid-execution | DTO validation (@Valid) and global structured exceptions |
| **Scalability** | Slow, manual, and unmanageable at scale | API-driven, cloud-ready, and highly automated |

---

## 🎯 Core Objectives

* **Robust API Security**: Protect all network operations using a highly customized Spring Security filter pipeline and JWT.
* **Granular Role Segregation**: Validate user authorities strictly (`ADMIN`, `OPERATOR`, `VIEWER`) before allowing configuration writes or log inspections.
* **High-Fidelity UI**: Develop a live, dynamic dashboard using Spring Thymeleaf, Vanilla JS, and Bootstrap 5 to present network health metrics (online/offline device ratios, audit logs).
* **Automated Data Initialization**: Seamlessly bootstrap the MySQL database on startup with encrypted credentials and default schemas.
* **Interactive Documentation**: Integrate OpenAPI 3.0 (Swagger UI) for developers and administrators to perform interactive runtime API testing.

---

## 🏗️ System Architecture

The NMS backend employs a clean, decoupled **Layered Architecture** following strict enterprise software engineering standards:

```
[ Client Web Browser ] <-----(Thymeleaf/JSON API)-----> [ Controller Layer ]
                                                               |
                                                       [ Security Filter Chain ] (JWT & BCrypt)
                                                               |
                                                       [ Service Layer ] (Business Rules & Logs)
                                                               |
                                                       [ Repository Layer ] (Spring Data JPA)
                                                               |
                                                       [ Database Layer ] (MySQL 8.0)
```

### End-to-End Component Flow:
1. **Security Interception**: Every incoming request passes through the custom `JwtAuthenticationFilter`. If a valid `Bearer <token>` is present in the headers, user details are extracted and injected into the Spring `SecurityContextHolder`.
2. **Controller Routing**: Controllers handle endpoints (`/api/auth/login`, `/restconf/config/**`, `/api/audit-logs`) and validate incoming request payloads using `@Valid`.
3. **Business Processing**: Services orchestrate configuration CRUD tasks, verify credentials, and automatically trigger the `AuditLogService` to log events in a transaction.
4. **Data Persistence**: Spring Data JPA interacts with Hibernate to run optimized queries against the MySQL schema.

---

## 💻 Technology Stack

* **Language**: Java 17 (LTS)
* **Framework**: Spring Boot 3.2.0 (Starter Web, Thymeleaf, Security, Data JPA, Test)
* **API Documentation**: Springdoc OpenAPI 2.2.0 (Swagger UI)
* **Security & Tokens**: Spring Security 6.2, JJWT (Java JWT Library 0.11.5), BCrypt Password Hashing (Strength 10)
* **Database**: MySQL 8.0 Community Server (InnoDB Engine, UTF-8 Charset)
* **Frontend**: Spring Thymeleaf Template Engine, HTML5, Vanilla CSS3 (Custom Glassmorphism & Dark Mode), Bootstrap 5 Grid, Fetch API (Asynchronous Requests)
* **Build Tool**: Apache Maven
* **Version Control**: Git (Distributed multi-remote tracking to GitHub and GitLab)

---

## 🔐 Role-Based Access Control (RBAC)

The application enforces a rigid Role-Based Access Control matrix to prevent unauthorized configurations:

| Role | Permitted Actions | RESTCONF Config Access | Audit Log Access | UI Panels Visible |
| :--- | :--- | :--- | :--- | :--- |
| **ADMIN** | Full administrative rights. Can create, read, update, and delete configuration files, manage users, and inspect historical audit trails. | **GET, POST, PUT, DELETE** | **GET (Full Access)** | Dashboard, Device Manager, Audit Logs (Full) |
| **OPERATOR** | Configuration manager. Can create, read, and edit device settings. Blocked from deleting devices or inspecting audit logs. | **GET, POST, PUT** (No DELETE) | ❌ *Access Denied* | Dashboard, Device Manager (No Delete Button) |
| **VIEWER** | Read-only auditor. Can only inspect current configurations and dashboard metrics. Blocked from all writes, updates, deletes, and logs. | **GET** (No POST, PUT, DELETE) | ❌ *Access Denied* | Dashboard (Read-Only) |

---

## 📊 Database Schema

The database utilizes three relational tables managed by Hibernate with automatic relational integrity constraints:

### 1. `users` Table
Stores registered operators and administrators with heavily hashed passwords.
* `id` (BIGINT, PK, Auto-Increment)
* `username` (VARCHAR(255), Unique, Not Null)
* `password` (VARCHAR(255), Not Null) — *Enforced BCrypt 10 rounds*
* `role` (VARCHAR(255), Not Null) — *ADMIN, OPERATOR, or VIEWER*
* `created_at` (DATETIME(6))

### 2. `network_configs` Table
Represents configurations assigned to active network devices.
* `id` (VARCHAR(255), PK) — *Manually assigned unique device ID (e.g., `dev-01`)*
* `hostname` (VARCHAR(255))
* `ip_address` (VARCHAR(255))
* `status` (VARCHAR(255)) — *ACTIVE or INACTIVE*
* `created_by` (BIGINT, FK -> `users.id`) — *Tracks which operator created the config*
* `updated_at` (DATETIME(6))

### 3. `audit_logs` Table
An immutable ledger storing all transaction logs. This table has **no UPDATE or DELETE controllers**, making it completely append-only.
* `id` (BIGINT, PK, Auto-Increment)
* `operation` (VARCHAR(255), Not Null) — *CREATE, READ, UPDATE, DELETE, or READ_FAILED*
* `entity_type` (VARCHAR(255), Not Null) — *Defaults to `NetworkConfig`*
* `username` (VARCHAR(255), Not Null) — *Logs who performed the action*
* `timestamp` (DATETIME(6), Not Null) — *Precise timestamp of execution*
* `details` (LONGTEXT) — *Detailed description of the payload or action outcome*

---

## 📋 API Endpoints Reference

| Method | Endpoint | Description | Role Required | Request Body (JSON) / Notes |
| :--- | :--- | :--- | :--- | :--- |
| **POST** | `/api/auth/login` | Authenticate user credentials and return bearer JWT | **Public** | `{ "username": "admin", "password": "adminpassword" }` |
| **GET** | `/restconf/config` | Retrieve configuration files for all devices | `ADMIN`, `OPERATOR`, `VIEWER` | Returns `200 OK` with JSON List |
| **GET** | `/restconf/config/{id}` | Retrieve configuration files for a specific device | `ADMIN`, `OPERATOR`, `VIEWER` | Returns `200 OK` or `404 Not Found` |
| **POST** | `/restconf/config` | Create a new network device configuration | `ADMIN`, `OPERATOR` | `{ "id": "dev-03", "hostname": "Router-Edge", ... }` |
| **PUT** | `/restconf/config/{id}` | Update an existing device configuration | `ADMIN`, `OPERATOR` | `{ "hostname": "Router-Updated", "status": "ACTIVE" }` |
| **DELETE**| `/restconf/config/{id}` | Remove a device configuration from the NMS | `ADMIN` only | Returns `200 OK` with success text |
| **GET** | `/api/audit-logs` | Retrieve chronological, immutable NMS audit logs | `ADMIN` only | Returns `200 OK` sorted newest first |
| **GET** | `/login` | Serves the dynamic Login Page HTML template | **Public** | Server-side rendered (Thymeleaf) |
| **GET** | `/dashboard` | Serves the rich Dashboard Interface HTML template | **Public** | Security handled via asynchronous token validation |

---

## 🛡️ Security Mechanisms

### 1. Stateless Authentication (JWT)
Instead of consuming memory with heavy HTTP sessions, the server utilizes a **custom JWT implementation**. When a user logs in successfully:
* A payload containing their `username` and `role` is embedded.
* The token is digitally signed using **HMAC-SHA256 (HS256)** with a secure, server-side secret key.
* The token has a configurable lifespan of **24 hours**.
* Every subsequent frontend request sends this token in the header: `Authorization: Bearer <token>`.

### 2. Password Encryption
Passwords are never stored in plain text. When data is initialized on startup:
* The raw passwords (`adminpassword`, `operatorpassword`, `viewerpassword`) are securely run through **BCrypt** with an algorithmic complexity factor of **10**.
* During login, Spring Security's `AuthenticationManager` securely matches the submitted credentials against these stored hashes.

---

## 🤖 RESTCONF Client Demo

The repository includes a standalone Java client, `RestconfClient.java`, located in `src/main/java/com/example/client/RestconfClient.java`. 

This class showcases the complete capabilities of the RESTCONF API in an automated, console-based routine without requiring external libraries:
* **Part 1**: Authenticates as `admin`, retrieves the JWT, and performs a complete **CRUD cycle** (Create configuration, Get configuration, Update configuration, Verify configuration change).
* **Part 2**: Authenticates as `viewer` and successfully performs a **GET** request (Read Allowed), then immediately attempts a **POST** configuration creation (Write Blocked) to demonstrate strict **403 Forbidden RBAC enforcement**.
* **Part 3**: Re-authenticates as `admin` to delete the test device and verifies the deletion via a final GET request (returning **404 Not Found**).
* **Part 4**: Fetches the complete, chronological database **Audit Logs** to prove that every step of the client operations was immutably captured.

To run the client, simply launch the main method in your IDE or use Maven:
```bash
mvn exec:java -Dexec.mainClass="com.example.client.RestconfClient"
```

---

## 🚀 Installation & Getting Started

### 📋 Prerequisites
1. **Java Development Kit (JDK) 17** or higher.
2. **Apache Maven** installed.
3. **MySQL Server 8.0** running locally.

### Step 1: Database Setup
1. Log in to your MySQL terminal:
   ```sql
   CREATE DATABASE restconf_db;
   ```
2. Open `src/main/resources/application.properties` and verify your username and password:
   ```properties
   spring.datasource.username=root
   spring.datasource.password=yourpassword
   ```

### Step 2: Build & Start the Server
Navigate to the project root directory `restconf-new-updated/restconf-project/` and build the application:
```bash
mvn clean install
mvn spring-boot:run
```
The server will boot up and bind to port `8080`. MySQL tables will be generated instantly and populated with default credentials.

### Step 3: Access the Dashboard UI
Open your browser and navigate to:
```
http://localhost:8080/login
```
Log in using any of the following pre-configured credentials:
* **Admin**: `admin` / `adminpassword`
* **Operator**: `operator` / `operatorpassword`
* **Viewer**: `viewer` / `viewerpassword`

### Step 4: Explore Swagger Documentation
Test all endpoints interactively in your browser at:
```
http://localhost:8080/swagger-ui/index.html
```

---

## 🔮 Future Roadmap

* **Docker & Kubernetes Integration**: Containerize the NMS services and configure Kubernetes deployments for high-availability auto-scaling.
* **Real Network Protocols**: Extend the database-backed configuration logic to interact directly with hardware switches/routers using real **SNMP v3** and **NETCONF/YANG** models.
* **WebSocket Alerts**: Implement instant UI push notifications and SMTP email alerts for critical device state transitions or unauthorized intrusion attempts.
* **Interactive Network Topology Map**: Incorporate custom UI libraries (like D3.js or Vis.js) on the dashboard to visualize device IP interconnections dynamically.
* **Time-Series Grafana Metrics**: Push real-time network transaction stats to Prometheus/Grafana dashboards for executive reporting.

---

## Author

Md. Anas

https://gitlab1.rpsconsulting.in/25SUB5933_U27/capstone-project.git
https://github.com/anasashar/CRUD-operations-with-RESTCONF-and-Java.git
