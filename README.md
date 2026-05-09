# 🔐 FUTURE_CS_01 — Vulnerability Assessment Report

> **Future Interns | Cyber Security Internship 2026 | Task 1**
> 📅 Internship Period: 27 April 2026 – 27 May 2026
> 👤 Intern: **Steven Anthony** | 🏷️ Track: **CS** | Repo: **FUTURE_CS_01**

---

## 📋 Task Overview

**Task 1 — Vulnerability Assessment Report for a Live Website (Read-Only Scope)**

| Field | Details |
|-------|---------|
| **Target** | http://testfire.net (Altoro Mutual — HCL intentionally vulnerable demo) |
| **Scope** | Public-facing pages only — passive/read-only, no exploitation |
| **Tools** | OWASP ZAP 2.17.0 · Nmap 7.99 (Zenmap) · Chrome DevTools |
| **Prepared by** | Steven Anthony |
| **Date** | May 2026 |

---

## 🔍 Findings Summary

| ID | Vulnerability | Risk | Evidence |
|----|--------------|------|---------|
| F-01 | Cross-Site Scripting (XSS) – Reflected | 🔴 HIGH | Manually confirmed — alert box executed |
| F-02 | SQL Injection | 🔴 HIGH | ZAP flagged 5 instances |
| F-03 | Missing Security Headers (CSP, X-Frame-Options) | 🟠 MEDIUM | DevTools — headers absent |
| F-04 | Insecure Session Cookie (No HttpOnly/Secure) | 🟠 MEDIUM | DevTools — JSESSIONID flags missing |
| F-05 | Server Version Disclosure | 🟠 MEDIUM | Nmap + DevTools — Apache-Coyote/1.1 |
| F-06 | Absence of Anti-CSRF Tokens | 🟠 MEDIUM | ZAP — 3 instances |
| F-07–13 | Additional ZAP Alerts | 🟡 LOW | ZAP automated scan |

**Total: 13 Alerts — 2 High | 7 Medium | 4 Low/Info**

---

## 📄 Report

👉 [`Vulnerability_Assessment_Report_Steven_Anthony.pdf`](./Vulnerability_Assessment_Report_Steven_Anthony.pdf)

Includes real screenshots from OWASP ZAP, Nmap/Zenmap, and Chrome DevTools.

---

## 🛠️ Tools & Evidence

All findings are backed by real tool output screenshots included in the report:
- **OWASP ZAP 2.17.0** — 13 alerts across testfire.net
- **Nmap 7.99 via Zenmap** — ports 80, 443, 8080 open; Apache-Coyote/1.1 identified
- **Chrome DevTools** — missing headers and insecure cookie confirmed manually
- **Browser manual test** — XSS payload confirmed, login input validation tested

---

## ⚠️ Ethics Statement

All testing was **passive and read-only** on `testfire.net`, an intentionally vulnerable demo published by HCL Technologies for legal security training. No exploitation, login bypass, brute force, or DoS was performed.

---

## 👤 Intern

**Steven Anthony** | Future Interns Cyber Security Internship 2026
🏷️ #futureinterns #cybersecurity #vapt #ethicalhacking
