# Example: generic MCP-HID device

A walk-through of what an MCP-HID device looks like on the wire, independent of any specific silicon. The nRF5340 reference in [`nrf5340.md`](nrf5340.md) does the same exercise for a specific SoC.

The example device is the same hypothetical environmental sensor pack used in [`../../mcp-usb-class/examples/generic-device.md`](../../mcp-usb-class/examples/generic-device.md): one tool (`take_reading`), one resource (`live://sensors`), no prompts. The point of using the same device for both proposals is to make the two implementations directly comparable.

## Device-side: the HID report descriptor

The device is composite:

- **Interface 0**: standard HID (keyboard / gamepad / vendor — whatever the device already was).
- **Interface 1**: a *new* HID interface whose top-level collection is the MCP usage page.

A device that has no prior HID interface uses a single HID interface and adds the MCP collection there. There's nothing special about putting MCP on its own interface; it just keeps the report-ID space clean.

### Top-level collection

```
Usage Page (MCP, 0xFFA5)
Usage      (McpServer, 0x01)
Collection (Application)

  Usage (McpEnumeration, 0x02)
  Report ID (0x01)
  Report Size (8)
  Report Count (32)
  Feature (Cnst,Var,Abs)

  Usage (McpCapabilityIndex, 0x03)
  Report ID (0x02)
  Report Size (8)
  Report Count (256)
  Feature (Cnst,Var,Abs)

  Usage (McpRequest, 0x04)
  Report ID (0x10)
  Report Size (8)
  Report Count (256)
  Output (Data,Var,Abs)

  Usage (McpResponse, 0x05)
  Report ID (0x11)
  Report Size (8)
  Report Count (256)
  Input (Data,Var,Abs)

  Usage (McpNotification, 0x06)
  Report ID (0x12)
  Report Size (8)
  Report Count (256)
  Input (Data,Var,Abs)

  Usage (McpControl, 0x08)
  Report ID (0x20)
  Report Size (8)
  Report Count (4)
  Feature (Data,Var,Abs)

End Collection
```

256-byte request/response/notification reports give 252 bytes of JSON-RPC payload per frame after the 4-byte framing header (§5.2). Comfortable for almost everything the device will say. The capability index is a 256-byte feature report; the actual index for two items fits in ~100 bytes.

No `McpBulkEndpointPair` declared — this device is small enough to stay HID-only.

## Host-side: the discovery flow

A host that already knows this device (matched by VID/PID/serial + `descriptorCacheHash`) can short-circuit to step 4.

### 1. HID enumeration
Host enumerates HID devices (any platform: `hidapi`, `HidD_*` on Windows, `IOHID*` on macOS, `/dev/hidraw*` on Linux, `navigator.hid.getDevices()` in a browser). Finds a device whose report descriptor contains an Application Collection with Usage Page `0xFFA5` and Usage `0x01`.

### 2. Tier 1
Host issues `GET_REPORT(FEATURE, ReportID=0x01)`, reads the 32-byte enumeration record (`SPEC.md` §6.1). Extracts the capability bitmap, counts, and `descriptorCacheHash`.

### 3. Cache check
Host looks up `(VID, PID, serial, descriptorCacheHash)`. If present, jump to step 5.

### 4. Tier 2
Host issues `GET_REPORT(FEATURE, ReportID=0x02)`, receives the CBOR capability index. For each tool/resource/prompt, checks the per-item `h` against the cache; only fetches schemas for items not already known.

### 5. Initialize over HID reports
Host sends an MCP `initialize` request as a single-fragment frame on report ID `0x10`:

```
sequence = 0, fragments = 1, fragment_index = 0, payload = '{"jsonrpc":"2.0","id":1,"method":"initialize",...}'
```

Device replies on report ID `0x11` with the standard MCP `initialize` result, advertising the same capabilities the Tier-1 bitmap declared.

### 6. Fetch missing schemas
Host issues standard MCP `tools/list` / `resources/list` over the request channel as needed. Multi-fragment messages are handled per §5.2.

### 7. Notifications
Device pushes `notifications/resources/updated` on report ID `0x12`, framed identically.

## What the device firmware looks like (sketch)

Pseudocode for the HID side of the dispatcher (transport-agnostic; substitute your HID stack's report read/write):

```c
typedef struct {
  uint16_t seq;
  uint8_t  total_frags;   // count - 1
  uint8_t  frag_idx;
} __packed mcp_hid_hdr_t;

static uint16_t rx_seq = 0;
static size_t   rx_len = 0;
static uint8_t  rx_buf[256 * 1024];

void on_output_report_10(const uint8_t *report, size_t n) {
  const mcp_hid_hdr_t *h = (const mcp_hid_hdr_t *)report;
  const uint8_t *payload = report + sizeof *h;
  size_t plen = n - sizeof *h;

  if (h->frag_idx == 0) {                 // start of message
    rx_seq = h->seq;
    rx_len = 0;
  } else if (h->seq != rx_seq) {          // out-of-order sequence
    send_control_abort();                 // §8
    rx_len = 0;
    return;
  }

  memcpy(rx_buf + rx_len, payload, plen);
  rx_len += plen;

  if (h->frag_idx == h->total_frags) {    // last fragment
    json_t *req = json_parse_n(rx_buf, rx_len);
    json_t *res = mcp_dispatch(req);       // same dispatcher as any transport
    uint8_t *out; size_t out_len;
    json_serialize(res, &out, &out_len);
    send_framed_response_11(out, out_len); // chunks into report-sized frames
    json_free(req); json_free(res); free(out);
  }
}
```

`send_framed_response_11()` is the symmetric writer: it splits the message into 252-byte fragments and writes each as an input report on ID `0x11` with the right sequence and fragment index.

## What the wire looks like in flight

A short `tools/call` request fits in a single fragment. A larger response (a 4 KB resource read, say) ends up as ~16 input-report fragments at the device's polling rate. With a 1 ms HID polling interval, that's ~16 ms of wall time for the body, plus per-frame USB overhead.

If you need to push tens of KB regularly, declare the optional secondary endpoint (`SPEC.md` §6.4) — that turns the device into something structurally close to MID, with HID kept for discovery and control only.

## Host-side smoke test (Python + hidapi)

```python
import hid, struct, json

dev = hid.device()
dev.open(0x1915, 0x53A0)

# Tier 1
tier1 = bytes(dev.get_feature_report(0x01, 33))  # report id byte + 32 payload
print("Tier 1:", tier1.hex())

# Tier 2
tier2 = bytes(dev.get_feature_report(0x02, 257))
print("Tier 2 (cbor):", tier2[1:].hex())

# Send initialize as a single-fragment output report on ID 0x10
init = json.dumps({"jsonrpc":"2.0","id":1,"method":"initialize","params":{
    "protocolVersion":"2025-06-18","capabilities":{},
    "clientInfo":{"name":"smoke","version":"0"}}}).encode()
hdr = struct.pack("<HBB", 0, 0, 0)  # seq=0, total-1=0 (single), idx=0
report = bytes([0x10]) + hdr + init.ljust(252, b'\x00')
dev.write(report)

# Read response frames on ID 0x11; reassemble per §5.2
# (left as an exercise; see the device sketch above for the algorithm)
```

(On Windows, hidapi handles the WinHID quirks; on Linux you may need `udev` rules so `hidraw` is accessible without root.)

## Browser-side smoke test (WebHID)

```html
<button id="go">Probe MCP-HID device</button>
<pre id="out"></pre>
<script>
document.getElementById('go').onclick = async () => {
  const [dev] = await navigator.hid.requestDevice({
    filters: [{ usagePage: 0xffa5, usage: 0x01 }],
  });
  await dev.open();
  // Tier 1 — DataView returned by receiveFeatureReport
  const tier1 = await dev.receiveFeatureReport(0x01);
  document.getElementById('out').textContent =
    'Tier 1: ' + Array.from(new Uint8Array(tier1.buffer))
      .map(b => b.toString(16).padStart(2,'0')).join('');
};
</script>
```

This is the WebHID-first distribution path; a device that can be probed from a browser tab is much easier to demo than one that needs hidapi installed.

## What this example deliberately doesn't show

- The MCP message contents (standard MCP).
- The CBOR canonicalisation for the capability index hash (`mcp-usb-class` `SPEC.md` §6.4).
- The MS OS 2.0 dance — HID doesn't need it; Windows binds HID natively.
- Authentication (left to the application layer per `SPEC.md` §10).
