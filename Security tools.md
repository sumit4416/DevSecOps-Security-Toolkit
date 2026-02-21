## Top 20 Widely Used Code Scanning Tools in DevOps. 
#  Code Scanning Tools Cheat Sheet (DevOps)

A **visual guide** to the **Top 20 Security Tools** (SAST, DAST, IAST, SCA) used in DevOps pipelines.  
Designed for **quick learning + easy reference**

---

##  Categories of Security Tools

| Category | Meaning | Example Tools |
|----------|---------|---------------|
| **SAST** | *Static Application Security Testing* – scans source code before running. | SonarQube, Checkmarx, CodeQL |
| **DAST** | *Dynamic Application Security Testing* – tests running apps like a hacker. | OWASP ZAP, Burp Suite, Acunetix |
| **IAST** | *Interactive Application Security Testing* – analyzes apps *while running*. | Contrast Security, Seeker, HCL AppScan |
| **SCA**  | *Software Composition Analysis* – scans dependencies & open-source libs. | Snyk, WhiteSource, Dependency-Check |

---
##  ASCII Visual – Where They Work

##  Static Application Security Testing (SAST) Tools 
1.  **SonarQube** -- Detects code quality & security vulnerabilities.

2.  **Checkmarx** -- Advanced SAST tool for secure code analysis.

3.  **Fortify Static Code Analyzer (SCA)** -- Enterprise-grade static
    security scanner.

4.  **Veracode SAST** -- Cloud-based static code analysis.

5.  **Semgrep** -- Lightweight, fast static code scanning with custom
    rules.

6.  **PVS-Studio** -- Detects bugs & security issues in C, C++, C#,
    Java.

7.  **CodeQL (GitHub Advanced Security)** -- Semantic code analysis for
    vulnerabilities.

**🔹 Dynamic Application Security Testing (DAST) Tools**

8.  **OWASP ZAP (Zed Attack Proxy)** -- Free & open-source dynamic
    scanner.

9.  **Burp Suite (Pro/Enterprise)** -- Web vulnerability scanning &
    penetration testing.

10. **Acunetix** -- Automated DAST for websites & APIs.

11. **Netsparker (Invicti)** -- DAST scanner with automation for DevOps.

12. **AppSpider (Rapid7)** -- Dynamic scanning for web & mobile apps.

**🔹 Interactive Application Security Testing (IAST) Tools**

13. **Contrast Security (IAST)** -- Real-time vulnerability detection
    inside running apps.

14. **Seeker (Synopsys)** -- IAST tool for runtime vulnerability
    detection.

15. **HCL AppScan** -- Hybrid testing with SAST, DAST & IAST support.

**🔹 Software Composition Analysis (SCA) Tools**

16. **Snyk** -- Detects & fixes vulnerabilities in dependencies (open
    source + containers).

17. **WhiteSource (Mend)** -- Open-source security & license compliance.

18. **Black Duck (Synopsys)** -- SCA for managing open-source risks.

19. **FOSSA** -- Dependency management & license compliance scanner.

20. **Dependency-Check (OWASP)** -- Open-source tool to detect
    vulnerable libraries.

### **1. SonarQube (SAST)**

**Definition:** Open-source platform for static code analysis, detecting
bugs, vulnerabilities, and code smells.

**Key Features:**

- Supports 25+ languages

- Detects OWASP Top 10 issues

- CI/CD integration (Jenkins, GitHub, GitLab, Azure DevOps)

- Quality Gates & dashboards

- IDE plugin (SonarLint)

**Strengths:** Free edition, strong dashboards, good CI/CD & IDE
integration.  
**Limitations:** Requires server setup, advanced security features in
paid editions.

### **2.** Checkmarx (SAST)

**Definition:** Checkmarx is an enterprise-grade Static Application
Security Testing (SAST) solution designed to scan source code, bytecode,
and binaries to identify security vulnerabilities early in the Software
Development Life Cycle (SDLC)

**Key Features:**

- Supports a wide range of languages

- Compliance-focused scanning (OWASP, PCI-DSS, HIPAA)

- IDE integrations (Eclipse, IntelliJ, VS Code)

- CI/CD pipeline support

- Detailed vulnerability remediation guidance

**Strengths:** Strong enterprise reporting, compliance-ready,
scalable.  
**Limitations:** Paid license, setup can be complex.

### 3. Fortify SCA (SAST)

**Definition: Fortify SCA** is an **enterprise-grade static application
security testing (SAST) tool** developed by Micro Focus. It scans source
code, bytecode, and binaries to identify vulnerabilities and coding
flaws during development, helping organizations comply with security
standards and reduce risk before deployment..  
**Key Features:**

- Supports 25+ languages

- Rich vulnerability database (CWE, OWASP)

- IDE & CI/CD integrations

- Advanced remediation guidance  
  **Strengths:** Deep enterprise features, strong reporting.  
  **Limitations:** Paid license, resource-heavy.

### 4. Veracode SAST

**Definition:** Veracode SAST is a **cloud-based static application
security testing platform** that scans source code and binaries to
identify security vulnerabilities. It enables **early detection of
coding flaws** and integrates with CI/CD pipelines for continuous
DevSecOps security.  
**Key Features:**

- No local setup, SaaS-based

- Compliance & policy management

- IDE and pipeline integrations

- Auto-scaling for enterprise use  
  **Strengths:** Easy deployment, compliance-ready.  
  **Limitations:** Paid, relies on internet/cloud.

### **5. Semgrep (SAST)**

**Definition:** Semgrep is a **lightweight static analysis tool** that
scans code for vulnerabilities using **customizable rules**. It provides
**fast, developer-friendly security checks** and integrates easily into
CI/CD pipelines for continuous code security.  
**Key Features:**

- Fast, developer-friendly

- Custom rule writing in YAML

- IDE & CI/CD support

- Open-source with enterprise version  
  **Strengths:** Free, flexible, fast scans.  
  **Limitations:** Limited deep analysis compared to enterprise tools.

### 

### **6. PVS-Studio (SAST)**

**Definition:** PVS-Studio is a **static code analyzer** for C, C++, C#,
and Java that detects **bugs, vulnerabilities, and code quality
issues**. It integrates with **IDEs and CI/CD pipelines** to help
developers identify problems early in the development process.

**Key Features:**

- Detects security issues & coding errors

- IDE integration (Visual Studio, CLion, Rider)

- CI/CD support

- Rich reporting options  
  **Strengths:** Strong for C/C++ projects.  
  **Limitations:** Paid, limited language support.

### 

### 7. CodeQL (SAST)

**Definition:** CodeQL is a **semantic code analysis engine by GitHub**
that scans code to detect **security vulnerabilities**. It allows
developers to write **custom queries** to identify patterns and
integrates seamlessly with **GitHub Actions** for continuous security
testing.  
**Key Features:**

- Query-based vulnerability detection

- Supports multiple languages

- Native GitHub Actions integration

- Community-driven rules  
  **Strengths:** Free, powerful GitHub ecosystem integration.  
  **Limitations:** Learning curve for queries.

### **8. OWASP ZAP (DAST)**

**Definition:** OWASP ZAP is a **free, open-source dynamic application
security testing (DAST) tool** that scans web applications for
vulnerabilities. It supports **active and passive scanning** and is
widely used for **security testing of websites and APIs**.  
**Key Features:**

- Web app scanning & spidering

- Active & passive vulnerability detection

- Extensible via plugins  
  **Strengths:** Free, strong community, widely adopted.  
  **Limitations:** Manual tuning needed for large apps.

### 9. Burp Suite (DAST)

**Definition:** Burp Suite is a **popular web vulnerability scanner and
penetration testing tool** that helps identify security flaws in web
applications. It supports **manual and automated testing** and is widely
used by security professionals for **web application security
assessments**..  
**Key Features:**

- Automated & manual scanning

- Advanced proxy & interception

- Extensions via BApp Store  
  **Strengths:** Strong testing flexibility, enterprise support.  
  **Limitations:** Paid Pro/Enterprise for full features.

### 

### **10. Acunetix (DAST)**

**Definition:** Acunetix is an **automated web application security
scanner** that detects vulnerabilities such as SQL injection, XSS, and
other web-based risks. It integrates with **CI/CD pipelines** to provide
continuous security testing for websites and APIs.  
**Key Features:**

- Detects OWASP Top 10 vulnerabilities

- API & website scanning

- CI/CD pipeline integration  
  **Strengths:** User-friendly, accurate scanning.  
  **Limitations:** Paid license.

### 11. Netsparker (Invicti) (DAST)

**Definition:** Netsparker (Invicti) is a **dynamic application security
testing (DAST) tool** for web applications that automatically detects
vulnerabilities with **proof-based scanning**. It integrates with
**DevSecOps pipelines** to provide continuous security testing..  
**Key Features:**

- Proof-based scanning (verifies exploits)

- API & CI/CD integration

- Detailed compliance reporting  
  **Strengths:** Accurate results, compliance focus.  
  **Limitations:** Paid enterprise tool.

### 12. AppSpider (DAST)

**Definition:** AppSpider by Rapid7 is a **dynamic web and mobile
application vulnerability scanner** that identifies security flaws in
real-time. It supports **continuous scanning** and integrates with
**DevSecOps pipelines** for automated security testing.  
**Key Features:**

- Mobile & API support

- CI/CD integrations

- Compliance reporting  
  **Strengths:** Covers modern apps & APIs.  
  **Limitations:** Paid, requires tuning.

### 

### 13. Contrast Security (IAST)

**Definition** Contrast Security is an **interactive application
security testing (IAST) tool** that detects vulnerabilities **inside
running applications** in real-time. It provides **continuous feedback**
to developers for early remediation during the software lifecycle

**Key Features:**

- Real-time vulnerability detection

- Works during functional testing

- CI/CD and DevOps integration  
  **Strengths:** Continuous monitoring, high accuracy.  
  **Limitations:** Paid, runtime overhead.

### 14. Seeker (IAST)

**Definition:** Seeker by Synopsys is a **runtime vulnerability
detection (IAST) tool** that identifies security flaws **inside running
applications**. It provides **real-time insights** and integrates with
CI/CD pipelines for continuous security monitoring.  
**Key Features:**

- Monitors applications in real-time

- Tracks sensitive data flows

- Integration with CI/CD pipelines  
  **Strengths:** Detailed runtime insights.  
  **Limitations:** Paid license.

### 

### 15. HCL AppScan (SAST/DAST/IAST)

**Definition:** HCL AppScan is a **hybrid application security testing
(SAST, DAST, IAST) solution** that helps identify vulnerabilities across
source code, running applications, and web interfaces. It integrates
with **DevSecOps pipelines** for continuous security and compliance
monitoring..  
**Key Features:**

- Supports SAST, DAST, IAST

- Compliance-ready reports

- IDE & pipeline integration  
  **Strengths:** Broad coverage, enterprise-ready.  
  **Limitations:** Paid, complex setup.

### 

### 16. Snyk (SCA) 

- **Definition:** Snyk is an **open-source dependency and container
  vulnerability scanner** that detects security issues in libraries,
  packages, and container images. It integrates with **CI/CD pipelines**
  to provide continuous monitoring and automated remediation
  suggestions.  
  **Key Features:**

<!-- -->

- Detects vulnerabilities in dependencies

- Supports Docker, Kubernetes, and IaC

- IDE & CI/CD integrations  
  **Strengths:** Developer-focused, fast updates.  
  **Limitations:** Paid features for enterprise scale.

### 17. WhiteSource (Mend) (SCA) 

**Definition:** WhiteSource (Mend) is an **open-source security and
license compliance tool** that scans dependencies to detect
vulnerabilities and ensure legal compliance. It integrates with **CI/CD
pipelines** for continuous monitoring and automated reporting.  
**Key Features:**

- Detects vulnerable libraries

- License compliance management

- CI/CD integration  
  **Strengths:** Enterprise reporting, license focus.  
  **Limitations:** Paid enterprise tool.

### 

### 18. Black Duck (SCA) 

**Definition:** Black Duck by Synopsys is an **open-source software
composition analysis (SCA) tool** that detects vulnerabilities and
license compliance issues in open-source components. It integrates with
**CI/CD pipelines** to provide continuous monitoring and risk
management.  
**Key Features:**

- Detects vulnerabilities & licenses

- Supports multiple ecosystems

- Policy enforcement  
  **Strengths:** Strong enterprise compliance support.  
  **Limitations:** Paid, setup complexity.

### 

### 19. FOSSA (SCA)

**Definition:** FOSSA is an **open-source license compliance and
vulnerability scanner** that automatically detects security issues and
license risks in dependencies. It integrates with **CI/CD pipelines**
for continuous monitoring and automated remediation.  
**Key Features:**

- Real-time dependency tracking

- License compliance management

- Integrates with GitHub, GitLab, Bitbucket  
  **Strengths:** Easy integration, good license focus.  
  **Limitations:** Paid for advanced features.

### 20. Dependency-Check (SCA)

**Definition:** Dependency-Check by OWASP is an **open-source software
composition analysis (SCA) tool** that detects **vulnerable libraries
and dependencies**. It supports multiple ecosystems and integrates with
**CI/CD pipelines** for continuous security monitoring.  
**Key Features:**

- Scans dependencies for CVEs

- Supports Java, .NET, Node.js, etc.

- CI/CD integration  
  **Strengths:** Free, open-source, widely adopted.  
  **Limitations:** Slower scans on large projects, needs tuning.
