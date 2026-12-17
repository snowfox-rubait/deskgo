# DeskGo

Modular, repairable, open-source thin-client hardware (brand: OpenPort).
A desktop PC does all computation; a portable ARM device hardware-decodes
video/audio and forwards keyboard/mouse/touchpad input back.

Status: concept phase, halted at Phase 1 (software prototype on existing
hardware). See `analysis.md` for the current review and measurement plan.

## Contents

- `deskgo.md` — concept doc: presentation script ("Bring Your Desktop
  Anywhere") plus project summary. Three tiers (75Hz general / 120Hz
  mid-range gaming / 240Hz+ high-end), Framework-inspired modularity,
  transparent BOM. Roadmap: Phase 1 software prototype on existing
  HP EliteDesk, Phase 2 Orange Pi 5 (RK3588S, hardware AV1 decode),
  Phase 3 full hardware (eDP panel, battery + BMS, modules),
  Phase 4 open-source release / crowdfunding.
- `extracts.md` — DeskGo sections extracted from companion Obsidian Vault
  files (`01_Profile.md`, `rubait-context.md`, `02_Business_Plans.md`,
  `03_Roadmap.md`), with source line references. Originals remain in the vault.
- `analysis.md` — analysis/deep-review (2026-12-15): conditional verdict,
  adopt Sunshine/Moonlight and build only the hardware, zero-new-hardware
  Phase 1 latency-measurement plan on existing PC + phone.

## Provenance

Consolidated 2026-12-15/17 from rubait's Obsidian Vault
(`mdFiles/DeskGo/`): concept doc moved there, companion sections extracted,
analysis written 2026-12-17. This repo is private while the concept is
parked; the long-term intent is an open-source release.

## Status

Concept phase, halted at Phase 1 (software prototype on existing hardware).
No ARM dev board yet, no latency measurements claimed — see
[analysis.md](analysis.md) for the conditional verdict and the Phase 1
measurement plan. Streaming layer: adopt Sunshine/Moonlight, build only
the hardware.

## License

MIT — see [LICENSE](LICENSE).
