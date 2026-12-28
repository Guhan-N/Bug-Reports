# Security Research & Vulnerability Disclosures

This repository contains technical write-ups of security vulnerabilities I've discovered and responsibly disclosed to affected organizations.

## ⚠️ Ethical Disclosure Notice

All vulnerabilities documented here were:
- ✅ Discovered through ethical security research
- ✅ Responsibly disclosed to affected vendors
- ✅ Reported following OWASP and industry best practices
- ✅ No data was accessed, modified, or exfiltrated during testing

**Status:** Reports submitted, awaiting vendor responses (as of December 2026)

---

## 📋 Vulnerability Summary

| ID | Target | Type | Severity | Status | Date |
|----|--------|------|----------|--------|------|
| VR-001 | E-commerce Platform | SQL Injection | **Critical (9.1)** | Reported | Dec 24, 2026 |
| VR-002 | Meesho Affiliate Platform | IDOR | **High (7.5)** | Reported | Dec 24, 2026 |
| VR-003 | Corporate SaaS Platform | IDOR | **Medium (6.5)** | Submitted via HackerOne | Dec 24, 2026 |
| VR-004 | ELFBAR India | WordPress User Enumeration | **Medium (5.3)** | Discovered | Dec 28, 2026 |

---

## 🔍 Findings

### [VR-001] Critical SQL Injection - E-commerce Admin Panel
**File:** [vaibhavgentswear_sqli.md](./vaibhavgentswear_sqli.md)

- **Severity:** Critical (CVSS 9.1)
- **Type:** Time-Based Blind SQL Injection
- **Impact:** Authentication bypass, database extraction, customer PII exposure
- **Status:** Reported via Instagram DM (email server misconfigured)

---

### [VR-002] High Severity IDOR - Meesho Affiliate Platform
**File:** [meesho_idor_affiliate_earnings.md](./meesho_idor_affiliate_earnings.md)

- **Severity:** High (CVSS 7.5)
- **Type:** Broken Access Control / IDOR
- **Impact:** Unauthorized access to affiliate earnings, financial PII disclosure
- **Status:** Reported to security@meesho.com

---

### [VR-003] Medium Severity IDOR - Corporate Tools Chat Platform
**File:** [corporate_tools_chat_idor.md](./corporate_tools_chat_idor.md)

- **Severity:** Medium (CVSS 6.5)
- **Type:** Insecure Direct Object Reference
- **Impact:** Unauthorized access to user chat transcripts
- **Status:** Submitted via HackerOne

---

### [VR-004] Medium Severity WordPress User Enumeration - ELFBAR India
**File:** [elfbar_wp_user_enum.md](./elfbar_wp_user_enum.md)

- **Severity:** Medium (CVSS 5.3)
- **Type:** Information Disclosure / User Enumeration
- **Impact:** Exposes admin username, enables targeted brute-force attacks
- **Status:** Discovered, pending disclosure

---

## 🛠️ Technical Skills Demonstrated

- **Vulnerability Types:** SQL Injection, IDOR, Broken Access Control, Authentication Bypass
- **Tools:** Python (urllib, requests), Burp Suite, Browser DevTools, Manual Testing
- **Methodologies:** OWASP Top 10, API Security Testing, Session Manipulation
- **Reporting:** CVSS Scoring, Technical Documentation, Responsible Disclosure

---

## 📊 Statistics

- **Total Vulnerabilities Found:** 4
- **Critical:** 1
- **High:** 1
- **Medium:** 2
- **Response Rate:** Pending (reports submitted same day)

---

## 📧 Contact

For questions about these findings or collaboration opportunities:
- **Email:** guhann4fdea6@bugcrowdninja.com
- **GitHub:** [@Guhan-N](https://github.com/Guhan-N)

---

## 📚 Methodology

My security testing approach follows these principles:

1. **Reconnaissance:** Subdomain enumeration, API discovery, technology stack analysis
2. **Testing:** Manual vulnerability assessment, automated scanning, custom exploit development
3. **Validation:** Proof-of-concept creation, impact analysis, severity assessment
4. **Disclosure:** Responsible reporting, 90-day disclosure timeline, vendor coordination

---

## ⚖️ Legal & Ethical Notice

All research was conducted:
- On systems where I had implicit permission (publicly accessible web applications)
- Following responsible disclosure practices
- Without causing harm or accessing sensitive data
- In compliance with applicable laws and regulations

**I do not:**
- ❌ Exploit vulnerabilities beyond proof-of-concept
- ❌ Access, modify, or exfiltrate sensitive data
- ❌ Disrupt services or availability
- ❌ Share exploits publicly before vendor remediation

---

## 📖 Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CWE Database](https://cwe.mitre.org/)
- [CVSS Calculator](https://www.first.org/cvss/calculator/3.1)
- [HackerOne Disclosure Guidelines](https://www.hackerone.com/disclosure-guidelines)

---

**Last Updated:** December 24, 2026
