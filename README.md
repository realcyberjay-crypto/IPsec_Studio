# IPsec Studio

Offline, single-file tool that builds matching site-to-site IPsec configuration for both ends of a tunnel.

**Supported**
- FortiGate — FortiOS 7.0 / 7.2 / 7.4 / 7.6, on the device or via FortiManager scripts
- Palo Alto Networks — PAN-OS 11.1 / 11.2 / 12.1, on the firewall or via Panorama (template + device group)
- Check Point — R81 / R81.10 / R81.20 / R82 / R82.10, SmartConsole steps, Management API (`mgmt_cli`) and Gaia clish VTI
- Cisco FTD — 7.2 / 7.4 / 7.6 via FMC: GUI steps, a values sheet and FTD CLI checks, route-based VTI or policy-based
- Cisco ASA — 9.16 to 9.24, ASDM steps and CLI, as a route-based VTI or a policy-based crypto map with NAT exemption

**Authentication:** pre-shared key, or certificates (local certificate, CA and subject DN per side; the tool never creates or stores certificates).

**What you get for each side:** GUI steps with menu paths, CLI or script, and verify / debug commands. It also includes compatibility checks, a table showing each parameter in each vendor's own terms, and eleven sample templates.

**How it works**
- Phase 1 offers only the crypto both vendors support (Check Point phase 1: no GCM; DH 14/19/20).
- A domain-based Check Point or an ASA / FTD crypto map → the peer gets matching per-subnet-pair selectors.
- Route-based on both sides → 0.0.0.0/0 selectors (Check Point VTI with an empty encryption domain).

**Governance:** runs entirely in the browser. It never connects to devices and stores no credentials. A pre-shared key you generate stays in the page.

Generated configuration is a starting point. Review and lab-test it against the vendor documentation for your exact release before applying it.

Open `index.html` in any modern browser.

— CyberJay Field Notes
