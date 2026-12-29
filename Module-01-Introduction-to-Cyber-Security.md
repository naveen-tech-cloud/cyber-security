# Module 1: Introduction to Cyber Security

## Course overview
- 23 modules, about **70% practical, 30% theory**
- **Foundation:** Intro, Linux, Networking, Cryptography, Compliance, Network Security, AD basics, Vulnerability Management
- **Red Team 1:** Network and AD pentesting, Bash/Python scripting, Social Engineering, Wi-Fi security
- **Red Team 2:** Web pentesting (Web Fundamentals to Bug Bounty), Mobile, IoT, Cloud
- **Blue Team:** Threat Intelligence, SOC, up to Enterprise Security Concepts

---

## 1. What is Cyber Security?
- **Cyber:** the digital world (computers, networks, devices)
- **Security:** keeping things safe from attacks
- **Cyber security:** protecting networks, devices and data from attackers
- Examples: screen lock, antivirus, strong passwords, 2FA, firewall

**Cyber attack:** unauthorized attempt to access, steal, misuse or damage systems or data.
Motives: money, blackmail, damaging reputation, revenge.

### Why it matters
- Badly configured devices are easy to hack.
- **Case study, AIIMS Delhi (23 Nov 2022):** ransomware encrypted hospital data (about 1.3 TB). A ₹200 crore demand was widely reported, but Delhi Police denied that any ransom demand was made.
- **Ransomware:** encrypts data and demands money for the key. Paying does not guarantee recovery.
- **Honey trap:** victim is lured into a compromising situation (for example a video call), recorded, then blackmailed repeatedly.

## 2. Social Engineering
Manipulating people (using human psychology) to steal money or information. Security tools alone cannot stop it; people need awareness.

- **Shoulder surfing:** watching someone type a password or PIN
- **Phishing:** fake messages or links that steal credentials
- **Example:** a caller posing as a friend of friends offered cheap gold, took ₹2 lakh cash and escaped. Cash avoids the account freeze and tracing that digital payments allow.

**Prevention is better than cure:** money lost to cyber fraud is often hard to recover. Report quickly (India: call **1930** or use cybercrime.gov.in).

## 3. Cyber Security Domains

| Domain | What it does |
|---|---|
| Security Architecture | Overall security design of the organisation |
| Network Security | Protects the network (Firewall, IDS, IPS) |
| Information Security | Protects information (CIA) |
| Cloud Security | Finds and fixes cloud weaknesses |
| Application Security | Secures apps from development to running (includes web security, bug bounty) |
| Physical / Endpoint Security | Protects devices and server rooms (guards, biometrics, CCTV) |
| Threat Intelligence | Collects information about threats to prepare defences |
| Security Operations (SOC) | Monitors, detects and responds to attacks |
| Compliance & Governance | Ensures rules and standards are followed |
| Risk Assessment | Identifies risks, using methods such as VAPT |
| User Education | Trains users to recognise attacks |

- **Bug bounty:** reward for responsibly reporting a bug in a program that permits testing.
- **SOC depends on logs** (what, when, how). No logs means no investigation.
- **Internal threat:** someone who already has access. **External threat:** an outsider.
- **HIPAA:** health data (US law). **PCI DSS:** card payment data.
- **Audit:** checks whether rules are actually followed.
- **VA:** finds weaknesses. **PT:** tests whether they can be exploited.
- **SCADA:** remote monitoring and control of industrial machines.

### Password safety
- Use a different password for every account; a password manager helps.
- Never share passwords. Banks do not call asking for them.

## 4. Key Terms

| Term | Meaning | House example |
|---|---|---|
| Asset | Anything of value | House with jewellery and cash |
| Vulnerability | Weakness or loophole | Glass window |
| Threat | Anything that can cause damage | Robber |
| Risk | Possible loss when a threat exploits a vulnerability | Losing cash and jewellery |

**Technical example:** system with sensitive data (asset), running unsupported Windows 7 (vulnerability), hacker (threat), data loss (risk).

**Types of threat**
- **Natural:** flood damages the server room
- **Unintentional:** employee installs a mod APK without knowing it is malware
- **Intentional:** employee installs malware for money

## 5. Elements of Information Security

| Element | Meaning | How / Example |
|---|---|---|
| **Confidentiality** | Only authorized people can access data | Authentication, encryption |
| **Integrity** | Data is not changed without authorization | Hashing |
| **Availability** | Services work whenever users need them | Monitoring, backups, redundant servers |
| **Authentication** | Verifying identity before giving access | PIN, biometrics, face |
| **Non-repudiation** | A person cannot deny what they did | Digital signatures, logs, CCTV |

> **Interview tip:** be ready to explain **CIA** (Confidentiality, Integrity, Availability) with examples.

### Hashing
- Converts data into a fixed-length string. It is one-way.
- Same data gives the same hash; changed data gives a different hash.
- Algorithms: MD5, SHA-1, SHA-256 (MD5 and SHA-1 are weak for security use).
- Tool: **CyberChef**
- **File check:** compare the downloaded file's SHA-256 with the value on the official site. A mismatch means it is incomplete or changed.

## 6. Hacking vs Ethical Hacking
- **Hacking:** gaining access without permission.
- **Ethical hacking:** testing security **with written permission**, within legal rules.
- Tools and techniques are the same; permission and purpose differ.

**Ethical hacker's work:** get written permission, find vulnerabilities, test them, report, and the company fixes them.

**AI in ethical hacking:** helps automate tasks but does not replace skilled people. Understand every command before running it.
Tools mentioned: ShellGPT (paid API), TGPT (free terminal alternative), PentestGPT, FreedomGPT.

## 7. Types of Hackers

| Type | Description |
|---|---|
| Black hat | Uses skills for malicious purposes |
| White hat | Protects systems with permission |
| Grey hat | In between, for example testing without permission and then reporting |
| Script kiddie | Uses ready-made tools without understanding them or the consequences |
| Hacktivist | Hacks for a social or political cause (example: Anonymous) |
| State-sponsored | Hired by a government |

**Web defacement:** replacing a website's home page with the attacker's message or image.

**Warning:** never test a website you do not own or have permission to test, even with good intentions.

## 8. Vulnerability, Exploit, Payload
- **Vulnerability:** the weakness (glass window)
- **Exploit:** code or tool that takes advantage of it (hammer)
- **Payload:** code that does the intended action after exploitation (bag to carry the cash)

**Vulnerability + Exploit + Payload = possible remote control of the system**

## 9. Ethical Hacking Framework
1. **Reconnaissance** (footprinting): gather information about the target
2. **Vulnerability scanning:** find weaknesses
3. **Gaining access:** use an exploit
4. **Privilege escalation:** go from normal user to admin
5. **Maintaining access:** backdoor
6. **Clearing tracks:** remove logs

In authorized testing, follow the agreed scope and remove any backdoors afterwards.

---

## Lab setup (download before next class)
- [ ] Kali Linux, VirtualBox image (kali.org)
- [ ] Parrot Security Edition, AMD64 ISO, about 7.7 GB (parrotsec.org)
- [ ] Parrot Security Edition, OVA, about 11 GB
- [ ] Metasploitable 2 (SourceForge)

**Note:** Metasploitable 2 is deliberately vulnerable. Keep it on a Host-only or Internal network.

## Quick revision questions
1. What are asset, vulnerability, threat and risk?
2. Explain CIA with one example each.
3. Authentication vs non-repudiation?
4. VA vs PT?
5. Exploit vs payload?
6. Black, white and grey hat differences?
