<h1 align="center">Çağrı Yalçın</h1>

<p align="center"><b>Purple team trained · web security, detection, hardening · Istanbul</b></p>

<p align="center">
<a href="https://cagri-yalcin.github.io/"><img alt="Home page" src="https://img.shields.io/badge/Home_page-4A5414?style=for-the-badge&logo=githubpages&logoColor=white"/></a>
<a href="https://www.linkedin.com/in/cagri-yalcin/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="https://www.freelancer.com/u/cagriyalcin05"><img alt="Freelancer" src="https://img.shields.io/badge/Freelancer-29B2FE?style=for-the-badge&logo=freelancer&logoColor=white"/></a>
<a href="mailto:cagriyalcin05@gmail.com"><img alt="E-mail" src="https://img.shields.io/badge/E--mail-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
</p>

I completed a **12-month, in-person purple team program** in Istanbul and worked on both sides of live red-vs-blue exercises. On the blue team I detected attackers with a Grafana/Loki SIEM and blocked them automatically. On the red team I got past a host-header defence with HTTP/1.0 and request smuggling.

I build open source security tools. They show evidence for what they say, and each README names what the tool cannot do.

**[Eight real settings. What do they do?](https://cagri-yalcin.github.io/)** Guess first, then see what was measured. All my projects are there, too.

## Start here

| Project | What it does | Checked how |
|---|---|---|
| [**Phantom Core**](https://github.com/cagri-yalcin/phantom-core)<br>Python, FastAPI, SQLite / PostgreSQL | Security event analysis platform: graph correlation, risk scores that show their reasons, REST API, tamper-evident audit log. In development. | 783 tests, every detection threshold measured |
| [**Bastion**](https://github.com/cagri-yalcin/bastion)<br>Python | Linux server hardening audit. Reads the SSH settings the way sshd does and writes a commented fix script. | Weak demo server: score 34, after the fixes 96 |
| [**WinHunt**](https://github.com/cagri-yalcin/winhunt)<br>Python | Threat hunting in Windows event logs: brute force, new admins, encoded PowerShell, log wiping. Mapped to ATT&CK. | Tested live on a Windows VM on every push |
| [**PhishLens**](https://github.com/cagri-yalcin/phishlens)<br>Python | Offline triage of suspicious e-mails: sender checks, look-alike links, dangerous attachments, risk score, IOC export. | 120 tests, no dependencies |
| [**TagAlong**](https://github.com/cagri-yalcin/tagalong)<br>JavaScript | Where does the browser take your login cookie? Answers from one `Set-Cookie` line. [Try it in the browser](https://cagri-yalcin.github.io/tagalong/). | 320,000 decisions of real Chromium, no difference |
| [**LostHour**](https://github.com/cagri-yalcin/losthour)<br>Python, JavaScript, C, Go | What do scheduled jobs do in the night in which the clocks change? cron, systemd, Kubernetes and others. [Try it in the browser](https://cagri-yalcin.github.io/losthour/). | Found a systemd timer that never starts again after that night; 37,459 random schedules compared, no difference |

## All projects

Grouped by what they are for. Click a group to open it.

<details>
<summary><b>Hunting and detection</b> (9): logs, network traffic, e-mail, files</summary>

| Project | What it does | Built with | |
|---|---|---|---|
| [**LogSentry**](https://github.com/cagri-yalcin/logsentry) | SSH brute force, web scanners and injection attempts in Linux server logs | Python |  |
| [**BeaconSpot**](https://github.com/cagri-yalcin/beaconspot) | C2 beaconing in Zeek and other flow logs, with a score that explains itself | Python |  |
| [**Burrow**](https://github.com/cagri-yalcin/burrow) | Data smuggled out inside DNS lookups, tested against real iodine and dns2tcp tunnels | Rust |  |
| [**RuleProof**](https://github.com/cagri-yalcin/ruleproof) | Unit and mutation tests for Sigma rules: would you notice if a rule broke? | Python |  |
| [**IOCSift**](https://github.com/cagri-yalcin/iocsift) | Indicators of compromise out of reports, logs and e-mails, with STIX 2.1 export | Python |  |
| [**HeaderTrail**](https://github.com/cagri-yalcin/headertrail) | Where an e-mail really came from, and what is proven about its sender | JavaScript | [try it](https://cagri-yalcin.github.io/headertrail/) |
| [**PEGlance**](https://github.com/cagri-yalcin/peglance) | Windows programs without running them: forged signers, packing, changes after signing | C# |  |
| [**GoneByThen**](https://github.com/cagri-yalcin/gonebythen) | How far back do your logs go? Reads logrotate settings and names the logs that are gone when a break-in is noticed | JavaScript | [try it](https://cagri-yalcin.github.io/gonebythen/) |
| [**NothingFound**](https://github.com/cagri-yalcin/nothingfound) | A log search that says "nothing", and the log is full of it. What a `grep` command really finds | JavaScript | [try it](https://cagri-yalcin.github.io/nothingfound/) |

</details>

<details>
<summary><b>Hardening and audits</b> (14): servers, containers, pipelines, databases</summary>

| Project | What it does | Built with | |
|---|---|---|---|
| [**Rampart**](https://github.com/cagri-yalcin/rampart) | Windows security audit in one file: 33 checks with evidence, reason and fix | PowerShell |  |
| [**HullCheck**](https://github.com/cagri-yalcin/hullcheck) | Ways out of Docker containers: 15 rules, backed by 16 attacks that run on real Ubuntu | Go |  |
| [**CIWarden**](https://github.com/cagri-yalcin/ciwarden) | Security holes in GitHub Actions workflows, who can use them and how to fix them | TypeScript |  |
| [**VhostCheck**](https://github.com/cagri-yalcin/vhostcheck) | Security holes in nginx configurations, each one shown on a real nginx | Python |  |
| [**RowWarden**](https://github.com/cagri-yalcin/rowwarden) | Which rows of a Supabase or PostgreSQL database a stranger can read and change | Python, PostgreSQL |  |
| [**LeakHound**](https://github.com/cagri-yalcin/leakhound) | Leaked credentials in code, git history and staged commits | Python |  |
| [**PhantomScan**](https://github.com/cagri-yalcin/phantomscan) | HTTP security assessor, locked to one local target: OWASP Juice Shop | Python |  |
| [**BackupProof**](https://github.com/cagri-yalcin/backupproof) | Reads a backup back and says whether it could be restored | Python |  |
| [**StillOpen**](https://github.com/cagri-yalcin/stillopen) | Is password login over SSH really off? Reads the settings the way sshd does | JavaScript | [try it](https://cagri-yalcin.github.io/stillopen/) |
| [**PastTheWall**](https://github.com/cagri-yalcin/pastthewall) | Docker ports that go past your firewall | JavaScript | [try it](https://cagri-yalcin.github.io/pastthewall/) |
| [**NotLocked**](https://github.com/cagri-yalcin/notlocked) | Who can delete a read-only file on Linux | JavaScript | [try it](https://cagri-yalcin.github.io/notlocked/) |
| [**Overruled**](https://github.com/cagri-yalcin/overruled) | Line 6 of a sudoers file forbids it, line 9 allows it again. Which line decides? | JavaScript | [try it](https://cagri-yalcin.github.io/overruled/) |
| [**MinusOne**](https://github.com/cagri-yalcin/minusone) | You asked for passwords with 12 characters. How short may they really be? | JavaScript | [try it](https://cagri-yalcin.github.io/minusone/) |
| [**AlsoGone**](https://github.com/cagri-yalcin/alsogone) | Cleanup commands with `find`, and what they take along: today's file in an old folder | JavaScript | [try it](https://cagri-yalcin.github.io/alsogone/) |

</details>

<details>
<summary><b>Web security, in the browser</b> (10): paste your own setting and see what it does</summary>

| Project | What it does | Built with | |
|---|---|---|---|
| [**SaysWho**](https://github.com/cagri-yalcin/sayswho) | Does your program believe the address that a visitor types into `X-Forwarded-For`? | JavaScript | [try it](https://cagri-yalcin.github.io/sayswho/) |
| [**CSPeek**](https://github.com/cagri-yalcin/cspeek) | Which of 16 attacks a Content-Security-Policy still lets through | JavaScript | [try it](https://cagri-yalcin.github.io/cspeek/) |
| [**StillSent**](https://github.com/cagri-yalcin/stillsent) | CORS shows an error. Did the request arrive anyway? | JavaScript | [try it](https://cagri-yalcin.github.io/stillsent/) |
| [**StillCached**](https://github.com/cagri-yalcin/stillcached) | Does the cache hand Ann's account page to Ben? | JavaScript | [try it](https://cagri-yalcin.github.io/stillcached/) |
| [**MailSeal**](https://github.com/cagri-yalcin/mailseal) | Can a stranger send e-mail in the name of your domain? | JavaScript | [try it](https://cagri-yalcin.github.io/mailseal/) |
| [**NotCovered**](https://github.com/cagri-yalcin/notcovered) | Which addresses a certificate covers, and why the others get a warning | JavaScript | [try it](https://cagri-yalcin.github.io/notcovered/) |
| [**SlipsThrough**](https://github.com/cagri-yalcin/slipsthrough) | What gets past a regular expression in seven languages | JavaScript | [try it](https://cagri-yalcin.github.io/slipsthrough/) |
| [**StillCrawled**](https://github.com/cagri-yalcin/stillcrawled) | What crawlers may still fetch although robots.txt closed it | JavaScript | [try it](https://cagri-yalcin.github.io/stillcrawled/) |
| [**Unasked**](https://github.com/cagri-yalcin/unasked) | What a Chrome extension can gain in an update without asking | JavaScript | [try it](https://cagri-yalcin.github.io/unasked/) |
| [**Residue**](https://github.com/cagri-yalcin/residue) | What is still inside the file you are about to send | JavaScript | [try it](https://cagri-yalcin.github.io/residue/) |

</details>

<details>
<summary><b>Same input, different answer</b> (14): where programs disagree, measured on the real ones</summary>

| Project | What it does | Built with | |
|---|---|---|---|
| [**ReadsFalse**](https://github.com/cagri-yalcin/readsfalse) | Write `NO` for Norway into a YAML file, and some programs read `false` | JavaScript | [try it](https://cagri-yalcin.github.io/readsfalse/) |
| [**NotPinned**](https://github.com/cagri-yalcin/notpinned) | `1.2.3` is one version for npm and everything below 2 for Cargo | JavaScript | [try it](https://cagri-yalcin.github.io/notpinned/) |
| [**WalksOut**](https://github.com/cagri-yalcin/walksout) | Join a folder and a file name, and the folder is gone | JavaScript | [try it](https://cagri-yalcin.github.io/walksout/) |
| [**LooksEqual**](https://github.com/cagri-yalcin/looksequal) | MySQL takes the number 9 for the token `9f3a` | JavaScript | [try it](https://cagri-yalcin.github.io/looksequal/) |
| [**HalfRead**](https://github.com/cagri-yalcin/halfread) | bcrypt stops reading after 72 bytes | JavaScript | [try it](https://cagri-yalcin.github.io/halfread/) |
| [**LastWins**](https://github.com/cagri-yalcin/lastwins) | The same field twice in a JSON text: which one counts? | JavaScript | [try it](https://cagri-yalcin.github.io/lastwins/) |
| [**TwoOrOne**](https://github.com/cagri-yalcin/twoorone) | `şeker` and `seker`: two users in your code, one in MySQL | JavaScript | [try it](https://cagri-yalcin.github.io/twoorone/) |
| [**SameSecret**](https://github.com/cagri-yalcin/samesecret) | One password in an `.env` file, read in different ways by seven programs | JavaScript | [try it](https://cagri-yalcin.github.io/samesecret/) |
| [**ShipsAnyway**](https://github.com/cagri-yalcin/shipsanyway) | Files that Git hides and Docker ships | JavaScript | [try it](https://cagri-yalcin.github.io/shipsanyway/) |
| [**CopyLoss**](https://github.com/cagri-yalcin/copyloss) | What a cp, rsync, scp, tar or zip command leaves behind | Python, JavaScript | [try it](https://cagri-yalcin.github.io/copyloss/) |
| [**OneCentOff**](https://github.com/cagri-yalcin/onecentoff) | The shop says 2.68, the invoice says 2.67 | JavaScript | [try it](https://cagri-yalcin.github.io/onecentoff/) |
| [**SkipsFebruary**](https://github.com/cagri-yalcin/skipsfebruary) | One month after January 31, in twenty ways | JavaScript | [try it](https://cagri-yalcin.github.io/skipsfebruary/) |
| [**EightOrTen**](https://github.com/cagri-yalcin/eightorten) | `010.0.0.1` is 8.0.0.1 for ping and 10.0.0.1 for nginx | JavaScript | [try it](https://cagri-yalcin.github.io/eightorten/) |
| [**WrongYear**](https://github.com/cagri-yalcin/wrongyear) | December 31, 2026 is written as 2027. What ten programs make of a date pattern | JavaScript | [try it](https://cagri-yalcin.github.io/wrongyear/) |

</details>

<details>
<summary><b>Applications</b> (4)</summary>

| Project | What it does | Built with | |
|---|---|---|---|
| [**CyberMAC**](https://github.com/cagri-yalcin/CyberMAC) | MAC address manager for Windows and Linux | Python |  |
| [**CyberTalk**](https://github.com/cagri-yalcin/CyberTalk) | Real-time chat with Firestore security rules, in development | React, Firebase |  |
| [**VANTÉ**](https://github.com/cagri-yalcin/vante) | Responsive sneaker store front-end with a working cart | Bootstrap 5 | [try it](https://cagri-yalcin.github.io/vante/) |
| [**Order Management System**](https://github.com/cagri-yalcin/OrderManagementSystem) | Console app with OOP and JSON storage | C# |  |

</details>

## Skills

| | |
|---|---|
| **Defence** | SIEM with Grafana/Loki, log analysis, Sigma rules, incident response, hardening of Linux, Windows and Docker |
| **Offence, in labs only** | OWASP Top 10, web testing on Juice Shop, Metasploit, Wi-Fi security, OSINT |
| **Code** | Python, JavaScript, C#; single tools in Go, Rust, PowerShell and TypeScript |
| **Tools** | Git, GitHub Actions, Docker, Linux, PostgreSQL |

## Certificates

Cisco Networking Academy: **Ethical Hacker**, **Endpoint Security**, **Introduction to Cybersecurity**

<p align="center"><sub>I only test systems that I am allowed to test.</sub></p>
