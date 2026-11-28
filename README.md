# Empire: LupinOne — Linux Penetration Test

I conducted this penetration test against **Empire: LupinOne**, an intentionally vulnerable Linux virtual machine distributed through VulnHub. I use this repository to bring together my client-style findings report, a concise technical summary, the demonstrated attack path, an evidence index, and links to my detailed walkthrough.

> **Lab assessment:** I performed this work against an intentionally vulnerable virtual machine in a controlled lab environment. The techniques and findings documented here relate only to that authorised lab assessment.

## Project links

| Resource | Description |
|---|---|
| [Penetration test report](report/README.md) | Formal findings report, including scope, methodology, technical findings, evidence, impact and remediation recommendations |
| [Medium walkthrough](https://medium.com/@Eth3r34l/how-small-misconfigurations-chained-to-root-on-empire-lupinone-457449b44394) | My detailed, phase-by-phase explanation of reconnaissance, enumeration and exploitation |
| [Findings summary](docs/findings-summary.md) | The seven findings and observations, their severity and remediation direction |
| [Attack path](docs/attack-path.md) | A concise account of how I progressed from unauthenticated access to root |
| [Methodology and scope](docs/methodology.md) | My lab environment, assessment approach, tools, scope and exclusions |
| [Evidence index](evidence/README.md) | A page-by-page index of the screenshots included in the PDF report |
| [References](references/README.md) | VulnHub machine attribution, the Medium walkthrough and technical references |

## Assessment at a glance

| Property | Details |
|---|---|
| Target | Empire: LupinOne |
| Platform | VulnHub |
| Machine authors | icex64 and Empire Cybersecurity |
| Published difficulty | Medium |
| Operating system | Linux |
| Assessment type | Internal lab penetration test |
| Target IP recorded during the assessment | `192.168.10.114` |
| Network context | Local lab subnet |
| Discovered services | TCP/22 (SSH) and TCP/80 (HTTP) |
| SSH service identified | OpenSSH 8.4p1 Debian 5 |
| HTTP service identified | Apache httpd 2.4.48 (Debian) |
| Assessment period | June–July 2026 |
| Report version | 1.0 |
| Outcome | Successful progression from unauthenticated web access to root-level access on the target |

I recorded `192.168.10.114` as the target address during my assessment. The machine uses DHCP, so another deployment may receive a different address.

## Assessment objectives

I set out to:

- Identify the target and enumerate exposed network services.
- Review the HTTP service and discover accessible directories and files.
- Investigate exposed credential material and assess SSH authentication.
- Enumerate local privileges and file permissions after obtaining access.
- Validate the impact of the identified privilege-escalation weaknesses.
- Document the findings and provide remediation and validation guidance.

## Summary of results

I documented **seven findings and observations**:

| ID | Finding | Severity |
|---|---|---|
| LUP-01 | Public `robots.txt` and user-style paths assisted enumeration | Informational |
| LUP-02 | SSH private key exposed via a web-accessible hidden file | Medium |
| LUP-03 | Weak SSH private-key passphrase | Medium |
| LUP-04 | Unsafe passwordless `sudo` delegation from `icex64` to `arsene` | Informational |
| LUP-05 | World-writable Python system module | Medium |
| LUP-06 | Passwordless `sudo` execution of `pip` as root | High |
| LUP-07 | Limited external attack surface | Informational |

The [findings summary](docs/findings-summary.md) provides the severity, individual CVSS-B scores where assigned, and the main remediation direction for each item. The PDF report contains the full descriptions, vectors, evidence and recommendations.

## Attack path in brief

```text
Unauthenticated access to the lab HTTP service
                    |
                    v
        robots.txt / web enumeration
                    |
                    v
     Hidden, web-accessible encoded file
                    |
                    v
       Encrypted SSH private key recovered
                    |
                    v
      Offline cracking of the key passphrase
                    |
                    v
             SSH as icex64
                    |
                    v
      Passwordless sudo delegation to arsene
                    |
                    v
      World-writable Python webbrowser module
                    |
                    v
              Shell as arsene
                    |
                    v
        Passwordless pip execution as root
                    |
                    v
             Root-level access
```

I documented the full sequence in the [Medium walkthrough](https://medium.com/@Eth3r34l/how-small-misconfigurations-chained-to-root-on-empire-lupinone-457449b44394). The [attack-path summary](docs/attack-path.md) provides a shorter technical overview.

## Tools used

| Activity | Tools |
|---|---|
| Host discovery and service enumeration | Netdiscover, Nmap |
| Web review and enumeration | Browser, Nikto, Gobuster |
| File retrieval and encoding analysis | `wget`, CyberChef, encoding identifier |
| SSH key analysis | `ssh2john`, John the Ripper |
| Linux and privilege enumeration | `sudo`, `ls`, Python 3, shell utilities |
| Privilege-escalation reference | GTFOBins (for the `pip` sudo technique) |

I used or documented these tools and utilities during the assessment; the report and walkthrough describe where I applied them.

## Repository contents

```text
empire-lupinone-pentest/
├── README.md
├── report/
│   ├── README.md
│   └── Empire Lupin Machine Security Assessment Report.pdf
├── evidence/
│    ├── README.md
│    ├── reconnaissance/
│    │   └── nmap-service-enumeration.png
│    ├── web-enumeration/
│    │   ├── robots-txt.png
│    │   └── hidden-file-discovery.png
│    ├── initial-access/
│    │   └── ssh-access.png
│    └── privilege-escalation/
│        ├── sudo-delegation.png
│        ├── arsene-access.png
│        └── root-access.png
├── docs/
│   ├── findings-summary.md
│   ├── attack-path.md
│   └── methodology.md
├── references/
│   └── README.md
└── .gitignore
```

I included the assessment screenshots in the PDF report. `evidence/README.md` indexes them by report page, so the repository does not duplicate the full set of images.

## Scope and limitations

I limited this assessment to the Empire: LupinOne virtual machine on the local lab subnet. I performed host discovery, port and service enumeration, web content discovery, credential discovery, SSH authentication testing, local privilege-escalation testing, `sudo` review and file-permission review.

I did not perform denial-of-service testing, social engineering, phishing, persistence beyond the lab demonstration, lateral movement to unrelated systems, testing outside the assigned machine, or destructive actions beyond controlled proof-of-concept activity.

I conducted this work against an intentionally vulnerable lab machine, not a production client environment. I documented remediation recommendations and validation steps, but did not perform remediation or a subsequent retest as part of this assessment.

## Attribution

The vulnerable machine is **Empire: LupinOne**, created by **icex64 and Empire Cybersecurity** and distributed through [VulnHub](https://www.vulnhub.com/entry/empire-lupinone,750/). I conducted an independent lab assessment; this project is not an official report from the machine authors or VulnHub.

## Author

[Quis-sum](https://github.com/Quis-sum) — cybersecurity and penetration testing portfolio project.
