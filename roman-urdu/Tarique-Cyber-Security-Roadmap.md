# Tarique Cyber Security Roadmap

## Tumhara Goal

**Cloud and Application Security Engineer** banna, jis ki khaas taqat **Identity Security aur Phishing Detection** ho.

Tumhari pehle se taqat:
- Ethical hacking
- Bug bounty interest
- Phishing detection interest
- Websites ka cyber security kaam
- University ka kaam
- Private kaam

Ab maqsad sirf kamzori dhoondna nahi hai. Maqsad ye hai ke company ko mehfooz bhi kar sako, taake company tumhein hire kare aur achi tankhwah de.

## Free Setup — Kharcha Zero

- **OpenCode:** free
- **Experiential Labs Free plan:** 0 dollar mahina
- **Model:** DeepSeek V4.1 Flash Uncensored
- **Roz ki limit:** 10 lakh tokens shared
- Limit khatam ho jaye to paisa mat lagao. Agle din subah 5 baje limit dobara milegi.
- Pro plan aur Kimi abhi mat lo.
- API key kisi ko mat bhejo.
- Free plan par client ka data, password, private system ki detail ya unpatched kamzori ki private maloomat mat bhejo.

## Roz Ka Routine

Agar roz 3 ghante de sakte ho:

1. **1 ghanta seekhna:** aik hi topic, video ya documentation.
2. **1 ghanta lab:** jo seekha, usay khud karke dekho.
3. **45 minute project:** phishing detection project par kaam.
4. **15 minute note:** aaj kya seekha, kya banaya, kal kya karna hai.

Har haftay ka aik saboot lazmi hai:
- GitHub par code, ya
- Aik write-up, ya
- Bug bounty report, ya
- Lab ka screenshot aur note.

Sirf video dekhna kaafi nahi hai. Company saboot dekhti hai.

---

# Pehle 90 Din

## Din 1–7: Bunyad Saaf Karo

### Seekho
- Internet kaise kaam karta hai: DNS, HTTP, HTTPS, cookies, sessions
- Email kaise kaam karti hai: SPF, DKIM, DMARC
- Password, MFA, session token aur OAuth kya hote hain
- Phishing email aur asal email mein farq

### Lab
- 10 asal aur 10 nakli misaalon ko dekho.
- Har misaal mein likho: bhejne wala kaun hai, domain kya hai, link kahan ja raha hai, khatra kya hai.

### Haftay ka saboot
- Aik page ka note: “Phishing email pehchanne ke 10 nishan.”

## Din 8–21: Identity Security

### Seekho
- Microsoft Entra ID ki bunyad
- MFA aur MFA fatigue attack
- Conditional Access
- OAuth consent phishing
- Session token chori
- Business Email Compromise
- Account lock, risky sign-in aur audit logs

### Lab
- Free Microsoft developer ya trial environment mein test users banao.
- MFA lagao.
- Galat login aur sahi login ke logs dekho.
- Aik policy banao jo mashkook login ko roke.

### Saboot
- Write-up: “Attacker MFA ko kaise bypass karne ki koshish karta hai aur company isay kaise roke.”

## Din 22–35: Cloud Security Shuruaat

Pehle **Microsoft Azure** seekho, kyun ke bohat si companies Microsoft 365 aur Azure istemal karti hain. Baad mein AWS ki bunyad bhi seekh lena.

### Seekho
- Azure account aur subscription
- Resource group
- Virtual machine
- Storage account
- Network security group
- Azure IAM aur role-based access
- Least privilege ka matlab: sirf utni ijazat jitni zaroorat hai
- Logs aur alerts

### Lab
- Aik test cloud environment banao.
- Aik user ko zyada ijazat do, phir usay kam karke sahi karo.
- Public storage ko private karo.
- Galat setting dhoondo aur theek karo.

### Saboot
- Checklist: “Cloud account mehfooz karne ki 20 settings.”

## Din 36–50: Web aur API Security

### Seekho
- OWASP Top 10
- Broken access control
- Authentication ki kamzoriyan
- API security
- SQL injection aur XSS ki bunyad
- Rate limiting
- Secure headers
- File upload security

### Lab
- Sirf apne lab ya ijazat wale bug bounty target par test karo.
- Har kamzori ke liye likho: masla kya hai, asar kya hai, saboot kya hai, hal kya hai.

### Saboot
- 2 achi bug bounty style reports, chahe wo lab ki hi kyun na hon.

## Din 51–75: Phishing Detection Project Banao

Ye tumhara sab se important project hai.

### Project ka kaam
Koi mashkook email ya link aaye to tool ye check kare:

1. Bhejne wale ka domain asal hai ya nakli
2. SPF theek hai ya nahi
3. DKIM theek hai ya nahi
4. DMARC theek hai ya nahi
5. Link kis website par le ja raha hai
6. Domain kitna purana hai
7. Domain kisi mashhoor company jaisa to nahi lag raha
8. Email mein jaldi, dhamki ya paisay mangne wali zaban hai ya nahi
9. Aakhir mein risk score: kam, darmiyana, zyada
10. Asaan Urdu aur English mein wazahat: ye khatarnak kyun hai aur bande ko kya karna chahiye

### Zaroori baat
Sirf AI model par bharosa mat karo. Pehle asal technical checks lagao, phir AI se asaan wazahat karwao.

### Haftay ke hisaab se banao
- **Hafta 1:** Email aur link lene wala hissa
- **Hafta 2:** SPF, DKIM, DMARC checks
- **Hafta 3:** Domain aur link checks
- **Hafta 4:** Risk score aur report
- **Hafta 5:** Urdu aur English wazahat, testing aur GitHub par saaf presentation

### Saboot
- GitHub par project
- 2 minute ki demo video
- Aik page ki wazahat: masla, hal, aur company ko faida

## Din 76–90: Portfolio aur Job Tayyari

### Banao
- GitHub profile saaf karo
- Phishing project ko sab se upar rakho
- 3 write-ups likho
- 2 bug bounty style reports rakho
- CV mein apna kaam numbers aur saboot ke sath likho

### CV mein ye line tumhara goal hai
“Cloud and Application Security Engineer focused on identity security and phishing detection, with hands-on experience in web security, bug bounty research, and building a phishing detection tool.”

### Apply karo
- Application Security Engineer
- Cloud Security Engineer
- Security Engineer
- SOC Analyst, agar pehli job ke liye zaroorat ho
- Penetration Tester
- Identity Security Engineer

Har job par wahi CV mat bhejo. Job ki zaroorat ke hisaab se apni skill upar neeche karo.

---

# Din 91–180: Level Up

## Cloud ko gehra karo
- Azure security ko aur gehra seekho
- AWS ki bunyad seekho: IAM, S3, EC2, CloudTrail, security groups
- Cloud ki galat settings dhoondna seekho
- Logs se hamla pehchanna seekho

## Detection seekho
- Microsoft Defender ki bunyad
- SIEM kya hota hai
- Alert kaise banta hai
- Phishing, token chori aur mashkook login ke alerts

## Project ko behtar karo
- Company ke liye dashboard banao
- Purani reports save karo
- Ghalat alarm kam karo
- Urdu aur English report behtar karo

## Certificate ka socho
Pehle free seekho. Certificate tab lo jab paisa aur waqt dono hon.

Mumkin raasta:
1. Microsoft SC-900 ki tayyari
2. Microsoft AZ-900 ki tayyari
3. Microsoft SC-300, identity ke liye
4. Baad mein AWS Security ya doosra cloud certificate

Certificate akela job nahi dega. Project, lab aur report ke sath certificate ki qeemat barhti hai.

---

# Har Haftay Ka Check

Har Sunday khud se poochho:

1. Is haftay maine kya seekha?
2. Maine kya banaya?
3. Mera saboot kahan hai?
4. Konsi cheez abhi kamzor hai?
5. Agle haftay ka aik sab se important kaam kya hai?

Agar saboot nahi hai, to samjho hafta sirf dekha hai, banaya nahi.

# Kya Nahi Karna

- Har roz naya topic mat pakro.
- Sirf certificate ke peeche mat bhago.
- Paid model aur monthly fees abhi mat lo.
- Bina ijazat kisi website ya company ko test mat karo.
- Client ka private data free AI model ko mat bhejo.
- Sirf bug bounty par poora career mat rakho.
- Project ko perfect karne ke chakkar mein shuru hi mat roko.

# Pehla Qadam — Aaj Se

Aaj sirf ye teen kaam karo:

1. OpenCode mein aik naya folder banao: `phishing-detection-project`
2. DeepSeek free model se project ka pehla plan likhwao, lekin code khud samajh kar likho.
3. Aik note banao: “Phishing email pehchanne ke 10 nishan.”

Kal se Din 1 wala kaam shuru karo.

## Aakhri Baat

Ethical hacking tumhari taqat hai.
Cloud aur identity tumhara paisa hai.
Phishing detection project tumhari pehchan hai.

Teeno ko mila kar tum wo bande bano ge jise company sirf hire nahi karegi, balke us par bharosa bhi karegi.
