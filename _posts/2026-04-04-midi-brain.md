---
layout: project
author: charles
permalink: /projects/midi-brain/
title: MIDIBRAIN
description: Performance-first MIDI middleware for desktop and Raspberry Pi. A node is a device, a wire is a MIDI cable, and you play your rig from the canvas.
date: 2026-04-04 08:00:00 -0700
last_modified_at: 2026-12-04 12:00:00 -0800
categories: [Projects, MIDI]
tags: [midibrain, midi, performance, raspberry-pi, nodejs, open-source, nophase]
kind: MIDI
status: Public alpha
version: 0.2.0
format: MIDI middleware · Pi & desktop
stack: Node.js / Python
thumb: /assets/img/projects/thumbs/midibrain-0.2.jpg
accent: "#e47cf0"
links:
  - { name: GitHub, url: "https://github.com/clewis10/midibrain", icon: fab fa-github, primary: true }
  - { name: Wiki, url: "https://github.com/clewis10/midibrain/blob/main/web/manual/index.md", icon: fas fa-book-open }
  - { name: Raspberry Pi setup, url: "https://github.com/clewis10/midibrain/blob/main/web/manual/raspberry-pi.md", icon: fab fa-raspberry-pi }
---

## Summary

MIDIBRAIN sits between your controllers and your instruments. It runs in a
browser as one canvas: **a node is a device, a wire is a MIDI cable**. You play
controls there, route them, switch channels live, modulate and recall. The
server keeps the patch running on a laptop or a Raspberry Pi with the browser
closed.

It only handles MIDI. Audio stays in your instruments and mixer.

**0.2 is a ground-up rewrite** of 0.1, and old rigs don't carry over.
It is still early, so expect bugs.

![MIDIBRAIN canvas with a keyboard, a controller bank, two switches, modulation nodes, a Digitone II and a Zoom L6](/assets/img/projects/midibrain-0.2-canvas.png)
_The example rig: a keyboard goes to a Digitone II, a MIDI Fighter Twister bank drives four Zoom L6 channels, and an LFO and envelope are combined onto one track._

## Try it without hardware

You need Node.js 20 or newer. There is nothing to build and no npm install.

```bash
git clone https://github.com/clewis10/midibrain.git
cd midibrain
npm run demo
```

Open `http://127.0.0.1:8810/`, then **Patch ▾ → Load example rig**. The built-in
wiki is at `/manual`.

With real gear, install the Python MIDI bridge and use `npm start`:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
npm start
```

Outputs start muted, so nothing is sent until you tap the badge in the top bar.
For a Raspberry Pi, follow the
[Pi guide](https://github.com/clewis10/midibrain/blob/main/web/manual/raspberry-pi.md).

## Snapshot

- Status: public alpha, v0.2.0
- Runs on: desktop and Raspberry Pi
- Stack: a Node.js server, a small Python `python-rtmidi` bridge, and a Preact
  interface with no build step
- Storage: JSON patches. No database or cloud service.
- License: [WTFPL](https://github.com/clewis10/midibrain/blob/main/LICENSE) for
  MIDIBRAIN; bundled third-party code and device maps keep their own
- Source: [github.com/clewis10/midibrain](https://github.com/clewis10/midibrain)

## What's in 0.2

- **Devices as face plates.** Knobs, faders, buttons, selectors and keys that
  mirror your hardware, or are purely virtual.
- **Cables, strips and a Switch.** Move a controller strip between MIDI channels
  or named destination tracks while you play, or send it to several at once.
- **Device maps.** Digitone II and Zoom LiveTrak L6 are bundled, with hundreds
  more from the [Pencil Research MIDI dataset](https://midi.guide).
- **Modulation.** LFO, envelope (including sidechain-style ducking), math,
  control wires and response curves.
- **MIDI FX.** Scale, Chord, Arp, Split, Notes and Looper.
- **Clock and recall.** Internal or external clock, and stored, default or
  random recall with morph.
- **Hardware behaviour.** MIDI learn, device sync, LED feedback, soft takeover
  and startup values.
- **Built-in wiki.** Searchable, works offline, and the inspector links to the
  entry for whatever you have selected.

## Gallery

![A Switch node sending four TempoPad strips to Digitone II channels, with its settings in the inspector](/assets/img/projects/midibrain-0.2-switch.png)
_Switch: four strips each pick a Digitone II channel. With Broadcast on, strip 1 plays channels 1 and 5._

![Keyboard, Scale, Chord, Arp and Looper nodes in a row feeding a Digitone II](/assets/img/projects/midibrain-0.2-midi-fx.png)
_MIDI FX: Scale and Chord share a key, so one held note becomes an arpeggiated seventh chord that the Looper records._

![A Digitone II track's named parameters in the inspector above the MIDI monitor](/assets/img/projects/midibrain-0.2-device.png)
_Devices: every track has named parameters with CC numbers and defaults. The monitor shows each message in and out._

![The Switch page in the built-in MIDIBRAIN wiki](/assets/img/projects/midibrain-0.2-wiki.png)
_The wiki ships with the app._

## Known limits in 0.2

- No SysEx, NRPN or 14-bit CC.
- No step sequencer yet.
- On a Raspberry Pi the server has only been checked through a loopback port,
  not with physical controllers and instruments.
- Using it beside a DAW works over ordinary MIDI ports, but it isn't obvious.
- The web page has no login. Run it on a network you trust, or start it with
  `--host 127.0.0.1`.

Next up are more MIDI tools (starting with sequencing), better CC looping and
clearer DAW integration. Bug reports with your controller and device models are
the most useful thing you can send.

## Technical Docs

How MIDIBRAIN is put together.

### Architecture

- **One engine.** `web/sim.mjs` holds the routing, modulation, MIDI FX and
  clock. The browser runs it as a simulation, and the server runs the same code
  against real ports.
- **Node.js server.** `server/main.mjs` runs the engine headless, serves the
  interface and keeps every open browser in step over a WebSocket.
- **Python bridge.** `server/midi_bridge.py` opens the hardware ports with
  `python-rtmidi`, rescans for plugged devices every two seconds, and talks to
  the server in JSON lines over stdin and stdout.
- **Interface.** Preact and HTM, vendored into the repository. No framework
  install and no build pipeline.

### Following one knob turn

1. The bridge receives a control change and passes it to the server.
2. The engine matches it to a control on that device.
3. The value follows the control's wires: every cable from the device's Out and
   every strip from its column, through any Switch or MIDI FX on the way.
4. Modulation is added to the base value, kept within 0–127, and sent only when
   it changes.
5. The server turns the result back into bytes for the destination port, unless
   outputs are muted.
6. Every open browser gets the new values and monitor rows in small batches.

Notes are protected along the way: a note-off follows its note-on even if the
wire or channel changed in between.

### Saving

Every edit is live straight away. **Save** stores the patch the server boots
with. Device names, maps and templates are shared by every browser; the patch
library and view preferences stay in each browser. The server keeps its data in
`~/.midibrain3/` unless you pass `--data`.

### Running on a Pi

After the install steps in the
[Pi guide](https://github.com/clewis10/midibrain/blob/main/web/manual/raspberry-pi.md):

```bash
./scripts/install_service.sh
journalctl -u midibrain -f
```

To keep the page off the network, start the server with `--host 127.0.0.1` and
use a tunnel:

```bash
ssh -N -L 8810:127.0.0.1:8810 user@pi
```

### Repository map

- `web/`: the interface, the engine and the wiki (`web/manual/`)
- `server/`: the Node server and the Python MIDI bridge
- `scripts/`: the systemd service installer
- `tests/`: engine, model and wiki tests, plus browser tests

Run the tests with `npm test`.
