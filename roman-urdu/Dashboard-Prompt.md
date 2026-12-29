# Cyber Security Dashboard — Poori Prompt

Ye wo poori prompt hai jis se Tarique ka Cyber Security Dashboard bana hai. Isay kisi bhi AI ya developer ko de kar waisa hi dashboard dobara banwaya ja sakta hai.

---

## Prompt

Mere liye aik professional Cyber Security Dashboard software banao. Main Tarique Aziz Jamali hoon: BCS First Division (Quaid-e-Awam University, Nawabshah), 20 saal se zyada IT tajurba, Senior Data Processing Officer (BPS-17), Agriculture Department, Government of Sindh. Main beginner nahi hoon. Mera goal hai Cloud and Application Security Engineer banna, khaas taqat Identity Security aur Phishing Detection ke sath. Mera kaam Linux aur Kali Linux par hoga, Windows par nahi.

### Zaban ka Qanoon

- Dashboard ki saari zaban Roman Urdu (Latin script) mein ho.
- Devanagari/Hindi script bilkul istemal nahi karni.
- Technical naam (tool, command, product) English mein reh sakte hain.

### Design

- Professional dark SEC-OPS (security operations) theme.
- Sidebar navigation mere profile ke sath: naam, degree, tajurba, current post, goal.
- Dashboard dekh kar lagna chahiye ke ye aik tajurbakar IT professional ka asal software hai, school project nahi.
- Mobile par bhi saaf chale, koi cheez screen se bahar na jaye.

### Upar wale Hisse (KPI Cards)

- Kul progress percentage
- Aaj ka din number (180 mein se)
- Mukammal din kitne hue
- Is haftay ka focus
- Agla milestone
- Progress ring ya bar

### Aaj ka Mission

- Aaj ki tareekh, din number, hafta, phase
- Aaj ka kaam
- Aaj ka saboot kya hoga
- Roz ka routine: 1 ghanta seekhna, 1 ghanta lab, 45 minute project, 15 minute note (kul 3 ghante)

### 180 Din ka Roadmap

Roadmap 30 December 2026 se 27 June 2027 tak hai. Pehle 90 din 29 March 2027 tak.

1. Din 1-7 (30 Dec 2026 - 5 Jan 2027): Bunyad — DNS, HTTP/HTTPS, cookies, sessions, SPF/DKIM/DMARC, MFA, token, OAuth bunyad. Saboot: aik page ka note.
2. Din 8-21 (6 Jan - 19 Jan 2027): Identity Security — Entra ID, MFA fatigue, Conditional Access, OAuth consent phishing, token chori, BEC, sign-in logs. Saboot: identity attack map.
3. Din 22-35 (20 Jan - 2 Feb 2027): Cloud Security — Azure, IAM, least privilege, storage, network, logs. Saboot: cloud security checklist.
4. Din 36-50 (3 Feb - 17 Feb 2027): Web/API Security — OWASP Top 10, access control, authentication, API. Saboot: 2 practice reports.
5. Din 51-75 (18 Feb - 14 Mar 2027): Phishing Detection Project — email/link/domain check, risk score, Urdu/English report, GitHub. Saboot: chalta hua project.
6. Din 76-90 (15 Mar - 29 Mar 2027): Portfolio/Job — GitHub, 3 write-ups, 2 reports, CV, apply. Saboot: portfolio tayyar.
7. Din 91-120 (30 Mar - 28 Apr 2027): Cloud Gehra — Azure gehra, AWS bunyad. Saboot: cloud lab notes.
8. Din 121-150 (29 Apr - 28 May 2027): Detection — Defender, SIEM, alerts, incident soch. Saboot: detection notes.
9. Din 151-180 (29 May - 27 Jun 2027): Level Up — project behtar, certificate tayyari, job/client. Saboot: project v2.

Har din ke liye: tareekh, hafta, phase, aaj ka kaam, saboot, aur status (Baqi / Chal raha hai / Mukammal) jo save ho. Har din par note likhne ki jagah bhi ho jo save ho. 180 din ki table mein filter ho: phase ke hisaab se, status ke hisaab se.

### Charts aur Timeline

- Phase-wise progress chart
- Weekly output chart
- 180 din ka activity map (konsa din mukammal, konsa baqi)
- Phase timeline

### Weekly Tracker

Har haftay ke liye ye likh kar save kar sakun:
- Is haftay kya seekha?
- Kya banaya?
- Saboot kahan hai?
- Kya kamzor hai?
- Agle haftay ka sab se important kaam?

### Linux / Kali Tools Table

Alag section mein Excel jaisi table ho. Columns: Tool, Category, Kaam kya hai, Kis kaam/phase mein aayega, Priority (Pehle / Baad mein), Status (Seekhna hai / Chal raha hai / Aa gaya) jo save ho.

Categories:
1. Linux/Kali Bunyad: Kali Linux, terminal/bash, Python, git, Docker, VirtualBox lab.
2. Phishing Detection: dig, nslookup, whois, curl, openssl, urlscan.io, VirusTotal, Google Safe Browsing, PhishTank, MXToolbox, email header analysis, Python requests/dnspython.
3. Identity Security: Entra ID portal, sign-in logs, Conditional Access, Defender for Identity, Have I Been Pwned.
4. Cloud Security: Azure Portal, Azure CLI, AWS CLI, Prowler, ScoutSuite, Terraform bunyad.
5. Web/API aur Bug Bounty: Burp Suite, OWASP ZAP, nmap, gobuster, nikto, sqlmap (sirf lab/scope), ffuf, subfinder, httpx, nuclei.
6. Network aur Packet: Wireshark, tcpdump, netcat, Hydra (sirf lab), John the Ripper (sirf lab), Metasploit bunyad (sirf lab).
7. Detection aur Logs: Defender XDR, Sentinel bunyad, Splunk bunyad, Sigma rules, MITRE ATT&CK.

Har category ke upar chhota note ke ye tools kis maqsad ke liye hain. Har tool ke sath saaf note: sirf apni lab ya ijazat wale target par istemal karo.

### Powerful Company-Level Tools

Aik aur section: "Powerful Company-Level Tools". 72 tools, 7 categories, search aur category/priority filter ke sath. Har tool: kaam kya hai, company mein kyun important hai, priority (Sab se pehle / Pehle / Baad mein / Sirf naam-defence), safety note, aur save hone wala status.

Upar sab se powerful pehle 5 tools alag se dikhao:
1. Microsoft Defender XDR + Entra ID Protection
2. Microsoft Sentinel
3. Microsoft Defender for Cloud / Wiz
4. Burp Suite Professional
5. BloodHound

Categories aur tools:
- Identity/AD: BloodHound, ROADtools, Entra ID Protection, Defender for Identity, NetExec, Impacket, Mimikatz (sirf lab), Rubeus, Responder, Evil-WinRM.
- Phishing/Email: Proofpoint, Mimecast, Abnormal Security, Cofense, KnowBe4, GoPhish (training), Evilginx (concept), MISP, TheHive.
- Cloud: Wiz, Prisma Cloud, Orca, Defender for Cloud, AWS Security Hub, GuardDuty, Trivy, Checkov, Snyk, Semgrep, CodeQL.
- Web/API: Burp Suite Pro, Acunetix/Invicti, Nessus, Qualys, Rapid7 InsightVM, Amass, Katana, Dalfox, jwt_tool, mitmproxy, MobSF, Frida.
- Detection/SOC: Defender XDR, Sentinel, Splunk, Elastic Security, Wazuh, CrowdStrike, SentinelOne, Cortex XDR, Sysmon, Zeek, Suricata, Security Onion, Velociraptor, Sigma, MITRE ATT&CK.
- Red Team concept: Cobalt Strike (naam/defence), Sliver, Mythic, Atomic Red Team, Caldera.
- Forensics/OSINT: Volatility, Autopsy, FTK, EnCase, Ghidra, IDA Pro, REMnux, SIFT, Shodan, Censys, GreyNoise.

Saaf note likho: khatarnak tools sirf lab ya ijazat par hain, kuch sirf naam aur defence samajhne ke liye hain.

### Free Setup aur Qanoon

Dashboard par ye note bhi ho:
- Free setup: OpenCode + Experiential Labs Free plan + DeepSeek V4.1 Flash Uncensored. Monthly kharcha zero.
- Bina ijazat kisi system ko test nahi karna.
- Client ka private data free model ko nahi dena.
- API key kisi ko nahi deni.

### WhatsApp Reminders

- Reminder ki pasand (subah/raat ka waqt) dashboard mein save ho.
- Asal WhatsApp connect aur reminder bhejna Muse chat se hoga. Dashboard ke andar WhatsApp login mat banao.
- Roz subah takreeban 9 baje aaj ka kaam yaad dilaya jaye, har Sunday raat takreeban 8 baje haftay ka review.

### Data Save

- Har din ka status aur note save ho.
- Weekly tracker save ho.
- Har tool ka status save ho.
- Reminder pasand save ho.
- Page dobara khulne par sab waisa hi dikhe jaisa chhoda tha.

---

## Dashboard mein kya kya add hai — Mukammal List

1. Sidebar profile: Tarique Aziz Jamali, BCS First Division, 20+ saal IT, Senior Data Processing Officer BPS-17, goal.
2. KPI cards: progress %, din number, mukammal din, haftay ka focus, agla milestone.
3. Progress ring.
4. Aaj ka mission: tareekh, din, hafta, phase, kaam, saboot, 3 ghante ka routine.
5. Phase-wise progress chart.
6. Weekly output chart.
7. 180 din ka activity map.
8. Phase timeline (9 phases).
9. 180 din ki table filters ke sath, har din status aur note save.
10. Weekly tracker: seekha, banaya, saboot, kamzori, agla kaam — save hota hai.
11. Linux/Kali tools table: 7 categories, 52 tools, priority aur status save.
12. Powerful Company-Level Tools: 72 tools, 7 categories, search, filter, top 5 powerful tools, status save.
13. Free setup note aur qanoon ke usool.
14. WhatsApp reminder pasand save.
15. Saari zaban Roman Urdu, Devanagari bilkul nahi.

---

## Master UI/UX Design System (30 Dec 2026)

- Theme: premium enterprise Cyber Security Command Center, dark SEC-OPS, commercial SaaS quality.
- Colors: background #090A0D, secondary #101216, card #15171D, elevated #1B1E26, sidebar #0B0D12, border #30343F, text #F5F6FA, secondary text #A7ACB8.
- Accents: Red #FF3434 primary brand (active nav, primary buttons, alerts, roadmap, progress), Green #16C784 success, Amber #F5A623 warning/pending, Purple #A855F7 AI/weekly focus, Cyan #22B8FF technology/tools/search.
- Style: deep charcoal/black, red dominant, subtle neon borders, controlled glow, glass panels, 12-16px radius, thin borders, soft shadows, Lucide icons, Inter/Manrope typography. No cartoon, no random colors, no excessive glow.
- Sidebar: shield logo, branding, profile card, goal/experience, icon navigation, active page red with glow, bottom security status panel.
- Header: breadcrumb, page title, global search, notifications with badge, date selector, theme/fullscreen controls.
- KPI cards: Overall Progress red, Day Today green, Completed Days amber, This Week Focus purple, Next Milestone green; large numbers, icons, colored borders, progress rings.
- Charts: red main progress/weekly output, green completed, amber pending, purple AI/milestone, cyan technical.
- Buttons: primary red, secondary dark with grey border, success green, AI purple, info cyan.
- Responsive desktop/tablet/mobile, no horizontal overflow.
- Apply to all 8 pages; preserve all functionality, data, roadmap and Roman Urdu text; no dummy statistics.
