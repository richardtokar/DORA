# DHCP DORA Order Game

A drag-and-drop puzzle where students put the four DHCP messages (Discover, Offer, Request, Acknowledge) in the right order to get an IP address.

**[▶ Play it live](https://richardtokar.github.io/DORA/)** · No install, no login — runs in any modern browser.

![Screenshot of DHCP DORA Order Game](.github/screenshot.png)

## What students do

- Start each round with the four DORA cards shuffled in a card tray and four empty, numbered slots.
- Drag each card into a slot, or tap a card and then tap a slot. Tapping a card that is already in a slot sends it back to the tray.
- Press **Submit** once all four slots are filled. Each slot turns green or red, and a wrong answer shows the correct order: Discover → Offer → Request → Acknowledge.
- On a correct answer, a "Lease Granted" panel appears with a sample assigned address (192.168.1.100–200), tying the sequence to its result.
- Read the "Step Explanations" panel, which describes who sends each message and why (client broadcast, server offer, client request, server acknowledgment).
- Keep playing with **Next Round**; the score shows correct rounds out of rounds attempted.

## Learning objectives

- Students will be able to list the four DHCP messages in order.
- Students will be able to say whether the client or the server sends each DORA message.
- Students will be able to explain that the Discover is a broadcast because the client does not yet have an address.
- Students will be able to describe a DHCP lease as an address assigned for a limited time.

## Exam alignment

- **CompTIA Network+ (N10-009):** 1.0 Networking Concepts; 3.0 Network Operations
- **CompTIA A+ Core 1 (220-1201):** 2.0 Networking

## Using it in class

- **Time:** 2–5 minutes. A single round takes under a minute, so it works as a quick check right after you teach DHCP.
- **Warm-up:** have students get three correct rounds in a row before the lesson continues.
- **Exit ticket:** after playing, ask students to write one sentence about each DORA step in their own words, using the Step Explanations panel as a model.
- **Lab tie-in:** run it before a lab where students use `ipconfig /release` and `ipconfig /renew` (or watch DHCP traffic in Wireshark) so they know what to look for.
- **Checking completion:** the game does not save scores or issue a code. Ask students to show you their score or the "Lease Granted" panel.

## Run it locally

```bash
git clone https://github.com/richardtokar/DORA.git
cd DORA
# then open index.html in any modern browser
```

## License

Released under the [MIT License](LICENSE). © 2026 Richard Tokar. Teachers: feel free to use and adapt it with your classes.

## About

Built by [Richard Tokar](https://richardtokar.us), Computer Technology teacher at OCM BOCES.
