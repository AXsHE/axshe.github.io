---
title: "SOC282 Phishing Alert: Deceptive Mail Detected | LetsDefend"
description: "Investigating a phishing alert end to end: from a fake coffee voucher to an AsyncRAT payload running on the user's host."
date: 2026-12-16 09:00:00 -0700
categories: [SOC Investigations, LetsDefend]
tags: [phishing, email-security, virustotal, incident-response, mitre-attack, letsdefend]
---

## Summary

A user received a phishing email offering a free coffee voucher. The email was allowed by the mail gateway and delivered. It contained a link to a ZIP file hosted on an S3 bucket, and VirusTotal flagged the URL as malicious. Browser history confirmed the download, the process list showed the user running `Coffee.exe` (identified as AsyncRAT) from the Downloads folder, and seconds later the host ran a burst of reconnaissance commands. The host was contained. No other employees received the same email.

**Verdict: True Positive.** Host contained.

> This is a simulated alert from the LetsDefend SOC environment. All users, hosts and addresses are part of the lab.
{: .prompt-info }

## Alert

| Field | Value |
|---|---|
| Event ID | 257 |
| Rule | SOC282 - Phishing Alert - Deceptive Mail Detected |
| Severity | Medium |
| Type | Exchange |
| SMTP address | 103.80.134.63 |
| Sender | free@coffeeshooop[.]com |
| Recipient | Felix@letsdefend.io |
| Subject | Free Coffee Voucher |
| Device action | Allowed |

![Alert overview](/assets/img/posts/letsdefend-soc282/01-alert.png)
![Alert details](/assets/img/posts/letsdefend-soc282/02-alert-details.png)

Two things stand out before even opening the email: the device action is **Allowed**, so the email reached the user's inbox, and the sender domain `coffeeshooop.com` (three o's) looks like a throwaway or lookalike domain.

## Investigation

### 1. Finding the email

In Email Security I filtered by the recipient, `Felix@letsdefend.io`, and found the email.

![Email search by recipient](/assets/img/posts/letsdefend-soc282/03-email-filter.png)

The body is a classic lure: a free offer, personalized with the user's name ("Dear Felix"), a "Redeem Now" button and urgency ("this offer expires soon!"). The email also shows an attachment called `free-coffee.zip`.

Hovering over the link without clicking showed where it actually points:

```text
https://download.cyberlearn[.]academy/download/download?url=https://files-ld.s3.us-east-2.amazonaws[.]com/59cbd215-76ea-434d-93ca-4d6aec3bac98-free-coffee.zip
```

A "coffee voucher" that downloads a ZIP from a cloud storage bucket is already a strong red flag. Hosting payloads on legitimate services like S3 is common because those domains are rarely blocked.

![Email body and link](/assets/img/posts/letsdefend-soc282/04-email-body.png)

### 2. Checking the URL in VirusTotal

I submitted the URL to VirusTotal and **requested a new analysis** instead of trusting the existing result.

Why: a cached verdict can be outdated. An attacker can have a URL scanned while it's still clean, get a "safe" result, and change what it serves later. Anyone who looks at the old report sees "clean." Rescanning gives the current state.

The rescan returned **10/93 vendors flagging the URL as malicious**, with categories including phishing and fraud and malicious web sites.

![VirusTotal rescan](/assets/img/posts/letsdefend-soc282/05-virustotal.png)

### 3. Did the user open it?

The key question for a delivered phishing email is whether the user interacted with it. In Endpoint Security I opened Felix's host (`172.16.20.151`) and checked the browser history.

At **2024-05-13 12:59** the host accessed the exact S3 URL of `free-coffee.zip`. That confirms the user clicked the link and downloaded the file.

![Browser history on Felix's host](/assets/img/posts/letsdefend-soc282/06-browser-history.png)

### 4. Was it executed?

A download doesn't prove the file ran, so I went through the host's process list and terminal history after 12:59.

**Two processes that looked suspicious but weren't**

The first thing that caught my eye was `chrome.exe` launching `cmd.exe` at 12:59:10. A browser opening a command shell right after a download looks like execution. But the full command line told a different story:

```text
C:\Windows\system32\cmd.exe /d /c "C:\Program Files\SentinelOne\Sentinel Agent 23.1.2.400\SentinelBrowserNativeHost.exe" chrome-extension://iekfdmgbpmcklocjhlabimljddkeflgl/ --parent-window=0 < \\.\pipe\chrome.nativeMessaging.in.3b783a5f0420d379 > \\.\pipe\chrome.nativeMessaging.out.3b783a5f0420d379
```

That's Chrome's **native messaging**: an extension talking to a locally installed program through named pipes. The program is SentinelOne's browser host, part of the company's EDR. Legitimate.

![cmd.exe launched by Chrome: SentinelOne native messaging](/assets/img/posts/letsdefend-soc282/08-cmd-native-messaging.png)

The second one was `wevtutil.exe` at 12:59:14. Attackers use `wevtutil` to clear Windows event logs and cover their tracks. Here it ran as `NT AUTHORITY\SYSTEM`, its parent was `MpSigStub.exe` in `System32` (Windows Defender's signature update stub) and it only spawned `conhost.exe`. That matches a Defender update, not log clearing.

![wevtutil.exe launched by MpSigStub.exe](/assets/img/posts/letsdefend-soc282/09-wevtutil.png)

Both looked bad by name alone. Both were ruled out by checking the command line, the parent process and the user.

**The payload runs**

Going further down the process list, at **13:00:38** there's the one that matters:

| Field | Value |
|---|---|
| Process | `Coffee.exe` (PID 6697) |
| Image path | `C:\Users\Felix\Downloads\Coffee.exe` |
| Parent | `C:\Windows\Explorer.EXE` |
| User | `EC2AMAZ-ILGVOIN\Felix` |
| Hash | `CD903AD2211CF7D166646D75E57FB866000F4A3B870B5EC759929BE2FD81D334` |

An executable named `Coffee.exe` running from the Downloads folder, with `explorer.exe` as its parent, means Felix extracted the ZIP and double-clicked the file inside. A "voucher" that is actually an `.exe` is the whole trick.

![Coffee.exe launched from Downloads](/assets/img/posts/letsdefend-soc282/11-coffee-exe.png)

**Identifying the payload**

I searched the hash in VirusTotal:

- **60/69 vendors** flag it as malicious.
- Popular label: **trojan.asyncrat/msil**. AsyncRAT is a .NET remote access trojan. It gives the attacker remote control of the machine and is commonly used to steal credentials, log keystrokes and download more malware.
- The original file name is **`dllhost.exe`**, the name of a legitimate Windows process. Renaming malware after a system process helps it blend in.
- Tags include `obfuscated`, `long-sleeps` and `detect-debug-environment`, which suggest it tries to avoid analysis: hiding its code, waiting before acting and checking whether it's being debugged.

![VirusTotal result for Coffee.exe](/assets/img/posts/letsdefend-soc282/12-virustotal-hash.png)

Knowing it's a RAT changes the priority: the attacker may have had live access to the machine, not just a one-time script.

**What it did: discovery commands**

The terminal history showed what came next. Twenty-two seconds after `Coffee.exe` started, a command shell opened and ran a series of reconnaissance commands, one every few seconds:

| Time | Command | What it collects |
|---|---|---|
| 13:01:00 | `cmd.exe` | Shell starts |
| 13:01:05 | `systeminfo` | OS version, patches, hardware |
| 13:01:07 | `hostname` | Machine name |
| 13:01:10 | `wmic logicaldisk get caption,description,providername` | Drives, including mapped network drives |
| 13:01:15 | `net user` | Local user accounts |
| 13:01:20 | `tasklist /svc` | Running processes and services (including security tools) |
| 13:01:25 | `ipconfig /all` | Network configuration |
| 13:01:30 | `route print` | Routing table, other reachable networks |

![Terminal history on Felix's host](/assets/img/posts/letsdefend-soc282/10-terminal-history.png)

The regular 5-second spacing points to a script, not a person typing. This is the typical first step after a payload runs: map the machine and the network before deciding what to do next. Together with `Coffee.exe`, it gives the full chain: email, download, execution, reconnaissance.

### 5. Containment

With the download and execution confirmed, I **contained the host** to cut it off from the network before the attacker could act on what they collected, for example connecting to a command and control server or moving laterally.

### 6. Scope: did anyone else get it?

I went back to Email Security and filtered by the sender IP, `103.80.134.63`. Only one email came from that address, the one to Felix. No other employees were targeted in this campaign, at least from this source.

![Sender IP search](/assets/img/posts/letsdefend-soc282/07-sender-scope.png)

## IOCs

| Type | Value |
|---|---|
| Sender IP | 103.80.134.63 |
| Sender address | free@coffeeshooop[.]com |
| Sender domain | coffeeshooop[.]com |
| Link domain | download.cyberlearn[.]academy |
| Payload URL | hxxps://files-ld.s3.us-east-2.amazonaws[.]com/59cbd215-76ea-434d-93ca-4d6aec3bac98-free-coffee.zip |
| File name | free-coffee.zip |
| Payload | Coffee.exe (AsyncRAT, original name dllhost.exe) |
| Payload path | C:\Users\Felix\Downloads\Coffee.exe |
| Payload hash (SHA-256) | CD903AD2211CF7D166646D75E57FB866000F4A3B870B5EC759929BE2FD81D334 |
| Subject | Free Coffee Voucher |

## MITRE ATT&CK

| Technique | ID | How it shows up here |
|---|---|---|
| Phishing | T1566 | Lure email with a fake offer |
| Spearphishing Link | T1566.002 | "Redeem Now" link pointing to the payload |
| User Execution: Malicious File | T1204.002 | Felix ran `Coffee.exe` from Downloads |
| Windows Command Shell | T1059.003 | `cmd.exe` running the discovery commands |
| System Information Discovery | T1082 | `systeminfo`, `hostname`, `wmic logicaldisk` |
| Local Account Discovery | T1087.001 | `net user` |
| Process Discovery | T1057 | `tasklist /svc` |
| System Network Configuration Discovery | T1016 | `ipconfig /all`, `route print` |
| Masquerading | T1036 | Original file name `dllhost.exe`, a legitimate Windows process name |


## Timeline (2024-05-13)

| Time | Event |
|---|---|
| Before 12:59 | Phishing email delivered to Felix (action: Allowed) |
| 12:59 | Felix's browser downloads `free-coffee.zip` from S3 |
| 12:59:10 | Chrome launches SentinelOne native messaging host (legitimate) |
| 12:59:14 | Defender signature update runs `wevtutil` (legitimate) |
| 13:00:38 | Felix runs `Coffee.exe` from Downloads (parent: explorer.exe) |
| 13:01:00 to 13:01:30 | Scripted discovery commands run on the host |
| Response | Host contained, email deleted, scope checked by sender IP |

## Verdict

**True Positive.** The email is malicious, it was delivered, the user downloaded and ran `Coffee.exe` (AsyncRAT), and it ran discovery commands on the host. The host was contained.

## Recommendations

- **Delete the email** from the recipient's mailbox, which was part of the playbook.
- **Block the IOCs**: the sender IP and domain at the mail gateway, and the link domain and payload URL at the proxy or DNS level.
- **Find the C2 server.** AsyncRAT keeps a connection to its operator, so check the host's network connections after 13:00 and block the destination.
- **Reimage the host** instead of trying to clean it, since we don't know everything the payload did.
- **Hunt across the environment** for the `Coffee.exe` hash, for any host that contacted the link domain or the S3 URL, and for the same sequence of discovery commands.
- **Block executables from running in user Downloads folders** where the business allows it, since that's where this payload ran from.
- **Reset the user's credentials** and review recent sign-ins, since AsyncRAT is commonly used to steal passwords and it ran under Felix's account.
- **Add a detection** for many discovery commands (`systeminfo`, `net user`, `tasklist`, `ipconfig`, `route print`) from the same parent process within a short window. Admins run these too, but rarely all together in 30 seconds.
- **Follow up with the user**, without blame: free offers with urgency and an unexpected download are the pattern to watch for.

## Key takeaways

**Don't judge a process by its name.** `chrome.exe` launching `cmd.exe`, and `wevtutil.exe` running right after a download, both look like attacker activity by name. Both turned out to be legitimate (the EDR's browser extension and a Defender update) once I read the full command line, the parent process and the user. If I had stopped at the process names, I would have put false evidence in the report. The real evidence was a few pages further down: `Coffee.exe` running from Downloads, followed by the discovery commands in the terminal history.

**Contain first, keep investigating.** I contained the host as soon as the download was confirmed, and found `Coffee.exe` and the AsyncRAT verdict afterwards. That's the right order. A malicious URL plus a confirmed download is enough to isolate a machine, and containment keeps the evidence on the host for the rest of the investigation. Waiting to identify the exact payload would have left a remote access trojan connected to the network for longer.
