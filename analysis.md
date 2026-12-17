# DeskGo — analysis (2026-12-15)

Status: prepared from `mdFiles/DeskGo/deskgo.md` + `extracts.md`, and the
Sunshine/Moonlight setup verified on rubait's own PC/phone 2026-12-13/15.
Written into `mdFiles/DeskGo/analysis.md` 2026-12-17 at rubait's direction.

## Verdict

**Conditional.** The modular / repairable / open-hardware concept and the
phased de-risking survive review. The streaming claim and the software plan
do not — yet. DeskGo's differentiator was never streaming; it is the
hardware around a solved streaming stack.

## Why — specific failure modes

1. **"Near-zero latency" is unmeasured and, as stated, false.**
   Measured/estimated on rubait's own LAN setup (PC on Wi-Fi, HD 530 H.264
   encode, phone decode, 60 fps): ~30–60 ms added over sitting at the PC,
   best case ~20 ms; frame interval alone is 16.7 ms at 60 fps. Network is
   the small part (roughly 2–10 ms on LAN); capture + encode + decode +
   display dominate. No network tweak removes those stages. Competitive
   play is not a claim this architecture can make; casual/single-player
   and desktop use are.
2. **Software layer is unspecified.** Capture, encode, protocol, input
   forwarding, pairing/security are all undefined in the doc. Building
   them from scratch means reinventing Sunshine/Moonlight, badly, for
   years, and maintaining it forever.
3. **AV1 host-encode mismatch.** Client decode is specified (RK3588S),
   host encode is not. Rubait's HD 530 encodes H.264 only (HEVC encode
   verified failing). The doc assumes a host that may not exist in the
   target user's house; codec choice must degrade to what the host has.
4. **No numbers.** No BOM, no price beyond `$ / $$ / $$$`, no weight,
   battery life, or network requirements. Tiers defined by refresh rate
   alone (75 / 120 / 240 Hz+) don't define a product: at 240 Hz the
   encode/decode/display budget, not the panel, is the binding constraint.

## Established alternative and tradeoffs

**Adopt Sunshine (host) + Moonlight-protocol client; build only the
hardware.** Already proven on rubait's hardware: H.264 LAN streaming to
the phone as thin client, certificate pairing, input forwarding.

- Gain: years of protocol/encode/input work, maintained upstream; DeskGo
  effort goes entirely into the actual differentiator (modular,
  repairable, transparent-BOM hardware).
- Cost: DeskGo inherits Sunshine/Moonlight's latency floor and codec
  limits; any "better than Moonlight" claim then needs measurements
  against it, not assertions.
- Rejected: custom protocol (reinvention, maintenance owned forever);
  WebRTC/GStreamer custom stack (same problem, more moving parts) unless
  a specific requirement Sunshine fails is demonstrated first.

## Phase 1 measurement plan — zero new hardware

The doc's Phase 1 (software prototype) can run today: PC = host, phone =
thin client, exactly the setup already working. This replaces the
~$130-board blocker for the *software/latency* questions; the board is
only needed for hardware questions.

1. Enable Moonlight's performance-stats overlay; record network RTT and
   decode time during a stream at 720p60 and 1080p60, H.264 forced.
2. Repeat with the phone close to the router on 5 GHz, Tailscale paused
   at home so the path stays direct LAN (already verified direct:
   `192.168.1.197` active, 2026-12-15).
3. Log per-stage numbers into a latency budget table (capture / encode /
   network / decode / display) — estimates labelled as estimates until a
   stage is actually measured.
4. Write the honest claim from the table (e.g. "X ms added on LAN,
   casual-grade") and delete "near-zero" everywhere it appears.

Pass/fail for reviving DeskGo as more than a portfolio anchor: a measured
budget, the build-vs-adopt decision recorded (adopt, above), and a real
BOM for the 75 Hz tier. Without those three, it stays parked — correctly.

## What would change the verdict

- Measured LAN latency materially below the ~20 ms best-case estimate on
  existing hardware (would reopen the competitive claim).
- A demonstrated requirement Sunshine/Moonlight cannot meet (would reopen
  the custom-software question — with maintenance ownership stated).
- A costed BOM showing the modular hardware lands near commodity
  thin-client prices (would move it from portfolio anchor to product).
