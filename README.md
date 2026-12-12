<!--
  oh hey, you opened the raw file.
  that's the correct instinct. never trust the rendered version of anything.
  there are a few more of these hidden around. the first one was free:
  argus{v13w_s0urc3_1s_4_l1f3styl3}
-->

<div align="center">

<img src="https://raw.githubusercontent.com/dark-argus/dark-argus.github.io/main/public/favicon.svg" width="96" alt="an eye. it is looking at your input validation. it is not impressed." />

# hi, i'm sheeban

### i read other people's code so their attackers don't have to

<a href="https://dark-argus.github.io"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&duration=2800&pause=900&color=FF5A1F&center=true&vCenter=true&width=560&lines=finding+bugs+in+software+you+probably+use;turning+%22weird+filename%22+into+uid%3D0(root);writing+it+all+down+so+you+don't+have+to+suffer;still+waiting+on+a+reply+from+September" alt="typing animation of things i do, and one thing i am waiting on" /></a>

[![blog](https://img.shields.io/badge/read_the_blog-dark--argus.github.io-FF5A1F?style=for-the-badge&labelColor=0d1117)](https://dark-argus.github.io)
[![x](https://img.shields.io/badge/@0xdark__argus-0d1117?style=for-the-badge&logo=x&logoColor=white)](https://twitter.com/0xdark_argus)
[![linkedin](https://img.shields.io/badge/linkedin-0d1117?style=for-the-badge&logo=linkedin&logoColor=0A66C2)](https://www.linkedin.com/in/mohammad-sheeban)

</div>

<br>

```console
argus@ops:~$ whoami
offensive security researcher. india. runs on chai and stack traces.

argus@ops:~$ cat ./job_description.txt
1. read a few thousand lines of someone else's java
2. find the one line that trusts a user
3. ask that user what they're doing (it's me, i'm the user)
4. write a polite email to the maintainers
5. wait. wait some more. follow up. wait.

argus@ops:~$ sudo make me-a-sandwich
[sudo] password for argus:
nice try. this incident will be reported. to me. i'm the admin.
```

## things i broke (responsibly)

The good stuff. Each one comes with a vendor-approved fix and a writeup I'm unreasonably proud of.

| | what | where | how bad |
|:-:|---|---|---|
| 🪲 | [**CVE-2026-149254**](https://github.com/DSpace/DSpace/security/advisories/GHSA-5xvx-grf4-4p7w)<br><sub>a submitter uploads a file with a funny name. an admin clicks "export". the server is now mine. as root.</sub> | DSpace | `7.6 High` |
| 🪲 | [**ElasticsearchIO `_bulk` injection**](https://github.com/apache/beam/pull/41923)<br><sub>one newline in a document, and suddenly you're sending Elasticsearch instructions it never asked for</sub> | Apache Beam | `CVE pending` |

<sub>there are more. they're under embargo. i am physically incapable of telling you about them, which is honestly the hardest part of this job.</sub>

**Full writeups → [dark-argus.github.io/research](https://dark-argus.github.io/research/)**

## what i actually do all day

<table>
<tr>
<td width="50%" valign="top">

**🔍 source code review**

I start where user input enters and follow it until it hits something it shouldn't touch: a file path, a query, a shell, a deserializer.

- Java / Spring, Go, Python, Perl
- path traversal, file write, injection, XXE, SSRF, broken access control
- "this is a file write" → "this is RCE" (my favourite genre)
- nothing gets reported until it works in Docker against unmodified code. learned that one the hard way. ask me about the XXE that wasn't.

</td>
<td width="50%" valign="top">

**🏰 active directory**

Where "it's on the internal network, it's fine" goes to die.

- null session → Domain Admin, more than once
- kerberoasting, pass-the-hash, DCSync, PrintNightmare
- moved into someone else's Sliver C2 and redecorated
- BloodHound graphs I stare at like modern art

</td>
</tr>
<tr>
<td valign="top">

**🕸️ web**

- auth and access control bugs, IDOR, business logic
- server-side injection, SSRF
- currently grinding all of PortSwigger Academy in order, which is a cry for help disguised as a study plan

</td>
<td valign="top">

**🚩 ctf**

- 🏆 **H7CTF 2026: finalist.** made it out of quals and into the finals. didn't win. the scoreboard and i are no longer on speaking terms.
- CSAW CTF 2026 Quals: crypto. lattices, LLL, a knapsack that forgot to be hard
- HTB Mini Pro Labs, HackSmarterLabs

</td>
</tr>
</table>

## the toolbox

<p>
<img src="https://img.shields.io/badge/Exegol-0d1117?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNTAwIDE1MDAiPjxwYXRoIGZpbGw9IiM3MmJlZjQiIGQ9Ik03MDAuOTUsMzE0LjY3bC0xMC42NC05Ny4xM2MtMTI1LjQ0LDEzLjU4LTIzNy44OSw3MC40Ni0zMjIuMSwxNTUuNGw2OS4zOSw2OC43OWM2OC44NS02OS40NSwxNjAuNzgtMTE1Ljk0LDI2My4zNC0xMjcuMDVaIi8%2BPHBhdGggZmlsbD0iIzcyYmVmNCIgZD0iTTMzNC41NSw4OTMuMDNsLTkyLjM4LDMxLjljNDAuMzIsMTE2Ljc5LDExOS45LDIxNS4yNiwyMjIuOTYsMjc5LjY4bDUxLjcxLTgyLjkxYy04NC4yNy01Mi42Ni0xNDkuMzMtMTMzLjE3LTE4Mi4yOS0yMjguNjZaIi8%2BPHBhdGggZmlsbD0iIzcyYmVmNCIgZD0iTTMxMC42Niw3NTAuMDVjMC04Ni4yMiwyNC45My0xNjYuNiw2Ny45NC0yMzQuMzdsLTgyLjU1LTUyLjI5Yy01Mi42MSw4Mi44OS04My4xLDE4MS4yMS04My4xLDI4Ni42NiwwLDIwLjk4LDEuMjUsNDEuNjgsMy42LDYyLjAzbDk3LjA1LTExLjMxYy0xLjkyLTE2LjY0LTIuOTQtMzMuNTYtMi45NC01MC43MloiLz48cGF0aCBmaWxsPSIjNzJiZWY0IiBkPSJNMTEyOS4wNCwzNzIuOTRjLTg0LjIxLTg0Ljk0LTE5Ni42NS0xNDEuODEtMzIyLjEtMTU1LjRsLTEwLjY0LDk3LjEzYzEwMi41NiwxMS4xMSwxOTQuNSw1Ny42LDI2My4zNSwxMjcuMDVsNjkuMzktNjguNzlaIi8%2BPHBhdGggZmlsbD0iI2RmNGU0ZSIgZD0iTTEwODMuMjUsODY1LjU5YzguMjItMjMuOCwxMy45Ni00OC43NiwxNi45My03NC41NiwxLjU1LTEzLjQ1LDIuMzgtMjcuMTIsMi4zOC00MC45OSwwLTY5LjY3LTIwLjE1LTEzNC42NC01NC45MS0xODkuNC0xMy43My0yMS42Mi0yOS43My00MS42Ni00Ny42OC01OS43Ni01NS42NC01Ni4xMi0xMjkuOTMtOTMuNy0yMTIuODItMTAyLjY3LTEyLjY2LTEuMzctMjUuNTEtMi4xLTM4LjUzLTIuMXMtMjUuODcuNzItMzguNTMsMi4xYy04Mi44OCw4Ljk3LTE1Ny4xOCw0Ni41NS0yMTIuODIsMTAyLjY3LTE3Ljk1LDE4LjExLTMzLjk1LDM4LjE0LTQ3LjY4LDU5Ljc2LTM0Ljc2LDU0Ljc3LTU0LjkxLDExOS43My01NC45MSwxODkuNCwwLDEzLjg3LjgyLDI3LjU0LDIuMzcsNDAuOTksMi45OCwyNS44LDguNzIsNTAuNzUsMTYuOTQsNzQuNTYsMjYuNjQsNzcuMTcsNzkuMjIsMTQyLjIzLDE0Ny4zMiwxODQuNzlsOTEuODktMTQ3LjM0Yy0zNC42OS0yMS42OC02MS40Ni01NC44Mi03NS4wMy05NC4xNC00LjE5LTEyLjEzLTcuMTItMjQuODMtOC42NC0zNy45OC0uNzktNi44NS0xLjI0LTEzLjgxLTEuMjQtMjAuODgsMC0zNS41LDEwLjMtNjguNTcsMjguMDEtOTYuNDgsNi45OS0xMS4wMiwxNS4xMi0yMS4yNCwyNC4yNi0zMC40NiwyOC4zNS0yOC41OSw2Ni4xOS00Ny43MywxMDguNDItNTIuMyw2LjQ1LS43LDEyLjk5LTEuMDgsMTkuNjMtMS4wOHMxMy4xOC4zOCwxOS42MywxLjA4YzQyLjIzLDQuNTcsODAuMDgsMjMuNzEsMTA4LjQyLDUyLjMsOS4xNCw5LjIyLDE3LjI3LDE5LjQ1LDI0LjI2LDMwLjQ2LDE3LjcxLDI3LjksMjguMDEsNjAuOTgsMjguMDEsOTYuNDgsMCw3LjA3LS40NSwxNC4wMi0xLjI0LDIwLjg4LTEuNTIsMTMuMTQtNC40NSwyNS44NS04LjY0LDM3Ljk4LTEzLjU3LDM5LjMxLTQwLjM0LDcyLjQ1LTc1LjAzLDk0LjE0bDkxLjg5LDE0Ny4zNGM2OC4xLTQyLjU2LDEyMC42Ny0xMDcuNjIsMTQ3LjMyLTE4NC43OVoiLz48cGF0aCBmaWxsPSIjNzJiZWY0IiBkPSJNMTIwMS4yLDQ2My4zOWwtODIuNTUsNTIuMjljNDMuMDIsNjcuNzcsNjcuOTUsMTQ4LjE2LDY3Ljk1LDIzNC4zNywwLDE3LjE2LTEuMDIsMzQuMDctMi45NCw1MC43Mmw5Ny4wNSwxMS4zMWMyLjM1LTIwLjM2LDMuNi00MS4wNSwzLjYtNjIuMDMsMC0xMDUuNDUtMzAuNDktMjAzLjc3LTgzLjEtMjg2LjY2WiIvPjxwYXRoIGZpbGw9IiM3MmJlZjQiIGQ9Ik05ODAuNDEsMTEyMS42OWw1MS43MSw4Mi45MWMxMDMuMDYtNjQuNDEsMTgyLjY0LTE2Mi44OSwyMjIuOTYtMjc5LjY4bC05Mi4zOC0zMS45Yy0zMi45Nyw5NS40OS05OC4wMywxNzYtMTgyLjI5LDIyOC42NloiLz48L3N2Zz4%3D" alt="Exegol" />
<img src="https://img.shields.io/badge/Burp_Suite-0d1117?style=for-the-badge&logo=burpsuite&logoColor=FF6633" alt="Burp Suite" />
<img src="https://img.shields.io/badge/Kali-0d1117?style=for-the-badge&logo=kalilinux&logoColor=557C94" alt="Kali" />
<img src="https://img.shields.io/badge/Docker-0d1117?style=for-the-badge&logo=docker&logoColor=2496ED" alt="Docker" />
<img src="https://img.shields.io/badge/Python-0d1117?style=for-the-badge&logo=python&logoColor=3776AB" alt="Python" />
<img src="https://img.shields.io/badge/Java-0d1117?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
<img src="https://img.shields.io/badge/Go-0d1117?style=for-the-badge&logo=go&logoColor=00ADD8" alt="Go" />
<img src="https://img.shields.io/badge/Hack_The_Box-0d1117?style=for-the-badge&logo=hackthebox&logoColor=9FEF00" alt="Hack The Box" />
</p>

<sub>plus the usual suspects: nmap, netexec, impacket, bloodhound, rubeus, mimikatz, sliver, hashcat. and a terminal with 47 tabs open, none of which i'm going to close.</sub>

## recently in the notebook

- **[CVE-2026-149254: DSpace path traversal to root RCE](https://dark-argus.github.io/research/cve-2026-149254/)**: how a PDF with a weird name ends in `uid=0(root)`
- **[Puppet](https://dark-argus.github.io/writeups/puppet/)**: i moved into a stranger's C2 and took the whole domain
- **[Secret Treaties](https://dark-argus.github.io/writeups/secret-treaties/)**: a knapsack that forgot to be hard
- **[MartiniAD](https://dark-argus.github.io/writeups/martiniad/)**: null session to Domain Admin, shaken not stirred

<details>
<summary><sub>do not click this</sub></summary>
<br>

you clicked it. of course you did. you're exactly the kind of person who'd find bugs.

```
eW91IGZvdW5kIGl0LiBub3cgZ28gdG91Y2ggZ3Jhc3MsIHRoZW4gY29tZSBiYWNrIGFuZCByZWFkIGEgd3JpdGV1cC4=
```

<sub>(yes it's base64. no, i'm not going to decode it for you.)</sub>

</details>

## rules of engagement

- labs, CTFs and things i'm allowed to touch. that's the list.
- found something real? the vendor hears about it before anyone else does.
- you're a maintainer and you got an email from me? i promise i'm nice. please reply. 🙏

<div align="center">
<br>

<sub>a hundred eyes. one way in.</sub>

<!-- argus{y0u_r34d_t0_th3_v3ry_b0tt0m_r3sp3ct} -->

</div>
