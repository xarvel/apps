# HaptiPad Support

**Last updated:** 29 November 2026

HaptiPad turns your phone into a game controller for your Mac: for Mac games that support
controllers and for Windows games running in CrossOver. This page covers setup, common
problems and how to reach us.

---

## Contact

For bugs, feedback or privacy questions:

- **Email:** [valiullin.arthur.dev@gmail.com](mailto:valiullin.arthur.dev@gmail.com)

Please include your phone model, iOS or Android version, macOS version and, if something
went wrong, the HaptiPad log from the Mac (menu bar icon → More → Open the Log).

---

## Download

- **iPhone:** App Store
- **Mac:** [HaptiPad for Mac](https://xarvel.github.io/apps/haptipad/HaptiPad-mac.dmg) — macOS 12 or later, Apple silicon and Intel
  (also as a [zip](https://xarvel.github.io/apps/haptipad/HaptiPad-mac.zip))

---

## Setup

### 1. The Mac

1. Open the HaptiPad for Mac disk image, drag **HaptiPad** to Applications and open it from there
   (from the zip: unzip it, move **HaptiPad** to Applications and open it).
2. A gamepad icon appears in the menu bar, and a window shows a six-digit PIN for your phone.
   On macOS 26, if you do not see the icon, allow it in System Settings → Menu Bar.
3. If you have CrossOver, HaptiPad adds itself to every CrossOver bottle, new ones included.
   The menu lists your bottles; a checkmark means HaptiPad is in that bottle. If CrossOver
   rewrites a bottle during an update, HaptiPad puts itself back.

### 2. The phone

1. Connect the phone to the same Wi-Fi as the Mac and open HaptiPad.
2. On iPhone, allow **Local Network** access when asked.
3. The app finds your Mac by itself. Tap **⋯** below the Home button and enter the PIN
   from the Mac. You only do this once per phone. For another phone later, click the
   HaptiPad icon on the Mac and choose **Pair a Phone…**: it shows a new PIN.

### 3. Play

**Mac games.** Start a Mac game that supports controllers, from Steam, the App Store, GOG or
anywhere else: it sees a regular controller, no CrossOver needed. The HaptiPad menu →
**Mac Games** shows that Mac games see the controller.

**Windows games.** Start a Windows game in CrossOver. A game that reads XInput gets the phone
through HaptiPad's DLL, and the Mac menu shows "Game: …". A game that reads other input
(Windows.Gaming.Input, DirectInput) gets HaptiPad's DualSense, with ✕○□△.

The light bar on the phone lights up in your player's color. Up to four phones can play on
one Mac.

---

## Keyboard mode

On the phone, tap **⋯** → **Keyboard**: what you type appears on the Mac right away, and
⇧ ⌃ ⌥ ⌘ apply to the next key (⌘ then Q is ⌘Q). The first time, macOS has to allow
HaptiPad to type: in the HaptiPad menu choose **Allow Typing from the Phone…** and turn
HaptiPad on in System Settings → Privacy & Security → Accessibility.

The phone and the Mac pair with the PIN once, and after that everything they send each
other is encrypted, keyboard mode included.

---

## Troubleshooting

**The phone does not find the Mac.**
Make sure both are on the same Wi-Fi network and that it is not a guest network (guest
networks often keep devices apart). Turn off VPNs on both. On iPhone, check Settings →
Privacy & Security → Local Network → HaptiPad. You can also enter the Mac's address by
hand: it is in the HaptiPad menu under More → This Mac.

**"PIN needed", "Wrong PIN" or "That PIN is old".**
On the Mac, click the HaptiPad icon and choose **Pair a Phone…**, then tap **⋯** on the
phone and enter the six digits. Every pairing window has a new PIN; it works while the
window is open and for 5 minutes after, for three tries. "Forget This Phone" and "Forget
All Phones" in the Mac menu make phones pair again.

**A Mac game does not react.**
The game has to support controllers. If the HaptiPad menu → Mac Games says HaptiPad needs
Input Monitoring, choose **Allow Input Monitoring for HaptiPad…**, turn HaptiPad on in System
Settings → Privacy & Security → Input Monitoring and reconnect the phone. While a Windows
game in CrossOver has the phones, Mac games do not see the controller; it comes back when
that game quits. Some games look for controllers only at launch: connect the phone first,
then start the game.

**A Windows game does not react.**
The game has to support controllers; most PC games do. Check that the bottle has a checkmark
in the HaptiPad menu. If HaptiPad was added to a bottle while the game was running, restart
the game. If a bottle shows "did not work", quit the games in that bottle and click it in the
menu. A game that does not read XInput needs HaptiPad's DualSense: keep HaptiPad menu → Mac
Games → Virtual Controller for Mac Games on, and connect the phone before you start the game.

**"Phones cannot connect" in the Mac menu.**
Another copy of HaptiPad is already running. Quit it; this one keeps trying and connects
on its own.

**Stutter or delays.**
Controllers need a steady connection: use 5 GHz Wi-Fi when you can and keep the phone
and the Mac close to the router.

---

## FAQ

**Does it work with native Mac games?**
Yes: Mac games that support controllers see a regular controller,
no CrossOver needed. Its face buttons are shapes (✕○□△). For A B X Y in Mac games, install
the free [OpenJoystickDriver](https://github.com/OpenJoystickDriver/OpenJoystickDriver/releases/latest)
and choose A B X Y under Buttons in the phone's settings.

**Does it work with Steam in CrossOver?**
Yes. Games from Steam see a controller: those that read XInput a wired Xbox controller, the
others HaptiPad's DualSense. Steam itself sees the phone too.

**Is there an Android version?**
Yes, with the same features; it is on its way to Google Play.

**What does it cost?**
HaptiPad is free, without ads or in-app purchases.

**Is HaptiPad open source?**
Yes, under the Apache License 2.0: [github.com/xarvel/HaptiPad](https://github.com/xarvel/HaptiPad).
Bug reports, game reports and ideas are welcome there.

**What data does HaptiPad collect?**
None. See the [Privacy Policy](https://xarvel.github.io/apps/haptipad/privacy-policy).

---

HaptiPad is an independent app and is not affiliated with Sony, Microsoft or CodeWeavers.
CrossOver is a trademark of CodeWeavers, Inc.

[Privacy Policy](https://xarvel.github.io/apps/haptipad/privacy-policy) ·
[Terms of Use](https://xarvel.github.io/apps/haptipad/terms-of-use)
