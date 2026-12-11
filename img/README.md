# CSCI 4345 Network Labs: figures

Diagrams used in the CSCI 4345 (Computer Networks) lab handouts. They are hosted here with GitHub Pages so the handouts in Brightspace can embed them with ordinary image links.

Image URLs follow the pattern:

```
https://emenriquez.github.io/cs4345-network-labs/img/<file>.png
```

## Figures

| File | Used in | Shows |
|---|---|---|
| `img/vpn-1-overview` | Cross-Organization Tunnel (WireGuard) lab | Two organizations joined by an encrypted tunnel |
| `img/vpn-2-keys` | Cross-Organization Tunnel lab, Part 3 | Who holds which key, and the public-key exchange |
| `img/vpn-3-configs` | Cross-Organization Tunnel lab, Part 4 | How the two `wg0.conf` files mirror each other |
| `img/vpn-4-subnets` | Cross-Organization Tunnel lab, Part 4 | Why the tunnel gets its own subnet |
| `img/vpn-5-encapsulation` | Cross-Organization Tunnel lab, Part 5 | A packet inside a packet |
| `img/vpn-6-firewall` | Cross-Organization Tunnel lab, Part 6 | What the security group lets in |
| `img/vpn-7-company` | Join the Company Network (optional challenge) | Hub-and-spoke: every branch tunnels to HQ |

Each figure has an editable `.svg` source and a `.png` export (1520 px wide). To update a figure, edit the SVG and re-export:

```bash
inkscape img/vpn-1-overview.svg --export-type=png --export-filename=img/vpn-1-overview.png --export-width=1520
```

The IP addresses in the figures (203.0.113.25, 198.51.100.7) are from ranges reserved for documentation, not real hosts.
