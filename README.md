# FUTURE_CS_01
# 🔐 Website Vulnerability Assessment – Lichess

### Future Interns Cybersecurity Internship | Task 1

A read-only cybersecurity assessment of the publicly accessible **Lichess website**, focusing on HTTP security headers, cookie security observations, SSL/TLS certificate analysis, and security assessment documentation.

---

## 📌 Project Overview

This project focuses on evaluating selected security configurations of the Lichess website using browser-based inspection and cybersecurity tools.

The assessment follows a **Read-Only Security Testing Approach**, avoiding unauthorized exploitation, active scanning, brute-force attacks, and denial-of-service activities.

The objective is to identify observable security configurations, document findings, and provide practical security recommendations.

## 🎯 Project Objectives

- Analyze website information and HTTP response details.
- Verify commonly used HTTP security headers.
- Observe cookie-related security configurations.
- Inspect SSL/TLS certificate validity.
- Review OWASP ZAP passive scanner configuration.
- Understand the role of Nmap in network security assessments.
- Document observations and security recommendations.

## 🌐 Target Website

| Detail | Information |
|---|---|
| Website Name | Lichess |
| Website URL | https://lichess.org/ |
| Protocol | HTTPS |
| HTTP Status | 200 OK |
| Server Information | Cloudflare |
| Assessment Date | 25 December 2026 |
| Assessment Type | Read-Only Security Assessment |

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|---|---|
| Google Chrome DevTools | HTTP response and security header analysis |
| OWASP ZAP 2.17.1 | Passive scanner configuration review |
| Nmap | Network scanning concepts and assessment documentation |
| SSL Certificate Viewer | SSL/TLS certificate inspection |
| GitHub | Project documentation and version control |

## 🔍 Assessment Methodology

### 1. Website Information Analysis
- Checked website accessibility.
- Observed HTTP response status.
- Identified server information.
- Recorded website details.

### 2. HTTP Security Headers Analysis

The following six security headers were checked:

| Security Header | Result |
|---|---|
| Strict-Transport-Security | ✅ Present |
| Content-Security-Policy | ✅ Present |
| X-Content-Type-Options | ✅ Present |
| X-Frame-Options | ✅ Present |
| Referrer-Policy | ✅ Present |
| Permissions-Policy | ✅ Present |

**Observation:** All six checked security headers were present during the assessment.

### 3. Cookie Security Analysis

- Inspected the `/login` response.
- Checked for the `Set-Cookie` response header.
- The `Set-Cookie` header was not observed in the inspected response.
- Cookie security attributes could not be verified from this response.

### 4. SSL/TLS Certificate Analysis

| Certificate Detail | Observed Value |
|---|---|
| Issued To | lichess.org |
| Issued By | Google Trust Services |
| Certificate Authority | WE6 |
| Signature Algorithm | ECDSA with SHA-384 |
| Valid From | 19 December 2026 |
| Valid Until | 17 February 2027 |

**Observation:** The certificate was within its validity period on the assessment date.

### 5. OWASP ZAP Analysis

- Tool: OWASP ZAP 2.17.1
- Reviewed passive scanner configuration.
- Active scanning was not performed.
- Automated crawling was not performed.
- No vulnerability scan results were generated.

### 6. Nmap Analysis

Nmap port scanning was not performed because explicit authorization from the website owner was unavailable.

No port scan results were collected.

## 📊 Assessment Summary

| Assessment Area | Result |
|---|---|
| Website Accessibility | Observed |
| HTTP Security Headers | All six present |
| Cookie Security | Inconclusive |
| SSL/TLS Certificate | Within validity period |
| OWASP ZAP | Configuration reviewed; no scan results |
| Nmap | Not performed |

### Overall Result

No confirmed vulnerabilities were identified through the limited checks performed.

This assessment does not establish that the entire website is free from security vulnerabilities.

## 📸 Screenshots & Evidence

The project includes supporting screenshots documenting:

1. Website Homepage
2. HTTP Status
3. Server Information
4. Security Headers
5. Cookie Analysis
6. SSL Certificate Overview
7. SSL Certificate Details
8. OWASP ZAP Main Interface
9. OWASP ZAP Passive Scanner Configuration

## 📁 Project Structure

```text
Website-Vulnerability-Assessment/
│
├── 01_Target_Information/
│   └── target_details.txt
│
├── 02_Nmap_Scan/
│   └── nmap_analysis.txt
│
├── 03_ZAP_Analysis/
│   └── zap_analysis.txt
│
├── 04_Browser_Analysis/
│   ├── security_headers.txt
│   ├── cookie_analysis.txt
│   └── ssl_certificate_analysis.txt
│
├── 05_Screenshots/
│   ├── 01_website_homepage.png
│   ├── 02_http_status.png
│   ├── 03_server_information.png
│   ├── 04_security_headers.png
│   └── 05_ssl_certificate.png
│
├── 06_Vulnerability_Findings/
│   └── vulnerability_findings.txt
│
├── 07_Canva_Report/
│   └── Final_Assessment_Report.pdf
│
└── README.md
```

## 💡 Security Recommendations

- Maintain properly configured HTTP security headers.
- Monitor SSL/TLS certificate expiry dates.
- Ensure session cookies use appropriate security attributes.
- Perform regular authorized security assessments.
- Follow OWASP security guidelines.
- Maintain a responsible vulnerability disclosure policy.

## ⚠️ Scope & Disclaimer

This project was conducted for educational purposes as part of the Future Interns Cybersecurity Internship.

The assessment followed a read-only approach.

No exploitation, brute-force testing, denial-of-service testing, unauthorized port scanning, or active vulnerability scanning was conducted.

The findings represent only the configurations observed during the assessment period.

## 👨‍💻 Author

**Harish Lingam S**

Artificial Intelligence and Data Science Student

Cybersecurity Intern – Future Interns

## 📅 Project Information

- **Internship:** Future Interns
- **Task:** Task 1 – Website Vulnerability Assessment
- **Assessment Date:** 25 December 2026
- **Target:** Lichess

---

⭐ If you find this project useful, consider giving the repository a star!
