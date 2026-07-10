# CensorPulse Support

**Last updated:** September 19, 2026

Need help with **CensorPulse**? This page covers what the app does, how to read a run, common questions, and how to reach us.

---

## Contact

For bugs, feedback, or privacy questions:

- **Email:** [valiullin.arthur.dev@gmail.com](mailto:valiullin.arthur.dev@gmail.com)

We typically respond within a few business days. Including your device model, OS version (iOS or Android), and a screenshot of the result helps a lot.

---

## About CensorPulse

CensorPulse is a network‑diagnostics tool. With one tap it checks whether the network you are on interferes with connections to a built‑in list of public websites and services, and tells you — in plain language — whether each destination is reachable or something is getting in the way, and at which layer.

It checks several layers of each connection:

- **DNS** — compares your system resolver with independent DNS‑over‑HTTPS resolvers to spot manipulated answers
- **TCP** — whether a raw connection to the target completes, or times out / resets
- **TLS** — whether a TLS handshake negotiates cleanly
- **SNI** — whether interference is keyed on the TLS server name
- **HTTP** — for a few services, whether the service itself refuses your region (HTTP 451)

A run also performs **protocol checks** against a measurement server we operate (the "probe server"): it sends the opening handshake of common protocols — HTTPS, HTTP, DNS, QUIC and the handshake shapes of common encrypted tunnel protocols (OpenVPN, WireGuard, Tor, obfs4, WebRTC, VLESS) — and compares what your device sent with what the server saw. Because both ends are known, a failure points at the network rather than at a site, and the app can say *where* a protocol breaks (the handshake, the first data packets, or a particular port).

CensorPulse **only measures**. It is **not** a VPN or proxy: it does not route, tunnel, or modify your traffic, does not make you anonymous, and does not bypass any restriction. The protocol checks talk only to our own measurement server, which answers the handshake or echoes the app's own test packets and never relays anything. It requires **no account**, has **no ads**, and keeps results **on your device**.

---

## How to use it

1. Open the app. The **Run** screen shows a label for the network you are on (autonomous system / operator / country).
2. Tap **RUN** and keep the app open. A run takes two to three minutes; a progress card shows the current stage and the screen stays awake. Sending the app to the background stops the run (the report is then marked as interrupted). You can tap **CANCEL** to stop early; a run also has an overall time limit.
3. Open the **Results** tab. The **PROTOCOLS** section at the top lists each protocol family with its state; below it, one card per destination with a colored verdict.
4. Tap any card to expand the **per‑layer breakdown** (DNS / TCP / TLS / SNI / HTTP), or a protocol row to see where it breaks and which ports work.
5. To keep or send a run, tap **EXPORT JSON** on Results and choose a destination in the share sheet.

### What the verdicts mean

| Verdict | Meaning |
|---|---|
| **CLEAR** | No interference detected on the layers that ran |
| **DNS POISONED** | System DNS returns blackhole / non‑serving addresses while an independent view works |
| **DNS FAILED** | Trusted resolvers say the name does not exist (NXDOMAIN) |
| **SNI BLOCKED** | The same IP works with a decoy server name but fails with the real one |
| **TCP RESET** | The connection is actively reset — often DPI or a policy reject |
| **BLACKHOLED** | Packets vanish (timeout) — an IP‑level drop or dead route |
| **TLS STALL** | TCP works but TLS never finishes cleanly |
| **GEO BLOCKED** | TLS is clean, but the service refuses your region (HTTP 451) |
| **DEGRADED** | Inconclusive or partial signal — treat with caution |

### What the protocol states mean

| State | Meaning |
|---|---|
| **OK** | Passed every check on the path to the measurement server |
| **BLOCKED** | Failed where the neutral control traffic on the same port passed, with enough repeats to call it a rule — the network singles this protocol out |
| **SIGNAL** | Failed in places, without enough repeats to be sure. One timeout is not a block — run again on a stable connection |
| **UNCLEAR** | Failed, but so did the control traffic on the same port: the port or the network is at fault, not necessarily the protocol |
| **CAVEAT** | Works, but with a policy on some variants (for example a handshake without a server name), or only through a transparent proxy — the row explains what |
| **NO DATA** | Not tested in this run: the server does not offer this protocol's port or key, or the run was interrupted |

Expanded rows name *where* a protocol breaks — at the handshake, in the first data packets after it, or on particular ports — and a **PROXY** tag marks a path where a middlebox relays traffic it can parse while arbitrary bytes on the same port are lost.

A **Probe server unreachable** note at the top of the section means the network did not let the app reach the measurement server at all; the protocol checks have nothing to conclude for that run, and the website checks are unaffected.

---

## Settings

- **Language** — switch the interface between English and Russian on the **Privacy** tab. Probe logic is unchanged.

Your language choice and your most recent report are stored **locally on your device** only.

---

## Frequently Asked Questions

**Does CensorPulse need internet?**  
Yes. It measures how a network treats traffic, so it must send probe requests over that network. On an offline device there is nothing to measure.

**Is there an account or cloud sync?**  
No. There is no account, and your results are not uploaded. Everything stays on your device.

**Why does every result show CLEAR?**  
That is the healthy result. On an unrestricted network there is no interference to report. CensorPulse becomes informative on networks that filter or tamper with traffic.

**What leaves my device when I run it?**  
Probe traffic goes to the destinations being tested, to public DNS‑over‑HTTPS resolvers (Cloudflare, Google, Quad9), to a public IP/ASN‑lookup service used to show your network label, and — for the protocol checks — to the measurement server we operate. This is the measurement itself, not tracking. Your IP address is not stored in the report. See the [Privacy Policy](https://xarvel.github.io/apps/censorpulse/privacy-policy) for details.

**What is the probe server, and what does it see?**  
It is a measurement server we run so that both ends of a test connection are known. During the protocol checks your device connects to it directly, so it sees your public IP address and the test traffic, like any server. It keeps a parsed record of each test connection (ports, timings, byte counts, a hash of the payload, the test values the app put in the handshake) in memory for the measurement session — at most ten minutes — and then discards it. It never stores the content of a connection, never receives your report, and does not know which websites the app tested.

**Does the protocol check use a VPN?**  
No. The app sends the opening handshake of each protocol to our own server and reads the answer; no VPN profile is installed or used, nothing is tunnelled or relayed, and the app never connects to any VPN or proxy provider.

**Does it hide my traffic or unblock anything?**  
No. CensorPulse is a measurement tool only. It does not route, modify, or anonymize your traffic and does not provide access to any blocked content.

**The report says the run was interrupted.**  
The app was sent to the background (on iOS that stops network activity), or the run hit its overall time limit. Keep the app in the foreground for the two to three minutes a run takes — the screen stays awake by itself — and run again.

**The PROTOCOLS section says "Probe server unreachable".**  
The network did not let the app reach our measurement server, so there is nothing to conclude about protocols for that run. The website checks are unaffected. Try another network to compare.

**A run is taking a long time.**  
On a heavily filtered network some probes wait for timeouts. You can tap **CANCEL** at any time, and a run stops automatically when it reaches its overall time limit.

**How do I share or save a result?**  
On the **Results** tab, tap **EXPORT JSON** and pick a destination in your device's share sheet. The report contains what you see on screen and never your IP address, the measurement server's address, or the identifiers of your run.

**How do I reset the app?**  
Clear the app's storage in your device settings, or uninstall and reinstall.

**Why does Android list a network/internet permission?**  
CensorPulse needs internet access to perform its measurements. Internet access is the only permission it declares; it does not request location, contacts, camera, storage, or other sensitive permissions.

**Is it free? Are there in‑app purchases?**  
CensorPulse is free and has no in‑app purchases in this version.

---

## Privacy

CensorPulse keeps results on your device and does not upload them. The only server of ours the app talks to is the measurement server used by the protocol checks; it holds nothing about you beyond the few minutes of a run. For full details, see our [Privacy Policy](https://xarvel.github.io/apps/censorpulse/privacy-policy) and [Terms of Use](https://xarvel.github.io/apps/censorpulse/terms-of-use).

---

## App Information

**App:** CensorPulse  
**Bundle ID (iOS):** `com.censorpulse.app`  
**Package name (Android):** `com.censorpulse.app`

---

## Store Console Reference (for submission)

Use the public URL **https://xarvel.github.io/apps/censorpulse/support** as the **Support URL** in App Store Connect and as the support contact site on Google Play.

Apple requires a URL with support information on your App Store product page. This page satisfies that requirement.
