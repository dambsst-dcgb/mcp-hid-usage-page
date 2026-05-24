# Contributing

Pre-submission specification work. The contribution model is closer to a standards working group than a typical library repo.

## How to contribute

### Spec issues
File a GitHub issue. Label appropriately:
- `spec-normative` — proposes a change to MUST/SHOULD/MAY text in `SPEC.md`.
- `spec-editorial` — wording, typos, clarifications.
- `usage-allocation` — relating to the HID-WG usage page allocation request.
- `comparison` — additions or corrections to `comparison.md`.
- `example` — issues with `examples/`.
- `question` — open questions.

For normative changes, include:
- The section / paragraph being changed.
- The proposed wording.
- The rationale.
- Backward-compatibility implications.

### Pull requests
One normative concept per PR; editorial PRs may be bulkier. Run markdownlint-recommended before submitting.

### Reference implementations
If you have a working MCP-HID device or host, open an issue. The plan is to enumerate known implementations in the README once there are at least two from different authors.

### Code of conduct
Contributor Covenant 2.1. Disagreement welcome; disrespect not.

## What we're particularly looking for

- **WebHID demo host** — a short browser page that enumerates an MCP-HID device, reads Tier 1 and 2, and calls one tool. This is high-leverage because WebHID is the cheapest distribution channel for prototypes.
- **HID-WG review** — particularly on the usage page allocation (§4) and the Report ID pinning (§5.1). If you have HID-WG / Microsoft HID-stack experience, your eyes are welcome.
- **Independent device implementation** beyond the nRF5340 reference.
- **Windows HID-stack corner cases** — Windows is notoriously opinionated about HID report layouts; field reports from anyone who's shipped a vendor-defined HID device on Windows would help shake the spec out.

## What we're not looking for (yet)

- Premature optimisation of report layouts. The shapes in §5 are deliberately minimal.
- Adding extension points "in case." Every extension point is a future compatibility hazard. Bias toward `bcdMcpHid` bumps.
- Discussion of certification or test suites. Those follow ratification.

## Relationship to the MID proposal

This repo and [`mcp-usb-class`](../mcp-usb-class) are intentionally parallel. Issues that argue "you should drop this and converge with MID" (or vice versa) are welcome, but please read [`comparison.md`](comparison.md) first — the two-track choice is deliberate.

## Decision-making

Until v1.0 freeze, the maintainers decide. After freeze, this repo likely becomes the open mirror of an HID-WG draft, and normative changes move to that process.
