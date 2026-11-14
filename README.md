# LAB-4-Active-Activity---INDIVIDUAL REPORT
My personal findings regarding the active activity task in Lab 4 of VULNERABILITY ANALYSIS as given by Madame Adani for submission

- **Name:** AARIZ RYAN BIN AKHTAR RAZUL
- **Class:** IKB21403 VA LAB B01-B04
- **Submission Date:** 20/11/2026

## 1. Target Setup (Victims)
- **Application:** OWASP Juice Shop
- **Deployment Method:** Local Docker Container running on Windows host
- **Target URL / IP:** `http://192.168.56.1:3000`
- **Environment Details:** Node.js / Express web application configured with intentional security flaws for security testing.

## 2. Own Hosts (Attacker) & Reconnaissance
- **Operating System:** Kali Linux (Virtual Machine)
- **Attacker IP (`eth0`):** `10.0.2.15` (NAT / Host-Only Network)
- **Tools Utilized:**
  - **Burp Suite Community Edition (v2026.8):** Used as an intercepting proxy and HTTP history logger.
  - **Nmap:** Used for network service discovery and port scanning (`nmap -sV -sC -p 3000 192.168.56.1`).
  - **cURL:** Used for quick HTTP connectivity and header inspection.
- **Host & Scan Evidence:**
  - **Attacker IP Configuration (`ip a`):**
    ![Kali IP Address](images/kali-ip.png)
  - **Service Discovery (`nmap`):**
    ![Nmap Scan](images/nmap-scan.png)

## 3. Findings, Evidence, & Analysis

### Finding 1: SQL Injection (Authentication Bypass)
- **Severity:** Critical
- **Description:** The application's login form fails to properly sanitize user input, allowing malicious SQL commands to manipulate backend query logic.
- **Steps to Reproduce:**
  1. Navigate to the login page (`/#/login`).
  2. Enter `' OR 1=1--` into the Email field.
  3. Enter any random string into the Password field and click **Log in**.
- **Evidence:**
  ![SQL Injection Evidence](images/sqli.png)

### Finding 2: Sensitive Data Exposure (Exposed FTP Directory)
- **Severity:** Medium
- **Description:** Configuration files and confidential markdown documents are left exposed within an unauthenticated web-accessible FTP directory (`/ftp/`).
- **Steps to Reproduce:**
  1. Navigate directly to `http://192.168.56.1:3000/ftp/acquisitions.md` in the browser.
  2. The server directly returns confidential internal documents without requiring authentication.
- **Evidence:**
  ![Sensitive Data Exposure Evidence](images/ftp-exposure.png)

### Finding 3: Cross-Site Scripting (DOM / Reflected XSS)
- **Severity:** High
- **Description:** The search functionality dynamically reflects user-supplied input into the Document Object Model (DOM) without proper output encoding or sanitization, executing embedded HTML/JavaScript payloads.
- **Steps to Reproduce:**
  1. Click the search icon in the top navigation bar.
  2. Input the payload: `<iframe src="javascript:alert('XSS')">` and press **Enter**.
- **Evidence:**
  ![XSS Evidence](images/xss.png)

## 4. Limitations & Interpretation
- **Scope Constraints:** Testing was strictly limited to authorized web application paths (`Port 3000`) on a locally hosted isolated container. No automated Denial of Service (DoS) or destructive brute-force attacks were performed.
- **Defensive Observations:** While basic input validation and security headers (`X-Content-Type-Options`, `X-Frame-Options`) were present, fundamental backend flaws like raw SQL string concatenation and unauthenticated directory indexing highlight the critical need for parameterized queries, strict input sanitization, and proper access control lists (ACLs).

### Finding 1: SQL Injection (Authentication Bypass)
![SQL Injection Evidence](images/sqli.png.jpeg)

### Finding 2: Sensitive Data Exposure (Exposed FTP Directory)
![Sensitive Data Exposure Evidence](images/ftp-exposure.png.jpeg)

### Finding 3: Cross-Site Scripting (XSS)
![XSS Evidence](images/xss.png.jpeg)

### Network Reconnaissance & Host Setup
![Kali IP Address](images/kali-ip.png.jpeg)
![Nmap Scan](images/nmap-scan.png.jpeg)
