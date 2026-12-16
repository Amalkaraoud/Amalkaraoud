# Amal Karaoud

<img src="assets/logo-fss.png" alt="Logo de la Faculté des Sciences de Sfax" width="88" align="right">

Master's student in systems, networks and cloud computing at the Faculty of Sciences of Sfax, Tunisia.
Bachelor's degree in computer systems engineering (networks and systems), with highest honours.

I am looking for SOC analyst, CTI analyst and detection engineering opportunities, and building
toward network, system and cloud security engineering.

## Featured work

### [ONYX CTI](https://github.com/Amalkaraoud/onyx-cti): why should an analyst trust this indicator?

Final-year project at I. R. S. Technology, co-developed with Mahdi Ghozzi and reworked since.
It scores indicators from source corroboration and time decay, shows each factor of the score,
suggests ATT&CK techniques from report text with SciBERT (integrated and evaluated, not trained by us),
and exports STIX 2.1, TAXII, Sigma and YARA.
**[Live demo](https://amalkaraoud.github.io/onyx-cti/)** ·
[How the score works](https://github.com/Amalkaraoud/onyx-cti#readme) ·
[SciBERT: measures and limits](https://github.com/Amalkaraoud/onyx-cti/blob/main/docs/scibert.md)

### [RuleGate](https://github.com/Amalkaraoud/Rulegate): does this rule change stop detecting an attack?

A personal research prototype: a pull-request gate for Sigma rules. It replays pinned attack
recordings and benign events against the old and new rule, and answers PASS, FAIL, ERROR or
INCONCLUSIVE. Current scope: LSASS process access in Windows Sysmon (T1003.001), public data only.
[Architecture](https://github.com/Amalkaraoud/Rulegate/blob/main/docs/ARCHITECTURE.md)

### [Snowflake credential-theft lab](https://github.com/Amalkaraoud/snowflake-securite-reseaux): detecting and preventing the 2024 campaign

Network security course project with Mahdi Ghozzi. Detection logic over login and query logs,
access controls (MFA, network policy) and an [interactive replay](https://amalkaraoud.github.io/snowflake-securite-reseaux/).
All data is synthetic: it does not measure detection on a real account. (Report in French.)

## Skills, with where to check them

| Area | Tools and methods | Evidence |
|---|---|---|
| Detection | Sigma, pySigma, YARA rule generation, ATT&CK mapping | RuleGate, ONYX |
| Threat intelligence | OSINT pipelines, indicator scoring, STIX 2.1, TAXII | ONYX |
| Engineering | Python, FastAPI, SQL, Docker, GitHub Actions | ONYX, RuleGate |
| Services and containers | Docker Compose with non-root API, Spring Cloud, gRPC | ONYX, Microservices labs |
| Cloud data security | Log analysis, MFA and network policies (lab) | Snowflake lab |

Also used in coursework and labs: Linux, TCP/IP, Active Directory, pfSense, Wireshark, Bash.

## Other work

- **Embedded security, in simulation (ESP32):** [CAIRN](https://github.com/Amalkaraoud/Cairn-repo), tamper-evident sensor logs ·
  [TACET](https://github.com/Amalkaraoud/tacet), duress-aware authorization ·
  [SentinelRack](https://github.com/Amalkaraoud/SentinelRack), telecom equipment-room monitoring.
- **Coursework:** [Microservices architecture](https://github.com/Amalkaraoud/Architecture-Microservices), seven labs from
  dependency injection to service discovery, gRPC and MCP.
