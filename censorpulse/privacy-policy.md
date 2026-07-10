# CensorPulse — Privacy Policy

**Effective date:** 19 September 2026
**Last updated:** 19 September 2026

This Privacy Policy explains how CensorPulse ("CensorPulse", "we", "us", or "our")
handles information when you use the CensorPulse mobile application (the "App").
We built CensorPulse to be private by design: we do not require an account, we do
not run ads, we do not use analytics or tracking SDKs, and we do not sell your data.
Measurement results stay on your device.

---

## 1. Summary

- **No account required.** You can use the App without registering, giving us an email, or creating a profile on our servers.
- **Results stay on your device.** The App runs network measurements from your device and shows the results on your device. Results are **not uploaded** anywhere.
- **We do not receive your results.** The website checks talk directly to public destinations and public DNS resolvers. The protocol checks talk to a single measurement server we operate (Section 3.3); it sees test traffic, not your results, and keeps nothing about you beyond the few minutes of a run.
- **No advertising, no analytics, no data sales.** The App contains no advertising or analytics tracking SDKs, and we never sell or rent your personal information.
- **Not a VPN.** CensorPulse does not route, tunnel, or modify your internet traffic and does not make you anonymous. The protocol checks exchange test handshakes only with our own measurement server; the App never connects to, configures, or provides any VPN, proxy, or relay service. It only measures.

---

## 2. What the App does

CensorPulse is a network‑diagnostics tool. It measures whether the network you are
on interferes with connections to a built‑in list of public websites and services,
at several layers of the connection (DNS, TCP, TLS, and TLS server‑name / SNI), plus
an app‑layer HTTP reachability check for a small set of services. It reports, in plain
language, whether each destination is reachable or something is interfering — and at
which layer. The App also shows a label for the network you are on (autonomous system
/ operator / country).

A run also performs **protocol checks** against a measurement server operated by us
(the "probe server"). The App sends the opening handshake of common protocols — HTTPS
with several server names and client fingerprints, plain HTTP, DNS over UDP, TCP, TLS
and HTTPS, QUIC, and the handshake shapes of common encrypted tunnel protocols such as
OpenVPN, WireGuard, Tor and obfs4, WebRTC (STUN / DTLS) and VLESS — together with
neutral control traffic on the same ports, and compares what your device sent with
what the server saw. This tells apart "the network drops this protocol" from "a site
is down". The server answers each handshake or echoes the App's own test bytes back;
nothing is tunnelled, relayed or decrypted, and no connection to any third party is
made through it.

The App reports what it observes. It does not change your connection, route your
traffic, or provide access to any specific content.

---

## 3. Information we process

### 3.1 On‑device operation

Measurements run from your device. The App has no backend account system and does not
transmit your results to us. Everything described below is either processed locally
on your device or is a direct request from your device to a destination as an
inherent part of a measurement.

### 3.2 Requests made to perform measurements

Performing a network measurement necessarily means sending requests over the network.
When you open the App, and when it returns to the foreground, it performs a
network‑identity lookup to populate the Run screen. When you tap **RUN**, the App
performs a full measurement run. During these activities the App contacts:

| Request | Purpose |
|---|---|
| Public IP/ASN‑lookup providers (e.g. ipwho.is, ipapi.co) | Determine and display your network label — autonomous system (ASN), operator, and country |
| Public DNS‑over‑HTTPS resolvers (Cloudflare, Google, Quad9), by domain and by IP address | Obtain an independent DNS view to detect manipulated DNS answers |
| Target and control hosts | DNS, TCP, TLS and SNI probes that make up the website checks |
| A small set of selected services | An HTTPS request to read the HTTP status (e.g. to detect an app‑layer regional block) |
| Our measurement server (probe server) | The protocol checks described in Section 2: test handshakes and neutral control connections on the server's test ports, plus a small control channel over TLS with a pinned certificate that opens the measurement session and returns what the server observed |

These requests are the measurement itself, not telemetry about you. As with any normal
internet request, your public IP address is visible to the destinations you contact,
because the request originates from your connection.

### 3.3 Our measurement server

The website checks never go through the probe server; only the protocol checks do.
During them your device connects to the server directly, so the server sees your
public IP address and the test traffic, as any server does.

For each test connection the server keeps a parsed record: transport and ports,
timestamps, byte counts, a cryptographic hash of the payload, the protocol fields it
parsed (for example the server name and client fingerprint of a test TLS handshake, or
the name in a test DNS query — all of them values the App generated for the test), what
it answered and how the connection closed. **It never stores the content of a
connection.** Records are held **in memory only**, inside the measurement session they
belong to, for the sole purpose of returning them to your device so the App can pair
the server's view with its own. A session lasts at most ten minutes; when it expires
its records are discarded, and a restart of the server discards everything. Records are
never written to disk. Your IP address is held in memory only to attribute test connections
to your session; it is never exported, never written to the report, and never
associated with anything else.

The server does not receive your measurement report, does not know which websites
the App tested, and cannot be used to relay traffic: every responder stops at the
handshake or mirrors the peer's own bytes back to it. Operational logs of the server,
where enabled, hold at most one line per test connection and never its content.

### 3.4 IP address and approximate location

To show your network label (ASN / operator / country), the App queries independent
third‑party IP‑lookup providers (see Section 5). Your public IP address is inherently
visible to those providers because the request comes from your connection. The App
displays the result on your device and **does not store your IP address in the
measurement report**, and we do not store it on any server of ours beyond the
measurement session described in Section 3.3.

### 3.5 Measurement reports

The results of a run (per‑target verdicts and the per‑layer details, the protocol‑check
results, plus the network label) form a report that is shown and kept **locally on your
device**. The App stores your most recent report locally so it is available the next
time you open the App. You can **manually export** a report as a file through your
device's standard share sheet; when you do, you choose where it goes. The exported file
contains what you see on screen; it does not contain your IP address, the address of
our measurement server, or the identifiers of your measurement session. Nothing is
exported or uploaded automatically.

### 3.6 App settings and backups

Your preferences — such as interface language (English or Russian) — are stored
**locally on your device**.

On Android the App opts out of the operating system's cloud backup, so your last report
and settings are not copied to your Google account by the system. On iOS, app data may
be included in your device backup (iCloud or a computer) under Apple's terms and your
own backup settings.

We do **not** collect your name, email address, contacts, photos, precise GPS
location, or advertising identifiers, and the App contains no advertising or analytics
tracking SDKs. We do not create profiles about you.

---

## 4. How we use information

Because measurement results stay on your device, there is very little information for
us to use. The limited processing that happens is used only to:

- perform the network measurements you request and show you the results;
- run the protocol checks against our measurement server and return the server's view of each test connection to your device — the only purpose for which the server holds anything (Section 3.3);
- display the network label (ASN / operator / country) for the connection you are on;
- keep your most recent report and your settings available on your device;
- let you manually export and share a report if you choose to.

We do **not** use information for advertising, profiling, or sale to third parties.

---

## 5. Third‑party services

CensorPulse relies on a small number of third‑party destinations to perform its
measurements. Each has its own privacy policy. (Our own measurement server is not a
third party; it is described in Section 3.3.)

| Service | Purpose | Data involved |
|---|---|---|
| Public IP‑lookup providers (e.g. ipwho.is, ipapi.co) | Show your network label (ASN / operator / country) | Your public IP address at the time of the request |
| Public DoH resolvers (Cloudflare, Google, Quad9) | Independent DNS view for tamper detection | The domain names being resolved; your IP is visible to the resolver |
| Target and control hosts | The connectivity / interference probes | Standard connection data; your IP is visible as with any request |
| Apple App Store / Google Play | App distribution | Handled by Apple / Google under their terms |
| Code / documentation hosting (GitHub) | Host this policy and the App's documentation | Standard technical request data |

We do not control these providers and encourage you to review their privacy policies.
We do not sell your data to any of them, and we do not receive your measurement results
through them.

---

## 6. Data retention

- **On‑device data** (your most recent report, settings) remains on your device until
  you clear it, export and delete it, or uninstall the App.
- **Our measurement server** holds the records of a run's test connections in memory
  for the measurement session only (at most ten minutes) and then discards them. It
  writes nothing to disk and keeps nothing about you afterwards. We do not receive your
  results.
- **Requests to third parties** are subject to those parties' own retention practices.

---

## 7. Security

The measurements use standard secure transport (TLS/HTTPS) where applicable, and the
control channel to our measurement server uses TLS with a pinned server certificate.
No method of transmission or storage is completely secure, but because the App keeps
results on your device and does not maintain accounts, the amount of data at risk is
minimal.

---

## 8. Your rights

Depending on where you live (for example, under the EU/UK GDPR or similar laws), you
may have the right to access, correct, delete, or restrict the processing of your
personal data, and to object to certain processing. Because we do not maintain user
accounts and do not receive your results, the data the App produces lives only on your
device and can be removed by clearing it or uninstalling the App. If you have questions,
contact us using the details below and we will respond as required by applicable law.

---

## 9. Children

CensorPulse is not directed to children and is not intended for use by anyone under the
age required by their local law (for example, under 13, or the applicable age of
digital consent). We do not knowingly collect personal information from children.

---

## 10. International transfers

The public destinations and resolvers the App contacts to perform measurements, and
our measurement server, may be located in countries other than your own — this is
inherent to measuring how a network routes and treats internet traffic. The only data
that reaches a server of ours is the test traffic of the protocol checks, which the
server holds for the measurement session and then discards (Section 3.3).

---

## 11. Changes to this policy

We may update this Privacy Policy from time to time. We will post the updated version at
this URL and change the "Last updated" date above. Material changes will be reflected in
the App or store listing where appropriate.

---

## 12. Contact

If you have questions about this Privacy Policy or your data, contact us at:

**Email:** valiullin.arthur.dev@gmail.com
