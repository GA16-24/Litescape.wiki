# Phone or Tablet

Open the viewer on a phone or tablet so the materials list and build progress stay in view while Minecraft is full screen. The phone gets a read-only copy of the viewer over your Wi-Fi.

## Turn it on

1. On the computer running Minecraft, open the viewer and click **Settings**, then **Phone or tablet**.
2. Turn on **Phone and tablet access**. A QR code and an address such as `192.168.1.20:8723` appear.
3. Point the phone's camera at the QR code and open the link. The phone and the computer must be on the same Wi-Fi or local network.

The phone shows up under **Devices** with when it was last seen. Turning the switch off closes the connection at once.

Access is off again the next time Minecraft starts. To keep it on, turn on **Keep on when Minecraft restarts**. The pairing code changes on every restart either way, so the phone has to scan the new QR code.

The first time, your computer may ask whether Java can accept incoming connections. Allow it on private networks, or the phone can't connect.

## What the phone can and can't do

A paired phone sees what the viewer shows on your computer: your selection, placements and the schematics shared with you, their build progress, materials and chest contents, your player name, the servers you've joined with their addresses, and who's online.

It can't change anything. It can't share or unshare, answer share requests, load into Litematica, edit notes or access, or use shader packs. The mod refuses those requests, and the phone's page hides the buttons.

## Security

- Phone access is off until you turn it on, and you can only turn it on from the computer itself.
- The mod listens on your computer's local network address only, and only answers devices with a private or link-local address.
- Every request needs the pairing code from the QR code: 256 random bits, new each time you turn access on. After the scan, the phone keeps it in a cookie that page scripts can't read. Ten wrong guesses at the current code turn access off, and Settings says so.
- **It isn't encrypted.** It uses plain HTTP, so anyone on the same network who can capture traffic (café, school or other shared Wi-Fi, or a compromised router) can read the pairing code and see what the phone sees until you turn access off. Turn it on only on a network you trust, like your home Wi-Fi.
- Anyone who sees the QR code, for example on a stream, can pair too.

[Issue #163](https://github.com/GA16-24/Litescape/issues/163) has the full threat model.

## When it doesn't connect

- **"Not connected to your computer" on the phone:** access was turned off, Minecraft restarted, or the Wi-Fi dropped. Scan the QR code in Settings again.
- **The link doesn't load at all:** check that both are on the same network, and that you allowed Java through the computer's firewall. Guest Wi-Fi networks often keep devices apart.
- **"This computer isn't on a local network":** the computer has no private network address, so there's nothing for the phone to connect to.
- **A VPN is on:** the address shown should be your Wi-Fi or Ethernet address, not the VPN's. If it isn't, turn the VPN off, then turn phone access off and on.
