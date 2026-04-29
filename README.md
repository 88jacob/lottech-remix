# LotTech Remix — Four Aesthetic Directions

Four full-page redesigns of [lottech.com](https://lottech.com), each making a different aesthetic argument for the same product (voice AI for service-and-parts dispatch).

**Live:** https://88jacob.github.io/lottech-remix/

## The four directions

| | Codename | Aesthetic | Sells to |
|---|---|---|---|
| **V1** | Dispatch | Industrial brutalist · CRT scan-lines · oxblood + signal red + amber · "dispatch terminal" framing | Service managers who want loud |
| **V2** | Machine | Polished modern · Bricolage Grotesque · magnetic cursor · chrome gradients · three.js wireframe hero | A CFO at a forklift dealer |
| **V3** | Editorial | B2B SaaS that thinks it's The New Yorker · Fraunces serif · drop-cap essay · "By the Numbers" spread | Buyers who respond to prestige |
| **V4** | System | Tech-minimal · Inter + JetBrains Mono · live console with after-hours call transcript writing into a DMS payload pane | Operators who skip the show |

## Files

```
.
├── index.html              # chooser page (4 tiles)
├── v1-dispatch/index.html
├── v2-machine/index.html
├── v3-editorial/index.html
└── v4-system/index.html
```

Each variant is a single self-contained HTML file. No build step, no framework, no dependencies. Google Fonts CDN for typography; everything else is inline.

## Run locally

```bash
open index.html
```

Or serve over HTTP if you want font caching to behave:

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

## Tooling

Built with the [frontend-design plugin](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design) for Claude Code.
