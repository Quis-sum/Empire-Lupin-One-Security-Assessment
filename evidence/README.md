# Evidence Index

I included the screenshots listed below in my **Empire: LupinOne — Security Assessment Findings Report**. This index maps each evidence item to the relevant report pages and findings.

| Evidence ID | Evidence | Report page(s) | Related finding or stage |
|---|---|---:|---|
| E01 | [Nmap service enumeration](reconnaissance/Nmap-service-enumeration.png) | 11 | Reconnaissance; LUP-07 |
| E02 | [Public `robots.txt` entry and disclosed path](web-enumeration/robots.txt.png) | 12 | LUP-01 |
| E03 | [Retrieval and decoding of the hidden file](web-enumeration/hidden-file-discovery.png) | 14 | LUP-02 |
| E04 | [Successful SSH authentication as `icex64`](initial-access/ssh-access.png) | 16 | LUP-03; initial access |
| E05 | [`sudo -l` permission to execute `heist.py` as `arsene`](privilege-escalation/sudo-delegation.png) | 17 | LUP-04 |
| E06 | [Shell transition from `icex64` to `arsene`](privilege-escalation/arsene-access.png) | 20 | LUP-04 and LUP-05 |
| E07 | [`pip` execution and confirmation of root access](privilege-escalation/root-access.png) | 22 | LUP-06 |

The [formal report](../report/README.md) contains the screenshots alongside the corresponding finding descriptions. My [Medium walkthrough](https://medium.com/@Eth3r34l/how-small-misconfigurations-chained-to-root-on-empire-lupinone-457449b44394) explains the steps and observations in sequence.
