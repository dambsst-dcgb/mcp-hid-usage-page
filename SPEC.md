# MCP HID Usage Page Specification

**Version:** 0.1 (draft)
**Status:** Pre-submission to HID-WG. Normative language is RFC 2119; nothing here has been ratified by USB-IF / HID-WG.
**Companion:** [`mcp-usb-class`](../mcp-usb-class).

---

## 1. Scope

This document specifies a new **HID usage page**, plus a small set of report layouts and a framing scheme, that together let a USB HID device expose a [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server to a connected host.

It covers:

- The proposed usage page and the usages it defines (§4).
- The HID report descriptor pattern a conforming MCP-HID device uses (§5).
- The framing scheme that carries JSON-RPC messages inside HID reports (§5.2).
- Tiered discovery (§6), mirroring the model in `mcp-usb-class` but adapted to HID's constraints.
- An optional secondary Bulk-IN/OUT endpoint pair for high-throughput payloads (§6.4).
- Conformance (§9).

This document does **not** specify MCP itself; that is referenced normatively.

## 2. Terminology

Same as `mcp-usb-class` `SPEC.md` §2, with the addition:

- **MCP-HID device** — a USB HID device exposing at least one top-level collection whose Usage Page is the MCP usage page (§4).
- **MCP-HID host** — a host implementation that recognises and binds MCP-HID collections.

RFC 2119 normative keywords apply.

## 3. Why HID

(Non-normative.) See [`README.md`](README.md) and [`comparison.md`](comparison.md). The short version: HID is the only USB class today that ships in every OS's user-space tier without driver install, has wide tooling, and accepts vendor-defined usages without breaking compatibility.

## 4. Usage page allocation

This draft uses Usage Page **`0xFFA5`** (in the vendor-defined range `0xFF00`–`0xFFFF`) pending allocation by the USB-IF HID-WG. A submission to HID-WG requesting an allocation in the standard range (likely the `0x00C5`–`0x00CF` neighbourhood, alongside other emerging usages) is part of the v1.0 milestone.

Within the page:

| Usage ID | Symbolic name | Usage type | Where used |
|---|---|---|---|
| `0x01` | `McpServer` | CA (Collection Application) | Top-level collection wrapper |
| `0x02` | `McpEnumeration` | DV (Dynamic Value) | Feature report carrying Tier 1 (§6.1) |
| `0x03` | `McpCapabilityIndex` | DV | Feature report carrying Tier 2 (§6.2) |
| `0x04` | `McpRequest` | DV | Output report — host → device JSON-RPC frame |
| `0x05` | `McpResponse` | DV | Input report — device → host JSON-RPC frame |
| `0x06` | `McpNotification` | DV | Input report — device → host notification frame |
| `0x07` | `McpBulkEndpointPair` | DV | Feature report — declares optional secondary endpoint (§6.4) |
| `0x08` | `McpControl` | DV | Feature report — host-issued control (reset, abort) |

Usage IDs not listed are reserved and MUST NOT be used by implementations of this draft.

## 5. Report descriptor pattern

An MCP-HID device exposes its MCP server as a top-level Application Collection with Usage `McpServer` on the MCP usage page. The minimal descriptor structure (annotated):

```
Usage Page (MCP, 0xFFA5)
Usage      (McpServer, 0x01)
Collection (Application)

  ; ---- Tier 1 (always present) ----
  Usage          (McpEnumeration, 0x02)
  Report ID      (0x01)
  Report Size    (8)
  Report Count   (32)
  Feature        (Cnst,Var,Abs)        ; 32-byte enumeration record, §6.1

  ; ---- Tier 2 (always present) ----
  Usage          (McpCapabilityIndex, 0x03)
  Report ID      (0x02)
  Report Size    (8)
  Report Count   (N)                   ; up to feature report max for this device
  Feature        (Cnst,Var,Abs)        ; CBOR capability index, §6.2

  ; ---- Tier 3 carriers (always present) ----
  Usage          (McpRequest, 0x04)
  Report ID      (0x10)
  Report Size    (8)
  Report Count   (M)                   ; framed JSON-RPC, §5.2
  Output         (Data,Var,Abs)

  Usage          (McpResponse, 0x05)
  Report ID      (0x11)
  Report Size    (8)
  Report Count   (M)
  Input          (Data,Var,Abs)

  Usage          (McpNotification, 0x06)
  Report ID      (0x12)
  Report Size    (8)
  Report Count   (M)
  Input          (Data,Var,Abs)

  ; ---- Optional secondary-endpoint declaration (§6.4) ----
  Usage          (McpBulkEndpointPair, 0x07)
  Report ID      (0x03)
  Report Size    (8)
  Report Count   (4)
  Feature        (Cnst,Var,Abs)        ; declares secondary endpoint addresses

  ; ---- Optional control surface ----
  Usage          (McpControl, 0x08)
  Report ID      (0x20)
  Report Size    (8)
  Report Count   (4)
  Feature        (Data,Var,Abs)

End Collection
```

`Report Count (N)` for the capability index SHOULD be sized to a single feature report large enough to carry a typical 200-tool index (~6–8 KB). When that does not fit in a single report (most HID stacks cap feature reports around 4 KB), Tier-2 chunking applies (§6.2).

`Report Count (M)` for request/response/notification frames defines the MCP-over-HID *frame* size, not the message size. Multiple frames are reassembled into one JSON-RPC message per §5.2.

### 5.1 Why Report IDs are pinned

The Report IDs above (`0x01`, `0x02`, `0x03`, `0x10`, `0x11`, `0x12`, `0x20`) are pinned by the spec so that hosts can issue feature reports and dispatch input reports without parsing the report descriptor first. Devices MAY add additional non-MCP usages with non-overlapping Report IDs; they MUST NOT remap MCP Report IDs.

### 5.2 Framing inside MCP HID reports

A JSON-RPC message can exceed a single report's `M`-byte payload, so the McpRequest / McpResponse / McpNotification reports carry a 4-byte framing header followed by a payload slice:

```
Offset  Size  Field
0       2     uint16 LE  Sequence number (per direction; wraps at 65535)
2       1     uint8      Fragment count - 1 (0 = single-fragment message)
3       1     uint8      Fragment index (0 = first)
4       N     bytes      UTF-8 JSON-RPC slice (M - 4 bytes per fragment)
```

A receiver MUST buffer fragments by sequence number and assemble them in fragment-index order before parsing JSON. Out-of-order fragment delivery is permitted; loss is not (HID reports are reliable on this transport). Receivers SHOULD drop and reset on receipt of fragments with mismatched sequence numbers in mid-stream, and send an `McpControl` (§8) "abort" feature report to the peer.

Messages MUST NOT exceed 1024 fragments. With a typical `M = 256`, that yields a 252 KB upper bound, comfortably above MCP's typical message sizes. Larger messages SHOULD use the optional secondary endpoint (§6.4).

## 6. Tiered discovery

Three tiers, the same shape as `mcp-usb-class` `SPEC.md` §6, mapped to HID's reporting model.

### 6.1 Tier 1 — Enumeration (feature report 0x01)

A 32-byte feature report whose layout is identical to the MID functional descriptor of `mcp-usb-class` §5, with one substitution: the data-endpoint fields refer to *report IDs* rather than USB endpoint addresses, because in HID the carrier is the report stream:

| Offset | Size | Field | Notes |
|---|---|---|---|
| 0 | 1 | `bLength` | = 32 |
| 1 | 1 | `bReportFormat` | = 0x01 (HID Tier-1 v1) |
| 2 | 1 | `bReserved` | MBZ |
| 3 | 2 | `bcdMcpHid` | BCD spec version, e.g. 0x0100 for 1.0 |
| 5 | 1 | `bmCapabilities` | Same bit layout as `mcp-usb-class` §5 |
| 6 | 2 | `wToolCount` | |
| 8 | 2 | `wResourceCount` | |
| 10 | 2 | `wPromptCount` | |
| 12 | 16 | `descriptorCacheHash` | Low 128 bits of SHA-256, see `mcp-usb-class` §6.4 |
| 28 | 1 | `bRequestReportId` | = 0x10 |
| 29 | 1 | `bResponseReportId` | = 0x11 |
| 30 | 1 | `bNotificationReportId` | = 0x12, or 0 if not supported |
| 31 | 1 | `bIndexMaxBytes` | Capability index size ceiling in 256-byte units |

The host fetches this with `GET_REPORT(FEATURE, ReportID=0x01)`.

### 6.2 Tier 2 — Capability index (feature report 0x02)

Identical content to `mcp-usb-class` §6.2: a CBOR document of:

```cbor
{
  "v": 1,
  "tools":     [{"n": "...", "t": "...", "h": h128(...)}, ...],
  "resources": [{"u": "...", "t": "...", "h": h128(...)}, ...],
  "prompts":   [{"n": "...", "t": "...", "h": h128(...)}, ...]
}
```

Fetched via `GET_REPORT(FEATURE, ReportID=0x02)`. If the index exceeds the device's feature-report capacity (most HID stacks: 4 KB), the device returns a CBOR header object `{"v":1, "chunked":true, "totalBytes":<N>}` plus the first chunk, and the host issues `GET_REPORT(FEATURE, ReportID=0x02)` repeatedly with an offset specified in an `McpControl` (§8) "set-index-offset" feature report between fetches. Most devices won't need this.

### 6.3 Tier 3 — Full schemas

Hosts speak MCP over the Request/Response/Notification reports defined in §5. Framing per §5.2. The standard MCP `tools/list`, `resources/list`, `prompts/list` apply unchanged.

A device MUST be prepared to answer an MCP `initialize` request immediately after a host begins sending requests on report ID `0x10`. The MCP server inside the device MUST advertise only the capabilities consistent with the Tier-1 bitmap.

### 6.4 Optional secondary endpoint

A device that needs higher throughput than HID reports practically allow MAY declare a secondary Bulk-IN/OUT endpoint pair via the McpBulkEndpointPair feature report (ID `0x03`):

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | `bDataEndpointIn` (Bulk-IN address) |
| 1 | 1 | `bDataEndpointOut` (Bulk-OUT address) |
| 2 | 1 | `bInterfaceNumber` (the interface owning the Bulk pair; MAY differ from the HID interface) |
| 3 | 1 | `bmFlags` (bit 0: bulk channel required for all MCP traffic; bit 1: bulk channel optional / report channel still valid) |

When present and `bmFlags` bit 0 is set, all MCP traffic moves to the secondary endpoint pair using the framing of `mcp-usb-class` §7 (4-byte length prefix + JSON-RPC). The HID reports remain available only for `McpEnumeration`, `McpCapabilityIndex`, and `McpControl`. This degrades gracefully into the MID shape and is the recommended path for any device that genuinely exceeds HID's practical capacity.

When `bmFlags` bit 1 is set, the host MAY choose either channel per-message; small messages over HID reports, large ones over Bulk.

A device that declares Bulk endpoints under this section but is not a full MID device MUST NOT advertise itself as MID-class.

## 7. Notifications

Notifications use input reports on ID `0x12`, framed per §5.2. Devices SHOULD restrict notifications to the small-payload variants — `notifications/*/list_changed`, `notifications/resources/updated` — and avoid pushing large notifications through HID. The optional secondary endpoint is the right channel for large notifications.

## 8. Control feature report (`0x20`)

Hosts use `SET_REPORT(FEATURE, ReportID=0x20)` to issue device-level control. The 4-byte payload:

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | `bControl` |
| 1 | 1 | `bArg1` |
| 2 | 2 | `wArg2` |

`bControl` values:

| Value | Name | Notes |
|---|---|---|
| `0x00` | RESET | Drop all in-flight fragments, reset both sequence counters. |
| `0x01` | ABORT_REQUEST | Cancel the request with id `wArg2` (best-effort). |
| `0x02` | SET_INDEX_OFFSET | Tier-2 chunked fetch (§6.2); `wArg2` = byte offset of next `GET_REPORT(0x02)`. |
| `0x03`–`0xFF` | Reserved | MBZ. |

Devices SHOULD answer all defined control requests synchronously (i.e., `SET_REPORT` completes only when the action is performed).

## 9. Conformance

A conforming MCP-HID device MUST:

- Expose a top-level Application Collection with `(McpServer)` on the MCP usage page (§4).
- Provide feature reports `0x01` and `0x02` (Tier 1 and Tier 2).
- Provide output report `0x10` (request) and input report `0x11` (response).
- Implement the framing of §5.2.
- Respond to MCP `initialize` consistently with the Tier-1 capability bitmap.

A conforming MCP-HID device SHOULD:

- Provide input report `0x12` (notifications) if its MCP server emits any notifications.
- Provide feature report `0x20` (control) — required if the device implements Tier-2 chunking or supports request abortion.

A conforming MCP-HID host MUST:

- Recognise an MCP-HID device by enumerating its HID report descriptor and matching the MCP usage page top-level collection.
- Read Tier-1 (feature report `0x01`) and honour `descriptorCacheHash` for caching.
- Speak MCP over the Tier-3 reports with the framing of §5.2.

A conforming implementation MAY skip the secondary endpoint (§6.4) entirely; small devices will never need it.

## 10. Security considerations

Same threat model as `mcp-usb-class` §13: HID was never designed with multi-tenant security in mind, and on shared hosts a malicious MCP-HID device has the same exfiltration surface as any HID device. Devices needing finer-grained access control SHOULD implement application-layer authentication inside the MCP layer (a `session/authenticate` tool plus capability tokens).

One HID-specific risk: on Windows, vendor-defined HID usage pages are sometimes opened by arbitrary user-space processes without consent prompts. Devices that expose privileged tools through MCP-HID SHOULD assume any process can talk to them, and gate dangerous tools accordingly.

## Appendix A — Reserved values

| Resource | Value | Notes |
|---|---|---|
| MCP HID Usage Page | `0xFFA5` (draft) | Pending HID-WG allocation in the standard range. |
| Usage IDs | `0x01`–`0x08` | §4 |
| Report IDs | `0x01`, `0x02`, `0x03`, `0x10`, `0x11`, `0x12`, `0x20` | §5.1 |

## Appendix B — Open questions

- Should the MCP HID usage page request HID-WG allocation in the existing `Generic Desktop`-adjacent range, or under a brand-new page? Current draft argues for a brand-new page (`0x00C5` neighbourhood) to avoid namespace contention.
- Should the framing in §5.2 include a CRC, or is the HID-report integrity guarantee sufficient? Current draft: sufficient.
- Should `descriptorCacheHash` cover the entire MCP server fingerprint (including `serverInfo`) or just capabilities? Current draft: capabilities only, matching `mcp-usb-class` §6.4.
- Is the Report ID assignment in §5.1 the right pin? An alternative is to publish the IDs in Tier 1 and let devices choose freely. Pinning is the right call as long as MCP-HID is a single-purpose top-level collection; the moment we want to compose two MCP-HID collections in one report descriptor, we'd need to unpin.
