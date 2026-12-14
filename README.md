# Hi, I'm Divij

**Systems Engineering master's student with an Electronics & Communication Engineering background and graduate computer engineering coursework, graduating August 2027.** I like building things end to end:
firmware on real boards, tools that check their own answers, and apps I actually use every day.

- **Currently:** using my own job-matching app for my job search (it scores roles every day).
- **Looking for:** embedded / firmware and systems software engineering roles: internships and full-time new-grad roles, available to start now.

## Projects

### [Momentum Board](https://github.com/Joshidivij23/momentum-board) · [live demo](https://joshidivij23.github.io/momentum-board/)
A phone-first job-search board with an explainable job-matching engine. It pulls full job descriptions from six job-board
APIs and scores each role against a CV on 4 weighted dimensions with 8 hard caps, using rules, not AI. Every score shows
its working: matched skills, missing skills, and a quote from the posting for any rule that capped it.

- Installable web app that works offline, with cloud sync and email sign-in (Supabase, row level security)
- Flags work-authorisation blockers (export control, no sponsorship) with the exact sentence that triggered them
- 80+ automated tests, deployed to GitHub Pages by GitHub Actions
- Built with Claude Code as a pair programmer. I designed the matching rules, data model, sync and security, and tested on real devices.

`React` `Vite` `Node` `Supabase` `GitHub Actions`

### [SCADA multi-protocol firmware](https://github.com/Joshidivij23/scada-multi-protocol-firmware)
Firmware from my embedded systems internship at **Tata Elxsi**: a Phase 1 bench prototype of a SCADA system for oil & gas
field monitoring. A Grand Central M4 (Arm Cortex-M4) reads field signals and an ESP32 handles connectivity.

- 14 sketches exercising 5 protocols: I2C, UART, Wi-Fi, BLE and MQTT
- Pressure-switch alert path across both boards, BLE sensor notifications, and a local web control panel
- Tested on a lab bench; not deployed to a live site

`C++` `Arduino` `ESP32` `SAMD51`

### [Static timing analyzer](https://github.com/Joshidivij23/static-timing-analyzer)
A C++17 command-line tool that reads ISCAS'85 netlists and finds the critical (longest-delay) path with a topological
sort, or the shortest path with Dijkstra. Rejects combinational loops. 12 tests with answers checked by hand.

`C++17` `Graph algorithms` `Make`

### [Embedded mini projects](https://github.com/Joshidivij23/embedded-mini-projects)
Two Arduino Uno builds tested on real hardware: a dual-axis solar tracker (4 LDRs, 2 servos) and a GSM motion alarm
that sends an SMS and calls a phone using AT commands.

`Arduino` `AVR` `AT commands`

## Tools

**Languages:** C++, JavaScript · **Embedded:** Arduino, ESP32, SAMD51, I2C, UART, BLE, MQTT · **Web:** React, Vite,
Node, Supabase · **Workflow:** Git, GitHub Actions, automated testing
