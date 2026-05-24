# mcp-hid-usage-page vs. the alternatives

This proposal is one of two in a deliberately-parallel pair. The other is [`mcp-usb-class`](../mcp-usb-class). The trade-offs below explain why both exist.

## Against `mcp-usb-class` (the new-class proposal)

| | **HID usage page (this repo)** | **MID class (companion)** |
|---|---|---|
| Standards body | HID-WG | USB-IF Device WG |
| Estimated time-to-ratify | 6–12 months | 18–36 months |
| Existing OS support | Already first-class on every OS | Requires WinUSB binding via MS OS 2.0 (no install, but more moving parts) |
| Retrofittable | Trivially — add a collection to an existing HID descriptor | Requires a new interface |
| Discovery overhead | Constrained by HID feature-report size (~4 KB ceiling) | Bulk-friendly, multi-megabyte index possible |
| Native data path | HID reports (request / response / notification) | Bulk-IN/OUT with length-prefixed JSON-RPC |
| Notifications | HID input reports — low latency, low throughput | Optional Interrupt-IN endpoint, same shape |
| Big-message story | Awkward — fragment across reports, or fall back to optional Bulk pair (§6.4) | Native — Bulk handles megabytes |
| Pipelining | Fights HID's reporting model; sequence/fragment header in framing | Native to Bulk + JSON-RPC ids |
| Browser reach | **Yes** via WebHID (Chrome, Edge, Opera, Arc) | No — WebUSB exists but is more restricted and browser-only |
| Risk of getting it wrong | Lower — bolted onto a substrate that has 25+ years of corner cases shaken out | Higher — more fresh surface area |
| Risk of being structurally compromised | Higher — HID was never designed for RPC | Lower — purpose-built |

The honest summary: **this repo is the bet that ships sooner; the MID repo is the bet that survives longer.**

A device implementation that wants to be future-proof can support both — declare an MCP HID usage page collection *and* an MID interface in the same composite device. Hosts that prefer one over the other can choose; the same MCP dispatcher serves both. Per-message overhead is non-zero but small.

## Against vendor-defined HID (the status quo for "smart" HID devices)

Vendor-defined HID usage pages (`0xFF00`–`0xFFFF`) are already used by every gaming peripheral, dongle, and reprogrammable-keyboard maker. The problem is precisely the *vendor-defined* part: the host has no way to know what the device exposes without out-of-band knowledge (a vendor SDK, a published HID report descriptor decoder, or trial-and-error).

This proposal upgrades that pattern by reserving a single, registered usage page whose semantics are public, with a tiered discovery model the host can use without prior knowledge of the specific device. The same firmware patterns work; only the usage page changes.

## Against CDC + ad-hoc protocol (the "USB serial" approach)

Most "smart" peripherals today expose a CDC ACM interface and run a vendor protocol over it. This works, is portable, and ignores the discovery problem entirely. A host sees "a serial port" and has no idea what's on the other end.

Adding an MCP HID collection alongside a CDC interface is straightforward (composite USB), keeps the legacy serial path for existing tools, and gives any agent-aware host a structured way in. This is the *easiest* migration path for an installed base of CDC-only devices.

## Against WebHID + a custom JSON protocol

A pragmatic browser-side approach today is: open a WebHID device, send/receive JSON in vendor-defined feature reports, write a JS library to talk to it. This is fine for a single product but doesn't generalise — every product invents its own report layout and discovery scheme.

The MCP HID usage page lets the same WebHID code work against any conforming device. The browser script becomes "open device → read feature report 0x01 → match cache → speak MCP." Multi-vendor.

## Against HID Sensor Usages

HID Sensor Usages (Usage Page `0x20`) are the closest existing example of "structured, machine-readable, discoverable" HID. They are designed for sensors specifically — accelerometers, ambient light, GPS, etc. — and they work well within that scope. But the model is fixed: a finite vocabulary of sensor types with predefined fields. MCP's tool/resource/prompt model is much more open-ended, and the right comparison is to the *shape* of HID Sensor Usages (registered usage page + standardised reports for discovery), not the contents.

This proposal is, deliberately, "HID Sensor Usages for agent-callable surfaces." The HID-WG precedent for the pattern is part of why this proposal is realistic.

## Against waiting for an MCP transport binding to land

The MCP spec is converging on standard transports (stdio, HTTP-streamable, WebSocket). USB is not one of them, and a new transport in the MCP spec would need its own binding work regardless. This proposal is *both* the USB binding and a host discovery scheme; an MCP-transport binding can later reference the framing and discovery defined here.

## When to use this proposal

- You have an existing HID device and want to expose agent-readable capabilities without breaking compatibility.
- You want to ship a prototype that works in a Chromium browser today via WebHID.
- You are constrained to "no driver install, no special host stack" on Windows.
- You are happy with HID's report-size constraints (or the secondary-endpoint escape hatch is acceptable).

## When to use `mcp-usb-class` instead

- You are designing a new peripheral whose primary purpose is to be an agent surface.
- Your typical MCP messages are in the tens or hundreds of KB.
- You want a clean composition story with other USB classes without HID's report-model baggage.
- You are willing to wait through a USB-IF Device WG cycle.

## When to use both

- You have an installed base of HID devices and a forward-looking new product line. Ship the HID usage page now, plan MID for the next-gen hardware, run a single MCP dispatcher behind both.
