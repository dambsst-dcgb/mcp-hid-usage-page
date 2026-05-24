# mcp-hid-usage-page

A proposal for a new **HID usage page** that lets a USB HID device declare itself as an MCP server, so an LLM host can enumerate the device's tools, resources, and prompts and call them — using the HID infrastructure that already ships on every modern OS.

> Status: **Draft 0.1**, design-stage spec, pre–HID-WG submission. License [Apache-2.0](LICENSE). Companion proposal: [`mcp-usb-class`](../mcp-usb-class) (the more ambitious new-class approach).

## The pitch

A new USB device class is the structurally clean way to expose MCP over USB ([the companion repo](../mcp-usb-class) makes the case). It also takes years to ratify. This proposal takes the opposite bet: **piggyback on HID** — a class every OS already speaks, every USB stack already supports, and every "no driver install" promise already covers — and add the minimum machinery needed to expose an MCP server.

Specifically, this repo proposes:

1. A **new HID usage page** — `0xFFA5` initially (vendor-defined range until allocated; see [`SPEC.md`](SPEC.md) §4 for the request to HID-WG) — whose usages identify a top-level collection as an "MCP server endpoint."
2. A **set of feature, input, and output reports** that carry MCP's discovery and call/response flow inside HID reports.
3. An **optional secondary endpoint** for high-throughput payloads, declared via an HID descriptor extension, for devices that would otherwise be killed by HID's report size limits.
4. The same **tiered discovery model** as MID (Tier 1 in the HID report descriptor, Tier 2 via a feature report, Tier 3 via standard MCP listing methods) so a host can decide what to fetch and cache.

## Why this exists alongside `mcp-usb-class`

The two proposals are deliberately parallel and target different points on the **ambition × time-to-ship** curve. The pragmatic version of the argument:

- **HID is everywhere.** Any host that supports USB supports HID. The Windows, macOS, Linux, Android, ChromeOS, and most BSD stacks already expose HID raw access to user space.
- **HID retrofits trivially.** A keyboard, a game controller, a logic analyzer with an existing HID interface, a vendor-defined HID dongle — any of these can add an MCP collection alongside their existing usages without breaking anything.
- **HID ratifies faster.** A new usage page is the smallest change you can submit to USB-IF / HID-WG; weeks-to-months, not years.
- **HID is awkward for messages.** HID was designed for typed reports (deltas, button states, axes), not for length-prefixed RPC. This proposal works *with* the awkwardness rather than against it, but it's a real cost.

If you're shipping a new peripheral whose primary purpose is to be an agent surface, [`mcp-usb-class`](../mcp-usb-class) is structurally cleaner. If you have an existing HID device, or you want to ship before USB-IF acts, this is the right path.

## What you get

- **A standard HID usage page** that any HID-aware host can detect: open `/dev/hidraw*`, send a feature report, you're in.
- **No driver install on any major OS** — HID is already classed.
- **Discovery model identical in spirit to MID**: enumeration metadata in the report descriptor, capability index via a feature report, full schemas over standard MCP.
- **Notifications** via HID input reports — better latency than polling, worse throughput than a Bulk channel. Acceptable for `notifications/*/list_changed`.
- **Optional WebHID path**: browsers (Chrome, Edge, Opera) can talk to MCP-HID devices from JavaScript using the WebHID API. This is a real distribution channel for prototypes.

## What you don't get (versus MID)

- **Big messages are awkward.** HID feature reports cap at a few KB on a good day, less in practice. Anything large needs either chunking through reports or the optional secondary endpoint (`SPEC.md` §6.4).
- **The report-descriptor model wastes capacity.** HID reports were designed to be typed buffers. We're using them as opaque carriers. This is fine, but slightly fights the architecture.
- **Pipelining is awkward.** HID's reporting model isn't built for the request/response interleaving JSON-RPC assumes. The framing in `SPEC.md` §5 papers over this with a sequence/fragment header.

## Layout

- [`SPEC.md`](SPEC.md) — the normative draft: usage page, report layouts, framing, discovery tiers.
- [`comparison.md`](comparison.md) — this proposal vs. MID, plus the obvious foils (vendor-defined HID, CDC + ad-hoc protocol, WebHID + custom JSON).
- [`examples/`](examples/) — a generic device sketch ([`examples/generic-device.md`](examples/generic-device.md)) and an nRF5340 reference ([`examples/nrf5340.md`](examples/nrf5340.md)).
- [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Status & roadmap

- **0.1 (current)** — Design locked, draft spec, no reference implementation.
- **0.2** — nRF5340 reference firmware, host probe on Linux + Windows + WebHID demo.
- **0.3** — Second independent implementation, conformance checklist, draft submission to HID-WG.
- **1.0** — HID-WG-accepted usage page allocation; this draft becomes the open mirror of whatever they ratify.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). The most useful contributions right now are: review from HID-WG / Microsoft HID-stack veterans, a second device implementation, and a small WebHID-based host that demonstrates the end-to-end flow in a browser.

## License

[Apache-2.0](LICENSE).
