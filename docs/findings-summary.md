# Findings Summary

I documented seven findings and observations during my Empire: LupinOne assessment. Below, I summarise their classifications and the main remediation direction for each. I provide the complete descriptions, evidence, CVSS vectors, impact analysis, recommendations and validation steps in the [formal report](../report/README.md).

## Severity overview

| Severity | Count |
|---|---:|
| Critical | 0 |
| High | 1 |
| Medium | 3 |
| Low | 0 |
| Informational | 3 |
| **Total** | **7** |

## Findings register

| ID | Finding | Severity | CVSS v4.0 score | Main remediation direction |
|---|---|---|---:|---|
| LUP-01 | Public `robots.txt` and user-style paths assisted enumeration | Informational | N/A | Do not rely on `robots.txt` to protect paths; enforce access controls and review exposed web content. |
| LUP-02 | SSH private key exposed via a web-accessible hidden file | Medium | 6.9 | Remove sensitive files from the web root, treat the key as compromised, rotate it and restrict dotfile access. |
| LUP-03 | Weak SSH private-key passphrase | Medium | 6.9 | Replace the compromised key, remove its public key from `authorized_keys`, and use a long, unique passphrase. |
| LUP-04 | Unsafe passwordless `sudo` delegation from `icex64` to `arsene` | Informational | N/A | Review delegated `sudo` rules and ensure privileged scripts and all imported dependencies are protected. |
| LUP-05 | World-writable Python system module | Medium | 4.8 | Restore trusted ownership and restrictive permissions; verify or reinstall the affected Python package. |
| LUP-06 | Passwordless `sudo` execution of `pip` as root | High | 8.5 | Remove the rule permitting `pip` to run as root and use a controlled package-installation process. |
| LUP-07 | Limited external attack surface | Informational | N/A | Keep unnecessary services disabled and regularly review exposed services and web content. |

## Findings in context

- **LUP-01:** I recorded how a publicly accessible `robots.txt` entry helped guide enumeration. I classified this observation as Informational.
- **LUP-02 and LUP-03:** I documented two related but distinct weaknesses: exposure of an encrypted private key and the weakness of the passphrase protecting it.
- **LUP-04:** I documented the passwordless delegated execution permission that allowed `icex64` to run `heist.py` as `arsene`. I documented the writable imported module separately under LUP-05.
- **LUP-05:** I identified the world-writable Python standard-library module that enabled code execution in the `arsene` context.
- **LUP-06:** I identified the permission that allowed `arsene` to execute `pip` as root, resulting in root-level code execution.
- **LUP-07:** I recorded the limited set of services exposed by the target during enumeration. I classified this as a positive Informational observation, not an exploitable vulnerability.

The demonstrated attack path combined web content exposure, offline recovery of an SSH key passphrase, unsafe delegated `sudo` execution, a world-writable Python module and root execution of `pip`. The chain resulted in root-level access to the target. See the [attack-path summary](attack-path.md) and my [Medium walkthrough](https://medium.com/@Eth3r34l/how-small-misconfigurations-chained-to-root-on-empire-lupinone-457449b44394).
