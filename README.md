# Web Application Penetration Test: OWASP Juice Shop

## 🛡️ Project Overview
This repository contains a professional penetration testing report for **OWASP Juice Shop (v12.11.0)**, a deliberately insecure e-commerce application used for security training. The assessment was conducted to identify, exploit, and provide remediation strategies for critical web vulnerabilities following the **OWASP Top 10** framework.

### 🎯 Objectives
- Conduct a structured penetration test using manual and tool-assisted methods.
- Identify and exploit common web vulnerabilities (SQLi, IDOR, XSS).
- Analyze business impact and provide actionable remediation recommendations.

---

## 🛠️ Methodology & Tools
The assessment followed a standard penetration testing lifecycle:
1. **Reconnaissance**: Manual application mapping and endpoint identification (`/login`, `/rest/basket`, search).
2. **Vulnerability Analysis**: Identification of security flaws using proxy interception and manual fuzzing.
3. **Exploitation**: Proof-of-Concept (PoC) execution to demonstrate risk without service disruption.
4. **Reporting**: Comprehensive documentation of findings, impact, and fixes.

**Tools Used:**
- **Burp Suite Community Edition**: Intercepting and modifying HTTP/S traffic.
- **Browser Developer Tools**: DOM inspection and network monitoring.
- **Docker**: Hosting the local Juice Shop environment for controlled testing.

---

## 🔍 Key Findings

### 1. Authentication Bypass (SQL Injection)
- **Vulnerability**: SQL Injection in the Login Form.
- **Exploitation**: Bypassed authentication using `' OR 1=1 --` in the email field.
- **Impact**: Critical. Allows total administrative access without a valid password.
- **Remediation**: Implement **Parameterized Queries (Prepared Statements)**.

### 2. Insecure Direct Object Reference (IDOR)
- **Vulnerability**: Unauthorized access to customer baskets.
- **Exploitation**: Manipulated the `/rest/basket/X` endpoint to view other users' (including Admin's) shopping baskets.
- **Impact**: High. Exposure of Personally Identifiable Information (PII) and order history.
- **Remediation**: Implement **Object-Level Access Control** on the server side.

### 3. Reflected Cross-Site Scripting (XSS)
- **Vulnerability**: Reflected XSS in the Search Functionality.
- **Exploitation**: Injected `<script>alert('XSS_Found')</script>` which executed in the browser.
- **Impact**: Medium. Can be used for session hijacking or phishing.
- **Remediation**: Apply **Context-Aware Output Encoding**.

---

## 📈 Impact Analysis
| Vulnerability | Severity | Likelihood | Business Impact |
| :--- | :--- | :--- | :--- |
| **SQL Injection** | Critical | High | Full database compromise and data loss. |
| **IDOR** | High | High | Violation of privacy laws (GDPR/NDPR) and loss of trust. |
| **Reflected XSS** | Medium | Moderate | Potential account takeover via session hijacking. |

---

## 📝 Conclusion
This project demonstrates a proactive approach to identifying and mitigating web-based threats. By simulating real-world adversary techniques, we can strengthen the security posture of e-commerce platforms and protect sensitive customer data.

---
**Author**: Fortune Migwi Wanyoike  
**Role**: Junior Penetration Tester  
**Date**: April 11, 2026
