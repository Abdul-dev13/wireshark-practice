# Practice 6 — Spot a Port Scan

Date: 5 December 2026

## Goal

Learn what a port scan looks like in Wireshark, so I can recognize one on a company network.

## What I did

1. Started a Wireshark capture on Wi-Fi.
2. Ran a Regular scan of my own router (192.168.1.1) in Zenmap.
3. Stopped the capture.
4. Used the filter `tcp.flags.syn == 1` to show only the SYN packets.

## What the capture showed

- Capture file: `wireshark_Wi-Fi 3J794Z3.pcapng` — 2499 packets, 1032 SYNs.
- The scan: all SYNs from my PC (192.168.1.7) to the router (192.168.1.1), one source port (59822), Win=1024, many ports in about 0.1 seconds.
- The router answered SYN,ACK on port 443 — port 443 is open.
- Normal traffic before the scan: only a few SYNs, Win=65535, one port each, then a real conversation.

## What a SOC analyst notices

- One computer, many ports, in under a second.
- Identical packets: same source port, same Win=1024, Seq=0.
- The speed: about 1000 hellos in under a second — no human is that fast.
- Few answers: only a few SYN,ACK replies, on open ports like 443 and 80.

## Lesson learned

A big scan (192.168.1.0/16) kept running in the background even after I closed the Zenmap tab. Zenmap is only the window — Nmap (nmap.exe) is the worker. I had to stop nmap.exe in Task Manager (Details tab). Closing the window does not always stop the scan.

## Screenshot

`practice-6-clean-capture.png` — the filtered capture showing the scan SYNs to the router.
