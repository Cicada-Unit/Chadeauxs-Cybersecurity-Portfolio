# Hack The Box --- Certified Penetration Testing Specialist (CPTS)

> **Status:** Currently in Progress\
> **Platform:** Hack The Box Academy\
> **Learning Path:** Penetration Tester Job-Role Path\
> **Certification Goal:** HTB Certified Penetration Testing Specialist
> (CPTS)\
> **Focus:** Offensive Security · Penetration Testing · Enterprise
> Security Assessment

------------------------------------------------------------------------

## Overview

I am currently undertaking the Hack The Box Academy **Penetration Tester
Job-Role Path**, the structured training curriculum designed to prepare
learners for the **HTB Certified Penetration Testing Specialist (CPTS)**
certification.

The curriculum is designed to develop practical penetration-testing
skills across the complete assessment lifecycle. It progresses from
engagement planning and reconnaissance through network enumeration,
vulnerability assessment, exploitation, web application testing, Active
Directory assessment, privilege escalation, and professional reporting.

The emphasis is not simply on learning how to operate individual tools.
It is on understanding the technologies being assessed, interpreting the
information those technologies expose, identifying and validating
security weaknesses, evaluating their impact, and documenting findings
in a professional manner.

The path combines technical instruction, demonstrations, hands-on
laboratory exercises, and independent skills assessments. Its final
enterprise-focused work brings multiple subject areas together in a
larger simulated assessment.

> **Important distinction:** The Academy learning path and the CPTS
> certification are separate milestones. Completing the training path
> does not, by itself, mean the certification has been earned. The
> certification requires passing the separate practical examination and
> meeting its reporting requirements.

## Curriculum at a Glance

  -----------------------------------------------------------------------
  Attribute                           Description
  ----------------------------------- -----------------------------------
  Training platform                   Hack The Box Academy

  Learning path                       Penetration Tester Job-Role Path

  Certification target                HTB Certified Penetration Testing
                                      Specialist (CPTS)

  Curriculum size                     28 modules

  Published learning estimate         Approximately 342 hours

  Published learning sections         Approximately 495

  Delivery                            Guided instruction, practical labs,
                                      skills assessments

  Primary outcome                     Practical penetration-testing
                                      methodology across infrastructure
                                      and web environments
  -----------------------------------------------------------------------

*Module counts, section counts, and estimated study time reflect the
curriculum information referenced when this document was prepared. HTB
may update its path, module contents, or estimates over time. Actual
completion time varies with prior experience and study pace.*

------------------------------------------------------------------------

# 1. Curriculum and Module Breakdown

The following descriptions summarize the subject areas covered by the
learning path and the practical competencies they are intended to
develop. They are descriptions of curriculum scope, not claims that
every topic is mastered simply by reading the material.

## Stage I --- Penetration Testing Foundations

This stage introduces the professional process, environment, and working
practices needed to approach a penetration test systematically.

### 1. Penetration Testing Process

**Focus:** Engagement methodology and professional practice

Introduces the lifecycle of a penetration-testing engagement, from
initial planning through final reporting.

**Topics include:** - Pre-engagement planning and client
authorization. - Defining scope, objectives, and rules of engagement. -
Information gathering and reconnaissance. - Vulnerability identification
and assessment. - Exploitation and post-exploitation concepts. -
Evaluating findings and their impact. - Post-engagement activities and
reporting.

**What this develops:** An understanding of penetration testing as a
structured professional engagement rather than an isolated collection of
offensive tools. It establishes the importance of authorization, scope
control, documentation, and methodical decision-making.

**Depth:** Foundational methodology.

### 2. Getting Started

**Focus:** Training environment and operating fundamentals

Introduces the HTB Academy environment and the basic workflow used
throughout the learning path.

**Topics include:** - Working within a dedicated security-testing
environment. - Navigating the Academy and its lab infrastructure. -
Linux command-line fundamentals. - Using terminal-based tools. -
Establishing a repeatable testing workflow.

**What this develops:** Familiarity with the environment, command-line
workflow, and basic operational habits needed for later technical
modules.

**Depth:** Foundational.

## Stage II --- Reconnaissance, Enumeration, and Assessment

This stage concentrates on discovering systems and services, gathering
information, understanding exposed technologies, and identifying areas
that warrant further investigation.

### 3. Network Enumeration with Nmap

**Focus:** Network discovery and service enumeration

Covers the use of Nmap to discover hosts and understand the services
exposed by a network.

**Topics include:** - Host discovery and network mapping. - TCP and UDP
port-scanning concepts. - Service and version detection. -
Operating-system fingerprinting. - Scan selection and interpretation. -
Identifying exposed network services. - Organizing results for further
assessment.

**What this develops:** The ability to map an authorized network,
identify reachable systems, interpret exposed services, and use
enumeration results to guide subsequent investigation.

**Depth:** Foundational to intermediate.

### 4. Footprinting

**Focus:** Service-specific information gathering

Moves beyond identifying open ports and examines how information can be
gathered from commonly deployed network services.

**Topics include:** - Identifying and enumerating network services. -
Understanding common enterprise protocols. - Gathering information from
exposed services. - Recognizing information disclosure. - Examining
service configurations and potential weaknesses. - Identifying areas for
additional investigation.

**What this develops:** The ability to investigate services in context,
extract useful information, and recognize configurations that may expose
an organization to risk.

**Depth:** Intermediate practical enumeration.

### 5. Information Gathering --- Web Edition

**Focus:** Web reconnaissance and attack-surface discovery

Introduces methods for building a technical picture of a web application
before conducting deeper security testing.

**Topics include:** - Passive and active web reconnaissance. - DNS
enumeration. - Web crawling and content discovery. - HTTP header
analysis. - Web-technology fingerprinting. - Historical website and
archive research. - Identifying exposed resources and application
functionality.

**What this develops:** The ability to profile web applications,
identify their technologies, discover publicly accessible resources, and
recognize potentially overlooked functionality.

**Depth:** Foundational to intermediate.

### 6. Vulnerability Assessment

**Focus:** Identification, validation, prioritization, and communication
of weaknesses

Examines how vulnerabilities are identified and evaluated, and how
assessment results should be interpreted.

**Topics include:** - Vulnerability assessment versus penetration
testing. - Vulnerability identification and validation. - Interpreting
scanner results. - False-positive recognition and verification. - Risk
evaluation and prioritization. - Vulnerability documentation. -
Remediation recommendations.

**What this develops:** The ability to distinguish a potential
vulnerability from a verified security weakness, interpret assessment
results, and communicate findings in a useful way.

**Depth:** Foundational to intermediate assessment practice.

### 7. File Transfers

**Focus:** Moving files between systems during an assessment

Covers file-transfer concepts and commonly available capabilities across
Windows and Linux environments.

**Topics include:** - Windows file-transfer capabilities. - Linux
file-transfer capabilities. - Working with built-in system utilities. -
Moving assessment resources between environments. - Understanding
operating-system differences and tooling limitations.

**What this develops:** The ability to work across different operating
systems and transfer required resources in controlled testing
environments, including situations where a graphical interface or
additional software is unavailable.

**Depth:** Intermediate practical systems knowledge.

### 8. Shells & Payloads

**Focus:** Remote command access and shell fundamentals

Introduces remote shell concepts and the role of payloads in authorized
security testing.

**Topics include:** - Shell types and their characteristics. - Remote
command-line access. - Payload concepts. - Interactive and
non-interactive shells. - Windows and Linux shell environments. -
Session stability and operational limitations.

**What this develops:** An understanding of how remote command access
works, why shell types behave differently, and how to recognize the
limitations of a remote session.

**Depth:** Intermediate practical exploitation knowledge.

### 9. Using the Metasploit Framework

**Focus:** Exploitation framework fundamentals

Introduces Metasploit as an integrated framework used in
penetration-testing workflows.

**Topics include:** - Framework architecture and components. - Module
categories and their purposes. - Exploit and auxiliary module
concepts. - Payload management. - Session management. - Enumeration and
vulnerability testing. - Post-exploitation framework capabilities.

**What this develops:** Familiarity with a widely used security-testing
framework, while reinforcing the importance of understanding what a tool
is doing rather than relying exclusively on automated exploitation.

**Depth:** Foundational to intermediate framework proficiency.

## Stage III --- Exploitation and Network Access

This stage expands from identifying weaknesses to understanding how
vulnerabilities, authentication weaknesses, and network configurations
can affect interconnected systems.

### 10. Password Attacks

**Focus:** Authentication security and credential auditing

Examines password storage, credential formats, and weaknesses in
authentication practices.

**Topics include:** - Password storage and hashing concepts. - Hash
identification. - Offline password auditing. - Password-cracking
methodologies. - Wordlists and password patterns. - Credential reuse and
weak authentication. - Security implications of exposed credentials.

**What this develops:** An understanding of how weak password practices
can undermine authentication, how credential representations differ, and
how password security can be assessed in an authorized environment.

**Depth:** Intermediate credential-auditing knowledge.

### 11. Attacking Common Services

**Focus:** Assessment of commonly deployed network services

Examines common services and the weaknesses that may arise from insecure
configurations or vulnerable implementations.

**Topics include:** - Enterprise service enumeration. - Common service
protocols. - Service-specific security weaknesses. - Identifying
misconfigurations. - Recognizing known vulnerabilities. - Evaluating
exposed services in internal and external environments.

**What this develops:** The ability to investigate network services
individually, understand their purpose, and recognize how insecure
configurations or outdated implementations can create security exposure.

**Depth:** Intermediate to advanced practical enumeration and
assessment.

### 12. Pivoting, Tunneling, and Port Forwarding

**Focus:** Network segmentation and access paths

Explores how network architecture and intermediate systems affect access
to other parts of an environment.

**Topics include:** - Network segmentation concepts. - Pivoting through
intermediate systems. - Port-forwarding concepts. - Tunneling. - Access
to otherwise unreachable network resources. - Network paths and trust
boundaries.

**What this develops:** An understanding of complex network
relationships and the security implications of systems that provide
pathways between otherwise separated network segments.

**Depth:** Advanced application of networking concepts.

### 13. Active Directory Enumeration & Attacks

**Focus:** Windows enterprise identity and access infrastructure

Introduces Microsoft's Active Directory ecosystem and common security
weaknesses associated with centralized identity and access management.

**Topics include:** - Active Directory architecture. - Domains and
organizational structures. - Users, groups, computers, and
permissions. - Domain authentication and authorization. - LDAP and
directory enumeration. - Kerberos authentication concepts. - Domain
relationships and trust. - Common Active Directory misconfigurations. -
Security exposure in enterprise identity infrastructure.

**What this develops:** The ability to understand how enterprise Windows
environments are organized, how identity and access management function,
and how misconfigurations can create exposure across an organization.

This is particularly relevant to internal penetration testing because
enterprise Windows environments often depend on interconnected identity,
authentication, and authorization systems.

**Depth:** Advanced foundational enterprise-security knowledge.

## Stage IV --- Web Application Security and Exploitation

This stage focuses on how web applications operate, how application
components can fail securely, and how application-level vulnerabilities
can be identified and validated.

### 14. Using Web Proxies

**Focus:** Web traffic inspection and application testing

Introduces web application testing proxies, including Burp Suite and
OWASP ZAP.

**Topics include:** - HTTP request and response analysis. - Intercepting
web traffic. - Understanding application communication. - Modifying and
replaying requests. - Inspecting cookies and headers. - Observing
application behavior. - Using proxies for testing and debugging.

**What this develops:** The ability to examine communication between a
browser and an application, understand how functionality is implemented,
and identify weaknesses that may not be apparent through ordinary
browsing.

**Depth:** Intermediate practical web assessment.

### 15. Attacking Web Applications with Ffuf

**Focus:** Web content discovery and fuzzing

Introduces web fuzzing and the discovery of resources that may not be
directly visible through normal application navigation.

**Topics include:** - Web-fuzzing concepts. - Directory and file
discovery. - Identifying hidden application resources. - Parameter
discovery. - HTTP response interpretation. - Understanding enumeration
results.

**What this develops:** The ability to investigate the exposed structure
of web applications and identify resources or functionality that may
otherwise be overlooked.

**Depth:** Intermediate.

### 16. Login Brute Forcing

**Focus:** Authentication security assessment

Examines weaknesses in login workflows and authentication
implementations.

**Topics include:** - Authentication workflows. - Password-policy
weaknesses. - Authentication response analysis. - Credential auditing. -
Common authentication security failures. - Familiarity with tools such
as Hydra and Medusa.

**What this develops:** The ability to evaluate authentication security
and understand why rate limiting, account protections, and strong
credential policies matter.

**Depth:** Intermediate.

### 17. SQL Injection Fundamentals

**Focus:** Database-backed application security

Introduces SQL injection and the relationship between web applications
and backend databases.

**Topics include:** - SQL fundamentals. - Database-backed application
functionality. - Query construction. - Unsafe input handling. - SQL
injection vulnerability classes. - Authentication and database-security
implications. - Risks associated with improperly handled user input.

**What this develops:** An understanding of how insecure
application-to-database interactions can expose sensitive information,
undermine authentication, and potentially compromise application
environments.

**Depth:** Intermediate to advanced application-security fundamentals.

### 18. SQLMap Essentials

**Focus:** Automated SQL injection assessment

Introduces SQLMap and its role in supporting database-related security
assessments.

**Topics include:** - SQLMap functionality. - Automated vulnerability
detection. - Understanding injection techniques. - Database
identification. - Database-enumeration concepts. - Interpreting
automated testing results. - The relationship between manual validation
and automated tooling.

**What this develops:** The ability to use automated testing tools as
part of an assessment while understanding what they are detecting and
why their results matter.

**Depth:** Intermediate practical tooling proficiency.

### 19. Cross-Site Scripting (XSS)

**Focus:** Client-side application security

Covers vulnerabilities involving the execution of untrusted JavaScript
in a user's browser.

**Topics include:** - Browser-side script execution. - Reflected XSS. -
Stored XSS. - DOM-based XSS concepts. - Unsafe input and output
handling. - Browser-security implications. - Application exposure and
prevention concepts.

**What this develops:** An understanding of how client-side
vulnerabilities occur, how they can affect users and application
sessions, and why secure output encoding and input handling are
essential.

**Depth:** Intermediate application-security knowledge.

### 20. File Inclusion

**Focus:** Application file-handling security

Examines vulnerabilities involving how applications load or process
files.

**Topics include:** - Local file inclusion concepts. - Remote file
inclusion concepts. - Application file-handling behavior. - Unsafe
file-path handling. - Exposure of server-side resources. - Security
implications of insecure file processing.

**What this develops:** An understanding of how poorly controlled file
access can expose server-side resources and potentially create broader
application-security issues.

**Depth:** Intermediate to advanced vulnerability assessment.

### 21. File Upload Attacks

**Focus:** Security of application upload functionality

Examines the risks associated with applications that accept files from
users.

**Topics include:** - File-upload functionality. - File validation and
restrictions. - File type and content verification. - Insecure file
storage. - Server-side file handling. - Identifying weaknesses in upload
mechanisms. - Potential application and server exposure.

**What this develops:** The ability to evaluate upload mechanisms and
recognize how insufficient validation or insecure storage can create
significant security vulnerabilities.

**Depth:** Intermediate to advanced.

### 22. Command Injections

**Focus:** Application-to-operating-system security boundaries

Examines vulnerabilities in which untrusted application input can
influence operating-system command execution.

**Topics include:** - Operating-system command-execution concepts. -
Unsafe input handling. - Application-to-system interaction. -
Identifying command-injection weaknesses. - Input filtering and
validation. - Security implications of application-level command
execution.

**What this develops:** An understanding of how application
functionality can expose underlying operating-system capabilities when
security boundaries between user input and system commands are not
properly enforced.

**Depth:** Advanced application-security assessment.

### 23. Web Attacks

**Focus:** Additional web application vulnerability classes

Introduces important weaknesses involving application behavior, access
controls, and data processing.

**Topics include:** - HTTP verb tampering. - Insecure Direct Object
References (IDOR). - XML External Entity (XXE) vulnerabilities. -
Application access-control weaknesses. - Insecure application
behavior. - Vulnerability identification, validation, and prevention.

**What this develops:** The ability to recognize how weaknesses in
application logic, access controls, and data processing can expose
information or functionality beyond what an authorized user should be
able to access.

**Depth:** Intermediate to advanced application-security knowledge.

### 24. Attacking Common Applications

**Focus:** Assessment of commonly deployed software

Examines security weaknesses in applications frequently encountered in
enterprise environments.

**Topics include:** - Content-management systems. - Common application
platforms. - Internal portals. - Administrative interfaces. - Developer
and system-administration applications. - Application enumeration. -
Configuration and patching weaknesses.

**What this develops:** The ability to investigate real application
environments rather than limiting security testing to custom
demonstration websites. It builds familiarity with the risks introduced
by outdated software and insecure application configurations.

**Depth:** Intermediate to advanced practical application assessment.

## Stage V --- Post-Exploitation and Privilege Escalation

This stage examines the security implications of established access,
especially when the available account has limited permissions.

### 25. Linux Privilege Escalation

**Focus:** Linux system security and privilege boundaries

Covers common Linux security weaknesses and misconfigurations that may
expose elevated privileges.

**Topics include:** - Linux users and group permissions. - System
enumeration. - File and directory permissions. - Sudo configuration. -
Scheduled tasks and services. - Installed software and system
configuration. - Common privilege-escalation weaknesses. - Insecure
administrative configurations.

**What this develops:** The ability to systematically assess a Linux
system after initial access, understand its security boundaries, and
identify misconfigurations that may expose elevated privileges.

**Depth:** Advanced practical Linux-security knowledge.

### 26. Windows Privilege Escalation

**Focus:** Windows system security and privilege boundaries

Covers common Windows security weaknesses that may allow a limited
account to obtain greater privileges.

**Topics include:** - Windows users and group permissions. - System and
environment enumeration. - Service configurations. - Installed
software. - Windows security settings. - Permissions and access
control. - Common administrative misconfigurations. - Legacy and modern
Windows environments.

**What this develops:** The ability to investigate Windows systems from
a security perspective, identify weaknesses in local configurations, and
understand how privilege boundaries can be undermined.

**Depth:** Advanced practical Windows-security knowledge.

## Stage VI --- Professional Reporting and Enterprise Assessment

The final stage connects technical assessment skills with the
responsibilities of a professional penetration tester.

### 27. Documentation & Reporting

**Focus:** Professional communication and technical evidence

Covers the process of translating technical discoveries into clear,
useful security findings.

**Topics include:** - Maintaining detailed technical notes. - Organizing
evidence. - Documenting vulnerabilities. - Demonstrating security
impact. - Risk assessment. - Actionable remediation recommendations. -
Professional report structure. - Communicating findings to technical and
nontechnical stakeholders.

**What this develops:** The ability to turn technical discoveries into
meaningful findings that an organization can understand, prioritize, and
remediate.

Finding a vulnerability has limited professional value if the tester
cannot accurately explain its impact or provide actionable
recommendations.

**Depth:** Professional reporting and assessment competency.

### 28. Attacking Enterprise Networks

**Focus:** Integrated enterprise penetration-testing assessment

The enterprise-focused capstone brings together technical and
methodological concepts from the preceding curriculum.

It requires the learner to apply multiple areas of knowledge in a larger
simulated enterprise environment rather than treating every challenge as
an isolated exercise.

**Topics include:** - Approaching a complex enterprise network. -
Conducting structured reconnaissance. - Enumerating network
infrastructure. - Identifying and validating vulnerabilities. - Applying
exploitation concepts. - Assessing interconnected systems. -
Understanding enterprise network exposure. - Working through a simulated
engagement. - Applying documentation and testing methodology.

**What this develops:** The ability to combine individual technical
skills into a coherent assessment methodology. The learner must
interpret collected information, make informed decisions, and apply
multiple areas of knowledge throughout a broader engagement.

**Depth:** Advanced integrated practical application.

------------------------------------------------------------------------

# 2. How In-Depth Is the Learning Path?

A major strength of the CPTS curriculum is its emphasis on understanding
the underlying technology and vulnerability rather than simply
memorizing commands.

The learning experience combines several forms of instruction and
assessment:

  -----------------------------------------------------------------------
  Learning component                  Purpose
  ----------------------------------- -----------------------------------
  Theoretical instruction             Explains technologies,
                                      vulnerabilities, and underlying
                                      concepts.

  Technical demonstrations            Shows how tools and techniques are
                                      applied.

  Guided exercises                    Allows learners to apply concepts
                                      in controlled environments.

  Interactive targets                 Provides practical exposure to
                                      vulnerable systems.

  Knowledge checks                    Tests understanding of individual
                                      subjects.

  Skills assessments                  Requires independent application of
                                      the material.

  Enterprise capstone                 Combines multiple subject areas in
                                      a larger simulated assessment.
  -----------------------------------------------------------------------

The skills-assessment component is particularly important. Learners must
demonstrate their understanding through practical work rather than
relying exclusively on memorized material or automated tools.

## Qualitative Technical Coverage

The following table represents a qualitative description of the
curriculum's breadth and practical emphasis. These are not official HTB
proficiency ratings.

  Technical domain                  Curriculum coverage
  --------------------------------- ---------------------
  Penetration-testing methodology   Strong
  Network reconnaissance            Strong
  Network-service enumeration       Strong
  Linux security                    Strong
  Windows security                  Strong
  Active Directory                  Strong
  Web application security          Strong
  SQL injection                     Moderate to strong
  Authentication security           Strong
  Exploitation frameworks           Moderate
  Pivoting and tunneling            Strong
  Privilege escalation              Strong
  Enterprise network assessment     Strong
  Professional reporting            Strong

The curriculum is intended to develop practical penetration-testing
competency across interconnected disciplines. It should not be
interpreted as making a learner an expert in every individual security
specialty.

------------------------------------------------------------------------

# 3. Expected Skills and Competencies

After completing the curriculum and developing proficiency through its
practical exercises, a learner should have a foundation for performing
the following types of work.

## Infrastructure Security Assessment

-   Identify hosts and services within authorized network ranges.
-   Enumerate exposed infrastructure.
-   Identify potentially vulnerable services and configurations.
-   Investigate operating systems and network environments.
-   Evaluate security weaknesses across interconnected systems.

## Offensive Security Methodology

-   Understand and apply manual and automated testing methodologies.
-   Identify and validate security vulnerabilities.
-   Evaluate authentication and authorization weaknesses.
-   Understand exploitation frameworks and remote-access concepts.
-   Assess the impact of identified vulnerabilities.

## Windows and Enterprise Security

-   Understand Active Directory architecture.
-   Enumerate enterprise identity infrastructure.
-   Identify common domain-configuration weaknesses.
-   Assess Windows security configurations.
-   Understand privilege boundaries and enterprise network exposure.

## Web Application Security

-   Analyze HTTP communications.
-   Assess application authentication and authorization.
-   Identify common web application vulnerabilities.
-   Understand database-related security weaknesses.
-   Evaluate insecure application functionality and input handling.

## Post-Exploitation Assessment

-   Assess Linux and Windows configurations.
-   Identify privilege-escalation opportunities.
-   Understand network segmentation and pivoting.
-   Evaluate the broader implications of an initial system compromise.

## Professional Penetration Testing

-   Maintain organized technical notes.
-   Preserve supporting evidence.
-   Document vulnerabilities and their impact.
-   Assess risk and prioritize findings.
-   Produce professional reports.
-   Communicate remediation recommendations.

------------------------------------------------------------------------

# 4. What Distinguishes CPTS from a Tool-Focused Course?

The most significant distinction is the expectation that learners
understand the complete assessment process.

Knowing how to operate Nmap, Burp Suite, Metasploit, or other security
tools is only one component of penetration testing.

The curriculum emphasizes the ability to:

1.  Understand the environment being assessed.
2.  Determine what information needs to be collected.
3.  Interpret enumeration results.
4.  Recognize potential security weaknesses.
5.  Independently investigate and validate findings.
6.  Understand how individual weaknesses can affect larger systems.
7.  Document technical evidence.
8.  Communicate risk and remediation.

This methodology-oriented approach makes the curriculum particularly
relevant to offensive security, infrastructure penetration testing, and
internal security assessment.

------------------------------------------------------------------------

# 5. CPTS Certification Examination

Completing the 28-module learning path and earning the CPTS
certification are separate milestones.

The certification examination is practical rather than multiple-choice
based. HTB describes it as requiring candidates to conduct external,
internal, and web penetration testing against a realistic enterprise
environment containing Active Directory infrastructure.

Candidates must demonstrate the ability to identify vulnerabilities,
achieve assessment objectives, and produce a professional
penetration-testing report.

The examination therefore evaluates both technical execution and the
ability to communicate security findings professionally.

**Certification objective:** HTB Certified Penetration Testing
Specialist (CPTS).

**Current status:** In Progress. The certification will only be
represented as earned after successfully passing the official
examination.

------------------------------------------------------------------------

# 6. Professional Development Objective

The CPTS learning path represents a significant component of my
continued development toward offensive security and penetration testing.

My objective is to develop beyond familiarity with individual security
tools and build the ability to independently conduct methodical,
technically sound security assessments.

The emphasis is on:

-   Practical vulnerability validation.
-   Understanding underlying technologies and security weaknesses.
-   Developing repeatable assessment methodologies.
-   Improving independent technical investigation and troubleshooting.
-   Understanding enterprise Windows and Active Directory environments.
-   Evaluating application and infrastructure security.
-   Translating technical findings into actionable security
    improvements.

The intended outcome is a stronger practical foundation for
penetration-testing work, with an emphasis on disciplined methodology,
technical understanding, and professional reporting.

------------------------------------------------------------------------

# 7. Official References

The following official HTB resources provide additional information
about the learning path, certification, and Academy curriculum:

-   [HTB Academy --- Penetration Tester Job-Role
    Path](https://academy.hackthebox.com/catalogue/paths)
-   [HTB Certified Penetration Testing Specialist --- Certification
    Information](https://academy.hackthebox.com/preview/certifications/htb-certified-penetration-testing-specialist)
-   [HTB Academy --- Learning Paths and
    Modules](https://academy.hackthebox.com/catalogue)
-   [HTB Academy Help Center](https://help.hackthebox.com/)

*Curriculum descriptions and published estimates may change as HTB
updates its Academy content. Refer to the official HTB pages for the
latest requirements and examination details.*

------------------------------------------------------------------------

## Current Progress

**HTB CPTS --- In Progress**

Working through the Penetration Tester Job-Role Path with the objective
of developing practical offensive-security competency and ultimately
obtaining the Certified Penetration Testing Specialist certification.
