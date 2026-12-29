# Tarique — Roadmap aur Tools

Ye file tumhare 180 din ke roadmap ke har subject ke sath us ke tools batati hai: konsa tool seekhna hai, wo kya karega, aur konsa tool us kaam ke liye sab se behtar hai.

**Qanoon:** Har tool sirf apni lab ya ijazat wale target (bug bounty scope) par istemal karna hai.

**System:** Cyber security ka kaam Linux aur Kali Linux par hoga, Windows par nahi.

---

## Sab Se Pehle Ye Tools Seekho

Roadmap shuru karne se pehle ye tools is order mein seekho. Ye tumhari bunyad hain, baaki sab baad mein aayega.

| Order | Tool | Kyun pehle |
|---|---|---|
| 1 | Kali Linux + terminal/bash | Tumhara main system aur hathiyaar |
| 2 | dig / nslookup | DNS aur email security ki bunyad |
| 3 | whois | Domain ki pehchan aur umar |
| 4 | curl | Link aur website terminal se check karna |
| 5 | Python | Project aur scripts ke liye |
| 6 | git + GitHub | Code save karna aur saboot dikhana |
| 7 | nmap | Network mein kya khula hai dekhna |
| 8 | Wireshark | Traffic dekh kar samajhna |
| 9 | Burp Suite | Web security aur bug bounty ka main tool |
| 10 | Microsoft Entra ID portal | Identity security ka asal maidan |

---

## Phase 1 — Din 1-7 (30 Dec 2026 - 5 Jan 2027): Bunyad

Subjects: DNS, HTTP/HTTPS, cookies, sessions, SPF/DKIM/DMARC, MFA, token, OAuth bunyad.

| Tool | Kya karega | Priority |
|---|---|---|
| Kali Linux | Tumhara main system, saare tools yahin chalenge | Pehle |
| Terminal / bash | Commands chalana, files aur network check karna | Pehle |
| dig / nslookup | DNS record dekhna: MX, TXT, SPF, DMARC | Pehle |
| whois | Domain kis ka hai, kab bana, kitna purana hai | Pehle |
| curl | Website/link ko terminal se check karna, headers dekhna | Pehle |
| openssl | Certificate check karna, asli website hai ya nakli | Pehle |
| Python | Chhoti scripts likhna, baad mein project ke liye | Pehle |
| git | Code save aur GitHub par bhejna | Pehle |

Sab se behtar: dig + whois + curl. Ye teen tools phishing ki bunyad hain.

---

## Phase 2 — Din 8-21 (6 Jan - 19 Jan 2027): Identity Security (14 din)

Subjects: Microsoft Entra ID, MFA fatigue, Conditional Access, OAuth consent phishing, token chori, BEC, sign-in logs.

| Tool | Kya karega | Priority |
|---|---|---|
| Microsoft Entra ID portal | Users, MFA, Conditional Access settings dekhna aur samajhna | Pehle |
| Entra sign-in logs | Kaun, kahan se, kab login hua; ajeeb login pakadna | Pehle |
| Conditional Access | Login ke qanoon banana: kis ko, kahan se, kis shart par ijazat | Pehle |
| Microsoft Defender for Identity | Identity par hamlay ke alert dekhna | Baad mein |
| Have I Been Pwned | Email/password leak hua hai ya nahi check karna | Pehle |
| Kali: curl / browser lab | Token aur session kaise kaam karta hai, lab mein samajhna | Pehle |

Sab se behtar: Entra ID portal aur sign-in logs. Identity security ka asal kaam yahin hota hai, Kali yahan sirf samajhne ke liye hai.

---

## Phase 3 — Din 22-35 (20 Jan - 2 Feb 2027): Cloud Security

Subjects: Azure bunyad, IAM, least privilege, storage, network, logs, ghalat settings ke khatre.

| Tool | Kya karega | Priority |
|---|---|---|
| Azure Portal | Cloud resources, users aur permissions dekhna | Pehle |
| Azure CLI (Kali par) | Terminal se Azure check karna | Pehle |
| Prowler | Cloud ki ghalat settings khud dhoondhna | Pehle |
| ScoutSuite | Cloud security report banana | Baad mein |
| AWS CLI | AWS ki bunyad samajhna | Baad mein |
| Terraform bunyad | Cloud settings code se banana samajhna | Baad mein |

Sab se behtar: Azure Portal + Azure CLI + Prowler.

---

## Phase 4 — Din 36-50 (3 Feb - 17 Feb 2027): Web/API Security aur Bug Bounty

Subjects: OWASP Top 10, access control, authentication, session, API security.

| Tool | Kya karega | Priority |
|---|---|---|
| Burp Suite | Web request rok kar dekhna aur badalna, bug bounty ka main tool | Pehle |
| OWASP ZAP | Muft scanner, Burp ka sathi | Pehle |
| nmap | Target par khulay ports aur services dekhna | Pehle |
| gobuster / ffuf | Chhupay hue pages aur folders dhoondhna | Pehle |
| nikto | Website ki aam kamzoriyan check karna | Baad mein |
| subfinder / httpx | Subdomains dhoondhna aur zinda sites check karna | Baad mein |
| nuclei | Tayyar templates se kamzoriyan check karna | Baad mein |
| sqlmap | SQL injection test, sirf lab ya scope mein | Baad mein |

Sab se behtar: Burp Suite. Bug bounty mein ye sab se important tool hai.

---

## Phase 5 — Din 51-75 (18 Feb - 14 Mar 2027): Phishing Detection Project

Subjects: Email check, link check, domain check, risk score, Urdu/English report, GitHub.

| Tool | Kya karega | Priority |
|---|---|---|
| Python + dnspython | Project ka code: DNS, SPF, DKIM, DMARC check | Pehle |
| Python requests | Link kahan jata hai, redirect check karna | Pehle |
| dig / whois / curl | Domain aur link ki jaanch | Pehle |
| urlscan.io | Link ko mehfooz tareeqay se khol kar dekhna | Pehle |
| VirusTotal | File/link ki reputation check karna | Pehle |
| Google Safe Browsing | Khatarnak site ki list se check karna | Pehle |
| PhishTank | Maloom phishing sites se milana | Baad mein |
| MXToolbox | Email settings check karna | Baad mein |
| Email header analysis | Asli bhejne wala kaun hai, header se pakadna | Pehle |
| git + GitHub | Project duniya ko dikhana, saboot | Pehle |

Sab se behtar: Python + dig/whois + urlscan.io + VirusTotal. Yehi tumhare project ki jaan hai.

---

## Phase 6 — Din 76-90 (15 Mar - 29 Mar 2027): Portfolio aur Job

Subjects: GitHub safai, 3 write-ups, 2 reports, CV, LinkedIn, job apply.

| Tool | Kya karega | Priority |
|---|---|---|
| GitHub | Project aur write-ups dikhana | Pehle |
| Markdown | Saaf write-up aur report likhna | Pehle |
| LinkedIn | Professional pehchan banana | Pehle |

Sab se behtar: GitHub. Company pehle tumhara kaam dekhti hai, baatein baad mein.

---

## Phase 7 — Din 91-120 (30 Mar - 28 Apr 2027): Cloud Gehra

Subjects: Azure gehra, AWS bunyad, identity + cloud sath, asal company scenarios.

| Tool | Kya karega | Priority |
|---|---|---|
| Azure CLI gehra | Cloud audit terminal se | Pehle |
| Prowler / ScoutSuite | Cloud report aur ghaltiyan | Pehle |
| AWS CLI | Dusra cloud samajhna | Pehle |
| Docker | Lab aur project chalana asaan | Baad mein |

Sab se behtar: Prowler. Aik command, poori cloud report.

---

## Phase 8 — Din 121-150 (29 Apr - 28 May 2027): Detection

Subjects: Defender, SIEM bunyad, alerts, incident soch.

| Tool | Kya karega | Priority |
|---|---|---|
| Microsoft Defender XDR | Company ke alerts aur hamlay dekhna | Pehle |
| Microsoft Sentinel bunyad | Logs jama kar ke hamla pakadna | Pehle |
| Splunk bunyad | Logs search karna seekhna | Baad mein |
| MITRE ATT&CK | Attacker ke tareeqay ki list, sochne ka naqsha | Pehle |
| Sigma rules | Detection ke qanoon likhna samajhna | Baad mein |
| Wireshark / tcpdump | Network traffic dekh kar hamla pakadna | Pehle |

Sab se behtar: Defender XDR + MITRE ATT&CK. Aik asal alert, dusra attacker ki soch.

---

## Phase 9 — Din 151-180 (29 May - 27 Jun 2027): Level Up

Subjects: Project behtar, certificate tayyari, job/client push.

| Tool | Kya karega | Priority |
|---|---|---|
| Apna phishing project v2 | Behtar features, behtar report | Pehle |
| GitHub + LinkedIn | Job aur client ke liye saboot | Pehle |
| Saare pehle wale tools | Practice aur speed | Pehle |

---

## Network aur Lab Tools (poore roadmap mein sath chalenge)

| Tool | Kya karega | Priority |
|---|---|---|
| Wireshark | Packet dekhna, network samajhna | Pehle |
| tcpdump | Terminal se traffic pakadna | Baad mein |
| netcat | Connection test karna, lab mein | Baad mein |
| John the Ripper | Password hash samajhna, sirf lab | Baad mein |
| Hydra | Login test samajhna, sirf lab | Baad mein |
| Metasploit bunyad | Kamzori ka asar lab mein dekhna | Baad mein |
| VirtualBox / VMware | Apni mehfooz lab banana | Pehle |

---

## Yaad Rakho

- Pehle wale tools pehle seekho, baad wale baad mein. Sab aik sath nahi.
- Har tool ke sath aik chhota note likho: tool kya karta hai, kab kaam aata hai, aik command.
- Haftay ka saboot lazmi hai: GitHub code, write-up, report ya lab note.
- Tool seekhna maqsad nahi hai. Maqsad hai: attacker ki soch, pakadne ke nishan, aur fix.

---

## Powerful Tools — Company Level

Tarique, tools duniya mein hazaaron hain. Company interview mein wo tool ka naam nahi, tumhari samajh dekhti hai: tool kya karta hai, kab istemal hota hai, aur us ka result kaise parhna hai. Neeche wo powerful tools hain jo asal companies istemal karti hain. In ke naam aur kaam tumhein aana chahiye, taake koi sawal poochhe to tum chup na raho.

### Identity aur Active Directory ke Powerful Tools

| Tool | Kya karta hai | Company mein kyun important |
|---|---|---|
| BloodHound | Active Directory mein attacker ke rastay naqshay ki tarah dikhata hai | Identity attack path samajhne ka sab se mashhoor tool |
| ROADtools / ROADrecon | Microsoft Entra ID ka data jama kar ke identity kamzoriyan dhoondhna | Cloud identity audit |
| Microsoft Entra ID Protection | Risky login aur risky user khud pakadna | Asal company identity defence |
| Microsoft Defender for Identity | AD par hamlay ke alert | On-prem identity protection |
| NetExec (purana CrackMapExec) | Network aur AD test karna, sirf lab | Red team ka aam tool |
| Impacket | Windows network protocols test karna, sirf lab | Attacker technique samajhne ke liye |
| Mimikatz | Credential chori ka mashhoor tool, sirf lab mein samajhna | Defence: credential guard, LSA protection |
| Rubeus | Kerberos ticket hamlay samajhna, sirf lab | Kerberoasting jaisi technique ki pehchan |
| Responder | Network par credential pakadne ki technique, sirf lab | LLMNR/NBT-NS band karne ki wajah samajhna |
| Evil-WinRM | Windows remote management test, sirf lab | Admin access ka khatra samajhna |

### Phishing aur Email Security ke Powerful Tools

| Tool | Kya karta hai | Company mein kyun important |
|---|---|---|
| Proofpoint | Bari companies ka email security system | Phishing rokne ka industry leader |
| Mimecast | Email security aur awareness | Proofpoint ka bara muqabla |
| Abnormal Security | AI se BEC aur phishing pakadna | Modern email defence |
| Cofense | Phishing report aur response | User report se hamla pakadna |
| KnowBe4 | Staff ko phishing training aur test | Awareness program |
| GoPhish | Apni lab/company training ke liye phishing simulation | Sirf ijazat se, training ke liye |
| Evilginx | MFA bypass phishing samajhna, sirf lab concept | Token chori aur AiTM hamlay ki pehchan |
| urlscan.io / VirusTotal | Link aur file ki jaanch | Roz ka phishing investigation |
| MISP | Threat intelligence share karna | Company aur community intel |
| TheHive + Cortex | Incident case aur analysis automation | SOC ka kaam |

### Cloud Security ke Powerful Tools

| Tool | Kya karta hai | Company mein kyun important |
|---|---|---|
| Wiz | Cloud ki kamzoriyan aur attack path dikhana | Aaj kal ki sab se mashhoor cloud security company |
| Prisma Cloud (Palo Alto) | Cloud security ka poora system | Bari companies ka aam choice |
| Orca Security | Agent ke baghair cloud scan | Tez cloud audit |
| Microsoft Defender for Cloud | Azure ki security aur score | Azure wali company ka main tool |
| AWS Security Hub + GuardDuty | AWS alerts aur findings | AWS wali company ka main tool |
| Prowler | Muft cloud audit, Kali/Linux par | Tumhare liye sab se kaam ka |
| ScoutSuite | Muft cloud report | Dusra muft option |
| Trivy | Container aur code ki kamzoriyan scan | DevSecOps ka aam tool |
| Checkov / tfsec | Terraform code ki ghaltiyan pakadna | Cloud banne se pehle fix |
| Snyk / Semgrep / CodeQL | Code mein kamzori dhoondhna | Application security ka main kaam |

### Web, API aur Bug Bounty ke Powerful Tools

| Tool | Kya karta hai | Company mein kyun important |
|---|---|---|
| Burp Suite Professional | Web test ka badshah tool | Har web tester ka main tool |
| OWASP ZAP | Muft scanner | Burp ka muft sathi |
| Acunetix / Invicti | Company level web scanner | Bari companies khareedti hain |
| Nessus (Tenable) | Vulnerability scan ka mashhoor tool | Har company ki pehchan |
| Qualys | Cloud based vulnerability management | Nessus ka bara muqabla |
| Rapid7 InsightVM | Vulnerability aur risk report | Teesra bara naam |
| Amass / subfinder | Subdomains dhoondhna | Recon ki bunyad |
| httpx / Katana | Zinda sites aur pages dhoondhna | Recon ki speed |
| ffuf / gobuster | Chhupay pages dhoondhna | Directory brute force |
| nuclei | Templates se kamzori check | Tez aur mashhoor |
| Dalfox / XSStrike | XSS test, sirf scope mein | Bug bounty ka aam kaam |
| jwt_tool | JWT token test karna | API security |
| mitmproxy | Traffic rok kar dekhna | API aur mobile test |
| Postman | API test karna | Har developer/tester ka tool |
| MobSF / Frida / JADX | Mobile app security test | Mobile app wali company |

### Detection, SOC aur Blue Team ke Powerful Tools

| Tool | Kya karta hai | Company mein kyun important |
|---|---|---|
| Microsoft Defender XDR | Endpoint, identity, email, cloud sab ke alert aik jagah | Microsoft wali company ka dil |
| Microsoft Sentinel | SIEM: logs jama kar ke hamla pakadna | SOC ka main system |
| Splunk | Logs search aur SIEM ka badshah | Bari companies ka aam SIEM |
| Elastic Security | Muft/open SIEM aur endpoint | Splunk ka muft muqabla |
| Wazuh | Muft SIEM/XDR | Chhoti company ke liye behtareen |
| CrowdStrike Falcon | Endpoint protection ka leader | Interview mein naam lazmi aayega |
| SentinelOne | Endpoint protection | CrowdStrike ka muqabla |
| Palo Alto Cortex XDR | Endpoint aur network defence | Teesra bara naam |
| Sysmon | Windows ki gehri logging | Detection ki bunyad |
| Zeek / Suricata / Snort | Network traffic ki nigrani aur alert | Network detection |
| Security Onion | Muft SOC lab, sab tools aik sath | Seekhne ke liye behtareen |
| Velociraptor | Incident investigation aur hunting | DFIR ka powerful tool |
| Sigma rules | Detection qanoon likhne ka standard | Har SOC mein istemal |
| MITRE ATT&CK | Attacker techniques ka naqsha | Interview ki zaban |

### Red Team aur Attack Simulation (naam aur concept samajhna)

| Tool | Kya karta hai | Note |
|---|---|---|
| Cobalt Strike | Professional red team ka mashhoor tool | Sirf naam aur defence samajhna |
| Sliver / Havoc / Mythic | Muft red team frameworks | Lab mein concept |
| Atomic Red Team | Chhote attack test chala kar defence check karna | Blue team ke liye bhi kaam ka |
| Caldera (MITRE) | Attack simulation automation | Defence test karne ke liye |
| Metasploit | Kamzori ka asar lab mein dekhna | Sirf lab |

### Forensics aur Malware Analysis

| Tool | Kya karta hai | Company mein kyun important |
|---|---|---|
| Volatility | Memory (RAM) ki jaanch | Incident ke baad saboot |
| Autopsy | Disk forensics, muft | Investigation ka aam tool |
| FTK / EnCase | Professional forensics | Bari investigation |
| Ghidra | Malware/program ulta parhna, muft | NSA ka banaya hua mashhoor tool |
| IDA Pro | Professional reverse engineering | Malware analyst ka tool |
| REMnux / SIFT / FlareVM | Analysis ke liye tayyar Linux/Windows lab | Seekhne ka sahi mahol |
| Shodan / Censys | Internet par khulay systems dhoondhna | Attack surface samajhna |
| GreyNoise / AlienVault OTX | Threat intelligence | Alert ki asaliyat check karna |

---

## Interview ke liye Asal Baat

Company tum se ye nahi poochhegi ke tum ne kitne tools chalaye. Wo poochhegi:

1. Phishing email aaye to tum kya check karoge? Jawab: header, sender domain, SPF/DKIM/DMARC, link, urlscan/VirusTotal, phir report.
2. MFA ke bawajood account hack ho jaye to kaise? Jawab: MFA fatigue, token chori, AiTM phishing, OAuth consent.
3. Cloud mein sab se bara khatra kya hai? Jawab: ghalat permission, khula storage, kamzor identity.
4. Hamla ho jaye to pehle kya dekhoge? Jawab: Defender/Sentinel alert, sign-in logs, MITRE ATT&CK se technique pehchanna.

Tool ka naam yaad karna kaafi nahi. Har tool ke sath ye teen cheezein yaad rakho: tool kya karta hai, kab istemal hota hai, aur us ka result dekh kar tum kya faisla karoge. Phir koi sawal tumhein chup nahi kara sakega.
