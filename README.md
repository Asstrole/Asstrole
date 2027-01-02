<div align="center">

<img src="docs/aporia-atelier-pill.svg" width="308" alt="Aporia Atelier">
<br>
<img src="docs/aporia-atelier-orb.svg" width="148" alt="Aporia Atelier Emblem (Beta)">
<br>
<img src="docs/release-date-badge.svg" height="26" alt="Public Beta · Zotero 7–11 &amp; Obsidian">

<h1>Aporia Atelier · Scholarly Research Suite</h1>

<p><strong>Local-First, Verbatim-Grounded Research Infrastructure for Obsidian &amp; Zotero 7–11</strong><br>
<sub>18 Open-Source Repositories · Zero Cloud Lock-In · Shared Pure-JS Cores · Offline-First Architecture</sub></p>

<p><sub><strong>Jump to:</strong> <a href="SCHEMA.md">Open Schema (SCHEMA.md)</a> · <a href="#the-l0--l5-research-pipeline">L0–L5 Pipeline</a> · <a href="#choose-your-starting-path">Starting Paths</a> · <a href="#core-design-commitments">Design Commitments</a> · <a href="#testing-transparency--academic-citation-apa-7th--bibtex">Testing &amp; Cite (APA 7)</a></sub></p>

</div>

<!-- AA_BETA_CALLOUTS_START -->
<table>
  <tr>
    <td width="86" align="center" valign="middle"><img src="docs/bento-beta-alert.svg" width="72" alt="Beta Alert"></td>
    <td valign="middle"><strong>ALERT:</strong> This software is in <strong>Public Beta</strong>. Core workflows are feature-complete and heavily tested, though rough edges may remain: back up your vault and Zotero library first, and press <code>F4</code> (<strong>Organon Suite Doctor</strong>) or use the built-in reporting tools to file PII-scrubbed feedback effortlessly.</td>
  </tr>
  <tr>
    <td width="86" align="center" valign="middle"><img src="docs/bento-suite-install.svg" width="72" alt="Suite Quick Install"></td>
    <td valign="middle"><strong>NOTE:</strong> Bootstrap <strong>Vault Fleet Sync</strong> or <strong>Taxonomy Triage</strong> via <strong>BRAT</strong> (or a GitHub Release <code>.xpi</code> / <code>.zip</code>), then copy companion BRAT slugs in 1 click (or download Zotero <code>.xpi</code> releases) from <strong>Vault Fleet Sync</strong> or <strong>Taxonomy Triage&#39;s Command Center (Cockpit Tab)</strong>. Suggestions and feedback are encouraged for future updates.</td>
  </tr>
</table>
<!-- AA_BETA_CALLOUTS_END -->

![Aporia Atelier Scholarly Research Suite](docs/suite-social-preview.png)

**Aporia Atelier** is an integrated, modular open-source suite spanning the full academic research lifecycle, from library ingestion and APA 7 hygiene (`L0`) through semantic reading, qualitative CAQDAS coding, verbatim AI first-pass triage, cross-corpus epistemic synthesis, manuscript compilation, citation provenance auditing, and multi-model MCP automation (`L5`). Every plugin works **completely standalone** and composes seamlessly when installed together.

---

## The `L0 → L5` Research Pipeline

| Stage | Plugin | Platform | Role in the Pipeline |
| :---: | :--- | :--- | :--- |
| **L0** | **[Zotero Desk](https://github.com/Asstrole/obsidian-taxonomy-zotero-sync)** (`v1.18.16`) | Obsidian (Desktop &amp; Mobile) | 5-tab Zotero 7–11 library browser (`Library`, `Search & Loupe`, `Dual-PDF`, `E-Ink`, `Migration`, `[‹] [›] [◧]` Inspector rail + `Literature Discovery` section, `28px` Slim Right-Sidebar Rack, `[Open ... \| ⧉]` pop-out parity), unified 3-tab `Library Sentinel` (`OpenAlex & Snowballing` \| `Citation & Bibliography Chaser` \| `Library Hygiene`), Whole-File `.pdf`/`.md` Harvester (`📚 Harvest Refs`), 3-Mode Zotero/Vault Broadcast Import + 2-Way Trash Undo, in-tab PDF Reader, Visual Template Studio & always-on 2-way local auto-sync. |
| **L0** | **[Library Sentinel](https://github.com/Asstrole/zotero-library-sentinel)** (`v1.3.15`) | Zotero 7–11 | Unified 3-tab `Literature Discovery & Hygiene` cockpit (`OpenAlex & Snowballing` \| `Citation & Bibliography Chaser` \| 7-Channel `Library Hygiene`), `36px` Left-Folding Mode Drawers, Whole-File PDF / Zotero Note / `.md` Harvester (PDF Reader `📚 Harvest Refs` + `🧭 Discover`/`🔎 Chase` bars), 3-Mode Multi-Collection Broadcast Import + 2-Way Trash Undo, APA 7 linter, duplicate & tag-collision merger, PDF filename normalizer & preprint upgrader. |
| **L1** | **[Taxonomy Note-Taker](https://github.com/Asstrole/obsidian-taxonomy-notetaker)** (`v1.16.13`) · **[Zotero](https://github.com/Asstrole/zotero-taxonomy-notetaker)** (`v1.16.12`) | Obsidian &amp; Zotero 7–11 | Keyboard-first 9-slot semantic palette (`Alt+1..9`), `#subcode` chips, Nested Tag Tree, `[Ⓐ]` Orb suite launcher, surgical sync zones, CIE76 Lab normalizer & live WCAG 2.1 Auditor. |
| **L1.5** | **[Qualitative Studio](https://github.com/Asstrole/obsidian-qualitative-studio)** (`v1.3.13`) · **[Zotero](https://github.com/Asstrole/zotero-qualitative-studio)** (`v1.0.8`) | Obsidian &amp; Zotero 7–11 | 6-tab CAQDAS workbench with hierarchical codebooks, playable audio/video waveform coding, saturation/co-occurrence grids, Empirical × Literature Triangulation, IRB Shield, `L1.5` Share Cart staging & REFI-QDA `.qdpx` / `.qdc` codebook exchange. |
| **L2** | **[Taxonomy Triage](https://github.com/Asstrole/obsidian-taxonomy-triage)** (`v1.33.13`) · **[Zotero](https://github.com/Asstrole/zotero-taxonomy-triage)** (`v1.32.13`) | Obsidian &amp; Zotero 7–11 | Verbatim-grounded multi-modality AI & `$0.00` deterministic offline 9-slot triage, 8-Lamp `Research Radar`, pure-vector Visual Books, 350k NotebookLM compiler, FSRS Anki `.apkg`, Local Write Bridge & **8-Tab Aporia Atelier Command Center + Global Package & Share Console** (`📜 Study Chronicle` + 6-folder `.qdc` Share Kits `/06_Study_Chronicle/`). |
| **L3** | **[Taxonomy Constellation](https://github.com/Asstrole/obsidian-taxonomy-constellation)** (`v1.12.14`) · **[Zotero](https://github.com/Asstrole/zotero-taxonomy-constellation)** (`v1.6.13`) | Obsidian &amp; Zotero 7–11 | Offline cross-corpus synthesis & **5-Lens Interactive Synthesis Matrix** (Obsidian `.base` & native Zotero Desktop window with 2-way `#tier/*`, `#prisma/*`, `#stance/*` tag parity), Louvain clusters, Swanson A-B-C structural-hole bridges, Toulmin stance maps, 7-metric Reviewer #2, `L3` Share Cart staging & 5-Zone Panoramic Murals. |
| **L3.5** | **[Evidence Loom](https://github.com/Asstrole/obsidian-evidence-loom)** (`v1.4.13`) · **[Zotero](https://github.com/Asstrole/zotero-evidence-loom)** (`v1.0.8`) | Obsidian &amp; Zotero 7–11 | Zero-CLI manuscript outliner, live epistemic density meters (`N_eff`), Layer 4 Pre-Submission Gate, R&R Rebuttal Studio, `L3.5` Share Cart staging & pure-JS `.docx`/`.tex`/`.qmd`/`.typ`/`.bib`/`.md` compiler. |
| **L4** | **[Citation Provenance](https://github.com/Asstrole/obsidian-citation-provenance)** (`v1.7.13`) · **[Zotero](https://github.com/Asstrole/zotero-citation-provenance)** (`v1.1.13`) | Obsidian &amp; Zotero 7–11 | Verbatim quote auditing, interactive `8-Lamp` Obsidian & `6-Lamp` Zotero Avionics Annunciators, APA 7 §8.6 secondary citation handling, printed-page offset inference, `.docx`/`.odt` `CSL_CITATION` audits, ambient CM6 gutter, `L4` Share Cart staging & Retraction Watch checks. |
| **L5** | **[Atelier Organon](https://github.com/Asstrole/obsidian-atelier-organon)** (`v1.0.13`) · **[Zotero](https://github.com/Asstrole/zotero-atelier-organon)** (`v1.1.12`) | Obsidian &amp; Zotero 7–11 | Multi-model AI workbench, `.ao-cmd-bezel` & `gift` Share Kit, Fast/Frontier/2-Phase router, Desktop CLI agent bridge, Visual Blueprint Studio (`ao-blueprint-pack-v1`), **`F4` Organon Suite Doctor** (`41`-module in-suite Component Picker) & atomic cross-session 2-Mode Atelier Cart (`160+`/`110+` Privacy Veil, `⚠️ Unredacted` guard, batch `$0.00` Smart Black-out, zoomable redaction & Colleague Share Kit). |
| **Fleet** | **[Vault Fleet Sync](https://github.com/Asstrole/obsidian-vault-fleet-sync)** (`v2.0.13`) | Obsidian Desktop | Multi-vault sync matrix for plugins, settings, hotkeys, themes, snippets, per-vault Study Chronicle isolation & AES-256-GCM Secret Relay credentials. |
| **MCP** | **[Aporia Atelier MCP](https://github.com/Asstrole/aporia-atelier-mcp)** (`v1.2.1`) | Python 3.10+ (Zero Deps) | Local Model Context Protocol server (`35` tools · `8` resources · `6` prompts) exposing your Zotero + Obsidian suite, Pipeline Cohesion, and `L0 → L5` Study Chronicle safely to MCP clients. |
| **AGY** | **[Context Cockpit](https://github.com/Asstrole/context-cockpit)** (`v0.1.5`) | Google Antigravity (MCP App + Hook) | Live Side-Pane & Global context-window gauge, auto-compaction sawtooth trajectory, `<10ms` zero-token `PreInvocation` threshold alerts, Left-Sidebar custom name & `📌 Pinned` chat sync, and `$0`-token On-the-Fly Context & Experience Hand-Off Prompt Studio. |

---

## Choose Your Starting Path

- **Zotero-Only Researcher:** Install `zotero-library-sentinel` (`L0`), `zotero-taxonomy-notetaker` (`L1`), `zotero-qualitative-studio` (`L1.5`), `zotero-taxonomy-triage` (`L2`), `zotero-taxonomy-constellation` (`L3`), `zotero-evidence-loom` (`L3.5`), `zotero-citation-provenance` (`L4`), and `zotero-atelier-organon` (`L5`), with zero Obsidian required.
- **Obsidian-Only Researcher:** Install `obsidian-taxonomy-notetaker` (`L1`), `obsidian-qualitative-studio` (`L1.5`), `obsidian-taxonomy-triage` (`L2`), `obsidian-taxonomy-constellation` (`L3`), `obsidian-evidence-loom` (`L3.5`), `obsidian-citation-provenance` (`L4`), and `obsidian-atelier-organon` (`L5`), with zero Zotero required.
- **Standalone Zotero ↔ Agent ↔ NotebookLM Researcher (`Zero Obsidian Required`):** Run `uvx aporia-atelier-mcp --install-antigravity-plugin --mode zotero-only` and load the bundled Manifest V3 `notebooklm.google.com` Firefox/Chromium extension (`browser-extension/`) to compile 350k-word `[p. X | @citekey]` packets and save verified syntheses straight back into Zotero 7–11.
- **Full Hybrid Zotero + Obsidian Researcher:** Pair **Zotero Desk** (`L0`) with **any** Aporia Zotero 7–11 add-on (`L0` Sentinel, `L1` Note-Taker, `L2` Triage, etc.) for zero-API-key local 2-way auto-sync over `localhost:23119`, calm single-Orb left-ribbon quick-launching, and user-customizable plain-English YAML properties ([SCHEMA.md](SCHEMA.md)).
- **Try Everything Free (`$0.00` Offline Demos):** Every major plugin ships with a built-in one-click offline demo (Interactive PDF Sandbox, Sample Hygiene Audit, Playable 24s Audio Interview, 60-Second Live Playground, 8-Paper Constellation Corpus, Evidence Loom Demo, Citation Provenance Demo, and Organon Offline Demo).

---

## Core Design Commitments

- **Verbatim-Grounded Epistemology:** Every AI highlight, synthesis edge, Visual Book card, and manuscript citation traces directly back to exact PDF coordinates or verbatim Markdown offsets.
- **Local-First &amp; Zero Telemetry:** All offline synthesis, linting, SQLite Anki `.apkg`, REFI-QDA `.qdpx`, `.docx`/`.tex`/`.qmd`/`.typ` compilation, `.docx`/`.odt` provenance auditing, and vector rendering execute locally with zero third-party cloud lock-in.
- **IRB, Study Chronicle &amp; Privacy Guardrails:** Automatic `_IRB_Key_Local_Only` / `pseudonyms.json` fail-closed firewalls across all `18` repositories, per-vault `📜 Study Chronicle (L0 → L5)` isolation in **Vault Fleet Sync**, 6-folder Colleague Share Kits (`/01_Codebook/*.qdc`, `/06_Study_Chronicle/` &amp; `Stage_Slices/`), Avionics Hardware Annunciators (`6-Lamp` Sentinel, `4-Lamp` Inspector, `8-Lamp` Radar &amp; Provenance), **19 Dark/Light Multi-Tab Visual Studio Guides**, and **`F4` Organon Suite Doctor + Capture Cart 2.0** (`160+`/`110+`-selector Privacy Blur Veil, `⚠️ Unredacted` warning badge, batch `$0.00` local `✨ Smart Black-out`, reactive cross-window sync &amp; zoomable redaction) prevent accidental leaks into Share Kits, NotebookLM packets, bug reports, or AI prompts.
- **Byte-Identical Shared Pure-JS Cores:** 17 shared pure-JS cores (`triage-core.js`, `command-center-core.js`, `constellation-core.js`, `provenance-core.js`, `sentinel-core.js`, `notetaker-core.js`, `qda-core.js`, `transcript-core.js`, `qdpx-core.js`, `loom-core.js`, `visual-book-core.js`, `tag-tree-core.js`, `template-core.js`, `organon-core.js`, `blueprint-core.js`, `irb-shield-core.js`, `pipeline-guide-core.js`) + 3 shared cross-app Pipeline UI/CSS files (`pipeline-guide-ui.js`, `pipeline-guide-zotero.js`, `pipeline-guide-zotero.css`) = 20 byte-identical modules guaranteeing exact parity across Obsidian and Zotero.

---

## Testing Transparency & Academic Citation (APA 7th & BibTeX)

- **Deterministic Core vs. Optional AI Boundary:** All library indexing, 9-slot coding, REFI-QDA `.qdpx` round-trips, graph math, `.docx`/`.tex`/`.qmd`/`.typ` compilation, quote-to-PDF provenance matching, and `_IRB_Key_Local_Only` scrubbing execute in deterministic local code. Where optional BYOK or local Ollama models are invoked, model outputs are treated as untrusted proposals checked against deterministic text-layer matching or human diff-before-apply review.
- **Inspectable Repository Tests & Public Beta Scope:** Every repository documents its runnable offline test suite (`967` automated unit and regression assertions across the 18 repositories, run on GitHub Actions CI with `0` live LLM or external network calls), cross-suite integration checks, and candid Public Beta scope limits inside its root `TESTING.md` file alongside `CITATION.cff`, `CONTRIBUTING.md`, and `SECURITY.md`.

**APA 7th Edition (§10.10 Computer Software: Suite Citation):**
> Aporia Atelier. (2026). *Aporia Atelier scholarly research suite* (Public Beta) [Computer software]. https://aporiaatelier.org

**BibTeX:**
```bibtex
@software{aporia_atelier_suite_2026,
  author  = {{Aporia Atelier}},
  title   = {Aporia Atelier Scholarly Research Suite},
  version = {2026.12-beta},
  year    = {2026},
  url     = {https://aporiaatelier.org},
  license = {MIT}
}
```

**Sample Methods-Section Transparency Note (adapt as needed):**
> Literature organization and quote-to-source verification were conducted locally using the *Aporia Atelier* suite (Aporia Atelier, 2026). Direct quotations and printed page locators were matched deterministically against local source PDFs prior to manuscript compilation. *(If optional LLM triage or synthesis was used, specify the model/provider and note that unverified model outputs were discarded by deterministic text-layer matching and reviewed by the researcher; if offline mode was used, note that zero external LLM or cloud requests were executed.)*
