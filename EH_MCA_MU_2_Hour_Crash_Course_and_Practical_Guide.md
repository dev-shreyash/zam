# Ethical Hacking (EH) Practical - 2-Hour Crash Course

**Prepared from:** `C25012_Shreyash_Bhosale_EH-journal-complete.pdf` (99 pages)

**Purpose:** Understand what each practical is about, when to choose each tool, what it does, how to interpret the result, and which commands or code are relevant in a controlled lab.

> **Lab and safety rule:** Run active tests only against `localhost`, your own isolated virtual machines, or systems for which you have explicit written permission. Do not run denial-of-service tests, credential attacks, ARP spoofing, keyloggers, file-infection code, or exploitation against public websites, college systems, office networks, or other people's devices. The guide gives safe demonstrations and defensive checks where the original journal leaves gaps or describes harmful actions.

---

## 0. The whole subject in one picture

Ethical hacking is an authorised security assessment. You behave like a tester, not like an intruder: define the scope, gather evidence, test only what is permitted, explain the impact, and recommend a fix.

A normal assessment moves through these stages:

1. **Footprinting / reconnaissance:** Learn what is publicly visible about a domain, organisation, or system.
2. **Scanning:** Discover live hosts, open ports, and exposed services.
3. **Enumeration:** Collect more detail about identified services, names, shares, users, versions, and configurations.
4. **Sniffing / monitoring:** Observe network packets to understand communication and troubleshoot suspicious activity.
5. **Vulnerability validation:** Test a suspected weakness in a safe lab, such as DVWA.
6. **Reporting:** Record the aim, tools, procedure, output, interpretation, risk, and preventive measure.

### Tool selection - what should I use?

| What the question asks you to do | Tool / command | Why it fits |
|---|---|---|
| Search publicly indexed pages and files | Google search operators | Search-engine reconnaissance; no direct connection to the target is needed |
| Find domain owner/registrar/name servers | WHOIS / DomainTools | Retrieves domain registration information that is publicly available |
| View an old version of a website | Internet Archive Wayback Machine | Shows saved historical snapshots |
| Trace the origin/authentication of an email | Full email headers + header analyser | Shows the mail path and SPF/DKIM/DMARC results |
| Find DNS records | `nslookup` or `dig` | Resolves domain names and queries DNS record types |
| Find live hosts and open ports | Nmap | Host discovery and port/service scanning |
| Inspect packets | Wireshark | Captures and filters network traffic |
| Detect malicious network behaviour | IDS such as Snort or Suricata | Compares observed traffic with rules/signatures and raises alerts |
| Check local network configuration/connectivity | `ipconfig`, `ping`, `tracert`, `netstat` | Shows local addresses, reachability, route, and connections |
| Learn web vulnerabilities | DVWA + XAMPP | Deliberately vulnerable PHP/MySQL application for a local lab |
| Encrypt/decrypt classical examples | CrypTool or Python Caesar program | Demonstrates plaintext, key, ciphertext, encryption, and decryption |
| Explore a penetration-testing framework | Metasploit Framework | Searches and runs authorised assessment modules |

---

# 1. Practical 1 - Indian Cyberlaw: IT Act 2000 and IT Amendment Act 2008

**Journal location:** Page 1 (the index gives the task; the journal does not include a full written answer for this practical).

### What this practical is asking

Prepare a report explaining the listed sections of the Information Technology Act, the type of cyber conduct they address, likely consequences, preventive measures, and examples/case references.

This is a **law and report-writing practical**, not a command-line practical. Your job is to identify the conduct, match it to the relevant provision, and explain how it can be prevented.

### Section overview for revision

| Section | Main subject in plain English | Example of the kind of conduct |
|---|---|---|
| 43 | Unauthorised access or damage to a computer resource; generally a civil compensation provision | Accessing a system without permission, copying data, introducing malware, disrupting a service, or damaging data |
| 65 | Tampering with computer source documents/code required to be maintained by law | Knowingly concealing, destroying, or altering legally required source code |
| 66 | Computer-related offences: dishonest or fraudulent acts covered by Section 43 become criminal offences | Hacking/data interference done dishonestly or fraudulently |
| 66A | Historically dealt with offensive messages through communication services | **Do not describe this as an enforceable current offence. It was struck down by the Supreme Court on 24 March 2015 and later omitted.** |
| 66B | Dishonestly receiving or retaining stolen computer resources or communication devices | Knowingly receiving a stolen phone or computer resource |
| 66C | Identity theft | Fraudulently using another person's password, electronic signature, or unique identity feature |
| 66D | Cheating by personation using a computer resource | Phishing or online impersonation to cheat someone |
| 66E | Violation of privacy involving images of a person's private area without consent | Capturing or transmitting such an image in circumstances violating privacy |
| 66F | Cyber terrorism | Serious acts falling within the statutory definition, including threats to national security/sovereignty |
| 67 | Publishing or transmitting obscene material electronically | Publishing obscene material in electronic form |
| 67A | Publishing or transmitting material containing sexually explicit acts electronically | Sharing sexually explicit material electronically |
| 67B | Material depicting children in sexually explicit acts, etc. | Publishing, transmitting, or dealing with prohibited child sexual-abuse material |
| 71 | Misrepresentation | Misrepresenting facts to obtain or secure an electronic-signature certificate |
| 72 | Breach of confidentiality and privacy by a person who obtains access under powers conferred by the Act | Improperly disclosing information obtained through authorised access |
| 73 | Publishing an electronic-signature certificate false in certain particulars | Publishing a certificate with required particulars that are false |
| 74 | Publication for fraudulent purpose | Publishing a certificate for a fraudulent purpose |

**Important law update:** The old text of Section 66A still appears in some older textbooks and PDFs, but it is not enforceable. The Supreme Court struck it down in *Shreya Singhal v. Union of India* (24 March 2015). The Ministry of Home Affairs later reiterated that police must not register cases under it. See the official references at the end of this guide.

### How to write the answer for any section

Use this repeatable structure:

1. **Section and heading** - state the number and the statutory topic.
2. **Meaning** - explain what conduct the section covers in one or two sentences.
3. **Example** - give a realistic, non-graphic example.
4. **Consequence** - mention the applicable penalty/compensation only after checking the currently applicable statutory text and amendments. Do not copy an old penalty table without checking its date.
5. **Prevention** - use strong authentication, access control, patching, backups, encryption, user awareness, logging, and prompt reporting as relevant.
6. **Case/reference** - cite a real judgment or official advisory; do not invent a case.

### Quick distinctions examiners may ask

- **Section 43 vs 66:** Section 43 addresses specified unauthorised acts and compensation; Section 66 criminalises the Section 43 acts when done dishonestly or fraudulently.
- **66C vs 66D:** 66C is misuse of another person's identity feature; 66D is cheating by pretending to be someone else using a computer/communication resource.
- **67 vs 67A vs 67B:** obscene material; sexually explicit material; material involving children in sexually explicit acts / related prohibited conduct.
- **66A:** historically listed in the Act, but struck down; do not cite it as a valid current offence.

---

# 2. Practical 2 - Footprinting and Reconnaissance

**Journal location:** Pages 2-24.

### What it means

Footprinting is collecting information about a target before any active test. The journal calls out two broad types:

- **Passive footprinting:** Use public sources without directly probing the target's systems. Examples: search engines, public WHOIS, public website archives, published documents.
- **Active footprinting:** Interact with the target's infrastructure, for example by querying its DNS or probing a host. This may be logged and requires permission.

The objective is to build a profile: domain names, IP ranges, DNS, mail servers, technologies, public pages, and historical changes.

## 2A. Google Hacking / search operators

**Tool:** Google Search.

The journal demonstrates normal keyword search, `OR`, `AND`, quotation marks, the minus sign, `define:`, calculator/conversion shortcuts, and examples such as `related:` and `filetype:pdf` / `site:`-style searches.

### Operators to understand

| Operator | Use | Example against a domain you own or are authorised to assess |
|---|---|---|
| `"exact phrase"` | Find the exact phrase | `"privacy policy" example.org` |
| `OR` | Find either term | `security OR cybersecurity example.org` |
| `-word` | Exclude a word | `example documentation -jobs` |
| `site:` | Restrict results to a domain | `site:example.org annual report` |
| `filetype:` | Restrict by file extension | `site:example.org filetype:pdf brochure` |
| `intitle:` | Search page titles | `site:example.org intitle:contact` |
| `related:` | Look for similar sites; availability can vary | `related:example.org` |
| `define:` | Look up a definition | `define:reconnaissance` |

`AND` is normally implied by putting search terms next to each other, so writing it explicitly often adds nothing. Some older operators shown in older practical journals (for example `cache:` or `info:`) may no longer work consistently. For historical snapshots, use the Wayback Machine instead of relying on Google's old cache operator.

### Procedure

1. Open Google Search.
2. Search for the organisation/domain using a basic keyword query.
3. Narrow results with `site:`, quotation marks, `OR`, `-`, and `filetype:`.
4. Open only information that is publicly intended to be accessible; do not download or expose private data.
5. Record the exact query, date, result title, URL, and what the result indicates.

**Output to record:** Search query + screenshot + result URL + one-sentence interpretation.

## 2B. Website / domain information using WHOIS

**Tool in journal:** DomainTools WHOIS Lookup (`https://whois.domaintools.com/`).

### What WHOIS can tell you

- Registrar (company through which a domain is registered)
- Creation, update, and expiry dates (when available)
- Name servers
- Registration status
- Registrant details when not privacy-protected
- Sometimes IP/hosting/ASN information, depending on the service

### Procedure

1. Open the WHOIS lookup service.
2. Enter a domain, for example `example.org` or a domain assigned by the examiner.
3. Submit the lookup.
4. Note registrar, dates, name servers, domain status, and any available registrant information.
5. Take a screenshot and explain that privacy protection may hide the registrant's personal details.

Optional terminal command (if the `whois` client is installed):

```bash
whois example.org
```

A WHOIS record is not proof of who currently controls the website content. Registration records can be privacy-protected, outdated, or managed by a proxy service.

## 2C. Archived website information

**Tool in journal:** Internet Archive - Wayback Machine (`https://web.archive.org/`).

### Why use it

A website changes over time. The Wayback Machine can show saved historical copies, which helps compare old layouts, pages, links, wording, or public contact details.

### Procedure

1. Open `https://web.archive.org/`.
2. Enter the website URL (for example `https://example.org`).
3. Open the timeline/calendar.
4. Choose a year and a highlighted snapshot date.
5. Open the snapshot and inspect the archived page.
6. Record the snapshot date; do not assume that every page or file was archived.

**Output to record:** Website URL + snapshot date + screenshot + what changed compared with the current site.

## 2D. Tracing a received email

**Journal gap:** The index lists email tracing, but the body pages available in this journal do not show a complete step-by-step procedure. The following is a safe way to understand the task using an email you received yourself.

### What to inspect

- `From`: Displayed sender; can be spoofed.
- `Return-Path`: Envelope return address.
- `Received`: Mail servers that handled the message. Read the chain from the bottom upward to understand the path, while remembering that a sender can forge some lower header lines.
- `Message-ID`: Identifier assigned by a mail system.
- `Authentication-Results`: Results of SPF, DKIM, and DMARC checks.
  - **SPF:** Whether the sending server is authorised by the domain's SPF policy.
  - **DKIM:** Whether a cryptographic signature validates the message/domain association and message integrity.
  - **DMARC:** Policy/alignment result based on SPF and/or DKIM.

### Gmail procedure (your own mailbox)

1. Open the message.
2. Click the three-dot menu beside Reply.
3. Select **Show original**.
4. Inspect the full headers and the SPF/DKIM/DMARC results.
5. Optionally paste the headers into a reputable header analyser. Remove personal addresses or sensitive message content before sharing headers with anyone.
6. Record the sending domain, authentication results, and the visible mail-server path.

**Do not conclude that an email is safe only because the display name looks familiar.** Check the links and attachments separately.

## 2E. Fetching DNS information

**Journal gap:** The index lists DNS lookup, but the body does not provide a complete command sequence. These are standard lookup commands.

### Windows Command Prompt

```bat
nslookup example.org
nslookup -type=A example.org
nslookup -type=AAAA example.org
nslookup -type=MX example.org
nslookup -type=NS example.org
nslookup -type=TXT example.org
```

### Linux / macOS (if `dig` is installed)

```bash
dig example.org A +short
dig example.org AAAA +short
dig example.org MX +short
dig example.org NS +short
dig example.org TXT +short
```

### Record types

- **A:** Domain to IPv4 address.
- **AAAA:** Domain to IPv6 address.
- **MX:** Mail exchange servers.
- **NS:** Authoritative name servers.
- **TXT:** Text records, often used for SPF, verification, and other policies.
- **CNAME:** Alias to another DNS name.

**What to write in the report:** Command used, returned records, what each record type means, and the date/time queried. DNS records can change, and a missing answer does not necessarily mean a domain is malicious or broken.

---

# 3. Practical 3 - Network Scanning, Enumeration and Sniffing

**Journal location:** Pages 25-37.

### Three ideas to separate

- **Host discovery:** Which devices appear to be alive?
- **Port scanning:** Which TCP/UDP ports on a discovered host are open, closed, or filtered?
- **Enumeration:** What service, version, OS, names, shares, or other detail can be identified after discovery?

### Port states

- **Open:** A service is accepting connections on that port.
- **Closed:** The host responded, but no service is listening there.
- **Filtered:** A firewall or other network behaviour prevents Nmap from determining whether it is open or closed.

## 3A and 3B. Nmap port and network scanning

**Tool:** Nmap. The journal uses Windows Command Prompt and demonstrates scans of hosts/domains, individual ports, port ranges, all TCP ports, fast scans, ping/host scans, and OS detection.

> Use the following commands only on your own machine, a lab VM, or an explicitly authorised target. `scanme.nmap.org` is a designated Nmap test host; observe its published usage limits. Do not scan a college/company/public target just because it is reachable.

### Start with your own lab machine

```bash
nmap 127.0.0.1
nmap --open 127.0.0.1
```

### Commands from the journal, explained

```bash
# Show open ports only
nmap --open scanme.nmap.org

# Scan one port (example: HTTP)
nmap -p 80 scanme.nmap.org

# Scan a port range
nmap -p 20-100 scanme.nmap.org

# Scan a specified range (use only on an authorised lab target)
nmap -p 1-200 192.168.56.101

# Scan all TCP ports (slow; lab target only)
nmap -p 1-65535 192.168.56.101

# Fast scan of Nmap's common/top ports
nmap -F 192.168.56.101

# Host discovery on a private lab subnet
nmap -sn 192.168.56.0/24

# OS detection (may require administrator/root privileges)
nmap -O 192.168.56.101

# Service/version detection
nmap -sV 192.168.56.101
```

The journal uses `-sP` for a ping scan. In current Nmap usage, prefer `-sn` for host discovery; `-sP` is an older spelling retained for compatibility in some versions.

### How to read the result

A typical result contains the target host, whether it is up, latency, port number, protocol, state, service name, and possibly a version. Example: `80/tcp open http` means TCP port 80 is open and Nmap identifies an HTTP service there.

### Common options

- `-p 80`: one port.
- `-p 20-100`: a range.
- `-p-`: all TCP ports.
- `-F`: fast scan of common ports.
- `--open`: display open ports.
- `-sn`: host discovery without a port scan.
- `-O`: OS fingerprinting.
- `-sV`: service/version detection.

## 3C. IDS tool

**Journal gap:** The index lists an IDS tool, but the main practical pages do not identify an IDS product or show its configuration/output.

**IDS = Intrusion Detection System.** It monitors a host or network and raises alerts when traffic or activity matches rules, signatures, or behavioural patterns.

- **NIDS:** Network-based IDS; monitors traffic at a network point.
- **HIDS:** Host-based IDS; monitors activity/logs on a device.
- **Signature-based:** Looks for known patterns.
- **Anomaly/behaviour-based:** Looks for activity that differs from an expected baseline.
- **IDS vs IPS:** IDS detects and alerts; an IPS can also block/prevent traffic inline.

Examples of IDS tools are Snort and Suricata. For a viva, be able to explain the job of an IDS, the difference between IDS and IPS, and why alerts need investigation. The journal does not provide a Snort/Suricata installation or rule-writing procedure, so do not claim that it does.

## 3D. Wireshark packet sniffing

**Tool:** Wireshark (GUI) or TShark (terminal). It captures packets from a selected network interface and lets you filter and inspect them.

### Safe local capture procedure

1. Open Wireshark.
2. Select the interface that is actually carrying your traffic (Wi-Fi or Ethernet).
3. Start capture.
4. Generate harmless traffic to your own machine, such as a few pings to `127.0.0.1` (loopback capture availability depends on the OS) or to your own router.
5. Stop capture.
6. Apply a display filter to narrow the packet list.
7. Select a packet and expand the protocol layers to inspect source, destination, ports, flags, and fields.

### Useful display filters

```text
icmp
 dns
 tcp
 udp
 http
 ip.addr == 192.168.56.101
 tcp.port == 80
 tcp.flags.syn == 1
```

Remove the leading space before `dns` if copying it. These are **display filters**, typed in Wireshark's filter bar after capture. Capture filters use a different syntax.

### What the packet layers mean

- **Frame:** Capture-level metadata.
- **Ethernet / Wi-Fi:** Local-link addresses (MAC addresses) and link-layer information.
- **IP:** Source and destination logical addresses.
- **TCP/UDP:** Transport ports and transport behaviour.
- **Application protocol:** HTTP, DNS, TLS, etc.

**Important:** HTTPS/TLS encrypts application contents. You may see endpoints, timing, and handshake metadata, but you should not expect to read protected passwords or page contents from encrypted traffic.

---

# 4. Practical 4 - Malware Threats, Password Attacks, Network Commands and Steganography

**Journal location:** Pages 38-49.

The index lists password cracking, dictionary attack, encrypt/decrypt passwords, DoS, ARP poisoning, network commands, and steganography. The body shifts the labels by one and does not provide a complete hands-on procedure for every item.

## 4A. Password cracking - what it is

Password cracking is the process of testing guesses or recovering a password from a stored/transmitted representation. Security auditors use controlled tests to assess password strength; unauthorised access is illegal and unethical.

Two broad cases:

- **Online guessing:** Attempts are sent to a live login service. Defences include rate limits, lockouts, MFA, monitoring, and bot protection.
- **Offline hash auditing:** A stored password hash is tested locally against candidate passwords. Strong password hashing (Argon2id, scrypt, bcrypt, or PBKDF2 with appropriate settings), unique salts, and strong passwords make this harder.

**Journal gap:** The journal gives a definition but no named cracking tool, hash type, wordlist, or reproducible command. Therefore there is no exact command to memorise from this manual. In an exam, explain the concept, dictionary method, risk, and prevention rather than inventing a command.

## 4B. Dictionary attack

A dictionary attack checks a prepared list of common passwords/words rather than trying every possible character combination.

**Advantages:** Faster than exhaustive brute force for common/weak passwords; uses pre-existing candidate lists.

**Limitations:** It fails when the password is not in the list; strong, unique passphrases make it ineffective.

**Defences:** MFA, password managers, long unique passwords, blocklists of common/known-compromised passwords, rate limiting, and slow salted password hashing.

The journal does not provide a specific tool or complete procedure for this item.

## 4C. DoS - Denial of Service

A DoS attack attempts to make a computer/service unavailable by exhausting bandwidth, connections, CPU, memory, or another resource. A distributed DoS (DDoS) uses many sources.

**Do not run a traffic flood or “ping of death” command.** It can interrupt networks and affect third parties. The journal itself recommends using virtual machines rather than a working environment, but even a VM should be isolated and the activity explicitly authorised.

For a safe practical explanation, describe the concept and show normal connectivity testing with a few packets:

```bat
ping -n 4 127.0.0.1
```

This is **not** a DoS attack; it is a basic connectivity check. Explain that DoS prevention includes rate limiting, upstream DDoS protection, filtering, capacity planning, and incident response.

## 4D. ARP spoofing / ARP poisoning

**Concept from the journal:** ARP maps an IPv4 address to a MAC address on a local network. Devices cache these mappings. An attacker may send false ARP information so that another device associates the wrong MAC address with a trusted IP. This can enable a man-in-the-middle (MITM) position, traffic interception/modification, or disruption.

- **ARP spoofing:** Sending deceptive ARP messages.
- **ARP cache poisoning:** The resulting incorrect mapping in a device's ARP cache.
- **MITM:** Intercepting communication between two parties.
- **Packet sniffing:** Capturing packets as they travel through a network.

**Do not perform ARP poisoning on a real/shared network.** The journal explains the concept but does not show a tool/command sequence for this item.

### Safe Windows inspection commands

```bat
arp -a
ipconfig /all
```

`arp -a` displays the current ARP cache. `ipconfig /all` displays interface addresses, MAC address, DHCP, DNS, and gateway information. An unexpected or changing IP-to-MAC mapping can be a clue, but it is not proof by itself.

Defences include encrypted protocols (HTTPS/SSH), switch protections such as Dynamic ARP Inspection where supported, static mappings for selected critical systems, segmentation, and monitoring for changing/duplicate IP-to-MAC mappings.

## 4E. Network commands: `ipconfig` / `ifconfig`, `ping`, `traceroute`, `netstat`

The journal's heading says `ifconfig`, but its screenshots are from Windows and use `ipconfig`. These commands are operating-system dependent.

### Windows

```bat
ipconfig
ipconfig /all
ping example.org
tracert example.org
netstat -an
netstat -ano
```

### Linux

```bash
ip addr
ip route
ping -c 4 example.org
traceroute example.org
ss -tunap
```

`ifconfig` may be installed on some Linux systems, but `ip addr` is the modern standard command. `netstat` may also be replaced by `ss` on modern Linux systems.

### Purpose and output interpretation

| Command | What it tells you | What to look for |
|---|---|---|
| `ipconfig` / `ip addr` | Local network interfaces and IP addresses | IPv4/IPv6 address, subnet/prefix, interface state |
| `ipconfig /all` | More detailed Windows interface information | Physical/MAC address, DHCP, DNS servers, default gateway |
| `ping` | Whether a host responds to ICMP echo | Replies, latency, packet loss; no reply does not always mean host is down |
| `tracert` / `traceroute` | The routed path toward a destination | Hop numbers, routers, delays, and `*` for unanswered probes |
| `netstat -an` | Listening ports and active connections | Local/foreign endpoint and state such as LISTENING or ESTABLISHED |
| `netstat -ano` | Adds process IDs on Windows | PID can be matched with Task Manager or `tasklist /FI "PID eq 1234"` |
| `ss -tunap` | Linux socket/connection information | TCP/UDP sockets, listening state, process details (permissions may be needed) |

### Important interpretation notes

- **Default gateway:** The router/next hop used to reach other networks.
- **Subnet mask/prefix:** Which addresses are treated as local.
- **TTL:** A hop-limiting field; it is not a direct measure of physical distance.
- **Request timed out:** May mean filtering, no response, congestion, or unreachable host; do not automatically assume an attack.
- **LISTENING:** A service is waiting for incoming connections.
- **ESTABLISHED:** A TCP connection is currently established.

## 4F. Steganography

**Meaning:** Hiding a message inside an ordinary-looking carrier (image, audio, video, text, or network data). Encryption hides the meaning of data; steganography attempts to hide the fact that a message exists.

### Terms

- **Cover image:** Original carrier image.
- **Message:** Data to hide.
- **Stego-image:** Resulting carrier containing hidden data.
- **Stego-key:** Optional key used by the steganography method.

### Types named in the journal

Text, image, audio, video, and network/protocol steganography.

### Journal's simple Windows file-concatenation demonstration

The journal shows a text file (`Msg.txt`), a JPEG (`D1.jpg`), and a `copy` command. The following is the corrected binary-copy form of that demonstration:

```bat
copy /b D1.jpg + Msg.txt Stego.jpg
```

This appends the message bytes after the image bytes. It is a **very basic file-concatenation demonstration**, not strong or robust steganography and not the same as least-significant-bit (LSB) image steganography. It may be detectable by examining the file size or trailing bytes.

To inspect the result, compare the original and output file sizes and open the output image in an image viewer. Keep the original image so the appended bytes can be separated later. Do not use this method to conceal real sensitive information.

---

# 5. Practical 5 - Developing and Implementing Malware

**Journal location:** Pages 50-55.

### Distinguish the terms

- **Virus:** Attaches to a host file/program and spreads when the infected host runs or is shared.
- **Worm:** Self-replicates and spreads across systems/networks without needing to attach to another host program.
- **Trojan:** Appears useful or harmless but performs an undisclosed harmful action when run; it does not need to self-replicate.
- **Keylogger:** Records keystrokes; can be software-based or hardware-based.

## 5A. Keylogger in Python

The journal explains software and hardware keyloggers, including JavaScript/form-based and USB/hardware variants, but the actual Python keylogger source code is not present in the PDF.

A real system-wide keylogger that records keys in the background can capture passwords and private information. I am not turning that into a ready-to-run credential-capture program. To understand file writing in Python, here is a safe substitute that saves only text you explicitly type into its own prompt:

```python
# safe_input_demo.py
# This is NOT a system-wide keylogger. It records only text entered at this prompt.

from pathlib import Path

text = input("Enter a sample string for the EH lab: ")
log_file = Path("sample_input.txt")

with log_file.open("a", encoding="utf-8") as file:
    file.write(text + "\n")

print(f"Saved your explicitly entered text to: {log_file.resolve()}")
```

**What it demonstrates:** taking input, opening a file in append mode, writing a line, and closing the file safely through a context manager.

## 5B. Virus demonstration in the journal

The journal's `Virus.vbs` code displays repeated message boxes. Its `SendKeys` line is commented out, and it does not infect or replicate into other programs. So it is better described as a harmless popup-loop demonstration, not a real virus.

A clean, harmless version for understanding VBScript loops is:

```vbscript
' popup_demo.vbs - harmless demonstration only
Dim i

For i = 1 To 3
    MsgBox "EH lab demonstration - no files are modified."
Next

WScript.Echo "Demonstration completed."
WScript.Quit
```

Save as `popup_demo.vbs` and run it only if VBScript is enabled in your lab environment. It displays three messages and exits. It does not spread, modify files, persist, or collect data.

## 5C. Trojan demonstration in the journal

The journal asks you to create a desktop shortcut and uses a forced-shutdown command as its demonstration. That command can close applications and cause loss of unsaved work. A shortcut that triggers a shutdown is not a full Trojan; it only demonstrates how a deceptive shortcut can execute a command.

For a harmless shortcut demonstration, use **Notepad** as the target instead:

1. Right-click the desktop.
2. Choose **New > Shortcut**.
3. Enter `notepad.exe` as the location.
4. Name it `EH Demo Shortcut`.
5. Finish and open it. Notepad should launch.

If the examiner asks what the dangerous command in the journal does, explain verbally: `/s` requests shutdown, `/f` forces running applications to close, `/t 15` sets a 15-second delay, and `/c` displays a comment. Do not execute it during practice. If a scheduled Windows shutdown has been accidentally started, `shutdown /a` may abort it before the timer expires.

---

# 6. Practical 6 - Hacking Web Servers and Web Applications

**Journal location:** Pages 56-66.

This practical contains three items: Remote File Inclusion, User-Agent spoofing as Googlebot, and a Kaspersky section.

## 6A. Remote File Inclusion (RFI) and Local File Inclusion (LFI)

### Meaning

A file-inclusion vulnerability occurs when an application takes a user-controlled value (often a URL parameter) and uses it to select or include a file without sufficient validation.

- **LFI:** The application includes a file from the server's local filesystem.
- **RFI:** The application includes a file hosted remotely, if the server/runtime is configured to allow it.

### Why it happens

A page parameter is trusted without validation/allow-listing. An attacker may try to make the application include an unintended file. The possible impact depends on the application, server configuration, permissions, and language/runtime.

**Journal gap:** The journal gives the RFI/LFI explanation but does not provide a complete, reliable, reproducible procedure for a separate website. Its DVWA pages later show a local File Inclusion exercise. Use that isolated local DVWA lab for learning rather than testing a real website.

### Prevention

- Do not let users supply filesystem paths or arbitrary URLs.
- Use a strict server-side allow-list of known page/template identifiers.
- Disable remote URL inclusion features unless genuinely required.
- Keep the runtime and framework updated.
- Run the web process with least privilege.
- Store secrets outside the web root and prevent directory traversal.

## 6B. Change Firefox User-Agent to a Googlebot-like string

**What a User-Agent is:** A request header that tells a website which browser/client is making the request. It is text supplied by the client and can be changed. Changing it does not prove that the request really comes from Google; websites can verify genuine crawlers using network checks.

**Procedure shown in the journal (pages 58-61):**

1. Install/open Mozilla Firefox.
2. Visit a browser-identification site such as `https://www.whatismybrowser.com/` and note the current browser identification.
3. Obtain the Googlebot User-Agent string shown in the journal:

```text
Googlebot/2.1 (+http://www.google.com/bot.html)
```

4. In Firefox's address bar, open `about:config` and accept the warning.
5. Search for the preference `general.useragent.override`.
6. If it does not exist, create a **String** preference with that exact name.
7. Set its value to the User-Agent string above and save.
8. Revisit the browser-identification page. It should display the changed User-Agent text.
9. Restore the browser by resetting/removing `general.useragent.override` in `about:config`.

**Interpretation:** This proves that the browser sends the changed label. It does not grant Google's privileges or bypass authentication. Do not use User-Agent spoofing to access hidden/private content or evade website controls.

## 6C. Kaspersky section - important correction

The heading in the journal says **“How to use Kaspersky for Lifetime without Patch.”** However, the pages that follow describe **Kaspersky Endpoint Security Cloud** account/workspace setup, adding users/devices, security profiles, and a 30-day trial. They do not show a legitimate method to obtain a lifetime licence or bypass licensing.

### What the documented workflow actually does

1. Open the Kaspersky Business Hub / Endpoint Security Cloud portal.
2. Create an account.
3. Create a workspace.
4. Complete the initial setup in the management console.
5. Invite users and connect devices.
6. Apply security profiles for the relevant operating systems.
7. Use the embedded trial period; the journal describes a 30-day trial.
8. To continue after the trial, enter a valid commercial activation code or subscription.

**Key point:** A trial is not a lifetime licence. Do not use patches, cracks, or licence bypasses.

---

# 7. Practical 7 - DVWA Installation, File Inclusion, SQL Injection and Session Hijacking

**Journal location:** Pages 67-74.

The practical title printed in this part says “Wireless network hacking, cloud computing security, cryptography,” but its content is actually **DVWA installation**. The index separately lists DVWA, RFI, SQL injection, and session hijacking. The screenshots show XAMPP, MySQL, DVWA configuration, the DVWA security page, and a File Inclusion example. The PDF does not document a complete SQL-injection or session-hijacking procedure.

## 7A. What is DVWA?

**DVWA = Damn Vulnerable Web Application.** It is a deliberately vulnerable PHP/MySQL web application for learning web security in a controlled environment. It should be installed locally or inside an isolated lab VM, never exposed to the public internet.

XAMPP bundles the components used in the journal:

- **Apache:** Web server.
- **MariaDB/MySQL:** Database server.
- **PHP:** Server-side language used by DVWA.
- **phpMyAdmin:** Optional browser-based database management interface bundled with many XAMPP installations.

## 7B. Install DVWA with XAMPP - journal-aligned workflow

The screenshots show Windows, XAMPP Control Panel, Apache and MySQL, a `C:\xampp\htdocs\DVWA-master` folder, and a `config.inc.php` file.

1. Install XAMPP in a lab Windows machine/VM.
2. Download the DVWA source from its official project source or from the class-provided package.
3. Extract the DVWA folder under XAMPP's `htdocs` directory. For example:

```text
C:\xampp\htdocs\dvwa
```

4. Open the XAMPP Control Panel.
5. Start **Apache** and **MySQL/MariaDB**. If a port is already in use, resolve the conflict in the lab setup; do not randomly change ports without updating the URL/configuration.
6. Open the DVWA configuration directory. Depending on the package version, copy the sample config file (often `config.inc.php.dist`) to `config.inc.php` if the latter does not already exist.
7. For a default local XAMPP-only lab, the database settings are typically configured for `127.0.0.1`, database `dvwa`, user `root`, and an empty password only if your local database really has that default. The journal screenshot shows those values. Do not use an empty root password on a production or internet-exposed database.
8. Open the local DVWA setup page. The journal's screenshot shows:

```text
http://localhost/dvwa-master/setup.php
```

Your folder name and Apache port may differ. Use the matching local path (the journal also mentions the XAMPP dashboard on port 8080 in one note, so check the actual port shown by XAMPP).

9. On the setup page, check for configuration errors and click **Create / Reset Database**.
10. Log in using the credentials specified by your DVWA package/class installation instructions.
11. Open **DVWA Security** and choose the low security level only for the intended local demonstration. Higher levels are useful when learning how mitigations change behaviour.

### What the journal's configuration screenshot means

It shows `db_server`, `db_database`, `db_user`, `db_password`, and `db_port` settings. It also shows `allow_url_fopen` and `allow_url_include` notes for file-inclusion exercises. These URL-inclusion settings are dangerous on a real server; only change them in a disposable isolated lab and restore secure settings afterwards.

## 7C. SQL Injection (SQLi)

### Meaning

SQL injection happens when an application builds a database query by directly concatenating untrusted input into SQL. The input changes the structure/meaning of the query instead of being treated as ordinary data.

### Safe local DVWA demonstration

Use only the local DVWA instance you installed, with the security level set to Low for the class demonstration.

1. Sign in to local DVWA.
2. Open **SQL Injection** from the left-hand menu.
3. Enter the normal sample ID shown by the module and observe the returned record.
4. In the local lab only, use the module's standard classroom test input to observe how an unsafe query can return more than the intended record. A common DVWA low-level teaching example is:

```text
1' OR '1'='1' #
```

5. Compare the output with the normal ID query.
6. Explain that the input has changed the query logic, rather than merely supplying a valid ID.

Do not copy this input into a real website's search/login form. The example is for your own local intentionally vulnerable DVWA instance only.

### Prevention

- Use parameterised queries / prepared statements.
- Validate input by expected type/format, but do not rely on validation alone.
- Use a database account with least privileges.
- Avoid displaying detailed SQL errors to users.
- Keep application frameworks and database drivers updated.

Example of a safe prepared-statement pattern in PHP (illustrative):

```php
$stmt = $pdo->prepare('SELECT first_name, last_name FROM users WHERE user_id = :id');
$stmt->execute(['id' => $id]);
$row = $stmt->fetch();
```

## 7D. Session hijacking

### Meaning

A web session lets a website recognise a user across multiple requests. After login, the server usually issues a session identifier (often stored in a cookie). If someone obtains a valid session token, they may be able to impersonate that session until it expires or is invalidated.

### What to understand for the practical/viva

- **Cookie:** Browser-stored value sent with matching requests.
- **Session ID / token:** Random identifier that links requests to server-side session state.
- **Session hijacking:** Unauthorised use of another user's valid session token.
- **Weak Session IDs:** Predictable or poorly generated session identifiers make guessing more feasible.

### Safe way to demonstrate session handling in your own DVWA/browser

1. Sign into your local DVWA instance.
2. Open browser Developer Tools.
3. Locate the site's cookies for `localhost` (often under Application/Storage > Cookies).
4. Identify the session cookie name, commonly `PHPSESSID` in PHP applications.
5. Observe that the browser sends the cookie with subsequent requests to the same site.
6. Log out and confirm that the session is invalidated. Do not copy, share, or replay another person's cookie.
7. If the DVWA module **Weak Session IDs** is part of your class demonstration, inspect it only in the local lab and describe why predictable tokens are unsafe.

### Prevention

- Use long, cryptographically random session identifiers.
- Regenerate the session ID after login and privilege changes.
- Use HTTPS everywhere.
- Set cookies `HttpOnly`, `Secure`, and an appropriate `SameSite` policy.
- Expire sessions on logout and after inactivity.
- Never put session tokens in URLs or logs.

Example PHP session hardening pattern (illustrative):

```php
session_start();
session_regenerate_id(true); // after successful authentication

setcookie('session_example', session_id(), [
    'httponly' => true,
    'secure' => true,     // requires HTTPS
    'samesite' => 'Lax',
]);
```

---

# 8. Practical 8 - Cryptography: CrypTool and Caesar Cipher

**Journal location:** Pages 75-90.

### Basic terms

- **Plaintext:** Original readable message.
- **Ciphertext:** Encrypted output.
- **Key:** Value controlling the transformation.
- **Encryption:** Plaintext to ciphertext.
- **Decryption:** Ciphertext back to plaintext using the correct key.
- **Cipher:** Algorithm used to transform the message.

## 8A. CrypTool 2 GUI workflow

The journal uses the CrypTool wizard and the Classic Encryption/Decryption section.

1. Install and launch CrypTool 2.
2. On the Home screen, choose **New > Wizard**.
3. Select **Encryption/Decryption**.
4. Select **Classic Encryption/Decryption**.
5. Select **Caesar**.
6. Enter the plaintext message (for example `HELLO`) and a key/shift (for example `3`).
7. Choose **Encrypt** and continue to the output.
8. Record the ciphertext.
9. Repeat the wizard, choose **Decrypt**, enter the ciphertext and the same key, and verify that the original plaintext returns.

The journal also names other classic ciphers in CrypTool: Vigenere, Substitution, Enigma, Playfair, ADFGVX, XOR, Transposition, and Scytale. It includes illustrative Playfair, Hill, Vigenere, and Rail Fence outputs. The exact outputs may depend on the selected key, alphabet settings, and padding rules, so record the software's actual output rather than memorising unexplained ciphertext.

## 8B. Caesar cipher - understand the algorithm

A Caesar cipher shifts each alphabetic letter by a fixed number of positions. The alphabet wraps from Z back to A.

For letters represented as numbers 0-25:

- Encryption: `E(x) = (x + k) mod 26`
- Decryption: `D(x) = (x - k) mod 26`

Example from the journal:

```text
Plaintext: HELLO
Shift:     3
Cipher:    KHOOR
```

Another journal example:

```text
Plaintext: ATTACKATONCE
Shift:     4
Cipher:    EXXEGOEXSRGI
```

## 8C. Corrected Python Caesar cipher program

The Python code printed on page 90 has formatting/indentation and input-string issues. This is a corrected, runnable version that preserves spaces and punctuation and handles upper/lowercase letters:

```python
# caesar_cipher.py


def caesar_encrypt(text: str, shift: int) -> str:
    result = []
    shift %= 26

    for char in text:
        if "A" <= char <= "Z":
            result.append(chr((ord(char) - ord("A") + shift) % 26 + ord("A")))
        elif "a" <= char <= "z":
            result.append(chr((ord(char) - ord("a") + shift) % 26 + ord("a")))
        else:
            result.append(char)  # Keep spaces, digits, and punctuation unchanged.

    return "".join(result)


def caesar_decrypt(ciphertext: str, shift: int) -> str:
    return caesar_encrypt(ciphertext, -shift)


if __name__ == "__main__":
    message = "HELLO"
    key = 3

    encrypted = caesar_encrypt(message, key)
    decrypted = caesar_decrypt(encrypted, key)

    print("Plaintext :", message)
    print("Shift     :", key)
    print("Ciphertext:", encrypted)
    print("Decrypted :", decrypted)
```

Run it from the folder containing the file:

```bash
python caesar_cipher.py
```

Expected output:

```text
Plaintext : HELLO
Shift     : 3
Ciphertext: KHOOR
Decrypted : HELLO
```

**Security point:** Caesar, Playfair, Hill, Vigenere, and Rail Fence are historical/classical ciphers for learning. They are not suitable for protecting modern sensitive data. Modern systems use established cryptographic algorithms and protocols.

---

# 9. Practical 9 - Penetration Testing with Metasploit and Metasploitable

**Journal location:** Pages 92-99.

### What each tool is for

- **Metasploit Framework:** A framework for organising vulnerability research and authorised security testing. It has modules for scanners, exploits, payloads, and post-exploitation tasks.
- **Metasploitable:** An intentionally vulnerable operating-system image designed for isolated security training.
- **Nmap:** Finds hosts, ports, and service versions. Metasploit can use Nmap results as part of the assessment workflow.

### Module types named in the journal

1. **Exploit:** Code that takes advantage of a vulnerability.
2. **Payload:** Code/action delivered after an exploit succeeds.
3. **Auxiliary:** Supporting modules such as scanners and service checks; they do not themselves exploit a vulnerability.
4. **Encoder:** Transforms payload representation; it does not make a malicious payload harmless or guarantee evasion.
5. **Evasion:** Attempts to change how activity is represented to avoid some detection mechanisms.
6. **Nops:** No-operation instructions used in certain exploit contexts.
7. **Post:** Modules used after a session/compromise for authorised assessment tasks.

## 9A. Install and open Metasploit (Kali Linux)

The journal shows Kali Linux and uses `apt` plus `msfconsole`. On a current Kali installation, package availability/version may vary; use the distribution's normal package manager and documentation.

```bash
sudo apt update
sudo apt install metasploit-framework
msfconsole
```

At the Metasploit prompt:

```text
help
version
search ssh
search cisco
```

## 9B. Understand the journal's Metasploit commands

```text
help
search <keyword>
info <module-path>
use <module-path>
show options
set <OPTION> <VALUE>
```

- `help`: lists commands.
- `search`: finds modules matching a word/filter.
- `info`: explains a selected module, its references, targets, options, and requirements.
- `use`: selects a module.
- `show options`: displays required/configurable values.
- `set`: sets a value for the currently selected module.

The journal includes search examples such as:

```text
search cisco
search cve:2020 type:exploit platform:-linux ssh
```

It then inspects a module using an `info` command. Reading `info` is not the same as running the module.

## 9C. Safe lab workflow: identify a service, then inspect a scanner module

1. Start your isolated Metasploitable VM and note its **lab-only** IP address.
2. Confirm the Kali VM and Metasploitable VM are on the same isolated host-only/internal virtual network.
3. Scan only that lab IP with Nmap:

```bash
nmap -sV <METASPLOITABLE_LAB_IP>
```

4. Start Metasploit:

```bash
msfconsole
```

5. Search for an SSH version-scanner module:

```text
search ssh_version
```

6. Select the auxiliary scanner returned by your installed version, then inspect its options:

```text
use auxiliary/scanner/ssh/ssh_version
show options
```

7. Set the target to the isolated Metasploitable lab IP and run the **scanner**:

```text
set RHOSTS <METASPLOITABLE_LAB_IP>
run
```

8. Record the detected service/version and explain why version information helps a tester identify outdated software.
9. Exit the console when finished:

```text
exit
```

Module names can differ by installed Metasploit version. Always run `search` and `info` first and verify the module's purpose before selecting it.

### Important correction to the journal's last example

Pages 97-99 select `exploit/linux/ssh/ibm_drm_a3user`, an exploit associated with an **IBM Data Risk Manager** SSH issue. That is not a generic Metasploitable exploit. The text then says to set `RHOSTS` and run `exploit`. Do not copy that procedure blindly or point it at a real host. For this crash course, learn the `search`, `info`, `use`, `show options`, and `set` workflow, then demonstrate the harmless SSH version scanner against your own isolated lab VM. Only run an exploit if the instructor has explicitly assigned that exact vulnerable target in a disconnected lab.

---

# 10. A repeatable practical-exam answer format

For almost any EH practical, explain it in this order:

1. **Aim:** What are you trying to find or demonstrate?
2. **Tool:** Which software/command is appropriate?
3. **Why this tool:** What information does it provide?
4. **Procedure:** What steps did you follow?
5. **Command/input:** What did you enter?
6. **Output:** What appeared on screen?
7. **Interpretation:** What does the result mean?
8. **Precaution / prevention:** How do you perform it legally and how can the weakness be prevented?

### Example report template

```text
Practical No.:
Title:
Aim:
Theory:
Tools / Requirements:
Procedure:
Commands / Inputs:
Output:
Analysis / Interpretation:
Precautions:
Conclusion:
```

Do not write only “command executed successfully.” State what the output proves. For example: “Nmap identified TCP port 80 as open and associated it with HTTP; this indicates a web service is listening on that port.”

---

# 11. Two-hour crash-study plan

Use a timer. The goal is to understand the purpose of each practical and memorise the small set of commands/flows that you can explain.

| Time | What to study | What you must be able to say/do |
|---|---|---|
| 0-7 min | Overall workflow + exam answer format | Explain reconnaissance → scanning → enumeration → analysis/reporting |
| 7-18 min | Practical 1: IT Act | Explain Sections 43/66, 65, 66B-66F, 67/67A/67B, 71-74; remember 66A is struck down |
| 18-33 min | Practical 2: Recon | Search operators, WHOIS, Wayback, email headers, DNS record types/commands |
| 33-50 min | Practical 3: Scanning/sniffing | Nmap flags, port states, Wireshark filters, IDS vs IPS |
| 50-64 min | Practical 4: Threats/network commands/stego | Password vs dictionary attack, DoS, ARP/MITM, `ipconfig`, `ping`, `tracert`, `netstat`, binary copy demonstration |
| 64-74 min | Practical 5: Malware | Virus vs worm vs Trojan vs keylogger; explain why the journal's popup script is not a real virus |
| 74-85 min | Practical 6: Web server | RFI vs LFI, User-Agent override, legitimate Kaspersky trial/licence workflow |
| 85-102 min | Practical 7: DVWA | XAMPP services, database config, setup/reset, SQLi idea, session-cookie idea and defences |
| 102-112 min | Practical 8: Cryptography | Plaintext/key/ciphertext, Caesar shift, CrypTool wizard, Python code |
| 112-120 min | Practical 9: Metasploit + rapid recall | Module types, console commands, safe scanner workflow, explain the IBM-vs-Metasploitable mismatch |

---

# 12. Rapid-fire viva revision

**Q: Footprinting vs scanning?**  
Footprinting collects public/initial information about a target. Scanning actively checks hosts, ports, or services to find what is reachable.

**Q: Active vs passive footprinting?**  
Passive uses public information without directly probing the target. Active interacts with the target and may be logged.

**Q: What is WHOIS?**  
A query service that returns domain-registration information such as registrar, dates, status, and name servers when available.

**Q: What is the Wayback Machine?**  
A service that displays archived snapshots of websites from different dates.

**Q: What is DNS?**  
The system that maps domain names to records such as IP addresses and mail/name servers.

**Q: What is an MX record?**  
A DNS record that identifies mail servers for a domain.

**Q: Port vs service?**  
A port is a numbered communication endpoint; a service is the application/protocol listening on it.

**Q: What is Nmap?**  
A network discovery and security-auditing tool used for host discovery, port scanning, service/version detection, and OS fingerprinting.

**Q: What does `nmap -sn` do?**  
Host discovery without a normal port scan.

**Q: What does `nmap -p 80 host` do?**  
Scans TCP port 80 on the specified authorised host.

**Q: Open vs closed vs filtered?**  
Open means a service is listening; closed means no service is listening; filtered means probes are blocked or inconclusive due to filtering.

**Q: What is enumeration?**  
Collecting detailed information about identified systems/services, such as versions, users, groups, shares, or routing information.

**Q: What is Wireshark?**  
A packet analyser used to capture, filter, and inspect network traffic.

**Q: What is a display filter?**  
A Wireshark expression used after capture to show only packets matching a condition, such as `dns` or `tcp.port == 80`.

**Q: IDS vs IPS?**  
IDS detects and alerts. IPS can additionally block/prevent malicious traffic.

**Q: Dictionary vs brute-force attack?**  
Dictionary tries words from a candidate list; brute force tries combinations systematically.

**Q: DoS vs DDoS?**  
DoS comes from one source or a small number of sources; DDoS uses many distributed sources.

**Q: What is ARP poisoning?**  
Manipulating local ARP mappings so devices associate an incorrect MAC address with an IP address, potentially enabling MITM or disruption.

**Q: What is `ipconfig /all` for?**  
It displays detailed Windows network configuration, including MAC address, DHCP, DNS, IP, subnet, and gateway information.

**Q: What does `ping` test?**  
Basic IP reachability/round-trip response using ICMP; no response alone does not prove a host is offline.

**Q: What does `tracert` show?**  
The sequence of network hops toward a destination, where responses are available.

**Q: What does `netstat -an` show?**  
Listening ports and active network connections using numeric addresses/ports.

**Q: Steganography vs encryption?**  
Encryption hides the meaning of a message; steganography attempts to hide the existence of the message.

**Q: Virus vs worm vs Trojan?**  
A virus attaches to a host file; a worm self-replicates across systems; a Trojan disguises itself as legitimate software.

**Q: What is RFI vs LFI?**  
RFI includes a remotely hosted resource; LFI includes a local server file.

**Q: What is a User-Agent?**  
A request header that identifies the client/browser; it can be changed and is not proof of identity.

**Q: What is DVWA?**  
A deliberately vulnerable PHP/MySQL application used to learn web-application security in a controlled lab.

**Q: What is SQL injection?**  
Untrusted input changes the structure of an SQL query because the application builds queries unsafely.

**Q: How do you prevent SQL injection?**  
Use parameterised queries/prepared statements, least-privileged database accounts, safe error handling, and appropriate input validation.

**Q: What is a session ID?**  
A token that allows the server to associate multiple requests with a logged-in session.

**Q: How do you protect a session?**  
Use random IDs, regenerate after login/privilege changes, HTTPS, `HttpOnly`, `Secure`, suitable `SameSite`, and expiry/logout invalidation.

**Q: What is Caesar cipher?**  
A substitution cipher that shifts alphabetic characters by a fixed key; encryption shifts forward and decryption backward.

**Q: What is plaintext/ciphertext/key?**  
Plaintext is original data, ciphertext is transformed data, and the key controls the transformation.

**Q: What is Metasploit?**  
A framework for authorised penetration testing with exploit, payload, auxiliary, encoder, evasion, NOP, and post modules.

**Q: Exploit vs payload?**  
An exploit takes advantage of a vulnerability; a payload is the action/code delivered in the exploit context.

**Q: What is an auxiliary module?**  
A supporting module such as a scanner or service checker; it is not itself an exploit.

---

# 13. Gaps, corrections, and caveats in the uploaded journal

This section is important: the aim is to help you avoid memorising mistakes or claiming that missing pages contain procedures.

1. **Practical 1:** Page 1 lists IT Act sections, but there is no full legal write-up in the body of the PDF.
2. **Practical 2:** Pages 2-24 show Google search examples, a DomainTools WHOIS lookup, and Wayback snapshots. The index also lists email tracing and DNS, but their full procedures are not present in the body.
3. **Practical 3:** Pages 25-36 contain Nmap examples; page 37 explains Wireshark. The index lists an IDS tool, but no detailed IDS tool setup/rules/output are documented.
4. **Practical 4:** The index and body labels do not line up perfectly. The body gives definitions for password cracking and dictionary attacks, a DoS explanation, ARP poisoning theory, Windows network-command screenshots, and a simple file-concatenation steganography demonstration. It does not provide a reproducible password-cracking tool setup or a safe DoS/ARP-poisoning procedure.
5. **Practical 5:** The PDF describes keyloggers but does not include the promised Python keylogger code. The VBS example is a popup loop, not a self-replicating virus. The shortcut in the Trojan section is a shutdown command, not a complete Trojan implementation.
6. **Practical 6:** The RFI section is mainly conceptual. The Googlebot section shows Firefox User-Agent override steps. The Kaspersky pages describe a legitimate cloud account/workspace setup with a 30-day trial and later commercial activation, not lifetime licensing.
7. **Practical 7:** The section title says wireless/cloud/cryptography, but pages 67-74 demonstrate DVWA setup and File Inclusion. The promised SQL Injection and session-hijacking procedures are not fully documented in the PDF.
8. **Practical 8:** CrypTool/Caesar cipher steps and several classical-cipher examples are present. The Python code on page 90 is broken by formatting/indentation, so use the corrected program in this guide.
9. **Practical 9:** The Metasploit section explains modules and commands. Its final SSH example selects an IBM Data Risk Manager exploit, not a generic Metasploitable module. Do not execute it against an arbitrary host.
10. **Operating system differences:** The practical index mentions `ifconfig`, but the screenshots use Windows `ipconfig`, `tracert`, and `netstat`. Use the command that matches the OS in your lab.
11. **Changing tool versions:** CrypTool, XAMPP, DVWA, Nmap, Firefox, and Metasploit screens/options can differ by version. If a menu name differs, explain the equivalent function rather than claiming the screenshot must be identical.

---

# 14. Authoritative / useful references

- **Information Technology Act, 2000 (India Code):** <https://www.indiacode.nic.in/bitstream/123456789/13116/1/it_act_2000_updated.pdf>
- **Ministry of Home Affairs / Press Information Bureau notice on Section 66A:** <https://www.pib.gov.in/PressReleasePage.aspx?PRID=1735545>
- **Nmap documentation:** <https://nmap.org/book/man.html>
- **Wireshark display-filter reference:** <https://www.wireshark.org/docs/dfref/>
- **Internet Archive Wayback Machine:** <https://web.archive.org/>
- **DomainTools WHOIS lookup (as used in the journal):** <https://whois.domaintools.com/>
- **DVWA project:** <https://github.com/digininja/DVWA>
- **Metasploit documentation:** <https://docs.metasploit.com/>

**Source note:** The nine-practical outline and the journal-specific examples above are drawn from the uploaded 99-page PDF. Where the PDF has an index item but no procedure, that is explicitly labelled as a journal gap and the additional explanation is marked as standard background or a safe lab workflow.

---

# APPENDIX A — MCA MU EH PRACTICAL PYQ ANSWER BANK (NOVEMBER 2024)

**Source:** The separate 15-page PDF uploaded as `Ethical hacking .pdf`. The photographed slips are headed **University of Mumbai, Practical Examination — November 2024, M.C.A. Semester III, Laboratory MCALE334 [Ethical Hacking Lab]**. The instructions visible on the slips specify **3 hours, 30 marks**, with viva during or after the practical if required. The photographed variants repeatedly use three 10-mark tasks. This appendix answers each distinct question appearing across the uploaded slips. Repeated questions are consolidated rather than copied several times.

**How to use this appendix:** Read the question wording first, then follow the matching answer. Replace `<LAB_IP>`, `<DOMAIN>`, filenames and example values with the values given by the examiner. Use only `localhost`, your own isolated virtual machines, or systems for which you have explicit written permission. The slips sometimes name public domains; do not assume that a past exam example grants permission to scan those domains today.

## A1. PYQ coverage map

| Uploaded slip PDF page | Tasks visible on that page |
|---:|---|
| 1 | Nmap: open ports, port 80, ports 1–200, all ports 1–65535, top 100; IT Act Sections 66E/66F; Caesar cipher |
| 2 | Dictionary attack; website information using WHOIS; archived website; trace received email; DNS; CrypTool + Caesar cipher |
| 3 | Password cracking and dictionary attack; Remote File Inclusion; implement a virus |
| 4 | DNS for indiana.edu and gmail.com; Nmap port-scan variations; WHOIS |
| 5 | Five Google Hacking operators; IT Act Sections 67A/67B; session hijacking |
| 6 | Google operators: allinanchor, inanchor, allintext, intext, intitle; SQL injection; Python keylogger |
| 7 | Password cracking and dictionary attack; RFI; Trojan |
| 8 | Nmap: open ports, one port, range, all ports, top 50; steganography; virus |
| 9 | Google operators; RFI; Python keylogger |
| 10 | SQL injection; IT Act Sections 66C/66D |
| 11 | Nmap ping scan and host scan; Wireshark sniffing; virus |
| 12 | Wireshark capture/filter/analysis; CrypTool Caesar, substitution and Playfair; MD5 hashes for two supplied strings |
| 13 | DNS for indiana.edu and gmail.com; Nmap scan variants; WHOIS |
| 14 | Nmap port-scan variants; Google operators; dictionary attack |
| 15 | Steganography; IT Act Sections 66D/66E; SQL injection |

---

# A2. Nmap / Npcap — complete port-scanning PYQ answer

**Appears on slip PDF pages:** 1, 4, 8, 13 and 14.

**Aim:** Use Nmap to scan a permitted target and prepare an analysis report showing open ports for different scan selections.

### What to use and why

- **Nmap** is the scanner. It sends probes to a target and reports host/port/service information.
- **Npcap** is a packet-capture driver used by Nmap and other Windows networking tools. It is not itself a port-scanning application. Install Nmap for the scan; allow its Npcap component if the installer asks.
- `127.0.0.1` means the local computer (loopback). It is a suitable basic practice target, although only ports with listening services will show as open.
- A port is a numbered logical endpoint used by a network service. Common examples: 22 SSH, 53 DNS, 80 HTTP, 443 HTTPS and 3306 MySQL.

### Step 1 — Confirm that Nmap is installed

Open Command Prompt or PowerShell:

```powershell
nmap --version
```

If Windows reports that `nmap` is not recognised, open the Nmap installation folder or add its install directory to PATH, then reopen the terminal.

### Step 2 — Run each requested scan

Use `127.0.0.1` for a local demonstration. If the examiner provides a lab target, replace it with that authorised IP.

```bash
# 1. Scan the target and display only open ports
nmap --open 127.0.0.1

# 2. Scan only port 80
nmap -p 80 127.0.0.1

# 3. Scan ports 1 through 200
nmap -p 1-200 127.0.0.1

# 4. Scan the complete TCP port range (1 through 65535)
nmap -p 1-65535 127.0.0.1

# 5. Scan Nmap's 100 most common ports
nmap --top-ports 100 127.0.0.1

# Some slips/manual pages use -F for the fast scan (top 100 TCP ports)
nmap -F 127.0.0.1

# The separate 50-port question
nmap --top-ports 50 127.0.0.1
```

**Meaning of the options**

| Option | Meaning |
|---|---|
| `--open` | Show only ports in an open state in the results |
| `-p 80` | Scan only port 80 |
| `-p 1-200` | Scan the inclusive range 1–200 |
| `-p 1-65535` | Scan all TCP port numbers in the standard range |
| `--top-ports 100` | Scan the 100 most common ports according to Nmap's frequency database |
| `--top-ports 50` | Scan the 50 most common ports |
| `-F` | Fast scan; normally the top 100 common ports |

### Step 3 — Understand the output

An Nmap result commonly contains:

- **Host is up:** Nmap received enough response to consider the host reachable.
- **PORT:** Port number and protocol, for example `80/tcp`.
- **STATE:** `open`, `closed` or `filtered`.
- **SERVICE:** Nmap's best-known service name for that port.

| State | Meaning |
|---|---|
| Open | A service is listening and accepting connections on that port |
| Closed | The host is reachable, but no service is listening on that port |
| Filtered | A firewall/filter prevents Nmap from determining whether it is open or closed |

Do not write that every open port is automatically a vulnerability. The service, version, configuration, exposure and business need must be assessed.

### Step 4 — Save the output for the report

```bash
nmap --open -oN nmap-open-ports.txt 127.0.0.1
```

`-oN` saves normal-format output. Take a screenshot showing the command and the result. Include the target, date/time, tool version and a short interpretation in the report.

### Additional Nmap commands that appear in the journal

```bash
# Host discovery / ping scan of one authorised host
nmap -sn 127.0.0.1

# Discover devices on your own lab subnet (example subnet only)
nmap -sn 192.168.1.0/24

# Operating-system guess; may need elevated privileges and may be inaccurate
nmap -O 127.0.0.1

# Service/version detection on selected ports
nmap -sV -p 1-200 127.0.0.1
```

The older journal uses `-sP` for ping scanning. In current Nmap, use `-sn`; `-sP` is the older alias. Host discovery results can be affected by firewalls, Wi-Fi client isolation and the discovery method.

### What if the result shows no open ports?

That can be a valid result. It may mean no service is listening on the selected ports. For a more useful local demonstration, start a local service first (for example, a local web server), then scan the specific port you chose. Do not start services exposed to the public internet just to create an exam screenshot.

### Short conclusion to write

> Nmap was used to discover open ports on the authorised target. The scans were performed for a single port, a specified range, the complete TCP port range and the most common ports. The output identified the reachable host and the port states/services. Open ports should be reviewed to confirm that only required services are exposed and that they are securely configured.

---

# A3. Google Hacking — five operators asked in the slips

**Appears on slip PDF pages:** 5, 6, 9 and 14.

**Aim:** Demonstrate five Google search operators and explain how they narrow search results.

Google Hacking (Google dorking) is the use of advanced search operators to make a search more precise. It is passive search-engine reconnaissance: it searches content already indexed by Google. It does not grant permission to access a site or bypass its authentication.

### Five exact operators from the question

| Operator | What it searches | Safe example query |
|---|---|---|
| `allinanchor:` | Pages whose inbound link anchor text contains all the words following the operator | `allinanchor: ethical hacking` |
| `inanchor:` | Pages with a specified word/phrase in link anchor text | `inanchor: cybersecurity university` |
| `allintext:` | Pages where all the specified words appear in the page text | `allintext: network security awareness` |
| `intext:` | Pages containing a specified word/phrase in the page text | `intext: cybersecurity site:example.edu` |
| `intitle:` | Pages with a specified word/phrase in the HTML page title | `intitle: "privacy policy" site:example.edu` |

### Procedure

1. Open Google.
2. Enter one operator query at a time.
3. Record the exact query used.
4. Review the visible result titles, URLs and snippets.
5. Capture a screenshot of the search and results.
6. Explain what the operator filtered for.

### A simple report example

**Query:** `intitle: "privacy policy" site:example.edu`

**Purpose:** Search within the example.edu domain for pages whose page title includes the phrase “privacy policy”.

**Observation:** Search results may show policy pages from the selected domain. Google may change or limit operator behaviour, so results can vary.

**Important:** Do not use search operators to locate or expose other people's private data, credentials, administrative interfaces or sensitive files. For an exam answer, use harmless public information and an organisation/domain you are authorised to assess.

### Extra operators shown in the practical journal

```text
"exact phrase"        Search for an exact phrase
OR                     Either term may appear
AND                    Both terms should appear
-site:example.com      Exclude a domain
site:example.com       Limit results to one domain
filetype:pdf           Limit results to PDF files
```

---

# A4. Website information using WHOIS / DomainTools

**Appears on slip PDF pages:** 2, 4 and 13.

**Aim:** Find publicly available registration information about a domain.

### What WHOIS tells you

WHOIS is a query service/protocol for domain registration data. Depending on registry policy and privacy protection, a result may show:

- Domain name and registry/registrar.
- Creation, update and expiry dates.
- Domain status codes.
- Name servers.
- Registrant/contact information, which may be redacted or privacy-protected.

### Procedure using the website in the slip

1. Open [DomainTools WHOIS](https://whois.domaintools.com/).
2. Enter a domain you are permitted to research, for example `example.com`.
3. Click Search.
4. Review the domain profile and WHOIS record.
5. Record registrar, dates, name servers, status and any publicly visible registrant details.
6. Take a screenshot and explain what the fields mean.

### Command-line alternative

On Linux/macOS, if the `whois` utility is installed:

```bash
whois example.com
```

On Windows, the DomainTools web interface is the straightforward method unless a WHOIS client has been installed separately.

### Difference: WHOIS vs DNS

- WHOIS asks: **Who registered/maintains the domain, and what registration information is published?**
- DNS asks: **What IP addresses and service records does this domain resolve to?**

Do not confuse registrar, registrant and hosting provider. They can be different organisations.

---

# A5. Archived website using the Wayback Machine

**Appears on slip PDF page:** 2.

**Aim:** Find historical snapshots of a website.

### Tool

[Internet Archive — Wayback Machine](https://web.archive.org/)

### Procedure

1. Open the Wayback Machine.
2. Enter the full website address, for example `https://example.com`.
3. Press Enter/Search.
4. Review the timeline/calendar showing years with saved captures.
5. Select a year, then a highlighted date/time.
6. The archived copy opens, if a successful capture exists.
7. Record the chosen snapshot date and what page/content is visible.

### What to explain

The Wayback Machine is useful for historical research, checking old website layouts, reviewing previously published policies, or understanding how public content changed over time. It is not a complete backup: some pages, images, scripts or dynamic content may be missing. A snapshot timestamp is the archive capture time, not necessarily the exact original publication date.

---

# A6. Trace a received email and generate a report

**Appears on slip PDF page:** 2.

**Aim:** Inspect the technical email headers to understand the route and authentication results of a received message.

### What is an email header?

An email header is metadata attached to a message. It can include `From`, `To`, `Date`, `Subject`, `Message-ID`, `Received`, `Return-Path`, `Authentication-Results`, `SPF`, `DKIM` and `DMARC` information.

### Procedure in Gmail

1. Open the received email.
2. Click the three-dot menu next to Reply.
3. Select **Show original**.
4. Review the original headers and authentication results.
5. Note the `Received` lines, `Message-ID`, sending domain and SPF/DKIM/DMARC outcomes.
6. If required, use the built-in view or a reputable header analyser. Do not paste confidential email content or personal data into an unknown website.

### Procedure in Outlook

Open the message's message details / view source / internet headers option (the exact menu differs between Outlook web and desktop versions), then inspect the raw headers.

### How to interpret the important fields

| Header | Meaning |
|---|---|
| `From` | Displayed sender address; it can be spoofed in some circumstances |
| `Return-Path` | Envelope return address used for delivery/bounces |
| `Received` | Server hop information added during delivery |
| `Message-ID` | Identifier assigned to the message |
| `Authentication-Results` | Receiving system's authentication evaluation |
| SPF | Checks whether the sending server is authorised by the domain's SPF policy |
| DKIM | Verifies a cryptographic signature associated with the sending domain |
| DMARC | Applies the domain's policy to SPF/DKIM alignment and reports outcomes |

**Reading route information:** `Received` headers are prepended by each receiving mail server. Read the chain from the oldest hop (usually the bottom relevant `Received` line) toward the newest hop to understand the delivery sequence. Mail providers may hide or replace the sender's originating IP, so the header may not reveal the sender's personal device or physical location.

### Report template

- **Aim:** To inspect the header of a received email and analyse its delivery path.
- **Tool:** Gmail/Outlook “Show original” or message-header viewer.
- **Procedure:** Open message → display original headers → inspect Received and authentication fields.
- **Observation:** Record the visible sender domain, Message-ID, mail-server hops, SPF result, DKIM result and DMARC result.
- **Conclusion:** Headers provide technical routing and authentication evidence, but a header alone is not proof of a person's identity or physical location.

---

# A7. DNS information — indiana.edu and gmail.com

**Appears on slip PDF pages:** 2, 4 and 13.

**Exact task:** Fetch DNS information for `www.indiana.edu` and `www.gmail.com` / `gmail.com`, including IP address and aliases, using Command Prompt, `ping` and `nslookup`.

### What DNS does

DNS (Domain Name System) translates human-readable domain names into records used by computers and services. The returned IP addresses can change and may differ by location, resolver, CDN, load balancing or time. Therefore, do not memorise a fixed IP as the answer; run the command during the practical and record the actual result.

### Windows Command Prompt commands

```cmd
:: Query the default DNS records for the domain
nslookup www.indiana.edu
nslookup www.gmail.com

:: Ask for IPv4 (A) records
nslookup -type=A www.indiana.edu
nslookup -type=A www.gmail.com

:: Ask for IPv6 (AAAA) records
nslookup -type=AAAA www.indiana.edu
nslookup -type=AAAA www.gmail.com

:: Ask for mail exchanger records
nslookup -type=MX indiana.edu
nslookup -type=MX gmail.com

:: Ask for name-server records
nslookup -type=NS indiana.edu
nslookup -type=NS gmail.com

:: Ping each name; the first line commonly shows the resolved address
ping -n 4 www.indiana.edu
ping -n 4 www.gmail.com

:: Reverse lookup an IP where reverse DNS is published
nslookup <IP_ADDRESS>
```

Some versions of `nslookup` display `Name`, `Address` and `Aliases`. If no alias is returned, record “No alias displayed by this resolver” rather than inventing one.

### Linux/macOS alternatives

```bash
dig www.indiana.edu A
dig www.gmail.com A
dig gmail.com MX
dig indiana.edu NS
host www.indiana.edu
host www.gmail.com
ping -c 4 www.indiana.edu
```

### How to write the output table

| Domain queried | Record type | Actual answer from your run |
|---|---|---|
| `www.indiana.edu` | A / IPv4 | Fill from `nslookup` |
| `www.indiana.edu` | AAAA / IPv6 | Fill from `nslookup` if present |
| `gmail.com` | A / IPv4 | Fill from `nslookup` |
| `gmail.com` | MX | Fill from `nslookup -type=MX` |
| `gmail.com` | NS | Fill from `nslookup -type=NS` |

### What if ping fails?

A failed ping does not always mean DNS is broken. The name may resolve correctly while ICMP echo requests are blocked. Use `nslookup`/`dig` to test DNS separately from `ping`, which tests reachability using ICMP.

---

# A8. Password cracking, MD5 and dictionary attack

**Appears on slip PDF pages:** 2, 3, 7, 12 and 14.

The uploaded PYQs ask for password cracking/dictionary attack and, on one slip, explicitly ask to generate MD5 hashes for:

1. `Admin12345`
2. `Ethical@#$%Hacking`

### Important distinction

- **Encryption** is designed to be reversible with the correct key.
- **Hashing** is designed to be one-way. MD5 is a hash function, not encryption; it cannot be “decrypted” in the normal sense.
- A dictionary attack takes candidate words, hashes each one with the same algorithm and compares the result with the stored hash.
- Password auditing should be performed only on hashes you own or have permission to test. Do not try passwords against real accounts or online login pages.

### A. Generate the two MD5 values

The slip mentions [MD5 Hash Generator](https://www.md5hashgenerator.com/). If you use the website, enter the exact text with the exact letter case and punctuation. These are the expected MD5 values for the exact strings shown in the question:

| Original text | MD5 hash |
|---|---|
| `Admin12345` | `e66055e8e308770492a44bf16e875127` |
| `Ethical@#$%Hacking` | `698543190dc248f71d96e5a4f1dd0bd2` |

You can independently generate the hash locally using Python:

```python
import hashlib

words = ["Admin12345", "Ethical@#$%Hacking"]

for word in words:
    md5_hash = hashlib.md5(word.encode("utf-8")).hexdigest()
    print(f"Text: {word}")
    print(f"MD5 : {md5_hash}\n")
```

Run:

```bash
python md5_hash.py
```

### B. Implement a small offline dictionary attack in Python

This educational program compares a tiny in-memory list against a known MD5 hash. It does not connect to any website, account or network. It is intentionally limited to a few demonstration candidates.

Save as `dictionary_attack.py`:

```python
import hashlib

# MD5 hash of the known lab string: Admin12345
target_hash = "e66055e8e308770492a44bf16e875127"

# Small demonstration dictionary; no network/login attempts are made.
wordlist = [
    "admin",
    "password",
    "Admin123",
    "admin12345",
    "Admin12345",
    "EthicalHacking",
]

found = False

for candidate in wordlist:
    candidate_hash = hashlib.md5(candidate.encode("utf-8")).hexdigest()
    print(f"Trying {candidate!r} -> {candidate_hash}")

    if candidate_hash == target_hash:
        print(f"\nMatch found: {candidate}")
        found = True
        break

if not found:
    print("\nNo match found in this demonstration dictionary.")
```

Run:

```bash
python dictionary_attack.py
```

Expected outcome: `Admin12345` is found because it is present in the demonstration list and its hash matches the target hash.

### C. What if the question says “password cracking” rather than “dictionary attack”?

Write this explanation:

> Password cracking is the process of testing candidate passwords against a stored password hash or other password-verification data. A dictionary attack tests likely words from a prepared list. Brute force systematically tries combinations. A dictionary attack is usually faster for common/weak passwords, but it may fail when the password is unique and not in the wordlist.

### D. Why MD5 is not suitable for real password storage

MD5 is fast and outdated for password storage. A modern system should use a dedicated password-hashing function such as Argon2id, bcrypt, scrypt or PBKDF2 with a unique salt and appropriate work factor. Never store users' passwords as plain text or as a bare MD5 hash.

---

# A9. Caesar cipher — programming implementation and worked example

**Appears on slip PDF pages:** 1 and 2; CrypTool cipher PYQs also appear on page 12.

**Aim:** Implement Caesar cipher encryption and decryption using any programming language.

### Principle

Caesar cipher is a substitution cipher. Each alphabetic character is shifted by a fixed number of positions. The shift is the key. The alphabet wraps around after Z.

For letters represented as numbers A=0 through Z=25:

- Encryption: `E(x) = (x + k) mod 26`
- Decryption: `D(x) = (x - k) mod 26`

Example:

```text
Plaintext : HELLO
Key       : 3
Ciphertext: KHOOR
```

### Correct, runnable Python program

Save as `caesar_cipher.py`:

```python
def caesar_encrypt(text: str, shift: int) -> str:
    result = []
    shift %= 26

    for char in text:
        if "A" <= char <= "Z":
            base = ord("A")
            result.append(chr((ord(char) - base + shift) % 26 + base))
        elif "a" <= char <= "z":
            base = ord("a")
            result.append(chr((ord(char) - base + shift) % 26 + base))
        else:
            # Keep spaces, numbers and punctuation unchanged.
            result.append(char)

    return "".join(result)


def caesar_decrypt(ciphertext: str, shift: int) -> str:
    return caesar_encrypt(ciphertext, -shift)


if __name__ == "__main__":
    plaintext = input("Enter plaintext: ")
    shift = int(input("Enter shift key: "))

    encrypted = caesar_encrypt(plaintext, shift)
    decrypted = caesar_decrypt(encrypted, shift)

    print("Plaintext :", plaintext)
    print("Shift key :", shift)
    print("Ciphertext:", encrypted)
    print("Decrypted :", decrypted)
```

Run:

```bash
python caesar_cipher.py
```

Test:

```text
Enter plaintext: HELLO
Enter shift key: 3
Plaintext : HELLO
Shift key : 3
Ciphertext: KHOOR
Decrypted : HELLO
```

### Explanation of important code

- `ord(char)` converts a character into its Unicode number.
- `chr(number)` converts a number back into a character.
- Subtracting `ord("A")` or `ord("a")` converts the letter to a zero-based position.
- `% 26` wraps the value around the 26-letter alphabet.
- Decryption uses a negative shift.
- Non-letter characters are preserved unchanged.

---

# A10. CrypTool 2 — Caesar, substitution and Playfair

**Appears on slip PDF pages:** 2 and 12.

**Aim:** Use CrypTool 2 to encrypt and decrypt a text/password using Caesar, substitution and Playfair ciphers.

### Common CrypTool wizard procedure

1. Install and open CrypTool 2.
2. Select **New → Wizard**.
3. Choose **Encryption/Decryption**.
4. Choose **Classic Encryption/Decryption**.
5. Select the requested algorithm.
6. Enter the plaintext/message and the required key.
7. Choose **Encrypt** and record the ciphertext.
8. Repeat the wizard with **Decrypt**, entering the ciphertext and the same key.
9. Confirm that the original plaintext is recovered.
10. Capture screenshots of the algorithm selection, input/key and output.

The exact button placement may vary slightly between CrypTool versions, but the wizard choices remain the same general flow.

### A. Caesar cipher

- Key: numeric shift value (example: 3).
- Rule: every letter shifts by the same number of positions.
- Example: `HELLO` with key 3 becomes `KHOOR`.
- Decrypt with the same shift in the reverse direction.

### B. Simple substitution cipher

- Key: a substitution alphabet/permutation mapping each plaintext letter to a corresponding ciphertext letter.
- Unlike Caesar, the mapping is not necessarily a uniform shift.
- Encryption replaces each letter according to the mapping.
- Decryption uses the inverse mapping.

For a report, show the entered plaintext, substitution key/mapping, ciphertext and decrypted plaintext. Make sure the decrypt operation uses the matching inverse mapping/key.

### C. Playfair cipher

Playfair encrypts pairs of letters (digraphs), not one letter at a time.

General process:

1. Choose a keyword.
2. Build a 5×5 key square using the keyword followed by the remaining alphabet letters. I and J are commonly combined to fit 25 cells.
3. Remove repeated letters from the keyword while constructing the square.
4. Split the plaintext into pairs. If a pair contains repeated letters, insert a filler (often X); if one final letter remains, add a filler.
5. Apply the Playfair rules:
   - Same row: replace each letter with the letter immediately to its right (wrap around).
   - Same column: replace each letter with the letter immediately below it (wrap around).
   - Rectangle: replace each letter with the letter in its own row and the other letter's column.
6. Decrypt using the reverse row/column movement; rectangle rule uses the same rectangle corners.

In CrypTool, enter the same keyword/key when asked. Record the exact tool output rather than manually guessing it. A mismatch in I/J handling, filler choice or key-square construction can change the output.

### Short conclusion

> CrypTool 2 was used to perform classical encryption and decryption. The selected cipher and key transformed the plaintext into ciphertext. Decryption with the correct key recovered the original message. Classical ciphers are useful for learning but are not suitable for protecting modern sensitive data.

---

# A11. Wireshark — capture, filter and analyse packets

**Appears on slip PDF pages:** 11 and 12.

**Aim:** Demonstrate network sniffing using Wireshark, capture packets, apply filters and inspect packet details.

### What Wireshark does

Wireshark is a packet analyser. It captures traffic from a selected network interface and presents packet information by protocol, source, destination, time and details. It is used for troubleshooting and protocol analysis. It does not automatically mean that the captured packets are malicious.

### Procedure

1. Install Wireshark. On Windows, install/allow Npcap when prompted so Wireshark can capture packets.
2. Open Wireshark.
3. Select the active interface (Wi-Fi or Ethernet). The small traffic graph can help identify the active interface.
4. Double-click the interface or click Start.
5. Generate a little test traffic by opening a known website or running `ping` to a host you are permitted to contact.
6. Stop the capture.
7. Enter a display filter in the filter bar.
8. Select a packet to inspect its packet-details pane and raw bytes.
9. Save the capture as a `.pcapng` file if required.

### Useful display filters

```text
dns
http
https
tcp
udp
icmp
arp
ip.addr == 127.0.0.1
tcp.port == 80
tcp.port == 443
dns.qry.name
```

A **display filter** only changes which captured packets are shown; it does not change the underlying capture. Capture filters are different and determine which traffic is collected from the start.

### What to inspect in a packet

- Frame: capture metadata, packet length and timestamp.
- Ethernet: source and destination MAC addresses.
- IP: source and destination IP addresses.
- TCP/UDP: source/destination ports and transport details.
- DNS: query name and response records.
- HTTP: request/response fields when visible; HTTPS content is encrypted in normal captures.

### Questions you may be asked

- **What is sniffing?** Capturing and inspecting packets travelling across a network.
- **What is a protocol?** A set of communication rules, such as TCP, UDP, DNS or HTTP.
- **Can Wireshark read HTTPS passwords?** Not from an ordinary encrypted HTTPS capture. The payload is encrypted unless the user has the relevant authorised decryption material/session secrets.
- **What is a filter?** A condition used to show packets of interest.
- **Wireshark vs Nmap?** Wireshark observes/analyses packets; Nmap actively probes hosts and ports.

### Short conclusion

> Wireshark captured packets from the selected interface. Display filters were applied to isolate protocols such as DNS, TCP, UDP and ICMP. Packet details were inspected to identify source/destination addresses, ports and protocol information.

---

# A12. SQL Injection — safe demonstration in local DVWA

**Appears on slip PDF pages:** 6, 10 and 15.

**Aim:** Demonstrate SQL injection against a deliberately vulnerable local website and explain prevention.

### Concept

SQL injection occurs when an application places untrusted user input directly into an SQL query. An attacker may change the intended query logic. It is a web-application vulnerability caused by unsafe query construction, not a problem with SQL itself.

### A. Prepare the authorised lab

1. Install XAMPP.
2. Start Apache and MySQL/MariaDB in the XAMPP Control Panel.
3. Extract DVWA into the XAMPP `htdocs` directory, e.g. `C:\xampp\htdocs\DVWA`.
4. Configure the database connection in DVWA's `config.inc.php` to match the local MariaDB setup.
5. Open `http://127.0.0.1/DVWA/setup.php` (or the correct extracted-folder path).
6. Click **Create / Reset Database**.
7. Log in to the local DVWA instance using the lab credentials shown in the installed version/readme. Change defaults if your lab configuration requires it.
8. Open **DVWA Security** and choose **Low** only for the isolated classroom demonstration.

Your uploaded manual's pages 67–74 show XAMPP, the `htdocs`/DVWA folder, `config.inc.php`, database setup and DVWA's security-level menu. Do not expose this deliberately vulnerable application to the internet or a shared network.

### B. Demonstration in DVWA

1. Open the SQL Injection module in DVWA.
2. Enter a normal test ID such as `1` and observe the returned test record.
3. In the **local DVWA low-security lab only**, use a benign logic-changing test input such as:

```text
1' OR '1'='1' #
```

4. Submit and compare the output with the normal ID lookup.
5. Record what changed and explain that the input altered the SQL condition.
6. Reset the lab after the exercise if needed.

This demonstration must stay inside your own DVWA instance. Do not test public sites, college sites, office applications or real accounts.

### C. Vulnerable vs safe PHP code

**Unsafe example — do not use in a real application:**

```php
// User input is concatenated directly into SQL.
$id = $_GET['id'];
$sql = "SELECT first_name, last_name FROM users WHERE user_id = '$id'";
```

**Safer example using PDO prepared statements:**

```php
<?php
$pdo = new PDO(
    "mysql:host=127.0.0.1;dbname=appdb;charset=utf8mb4",
    "app_user",
    "change_this_password",
    [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]
);

$id = filter_input(INPUT_GET, "id", FILTER_VALIDATE_INT);

if ($id === false || $id === null) {
    http_response_code(400);
    exit("Invalid ID");
}

$stmt = $pdo->prepare(
    "SELECT first_name, last_name FROM users WHERE user_id = :id"
);
$stmt->execute(["id" => $id]);

$rows = $stmt->fetchAll(PDO::FETCH_ASSOC);
print_r($rows);
```

Prepared statements separate SQL structure from user data. Also use least-privilege database accounts, input validation, secure error handling, patching and security testing.

### Short conclusion

> SQL injection was demonstrated only in a local DVWA training environment. A crafted input changed the behaviour of an unsafe query. Prepared statements with parameter binding prevent user input from being interpreted as SQL syntax.

---

# A13. Remote File Inclusion (RFI) — safe local DVWA demonstration

**Appears on slip PDF pages:** 3, 7 and 9.

**Aim:** Explain and demonstrate the file-inclusion weakness in a local training application.

### RFI vs LFI

- **Remote File Inclusion (RFI):** A vulnerable application includes a file from a remote source based on untrusted input.
- **Local File Inclusion (LFI):** A vulnerable application includes a file from its own local filesystem based on untrusted input.

RFI can become severe if a server is configured to include remote URLs and execute untrusted content. Never enable remote file inclusion on a production server.

### Safe demonstration approach

1. Start Apache and MySQL in XAMPP.
2. Start your isolated DVWA lab and select the File Inclusion module.
3. Read the normal page choices first, such as the built-in `file1.php` demonstration.
4. If a live RFI proof is required by the examiner, use a harmless static text file hosted only from your own local test machine/VM. Do not include remote PHP code, web shells, command execution payloads or files from a third-party site.
5. Record the application response and explain that unsafe user-controlled file paths create the vulnerability.

For a controlled local file server, create a folder containing a harmless `hello.txt` with the text `RFI lab demonstration only`, then run this from that folder:

```bash
python -m http.server 8000 --bind 127.0.0.1
```

This starts a local-only static HTTP server. It does not execute PHP. If the classroom DVWA version/configuration supports a harmless remote text include, use only the loopback-hosted fixture. If it does not, document the intended flow and use the built-in File Inclusion module rather than weakening your real machine's PHP configuration.

### Prevention

- Avoid dynamic inclusion based on raw request parameters.
- Use an allowlist of fixed file identifiers mapped to server-side file paths.
- Disable remote URL inclusion in PHP unless absolutely required.
- Validate and canonicalise paths; prevent traversal outside the intended directory.
- Keep PHP and the web server updated and run with least privilege.

### Short conclusion

> The File Inclusion module was inspected in a local DVWA environment. The demonstration illustrates the risk of using untrusted user input to select files. Production applications should use allowlisted server-side file mappings and must not include arbitrary remote resources.

---

# A14. Session hijacking — explanation and safe DVWA demonstration

**Appears on slip PDF page:** 5.

**Aim:** Explain how session hijacking can allow an unauthorised party to impersonate a logged-in user and demonstrate session security in a local lab.

### Concept

HTTP is stateless. After login, a web application commonly creates a session and gives the browser a session identifier in a cookie. The browser sends that cookie on later requests so the server can identify the logged-in session. If an attacker obtains a valid session identifier, they may be able to impersonate that user until the session expires or is invalidated. The session identifier is therefore a sensitive bearer token.

### Safe classroom demonstration using your own DVWA account

1. Open the local DVWA instance at `http://127.0.0.1/DVWA`.
2. Log in using your own test account.
3. Press F12 to open browser Developer Tools.
4. Open **Application/Storage → Cookies → 127.0.0.1** (the exact tab name varies by browser).
5. Observe that the application uses a session cookie, commonly named `PHPSESSID` in PHP applications.
6. Record the cookie name and security attributes (do not copy/share the value or use another person's session).
7. Log out, then verify that the previous session is no longer authorised.
8. Explain that disclosure or theft of a valid session token can permit impersonation; this is why sessions must be protected.

### Prevention

- Use HTTPS for the entire authenticated session.
- Set cookie attributes `Secure`, `HttpOnly` and an appropriate `SameSite` policy.
- Generate unpredictable session IDs and rotate the ID after login/privilege changes.
- Expire sessions after inactivity and invalidate them on logout/password reset.
- Protect against XSS and avoid exposing session IDs in URLs or logs.
- Use multi-factor authentication for sensitive operations.

### Short conclusion

> The local application session cookie was inspected to understand how a web application maintains authenticated state. A valid session identifier must be kept secret. HTTPS, secure cookie attributes, rotation and server-side invalidation reduce session-hijacking risk.

---

# A15. Python keylogger — safe, visible, consent-based demonstration

**Appears on slip PDF pages:** 6 and 9.

**Aim:** Demonstrate the idea of keystroke logging in Python.

A real covert keylogger records a user's keystrokes without their knowledge and may steal credentials. Do not create or run a hidden/global keylogger. For the practical concept, the following code records only text typed into its own visible training window, shows a clear notice and does not capture keystrokes from other applications or password fields.

### Safe Python demonstration

Save as `visible_typing_demo.py`:

```python
import tkinter as tk
from datetime import datetime
from pathlib import Path

LOG_FILE = Path("typing_demo_log.txt")


def record_text(event=None):
    # This callback runs only for the visible training application's text box.
    text = input_box.get("1.0", "end-1c")
    timestamp = datetime.now().isoformat(timespec="seconds")
    LOG_FILE.write_text(
        f"Training text captured at {timestamp}:\n{text}\n",
        encoding="utf-8",
    )
    status_label.config(text=f"Saved to {LOG_FILE.resolve()}")


root = tk.Tk()
root.title("Visible Keystroke Logging Demonstration")
root.geometry("560x360")

notice = tk.Label(
    root,
    text="LAB DEMO: This window records only the text you enter below.",
    fg="darkred",
    wraplength=520,
)
notice.pack(padx=12, pady=12)

input_box = tk.Text(root, height=10, width=62)
input_box.pack(padx=12, pady=8)

save_button = tk.Button(root, text="Save demo input", command=record_text)
save_button.pack(pady=8)

status_label = tk.Label(root, text="Nothing saved yet.")
status_label.pack(pady=8)

root.mainloop()
```

Run:

```bash
python visible_typing_demo.py
```

Type harmless sample text into the visible box and click **Save demo input**. The result is saved to `typing_demo_log.txt` in the current folder.

### What to explain to the examiner

- A keylogger records keystrokes.
- Software keyloggers run as programs; hardware keyloggers are physical devices.
- They can be abused to capture passwords and private information.
- Defensive measures include endpoint protection, application control, least privilege, MFA, patching and checking for suspicious processes/start-up entries.

**Limit:** This is a visible application-level input logger, not a covert system-wide keylogger. It demonstrates the concept without secretly monitoring the computer.

---

# A16. Virus — harmless replication simulation

**Appears on slip PDF pages:** 3, 7, 8 and 11.

**Aim:** Explain a computer virus and demonstrate the replication concept without creating a real file-infecting program.

A virus is malicious code that attaches to a host file/program and replicates when the host is executed. It may modify, corrupt or destroy data. A worm is different because it can self-replicate without attaching to another host program. A Trojan disguises itself as legitimate software.

### Harmless Python simulation

This program makes copies of a clearly labelled text marker inside a newly created demo folder. It does not modify executable files, spread over a network, run at startup or alter system settings.

Save as `virus_replication_simulation.py`:

```python
from pathlib import Path
import shutil

lab = Path("virus_simulation_lab")
lab.mkdir(exist_ok=True)

source = lab / "DEMO_MARKER.txt"
source.write_text(
    "Harmless classroom replication simulation. Not malware.\n",
    encoding="utf-8",
)

for number in range(1, 4):
    destination = lab / f"DEMO_COPY_{number}.txt"
    shutil.copyfile(source, destination)
    print(f"Created harmless copy: {destination}")

print("Simulation complete. No executable files or system settings were changed.")
```

Run:

```bash
python virus_replication_simulation.py
```

### What to write

> The program demonstrates the basic idea of replication by copying a harmless marker file inside a dedicated training directory. A real virus attaches to host programs and may spread or damage data; this demonstration intentionally does not implement those harmful behaviours.

### Prevention

Use updated endpoint protection, patch operating systems and applications, avoid unknown attachments, disable unnecessary macro execution, use least privilege and maintain tested backups.

---

# A17. Trojan — safe visible demonstration

**Appears on slip PDF page:** 7.

**Aim:** Explain a Trojan and demonstrate how a program can be presented as something it is not.

A Trojan is malware that disguises its true purpose as a legitimate or useful program to trick a user into running it. Unlike a virus, a Trojan does not need to infect another host file to be a Trojan. It may steal data, install additional malware or provide unauthorised access.

### Safe demonstration

1. On the desktop, right-click and select **New → Shortcut**.
2. For the shortcut target, enter the harmless Windows application:

```text
notepad.exe
```

3. Give it a misleading-but-clearly-labelled training name such as `Training_Document_Demo`.
4. Finish and open it. Notepad opens.
5. Explain that the visible filename/description can influence a user to click, but this harmless demo does not hide code or perform harmful actions.

Do not use the shutdown command shown in the journal as a Trojan payload. It forcibly closes the user's work and is disruptive; it is unnecessary to explain the Trojan concept.

### Prevention

Download software from trusted sources, verify publishers/signatures, avoid unexpected attachments, use endpoint protection, keep software updated and do not run files merely because their names look familiar.

---

# A18. Steganography — implement using a tool

**Appears on slip PDF pages:** 8 and 15.

**Aim:** Hide a message inside an ordinary media file and recover it.

Steganography conceals the **existence** of a message. Encryption changes the message into ciphertext. They can be combined: encrypt the message first, then hide the ciphertext inside a carrier file.

### Important terms

- **Cover file/image:** Original innocent-looking carrier.
- **Secret message:** Information to hide.
- **Stego-file/stego-image:** Output containing the hidden information.
- **Stego-key/passphrase:** Optional secret used to embed or extract the data.

### Recommended tool procedure with Steghide

Use a non-sensitive sample image and text file that you own.

1. Prepare `cover.jpg` and `secret.txt` in the same lab folder.
2. Install Steghide in a permitted Linux/Kali lab environment if available.
3. Embed the text file:

```bash
steghide embed -cf cover.jpg -ef secret.txt -sf stego.jpg
```

4. Enter a passphrase when prompted.
5. Check the resulting file:

```bash
steghide info stego.jpg
```

6. Extract the message:

```bash
steghide extract -sf stego.jpg
```

7. Enter the same passphrase and verify the recovered text.

### The binary-copy method shown in the journal

The journal's Windows command combines a JPEG and a text file:

```cmd
copy /b cover.jpg + Msg.txt stego.jpg
```

`/b` tells Windows `copy` to treat the inputs as binary. This appends the text bytes after the JPEG data; it is a simple demonstration of data appended to a file, **not the same as robust pixel-level image steganography**. Some viewers ignore data after the JPEG end marker, but the secret may be discoverable by inspecting the file. Do not describe this as strong concealment.

### Types of steganography

1. Text steganography.
2. Image steganography.
3. Audio steganography.
4. Video steganography.
5. Network/protocol steganography.

### Short conclusion

> A message was embedded into a carrier file using a steganography tool and then extracted using the correct passphrase. The output file is called the stego-file. Steganography hides the presence of information, whereas encryption protects the meaning of information.

---

# A19. IT Act law PYQs — descriptions, penalty, case and prevention

**Appears on slip PDF pages:** 1, 5, 10 and 15.

The slips ask for combinations of **66E/66F**, **67A/67B**, **66C/66D** and **66D/66E**. The answers below cover each section once. Penalties are the maximum statutory penalties stated in the cited IT Act text; the actual sentence depends on the proven facts, applicable law and court decision.

## Section 66C — Identity theft

**Description:** Fraudulently or dishonestly using another person's electronic signature, password or other unique identification feature. Examples include using someone else's login credentials or digital-signature identity without permission.

**Penalty:** Imprisonment up to 3 years and fine up to ₹1 lakh.

**Case example:** *Prateek Arora v. CBI*, Delhi High Court, order dated 20 December 2022. The court order records an FIR invoking Sections 66C and 66D concerning allegations that an illegal call centre impersonated police officers and cheated/extorted foreign nationals. This is an example of provisions being invoked in an investigation; the order is not a final conviction of every person named in the allegations.

**Prevention:** Use unique passwords and a password manager, enable MFA, never share OTPs, protect digital-signature credentials, monitor account login alerts, and report compromised credentials quickly.

## Section 66D — Cheating by personation using a computer resource

**Description:** Cheating someone by pretending to be another person or authority through a computer or communication device. Examples include fake customer-support agents, fraudulent police/bank impersonation calls, phishing pages and fake online identities used to obtain money or information.

**Penalty:** Imprisonment up to 3 years and fine up to ₹1 lakh.

**Case example:** The same *Prateek Arora v. CBI* Delhi High Court order dated 20 December 2022 records allegations of a call centre impersonating police officers to cheat foreign nationals and an FIR under Sections 66C/66D. A separate Delhi High Court order in *CBI v. Swarndeep Singh* (19 April 2024) describes alleged scam call centres using robocalls to impersonate US authorities and seek payments; the order records proceedings under Sections 66C/66D. These are case records of allegations/investigation, not a statement that all accused were convicted.

**Prevention:** Verify requests by calling the organisation's official published number, do not trust caller ID alone, use anti-phishing email controls, train users to recognise impersonation, and use transaction alerts and approval checks for payments.

## Section 66E — Violation of privacy

**Description:** Intentionally or knowingly capturing, publishing or transmitting an image of a person's private area without consent, in circumstances where the person's privacy is violated.

**Penalty:** Imprisonment up to 3 years, or fine up to ₹2 lakh, or both.

**Case example:** *Vivek Kumar Wadhwa v. State NCT of Delhi and Another*, Delhi High Court, 23 December 2024. The order records an FIR under Section 66E based on allegations that inappropriate pictures of the complainant were circulated among her friends through WhatsApp. The proceedings were disposed of after the parties reported a settlement; it should not be described as a conviction.

**Prevention:** Respect consent and privacy, prohibit hidden recording, restrict access to sensitive images, secure devices/accounts, remove unauthorised copies through lawful reporting channels, and preserve evidence without forwarding the material.

## Section 66F — Cyber terrorism

**Description:** Serious unauthorised computer activity carried out with the statutory intent and consequences involving threats to India's unity, integrity, security or sovereignty, terror, essential services or critical information infrastructure; it also covers specified access to restricted state/security information with the required intent/knowledge.

**Penalty:** Imprisonment which may extend to life imprisonment.

**Case example:** On 14 August 2025, the National Investigation Agency announced that it had filed a charge sheet under Section 66F in a cyber-terrorism case involving alleged DDoS attacks on critical government infrastructure websites. The press release names Jasim Shahnawaz Ansari and describes the charge-sheet filing. A charge sheet is an allegation formally placed before a court; it is not itself a conviction.

**Prevention:** Protect critical systems with network segmentation, strong authentication, timely patching, DDoS mitigation, monitoring/IDS, tested backups, incident response plans, restricted administrative access and coordinated reporting to the relevant authorities.

## Section 67A — Sexually explicit material in electronic form

**Description:** Publishing or transmitting, or causing the publication/transmission of, material in electronic form that contains a sexually explicit act or conduct.

**Penalty:** First conviction: imprisonment up to 5 years and fine up to ₹10 lakh. Second or subsequent conviction: imprisonment up to 7 years and fine up to ₹10 lakh.

**Case example:** *Apoorva Arora & Others v. State (NCT of Delhi) & Another*, Supreme Court of India, 19 March 2024. The case concerned allegations relating to profane language in the web series *College Romance* and proceedings invoking Sections 67 and 67A. The Supreme Court held that vulgar/profane language by itself does not automatically satisfy the statutory test for obscenity/sexually explicit material and quashed the FIR. It is a useful case for understanding that the legal ingredients of Section 67A must actually be established; mere offensive language is not automatically enough.

**Prevention:** Do not publish or forward non-consensual sexually explicit material; moderate uploaded content; provide quick reporting/takedown mechanisms; protect accounts and intimate data; and educate users about consent and digital privacy.

## Section 67B — Material depicting children in sexually explicit acts, etc.

**Description:** Covers specified conduct involving electronic material depicting children in sexually explicit, obscene or indecent ways. The provision includes publishing/transmitting, creating, collecting, seeking, browsing, downloading, advertising, promoting, exchanging or distributing such material, and specified online grooming/facilitation/recording conduct. A child for this section is a person below 18 years.

**Penalty:** First conviction: imprisonment up to 5 years and fine up to ₹10 lakh. Second or subsequent conviction: imprisonment up to 7 years and fine up to ₹10 lakh.

**Case example:** In June 2025, media reported that a Delhi court convicted Anurag Sharma under Section 67B(b) in a case involving the collection, viewing and downloading of child sexual-exploitation material. Use this only as a concise case reference; never download, store, copy or forward such material for a practical demonstration.

**Prevention:** Never access, save or share child sexual-abuse material; report it through official channels; use child-protection controls and safe reporting processes; preserve non-content evidence such as URLs/timestamps when lawfully required; and ensure staff/administrators are trained to respond without redistributing the material.

### Quick comparison table for viva

| Section | One-line memory cue | Maximum penalty (first conviction unless noted) |
|---|---|---|
| 66C | Using another person's password/identity feature | Up to 3 years + fine up to ₹1 lakh |
| 66D | Online cheating by pretending to be someone else | Up to 3 years + fine up to ₹1 lakh |
| 66E | Capturing/publishing/transmitting private-area image without consent in privacy-violating circumstances | Up to 3 years, or ₹2 lakh fine, or both |
| 66F | Cyber terrorism meeting statutory intent/impact requirements | Life imprisonment may be imposed |
| 67A | Sexually explicit material published/transmitted electronically | First: 5 years + ₹10 lakh; repeat: 7 years + ₹10 lakh |
| 67B | Electronic material/acts involving children as defined in the section | First: 5 years + ₹10 lakh; repeat: 7 years + ₹10 lakh |

### How to structure the 10-mark legal answer

For each section pair requested:

1. Write the heading and definition in 2–3 lines.
2. State the maximum penalty clearly.
3. Give one named, documented case. State whether it was an allegation, FIR, charge sheet, order, appeal or conviction.
4. List 3–5 preventive measures.
5. Finish with a one-line conclusion explaining why the section protects identity/privacy/national security/children in electronic environments.

**Legal note:** This is an exam-preparation summary, not legal advice. For a legal answer, quote the Act's current text and verify any case's procedural status before describing the outcome.

---

# A20. How to prepare a 10-mark practical submission from any PYQ

The slips repeatedly instruct students to generate an analysis report, use a seat-number folder and show program code/output to the examiner. Use this consistent structure regardless of the particular practical:

1. **Aim:** One clear sentence matching the question.
2. **Requirements:** OS, software/tool and lab target/inputs.
3. **Theory:** 3–5 lines explaining the concept and why the tool is suitable.
4. **Procedure:** Numbered steps in the order actually performed.
5. **Command/code:** Copy the exact commands or source code used.
6. **Output:** Screenshot or program output. Do not fabricate output; capture the actual result from your environment.
7. **Analysis:** Explain what the result means, including open/closed/filtered ports, DNS records, hash matches, packet protocol, or ciphertext.
8. **Prevention/limitations:** State one or more relevant defensive measures and any tool limitations.
9. **Conclusion:** One or two sentences confirming what the practical demonstrated.

### Practical folder and evidence checklist

```text
MCA_EH_PYQ/
├── 01_Nmap/
│   ├── commands.txt
│   ├── nmap-output.txt
│   └── screenshots/
├── 02_Google_WHOIS_DNS_Email/
│   ├── queries.txt
│   └── screenshots/
├── 03_Cryptography/
│   ├── caesar_cipher.py
│   ├── md5_hash.py
│   └── screenshots/
├── 04_Wireshark/
│   ├── capture.pcapng
│   └── screenshots/
├── 05_DVWA/
│   ├── report.txt
│   └── screenshots/
└── 06_Other_Demos/
    ├── dictionary_attack.py
    ├── visible_typing_demo.py
    └── screenshots/
```

Before submission, verify that the screenshots show the command/input and its result, source code runs without syntax errors, and the report names the actual lab target. Do not include passwords, session-cookie values, private email contents or personal data in screenshots.

---

# A21. Last-minute PYQ revision — what to memorise

| If the question says… | Your first choice | Must explain |
|---|---|---|
| Scan open ports / one port / range / all / top 50 or 100 | Nmap | `--open`, `-p`, `-F`, `--top-ports`; open/closed/filtered |
| Five Google Hacking commands | Google operators | allinanchor, inanchor, allintext, intext, intitle |
| Website registration information | WHOIS / DomainTools | registrar, dates, name servers, status |
| Archived website | Wayback Machine | year, calendar, snapshot time |
| Trace email | Original email headers | Received, Message-ID, SPF, DKIM, DMARC; limitations |
| DNS IP and aliases | `nslookup`, `ping` / `dig` | A, AAAA, MX, NS, CNAME and variable results |
| MD5 of supplied words | Python hashlib / MD5 generator | exact text, case, MD5 digest; hash is not encryption |
| Dictionary attack | Small offline Python demo | candidate list → hash → compare → match/no match |
| Caesar cipher | Python program / CrypTool | plaintext, key/shift, ciphertext, reverse shift |
| Caesar, substitution, Playfair | CrypTool 2 | classic cipher wizard and correct key |
| Network sniffing | Wireshark | select interface, capture, filter, inspect packet layers |
| SQL injection | Local DVWA | unsafe concatenation, effect of input, prepared statement fix |
| RFI | Local DVWA File Inclusion | remote vs local inclusion; unsafe input; prevention |
| Session hijacking | Local test session | session ID as bearer token; HTTPS, cookie flags, rotation |
| Keylogger | Visible local input demo | records keyboard input; risks and controls |
| Virus | Harmless replication simulation | host-file infection vs worm; prevention |
| Trojan | Harmless visible shortcut/demo | disguise/deception; do not use destructive payloads |
| Steganography | Steghide / safe file demo | cover, secret, stego-file, key; extraction |
| IT Act 66C / 66D | Identity theft / personation | definition, penalty, case, prevention |
| IT Act 66E / 66F | Privacy violation / cyber terrorism | definition, penalty, case, prevention |
| IT Act 67A / 67B | Sexually explicit content / child-related content | definition, penalty, case, prevention |

---

# A22. Sources and case references used in this PYQ appendix

## Uploaded examination source

- `Ethical hacking .pdf` — 15 photographed pages, University of Mumbai M.C.A. Semester III, Laboratory MCALE334, Practical Examination November 2024. The exact task groupings and wording in Appendix A1 were read from these images.
- `C25012_Shreyash_Bhosale_EH-journal-complete.pdf` — the original 99-page practical journal already used for the main guide. DVWA/XAMPP setup is shown on pages 67–74; CrypTool on pages 75–81; Caesar and classical ciphers on pages 82–90; Metasploit on pages 92–99.

## Statutory and case references

1. **India Code — Information Technology Act, 2000 (updated text):** <https://www.indiacode.nic.in/bitstream/123456789/13116/1/it_act_2000_updated.pdf>. See Sections 66C–66F and 67A–67B for the statutory wording and maximum penalties. The Act text itself notes that Section 66A was struck down by the Supreme Court in *Shreya Singhal v. Union of India*.
2. **Prateek Arora v. CBI**, Delhi High Court, order dated 20 December 2022: <https://dhccaseinfo.nic.in/jupload/dhc/JSM/judgement/23-12-2022/JSM20122022BA34822022_201735.pdf>. The order records an FIR under Sections 66C/66D and allegations of an illegal call centre impersonating police officers.
3. **CBI v. Swarndeep Singh**, order dated 19 April 2024: <https://app.ecourts.gov.in/ecourt_mobile_DC/display_pdf.php>. The case record describes alleged robocall/call-centre impersonation fraud and Sections 66C/66D. (The original eCourts document URL contains a generated access token; use the case title/date if the link expires.)
4. **Vivek Kumar Wadhwa v. State NCT of Delhi and Another**, Delhi High Court, 23 December 2024: <https://www.apnilaw.com/judgments/high-court-of-delhi/2024/crl-m-c-10095-2024-of-vivek-kumar-wadhwa-v-state-nct-of-delhi-and-anr-1550affa-3695-4d4a-bb27-96052f36d117/>. The order records an FIR under Section 66E relating to allegations about circulation of inappropriate pictures on WhatsApp; the proceedings were disposed of after settlement.
5. **NIA press release, 14 August 2025 — charge sheet in cyber terrorism case:** <https://nia.gov.in/sites/default/files/Document/enc_592c990553309041c8e2672c26f257f2.pdf>. The release says a charge sheet was filed under Section 66F in a case concerning alleged DDoS attacks on critical government infrastructure websites.
6. **Apoorva Arora & Others v. State (NCT of Delhi) & Another**, Supreme Court of India, 19 March 2024: <https://api.sci.gov.in/supremecourt/2023/17000/17000_2023_16_1501_51599_Judgement_19-Mar-2024.pdf>. The judgment concerns Sections 67/67A and explains why profane language alone does not automatically establish the statutory offence.
7. **Anurag Sharma — Section 67B conviction**, reported by *The Times of India*, June 2025: <https://timesofindia.indiatimes.com/city/delhi/delhi-court-convicts-man-in-child-sexual-exploitation-abuse-material-case/articleshow/121809071.cms>. Media report of a Delhi court conviction under Section 67B(b); consult the court record for the formal judgment and sentence.
8. **Sebin Thomas v. State of Kerala**, Kerala High Court, 2024: <https://www.livelaw.in/high-court/kerala-high-court/kerala-high-court-child-pornography-accidental-downloading-no-offence-section-67-b-b-it-act-261114>. Reported decision discussing the need for evidence of intentional conduct under Section 67B in the facts before the court.

---

**End of PYQ answer bank.** The original two-hour crash course above has been retained; this appendix is added after it.
