# Assessment Methodology and Scope

I conducted this assessment against the Empire: LupinOne virtual machine in a local lab environment. I summarize the environment, methodology, scope and limitations below, and provide the detailed findings and supporting evidence in the [formal report](../report/README.md).

## Assessment context

| Item | Recorded detail |
|---|---|
| Target | Empire: LupinOne |
| Platform | VulnHub |
| Target IP recorded during the assessment | `192.168.10.114` |
| Network | Local lab subnet |
| Attacker environment | Parrot OS running in the VirtualBox lab described in my Medium walkthrough |
| Assessment type | Internal lab penetration test |
| Starting credentials | No valid credentials were provided at the start of the assessment |
| Report version | 1.0 |
| Assessment period | June–July 2026 |

The target IP was visible at the machine's login screen. I also explored and documented host-discovery techniques for completeness. My attacker machine and the target were connected to the same local lab network.

## Methodology

I followed these stages:

1. **Initial checks and host discovery** — reviewed the target's initial state and identified the host on the local lab subnet.
2. **Service enumeration** — used Nmap to identify exposed ports and service information.
3. **Web enumeration** — manually reviewed the HTTP service, inspected `robots.txt`, used Nikto and performed content discovery with Gobuster.
4. **Sensitive-file discovery and analysis** — retrieved the discovered file, identified Base58 encoding and decoded it to recover encrypted SSH private-key material.
5. **Credential and key analysis** — converted the private key to a John-compatible format with `ssh2john` and attempted offline passphrase recovery using John the Ripper and the `fasttrack` wordlist.
6. **Initial access validation** — used the recovered key to authenticate to SSH as `icex64`.
7. **Local privilege enumeration** — reviewed `sudo` permissions, relevant scripts, imported modules and file permissions.
8. **Privilege-escalation validation** — demonstrated execution as `arsene` through the delegated script and writable Python module, then demonstrated root execution through the permitted `pip` command.
9. **Reporting** — documented evidence, impact, severity, recommendations and suggested remediation-validation steps.

## Tools used

| Phase | Tools and utilities |
|---|---|
| Host discovery | Netdiscover, Nmap |
| Service enumeration | Nmap |
| Web review | Browser, Nikto |
| Content discovery | Gobuster |
| File retrieval | `wget` |
| Encoding analysis | CyberChef, encoding identifier |
| SSH key conversion and analysis | `ssh2john` |
| Passphrase recovery | John the Ripper, `fasttrack` wordlist |
| Local enumeration | `sudo`, `ls`, Python 3, shell utilities |
| Privilege escalation | Python module modification, `pip` execution through `sudo` |
| Technique reference | GTFOBins |

## Scope

I assessed the Empire: LupinOne machine on the local lab subnet. The work covered:

- Port scanning and service enumeration.
- Web content discovery.
- Credential discovery and SSH authentication testing.
- Local privilege-escalation testing.
- `sudo` permission review.
- File-permission review.

## Exclusions

I did not perform the following activities as part of this assessment:

- Denial-of-service testing.
- Social engineering or phishing.
- Persistence beyond the lab demonstration.
- Lateral movement to unrelated systems.
- Testing outside the assigned lab machine.
- Destructive actions beyond controlled proof-of-concept activity.

## Allowances and limitations

- My attacker machine had access to the same local lab network as the target.
- I had no valid credentials at the beginning of the assessment.
- The target IP was visible when the VM was started, although I also explored and documented host-discovery techniques.
- I was not provided with source code, network diagrams, administrator credentials or internal documentation before testing.
- I assessed an intentionally vulnerable lab machine; this was not a production-system assessment.
- I did not perform remediation or a subsequent retest. I documented remediation recommendations and suggested validation steps for a subsequent remediation cycle.

## Reproduction notes

The target uses DHCP, so another deployment may not receive `192.168.10.114`. I used that address only for the recorded run; a different deployment will need to use its own assigned address when reproducing the commands. I conducted this assessment on a local lab network, not on a production or untrusted network.

My [Medium walkthrough](https://medium.com/@Eth3r34l/how-small-misconfigurations-chained-to-root-on-empire-lupinone-457449b44394) contains the step-by-step commands, observations, screenshots and troubleshooting notes.
