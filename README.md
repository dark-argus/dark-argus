<div align="center">

<img src="https://raw.githubusercontent.com/dark-argus/dark-argus.github.io/main/public/favicon.svg" width="72" alt="dark-argus eye" />

# Mohammad Sheeban · `dark-argus`

**Offensive security researcher. I find it, then I write it down.**

Source-code review · Web exploitation · Active Directory attack chains · CTF crypto

[![Blog](https://img.shields.io/badge/blog-dark--argus.github.io-FF5A1F?style=flat-square&logo=hackthebox&logoColor=white)](https://dark-argus.github.io)
[![X](https://img.shields.io/badge/@0xdark__argus-000000?style=flat-square&logo=x&logoColor=white)](https://twitter.com/0xdark_argus)
[![LinkedIn](https://img.shields.io/badge/Mohammad_Sheeban-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohammad-sheeban)

</div>

```console
$ whoami
mohammad sheeban: offensive security researcher, india

$ cat focus.txt
white-box source review → Docker-verified PoC → coordinated disclosure
labs, CTFs and authorized targets only. anything real goes to the vendor first.
```

---

## 🏴 Disclosures

| ID | Project | Bug | Severity |
|---|---|---|---|
| [**CVE-2026-149254**](https://github.com/DSpace/DSpace/security/advisories/GHSA-5xvx-grf4-4p7w) | DSpace | Bitstream-name path traversal in item export → arbitrary file write → root RCE via Spring XML gadget | 7.6 High |
| [apache/beam#41923](https://github.com/apache/beam/pull/41923) | Apache Beam | ElasticsearchIO `_bulk` request injection through document content | CVE pending |

Full write-ups: **[dark-argus.github.io/research](https://dark-argus.github.io/research/)**

---

## 🧰 Skills

### Vulnerability research & source-code review
- Tracing user input from **source to sink** across Java/Spring, Go, Python and Perl codebases
- Path traversal, arbitrary file write, injection (SQL, command, request/protocol), XXE, SSRF, broken access control, CSRF
- Turning a primitive into impact: file write → config gadget → RCE
- Every claim validated against unmodified code in a **Docker lab** before it's reported
- Coordinated disclosure: GHSA process, CVE requests, vendor-ready reports with `file:line` evidence

### Active Directory & internal networks
- Null sessions, SMB and LDAP enumeration, password reuse
- Kerberoasting, pass-the-hash, DCSync, PrintNightmare (CVE-2021-34527), UAC bypass
- Lateral movement and C2 operations (Sliver), including taking over someone else's implant
- Attack-path mapping with BloodHound

### Web exploitation
- Authentication and authorization flaws, IDOR, business logic
- Server-side injection classes and SSRF
- Burp-driven manual testing, working through PortSwigger Web Security Academy

### CTF
- Crypto: lattice reduction (LLL), knapsack and subset-sum, Merkle–Hellman
- Recent: **CSAW CTF 2026 Quals**, HTB Mini Pro Labs, HackSmarterLabs

---

## 🛠️ Toolbox

![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white)
![Kali / Exegol](https://img.shields.io/badge/Exegol-1E1E1E?style=flat-square&logo=kalilinux&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-0E83CD?style=flat-square)
![NetExec](https://img.shields.io/badge/NetExec-2E2E2E?style=flat-square)
![Impacket](https://img.shields.io/badge/Impacket-2E2E2E?style=flat-square)
![BloodHound](https://img.shields.io/badge/BloodHound-A00000?style=flat-square)
![Rubeus](https://img.shields.io/badge/Rubeus-2E2E2E?style=flat-square)
![Mimikatz](https://img.shields.io/badge/Mimikatz-2E2E2E?style=flat-square)
![Sliver](https://img.shields.io/badge/Sliver_C2-2E2E2E?style=flat-square)
![Hashcat](https://img.shields.io/badge/Hashcat-2E2E2E?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)

---

## 📓 Latest from the notebook

- [CVE-2026-149254: DSpace path traversal to root RCE via bitstream name](https://dark-argus.github.io/research/cve-2026-149254/)
- [Secret Treaties: a knapsack that forgot to be hard](https://dark-argus.github.io/writeups/secret-treaties/) · CSAW CTF 2026 Quals
- [Puppet: I moved into a stranger's C2 and took the whole domain](https://dark-argus.github.io/writeups/puppet/) · HTB Mini Pro Labs
- [MartiniAD: null session to Domain Admin](https://dark-argus.github.io/writeups/martiniad/) · HackSmarterLabs

<div align="center"><sub>A hundred eyes. One way in.</sub></div>
