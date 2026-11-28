# Attack Path Summary

I summarise the attack path I demonstrated during the Empire: LupinOne assessment here. My [Medium walkthrough](https://medium.com/@Eth3r34l/how-small-misconfigurations-chained-to-root-on-empire-lupinone-457449b44394) explains the commands, observations and troubleshooting in detail. The [formal findings report](../report/README.md) documents each finding and its remediation.

> **Environment:** I assessed the lab host recorded as `192.168.10.114` on the local lab subnet. The machine uses DHCP, so another deployment may receive a different address.

## Attack path

```text
Unauthenticated attacker on the lab network
                  |
                  v
        HTTP service on TCP/80
                  |
                  v
       robots.txt disclosed /~myfiles
                  |
                  v
      Web content discovery identified /~secret
                  |
                  v
  .mysecret.txt retrieved from the web server
                  |
                  v
    Base58 decoding revealed an encrypted SSH key
                  |
                  v
 ssh2john + John the Ripper recovered the key passphrase
                  |
                  v
             SSH as icex64
                  |
                  v
  sudo -l: icex64 may run heist.py as arsene
                  |
                  v
      heist.py imports the webbrowser module
                  |
                  v
 /usr/lib/python3.9/webbrowser.py is world-writable
                  |
                  v
  Modified module executes when heist.py is run as arsene
                  |
                  v
             Shell as arsene
                  |
                  v
       sudo -l: arsene may run pip as root
                  |
                  v
  pip installation executes package setup code as root
                  |
                  v
             Root-level access
```

## Stage-by-stage summary

### 1. Reconnaissance and web enumeration

I identified SSH on TCP/22 and HTTP on TCP/80 through host and service enumeration. I reviewed the HTTP service manually and with Nikto. The `robots.txt` file disclosed `/~myfiles`; further investigation of user-style paths and content discovery led me to `/~secret`.

**Related finding:** LUP-01 (Informational observation).

**Report evidence:** Pages 11–13.

### 2. Exposed SSH key and initial access

I found that `/~secret/.mysecret.txt` was accessible through the web server. Its contents were Base58-encoded; decoding revealed an encrypted SSH private key. I converted the key to a John-compatible format with `ssh2john` and used John the Ripper with the `fasttrack` wordlist to recover the weak passphrase. I then used the key to authenticate over SSH as `icex64`.

**Related findings:** LUP-02 (exposed private key) and LUP-03 (weak passphrase).

**Report evidence:** Pages 13–16.

### 3. Privilege escalation from `icex64` to `arsene`

My `sudo -l` enumeration showed that `icex64` could execute `/usr/bin/python3.9 /home/arsene/heist.py` as `arsene` without a password. The script imported Python's `webbrowser` standard-library module. Although `heist.py` itself was not writable by `icex64`, `/usr/lib/python3.9/webbrowser.py` was world-writable. Modifying that imported module caused code to execute in the context of `arsene` when I ran the permitted script.

**Related findings:** LUP-04 (passwordless delegated `sudo`, Informational) and LUP-05 (world-writable Python system module, Medium).

**Report evidence:** Pages 16–20.

### 4. Privilege escalation from `arsene` to root

Further `sudo -l` enumeration showed that `arsene` could run `pip` as root without a password. Because package installation can execute Python package setup code, I used the permitted `pip` command to execute code with root privileges. I confirmed the resulting root identity.

**Related finding:** LUP-06 (High).

**Report evidence:** Pages 21–22.

## Result

I obtained root-level access by chaining multiple weaknesses. The formal report assesses the findings individually and documents their combined exploitation path.

## Further reading

- [Full Medium walkthrough](https://medium.com/@Eth3r34l/how-small-misconfigurations-chained-to-root-on-empire-lupinone-457449b44394)
- [Findings summary](findings-summary.md)
- [Formal penetration test report](../report/README.md)
