# HaptiPad — Privacy Policy

**Effective date:** 26 November 2026
**Last updated:** 29 November 2026

This Privacy Policy explains how HaptiPad ("HaptiPad", "we", "us", or "our") handles
information when you use the HaptiPad apps for iPhone, Android and Mac (together, the
"App"). HaptiPad turns your phone into a game controller for your own Mac. It has no
servers, no accounts, no ads and no analytics: the phone talks only to the HaptiPad app
on your Mac, over your local network, and nothing is sent to us.

---

## 1. Summary

- **No account.** You can use HaptiPad without registering or giving us any personal information.
- **No servers of ours.** The phone app connects only to the HaptiPad app on your own Mac, on the same local network. We do not operate any server the App talks to.
- **We receive nothing.** Your button presses, settings and anything you type in keyboard mode never reach us or any third party.
- **No advertising, no analytics, no tracking.** The App contains no advertising, analytics, crash-reporting or tracking SDKs, and we never sell or share your data.

---

## 2. What the App does

The phone app shows a game controller on the screen. When you press a button, move a
stick or turn on gyro aim, it sends the state of the controller to the HaptiPad app on
your Mac. The Mac app passes it to the games on your Mac, which see a regular
controller: Mac games that support controllers and Windows games running in CrossOver.
It sends the game's vibration back to the phone. In keyboard
mode the phone sends the text and shortcuts you type, and the Mac app types them on the
Mac.

---

## 3. Information the App processes

### 3.1 Between your phone and your Mac

To find and pair with your Mac, and while you play, the phone app and the Mac app
exchange the following over your local network:

| Data | Why |
|---|---|
| Controller input: buttons, sticks, triggers, touchpad, and gyro aim turned into stick movement | To control the game |
| Text and shortcuts you type in keyboard mode | To type them on your Mac |
| The player name you choose, and a random identifier created when the app is installed | To show who is connected and to recognise a phone that is already paired |
| Pairing data derived from the PIN shown on your Mac (the PIN itself is never sent) | To let only your phones connect |
| The Mac's name, the player number and the game's vibration, from the Mac to the phone | To show the connection and to vibrate the phone |

The phone finds the Mac with Bonjour (`_haptipad._udp`) on the local network. This data
does not leave your network and is not sent to us. It is not stored by the Mac app,
except as described in Section 3.3.

### 3.2 Stored on your phone

Your settings (player name, haptics and gyro preferences, the Mac you connected to last,
a manually entered address) are stored locally on your phone and are removed when you
uninstall the App. The random identifier and the pairing key of each Mac you paired with
are kept in the phone's secure storage (the iOS Keychain or the Android Keystore), on this
device only; on iPhone the Keychain may keep them after the App is uninstalled.

### 3.3 Stored on your Mac

The Mac app stores, for each paired phone, its identifier, its name and a pairing key, so
that it can reconnect without the PIN; the PIN itself is not stored. This file
(`~/Library/Application Support/HaptiPad/config.json`) is readable only by your user and is
excluded from Time Machine. It keeps a log (`~/Library/Logs/HaptiPad.log`)
of connections: phone names, their local network addresses, and which games are running.
The log never contains the text you type. You can delete these files at any time, and
the "Forget This Phone" and "Forget All Phones" menu items remove paired phones and
disconnect them.

### 3.4 Permissions

- **Local network** (iPhone): to find your Mac and talk to it.
- **Motion sensors**: used only while gyro aim is on, to turn the phone's rotation into stick movement. Motion data is not stored and is not sent anywhere except, as stick movement, to your Mac.
- **Vibration / haptics**: to give feedback and play the game's rumble.
- **Accessibility** (Mac, optional): only if you allow keyboard mode, so the Mac app can type what your phone sends.

We do **not** collect your name, email address, contacts, photos, location, or
advertising identifiers, and we do not create profiles about you.

---

## 4. Security

The connection between the phone and the Mac stays on your local network. A phone pairs
with the Mac once, with a six-digit PIN shown on the Mac, through a password-authenticated
key exchange (SPAKE2): the PIN is never sent and cannot be guessed from recorded traffic, and
the Mac allows only three tries each time it shows a PIN. After that every packet between
the phone and the Mac is encrypted and authenticated (ChaCha20-Poly1305 with keys that are
new for every connection), so other devices on the network can neither read what you type
nor send input to your Mac. They can still see that the phone and the Mac talk, and when.
No protection helps if the phone or the Mac itself is compromised.

---

## 5. Third parties

| Service | Purpose |
|---|---|
| Apple App Store / Google Play | App distribution, under their own terms and privacy policies |
| GitHub | Hosts this policy, the support page and the download of the Mac app; standard technical request data applies when you open them |

CrossOver is a product of CodeWeavers, Inc. HaptiPad works with it but does not share
any data with it beyond the controller input your games receive on your own Mac. The same
goes for OpenJoystickDriver, a separate free app you can install for Mac games: if it is
installed, HaptiPad may pass it the controller input on your Mac and nothing else.

---

## 6. Data retention

Everything the App stores lives on your own devices and stays there until you delete it
or uninstall the App. We hold no data about you.

---

## 7. Your rights

Depending on where you live (for example, under the EU/UK GDPR), you may have rights to
access, correct or delete your personal data. Because HaptiPad keeps everything on your
own devices and we receive nothing, you can exercise these rights directly by clearing
the App's data or uninstalling it. If you have questions, contact us using the details
below.

---

## 8. Children

HaptiPad is not directed to children under 13, and we do not knowingly collect personal
information from anyone.

---

## 9. Changes to this policy

We may update this Privacy Policy from time to time. We will post the updated version at
this URL and change the "Last updated" date above.

---

## 10. Contact

**Email:** valiullin.arthur.dev@gmail.com
