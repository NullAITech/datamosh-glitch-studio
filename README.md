<div align="center">

# Datamosh Glitch Studio

Zero-egress datamosh synthesizer, pixel sorter, JPEG byte-bender, 8-bitplane slicer, and motion-vector lab with a local web workstation, CLI, and Model Context Protocol server.

[![Version](https://img.shields.io/badge/version-2.6.0-informational?style=flat-square)](package.json)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/python-%3E%3D3.9-blue?style=flat-square)](pyproject.toml)
[![MCP Tools](https://img.shields.io/badge/mcp-10_tools-lightgrey?style=flat-square)](src/datamosh_glitch_studio/mcp_server.py)

<p>
  <img src="assets/hero-banner.svg" alt="Datamosh Glitch Studio banner" width="100%" />
</p>

</div>

| Version | Endpoint | MCP Tools | Runtime Deps |
| :--- | :--- | :--- | :--- |
| `2.6.0` | `http://127.0.0.1:8081` | 10 (`datamosh_*`) | 0 external Python packages |

## 30-Second Quickstart

```bash
git clone https://github.com/NullAITech/datamosh-glitch-studio.git
cd datamosh-glitch-studio
python3 server.py --port 8081
# Verify health:
curl -s http://127.0.0.1:8081/health
```

Then open `http://127.0.0.1:8081` in a browser. The web workstation (`public/index.html` + `public/datamosh-engine.js`) uses an HTML5 2D Canvas engine styled with a Google Material 3 influenced theme (Editorial Ivory Light + Obsidian Gold Dark), with PNG, WebP, 30fps WebM (`MediaRecorder`), and JSON preset export.

```mermaid
flowchart LR
    Browser["Browser :8081"] --> UI["ui_server.py\nloopback + CORS + 1 MiB cap"]
    CLI["CLI: datamosh / datamosh-glitch-studio / TUI"] --> Engine["Engines: glitch_core, bitplane_glitch,\nmotion_vector_engine, presets, frame_io"]
    MCP["MCP stdio server: datamosh mcp"] --> Engine
    UI --> Engine
    Engine --> Canvas["Canvas workstation\npublic/datamosh-engine.js"]
```

## What It Does

Datamosh Glitch Studio combines a zero-dependency pure-Python backend (`src/datamosh_glitch_studio/`) with a matching client-side HTML5 2D Canvas engine (`public/datamosh-engine.js` + `public/index.html`):

- **Luminance Pixel Sorting**: Row/column threshold-gated pixel sorting by Rec.601 luminance.
- **Header-Safe JPEG Byte-Bending**: Locates the Start-of-Scan (`0xFF 0xDA`) marker and EOI (`0xFF 0xD9`) guard to mutate entropy scan bytes without corrupting container headers.
- **True 8-Bitplane Slicing & Mosaic (`bitplane_glitch.py`)**: Per-channel (`all`, `r`, `g`, `b`, `luminance`) bitmasking and bit inversion across Bits `0..7` plus XSS-escaped 8-panel SVG activity mosaics.
- **Sierpinski Spatial XOR Fractals**: Coordinate boolean interference (`xor`, `and`, `or`, `xor_and`) blended onto pixel buffers.
- **Macroblock Motion Vectors & Liquid Melt (`motion_vector_engine.py`)**: Block-matching SAD optical-flow estimation, live canvas vector overlay, ASCII/SVG vector maps, and multi-step liquid-melt P-frame compounding.
- **Local Exports**: PNG, WebP, 30fps WebM video loop (`MediaRecorder`), and schema-checked JSON Preset export/import, plus Before/After Split Scrubber and Editorial Ivory Light + Obsidian Gold Dark dual theme.

## How It Works

- **Loopback Server (`src/datamosh_glitch_studio/ui_server.py`)**: Strict loopback `Host` allowlist (`403` JSON on DNS-rebinding), exact-port CORS (`:8081` and `:3000` only), 4 security headers (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, loopback `CSP`), `HEAD` support, `realpath`/`commonpath` traversal protection (`403` JSON), `1 MiB` `POST` cap (`413` JSON), and bounded dimensions (`16..2048` px, `MAX_PIXELS = 2048 * 2048`).
- **Zero External Egress**: Zero Google Fonts, zero analytics, zero cloud APIs. Runs on `127.0.0.1:8081` and statically on Netlify with local fallbacks (`netlify.toml`).

## CLI & API

| Area | Command / Route | Purpose |
| :--- | :--- | :--- |
| CLI | `datamosh-glitch-studio --version` | Print `2.6.0` and exit |
| CLI | `datamosh-glitch-studio --status --json` | Status + portable JSON telemetry |
| CLI | `datamosh-glitch-studio diagnostics --json` | System diagnostics as JSON |
| CLI | `datamosh mosh -p cyberpunk_vcr --width 480 --height 320 --seed 42 -o /tmp/glitched.bmp` | Render glitched BMP from test card or BMP/PPM input |
| CLI | `datamosh presets --json` | List glitch presets |
| CLI | `datamosh corrupt <file> -o <out> --rate 0.002 --header-skip 64` | Byte-stream corruption with header protection |
| CLI | `datamosh bitplane --keep-bits 7,6,5 --invert-bits 7 --mosaic /tmp/mosaic.svg -o /tmp/bitplane.bmp` | Bitplane isolate/invert + 8-panel SVG mosaic |
| CLI | `datamosh motion --width 160 --height 120 --block-size 16 --svg /tmp/flow.svg --json` | Macroblock optical flow + ASCII/SVG maps |
| CLI | `datamosh melt --steps 8 --acc 1.2 -o /tmp/melt.html` | Liquid-melt sequence HTML player |
| CLI | `datamosh xor --formula xor --scale 1.0 --blend 0.5 -o /tmp/xor.bmp` | Sierpinski XOR texture frame |
| CLI | `datamosh-glitch-studio-tui --once` / `--json` | Unicode U+2800 Braille optical-flow TUI |
| CLI | `datamosh mcp` | JSON-RPC 2.0 Model Context Protocol stdio server (10 tools) |
| CLI | `datamosh serve --port 8081` / `node bin/datamosh.js web` | Start web UI on `127.0.0.1:8081` |
| API | `GET` / `HEAD` `/health`, `/api/health` | Status, version, uptime, UTC timestamp |
| API | `GET` `/api/presets` | List registered glitch presets |
| API | `GET` `/api/diagnostics` | Runtime, platform, preset counts |
| API | `GET` `/api/bitplane-mosaic` | 8-bitplane SVG mosaic (`channel` allowlist-checked) |
| API | `POST` `/api/mosh` | Preset glitch on Base64 BMP/PPM or color bars |
| API | `POST` `/api/sequence` | Multi-frame Base64 BMP sequence (`1..60` frames) |
| API | `POST` `/api/corrupt` | Header-safe Base64 byte-stream corruption |
| API | `POST` `/api/motion-estimate` | Optical flow (`4 <= block_size <= 128`), ASCII grid, SVG map |
| API | `POST` `/api/liquid-melt` | Multi-step liquid-melt frame array |
| API | `POST` `/api/bitplane-slice` | 8-bitplane slicing and bit inversion |
| API | `POST` `/api/sierpinski-xor` | Coordinate boolean (`xor`, `and`, `or`, `xor_and`) textures |

Registered MCP tools (10): `datamosh_apply`, `datamosh_generate_sequence`, `datamosh_presets`, `datamosh_corrupt_bytes`, `datamosh_motion_estimate`, `datamosh_liquid_melt`, `datamosh_bitplane_slice`, `datamosh_sierpinski_xor`, `datamosh_bitplane_mosaic`, `datamosh_diagnostics`.

<details>
<summary>Repository tree</summary>

```
.
├── assets/hero-banner.svg
├── bin/
│   ├── datamosh-glitch-studio
│   ├── datamosh-glitch-studio-tui
│   └── datamosh.js
├── public/
│   ├── index.html
│   └── datamosh-engine.js
├── server.py                  # launcher, default --port 8081
├── src/datamosh_glitch_studio/
│   ├── bitplane_glitch.py
│   ├── cli.py
│   ├── frame_io.py
│   ├── glitch_core.py
│   ├── mcp_server.py          # 10 datamosh_* stdio tools
│   ├── motion_vector_engine.py
│   ├── presets.py
│   └── ui_server.py           # :8081 REST + static
├── tests/
└── electron/main.cjs
```

</details>

## Testing & Verification

```bash
PYTHONPATH=src pytest -q
PYTHONPATH=src python3 -m datamosh_glitch_studio.cli test
node --test tests/test_frontend_engine.mjs
```

## Support

Datamosh Glitch Studio is 100% free and open-access software with zero paywalls.

- [Buy Us a Coffee (Stripe)](https://buy.stripe.com/3cIfZg27PdKo2D64Ocfw40X)
- Solana Tip: `GG2eQbVh8ut1BK6j1A2tz7pSySdLpD38BgyEhGcxdXoK`
- Zoth Studio route: [https://zoth.tech/tools/datamosh-glitch-studio](https://zoth.tech/tools/datamosh-glitch-studio)

## License

MIT License. Engineered by Neal Frazier Tech ([@1nc0gn30](https://github.com/1nc0gn30)) • [NullAI Platform](https://nullai.tech).
