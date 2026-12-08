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
