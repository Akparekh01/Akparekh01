[profile-README.md](https://github.com/user-attachments/files/36883436/profile-README.md)
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,100:00FF41&height=120&section=header" width="100%"/>

<div align="center">

```
 █████╗ ██████╗ ██╗████████╗██╗   ██╗ █████╗      ██████╗  █████╗ ██████╗ ███████╗██╗  ██╗██╗  ██╗
██╔══██╗██╔══██╗██║╚══██╔══╝╚██╗ ██╔╝██╔══██╗     ██╔══██╗██╔══██╗██╔══██╗██╔════╝██║ ██╔╝██║  ██║
███████║██║  ██║██║   ██║    ╚████╔╝ ███████║     ██████╔╝███████║██████╔╝█████╗  █████╔╝ ███████║
██╔══██║██║  ██║██║   ██║     ╚██╔╝  ██╔══██║     ██╔═══╝ ██╔══██║██╔══██╗██╔══╝  ██╔═██╗ ██╔══██║
██║  ██║██████╔╝██║   ██║      ██║   ██║  ██║     ██║     ██║  ██║██║  ██║███████╗██║  ██╗██║  ██║
╚═╝  ╚═╝╚═════╝ ╚═╝   ╚═╝      ╚═╝   ╚═╝  ╚═╝     ╚═╝     ╚═╝  ╚═╝╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝╚═╝  ╚═╝
```

### Aditya Parekh · Cybersecurity Graduate Student · RMIT University, Melbourne 🇦🇺
### Building AI systems that are private and secure by design
### Exploring the full spectrum — Offensive | Defensive | Forensics | AI Security

![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&pause=1000&color=00FF41&center=true&vCenter=true&width=650&lines=Masters+in+Cybersecurity+%40+RMIT;Building+Nyx%2C+a+private+AI+assistant;Pinned+TLS+%C2%B7+HKDF+%C2%B7+AES-256-GCM;Your+data+stays+on+your+machine.;Break+it+to+understand+it.+Then+fix+it.)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Aditya_Parekh-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aditya-parekh-4296621a5/)
[![Nyx](https://img.shields.io/badge/Featured-Nyx-00FF41?style=for-the-badge&logo=github&logoColor=black)](https://github.com/Akparekh01/nyx)
![Profile views](https://komarev.com/ghpvc/?username=Akparekh01&color=00ff41&style=for-the-badge&label=PROFILE+VIEWS)

</div>

---

## 🧠 whoami

```yaml
name:       Aditya Parekh
studying:   Masters in Cybersecurity @ RMIT University, Melbourne
focus:      [ai-security, offensive, defensive, forensics]
building:   Nyx — a private, voice-first AI assistant for Windows + Android
approach:   "understand the attack to build the defence"
learning:   [network analysis, malware behaviour, web vulnerabilities]
currently:  breaking things to understand how to fix them
```

---

## 🚀 Featured Project — [Nyx](https://github.com/Akparekh01/nyx)

> **A voice-first AI assistant for Windows and Android that actually runs your PC.**
> No subscriptions. Your files and personal data never leave your machine.

```console
nyx ▸ "open brave and search rtx 5070 reviews"
      ✓ brave · searching "rtx 5070 reviews"

nyx ▸ "lofi on youtube, then mute discord"
      ✓ youtube playing   ✓ discord muted

nyx ▸ "fill a form"
      ✓ boxes found and filled from My details   🔒 the AI only ever saw :NAME:

audio hub ▸ phone → pc
      🔐 fingerprint ✓   key derived from the pairing (HKDF)   every packet AES-256-GCM
```

<table>
<tr>
<td width="50%" valign="top">

### 🔐 Security

- **Encrypted phone ↔ PC audio**: keys derived from the device pairing with HKDF-SHA256, every packet sealed with AES-256-GCM, verified byte-identical across Rust and Kotlin
- **Privacy by placeholder**: personal details become `:NAME:`-style tokens before any AI sees them, and are filled back in locally
- **Fingerprint gate**: opening an audio channel needs the owner's biometric on the phone, even when the PC starts it
- **Clean by design**: no services, no startup entries, no updaters; every helper dies with the app

</td>
<td width="50%" valign="top">

### 🤖 AI

- **Hybrid command engine**: instant local rules first, then the Jev decision model with confidence gates (run · ask "did you mean…?" · ignore)
- **Local speech recognition** with Whisper: your voice is processed on your PC
- **One sentence, many actions**: "open Brave and search X, then pause YouTube"
- **Acts, not just answers**: apps, browser tabs, YouTube, Discord voice, PDF form filling, screen control

</td>
</tr>
</table>

<div align="center">

`Rust` · `Tauri` · `TypeScript` · `Kotlin` · `Jetpack Compose` · `Whisper` · `Jev` · `WASAPI` · `AES-256-GCM`

[![See Nyx](https://img.shields.io/badge/See_Nyx-README_·_architecture_·_security_model-00FF41?style=for-the-badge&logo=github&logoColor=black)](https://github.com/Akparekh01/nyx)

<sub>Source is private; access available on request.</sub>

</div>

---

## 🛠️ Toolbox

<p align="left">
  <img src="https://skillicons.dev/icons?i=py,rust,kotlin,ts,tauri,androidstudio,bash,linux,windows,git,vscode&theme=dark" />
</p>

<table>
<tr><th align="left">🔴 Red Team</th><th align="left">Beginner toolkit</th></tr>
<tr><td><b>Recon & scanning</b></td><td><img src="https://img.shields.io/badge/Nmap-004170?style=flat-square&logo=nmap&logoColor=white" alt="Nmap"/> <img src="https://img.shields.io/badge/Gobuster-B71C1C?style=flat-square" alt="Gobuster"/> <img src="https://img.shields.io/badge/ffuf-B71C1C?style=flat-square" alt="ffuf"/> <img src="https://img.shields.io/badge/Nikto-B71C1C?style=flat-square" alt="Nikto"/> <img src="https://img.shields.io/badge/enum4linux-B71C1C?style=flat-square" alt="enum4linux"/> <img src="https://img.shields.io/badge/theHarvester-B71C1C?style=flat-square" alt="theHarvester"/> <img src="https://img.shields.io/badge/Shodan-B71C1C?style=flat-square&logo=shodan&logoColor=white" alt="Shodan"/></td></tr>
<tr><td><b>Web</b></td><td><img src="https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white" alt="Burp Suite"/> <img src="https://img.shields.io/badge/OWASP_ZAP-00549E?style=flat-square&logo=owasp&logoColor=white" alt="OWASP ZAP"/> <img src="https://img.shields.io/badge/SQLmap-B71C1C?style=flat-square" alt="SQLmap"/></td></tr>
<tr><td><b>Exploitation & post-ex</b></td><td><img src="https://img.shields.io/badge/Metasploit-E34F26?style=flat-square&logo=metasploit&logoColor=white" alt="Metasploit"/> <img src="https://img.shields.io/badge/searchsploit_%2F_Exploit--DB-B71C1C?style=flat-square" alt="searchsploit / Exploit-DB"/> <img src="https://img.shields.io/badge/Netcat-B71C1C?style=flat-square" alt="Netcat"/> <img src="https://img.shields.io/badge/LinPEAS_%2F_WinPEAS-B71C1C?style=flat-square" alt="LinPEAS / WinPEAS"/></td></tr>
<tr><td><b>Passwords & wireless</b></td><td><img src="https://img.shields.io/badge/Hydra-B71C1C?style=flat-square" alt="Hydra"/> <img src="https://img.shields.io/badge/John_the_Ripper-B71C1C?style=flat-square" alt="John the Ripper"/> <img src="https://img.shields.io/badge/Hashcat-B71C1C?style=flat-square" alt="Hashcat"/> <img src="https://img.shields.io/badge/Aircrack--ng-B71C1C?style=flat-square" alt="Aircrack-ng"/></td></tr>
<tr><th align="left">🔵 Blue Team</th><th align="left">Hands-on</th></tr>
<tr><td><b>Malware analysis</b></td><td><img src="https://img.shields.io/badge/Ghidra-0D47A1?style=flat-square" alt="Ghidra"/> <img src="https://img.shields.io/badge/IDA_Free-0D47A1?style=flat-square" alt="IDA Free"/></td></tr>
<tr><td><b>Forensics</b></td><td><img src="https://img.shields.io/badge/Volatility-0D47A1?style=flat-square" alt="Volatility"/> <img src="https://img.shields.io/badge/Autopsy-0D47A1?style=flat-square" alt="Autopsy"/> <img src="https://img.shields.io/badge/FTK_Imager-0D47A1?style=flat-square" alt="FTK Imager"/> <img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white" alt="Wireshark"/></td></tr>
<tr><td><b>Detection & threat intel</b></td><td><img src="https://img.shields.io/badge/VirusTotal-394EFF?style=flat-square&logo=virustotal&logoColor=white" alt="VirusTotal"/> <img src="https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white" alt="Splunk"/> <img src="https://img.shields.io/badge/ELK_Stack-005571?style=flat-square&logo=elastic&logoColor=white" alt="ELK Stack"/> <img src="https://img.shields.io/badge/Sysmon-0D47A1?style=flat-square" alt="Sysmon"/> <img src="https://img.shields.io/badge/Microsoft_Defender-0D47A1?style=flat-square" alt="Microsoft Defender"/></td></tr>
<tr><th align="left">🧪 Labs</th><th align="left">Where I practise</th></tr>
<tr><td><b>Platforms</b></td><td><img src="https://img.shields.io/badge/Kali_Linux-268BEE?style=flat-square&logo=kalilinux&logoColor=white" alt="Kali Linux"/> <img src="https://img.shields.io/badge/HackTheBox-9FEF00?style=flat-square&logo=hackthebox&logoColor=black" alt="HackTheBox"/><!-- TryHackMe: uncomment when you have a profile badge to show
<img src="https://img.shields.io/badge/TryHackMe-212C42?style=flat-square&logo=tryhackme&logoColor=white" alt="TryHackMe"/>
--></td></tr>
<tr><th align="left">🤖 Built Nyx with</th><th align="left">Skills</th></tr>
<tr><td><b>Languages & apps</b></td><td><img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust"/> <img src="https://img.shields.io/badge/Tauri-24C8D8?style=flat-square&logo=tauri&logoColor=black" alt="Tauri"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/> <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin"/> <img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose"/> <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=black" alt="Android"/> <img src="https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54" alt="Python"/></td></tr>
<tr><td><b>AI</b></td><td><img src="https://img.shields.io/badge/Whisper_(local_STT)-412991?style=flat-square&logo=openai&logoColor=white" alt="Whisper (local STT)"/> <img src="https://img.shields.io/badge/Jev_decision_model-1B5E20?style=flat-square" alt="Jev decision model"/> <img src="https://img.shields.io/badge/Intent_routing_%26_confidence_gates-1B5E20?style=flat-square" alt="Intent routing & confidence gates"/></td></tr>
<tr><td><b>Security engineering</b></td><td><img src="https://img.shields.io/badge/TLS_certificate_pinning-1B5E20?style=flat-square" alt="TLS certificate pinning"/> <img src="https://img.shields.io/badge/HKDF--SHA256-1B5E20?style=flat-square" alt="HKDF-SHA256"/> <img src="https://img.shields.io/badge/AES--256--GCM-1B5E20?style=flat-square" alt="AES-256-GCM"/> <img src="https://img.shields.io/badge/Biometric_auth-1B5E20?style=flat-square" alt="Biometric auth"/> <img src="https://img.shields.io/badge/Privacy_by_placeholder-1B5E20?style=flat-square" alt="Privacy by placeholder"/></td></tr>
<tr><td><b>Systems</b></td><td><img src="https://img.shields.io/badge/WASAPI_audio-1B5E20?style=flat-square" alt="WASAPI audio"/> <img src="https://img.shields.io/badge/Win32_%26_Job_Objects-1B5E20?style=flat-square&logo=windows&logoColor=white" alt="Win32 & Job Objects"/> <img src="https://img.shields.io/badge/UDP_%2F_TLS_%2F_mDNS-1B5E20?style=flat-square" alt="UDP / TLS / mDNS"/> <img src="https://img.shields.io/badge/Chromium_extension-1B5E20?style=flat-square&logo=googlechrome&logoColor=white" alt="Chromium extension"/> <img src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="n8n"/></td></tr>
</table>

### 📈 Levelling up

My next focus is **dynamic malware analysis**, the part of the workflow I haven't done hands-on yet:

- [ ] **Sysinternals Suite**: Process Monitor, Process Explorer, Autoruns
- [ ] **ANY.RUN / Hybrid Analysis**: interactive sandboxes
- [ ] **CAPE Sandbox**: self-hosted detonation
- [ ] **FLARE VM / REMnux**: dedicated analysis labs
- [ ] **YARA**: writing detection rules from what I find

---

## 📊 GitHub Activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Akparekh01&show_icons=true&theme=chartreuse-dark&hide_border=true&count_private=true" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Akparekh01&layout=compact&theme=chartreuse-dark&hide_border=true" />

<img src="https://streak-stats.demolab.com?user=Akparekh01&theme=chartreuse-dark&hide_border=true" />

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=Akparekh01&bg_color=0D1117&color=00FF41&line=00FF41&point=FFFFFF&area=true&area_color=00FF41&hide_border=true" />

</div>

---

<div align="center">

**Open to connecting with security and AI folks, researchers, and anyone building in the space.**

[![LinkedIn](https://img.shields.io/badge/Let's_connect-LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aditya-parekh-4296621a5/)

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00FF41,100:0D1117&height=100&section=footer" width="100%"/>
