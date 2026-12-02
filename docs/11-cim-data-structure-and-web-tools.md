# CIM Data Structure and Web Tools Exploration

## Common Information Model (CIM) — NLS / nonlineari Implementation

The CIM referenced in this research is the proprietary conceptual and software framework developed within NLS Records / nonlineari practice. It is distinct from the IEC/DMTF Common Information Model used in power systems management.

### Dedicated Repository

- **https://github.com/nonlineari/cim**
- Title: CIM — Conversation Entity Archive (NLS Records)
- Version: 1.0.6 (as of documentation)
- License model: Layered (MIT for code, CIM v1.0 for architecture/tutorials, WTFPL for experiments, OFL/URW for fonts)

### Observed Data Structure

The CIM archive is primarily **directory- and code-driven** rather than a single formal schema file (no central JSON/YAML schema is evident in the root documentation). Layers include:

1. **Sources** — Raw PDFs (RAND materials) and OCR-parsed text/images.
2. **Code** — Java RAND BlockCode pipeline (modular 14-block system) and Processing sketches.
3. **Systems** — RAND System A (Neat Stacking) and System B (Cloud Collision); NLS STEM components (YOLODarket, OSINT Agent).
4. **Manifests** — Conversation Entity metadata and licensing scopes in `07_conversation_entity/`.
5. **Presentation** — NLS Visualist reference hub (`06_nls_refs/nls-video-monitor/`) and tutorials.

**RAND BlockCode** wires System A → System B → NLS YOLODarket STEM → NLS OSINT Agent STEM as a modular pipeline. Blocks include pixel_stack, lsystem_stack, audio_in, fft_collision, yolo_darket, osint_agent, nls_visualist_bridge, etc.

This supports layered multimedia associations and sequencers, consistent with the broader CIM description in NLS practice (layered associations for visual music, performance, and related media).

### Catalogue Presence on iama.cc

Catalogue entries explicitly titled or attributed to Common Information Model / Common Information Mødel appear (2017–2019), describing loosely linked approaches to patterns, visual society, and experimental problems. These function as public manifestations of the conceptual model.

## Web Tools: iama.cc Architecture

**Public site:** https://iama.cc/

**Source repository:** https://github.com/nonlineari/nonlineari.github.io (static site generator)

### Key Characteristics

- Built with Node.js alone (`node build.js` from content/ and data/ folders).
- Modular content structure: catalogue/, artists/, journal/, shop/, assets/, data/, scripts/.
- Text-browser support via `/text/` and `all.txt` dump; auto-switch via `assets/js/text-browser.js`.
- Protocol lab elements (ML-KEM, Noise XX, X3DH, MIDI/NLS channels).
- MAGMA neuro-linguistic visual interpreter referenced in catalogue drops.
- Related tools: nls-sound-portal (Web Audio + MIDI injector), section9 / NLSAR interfaces.

### Retrieval and Publishing Model

Content is source-driven under `content/` and structured data under `data/` and `catalogue/`. The build process generates the static site. This aligns with a publishing-as-agency model in which works (music, visual, text) are organised for retrieval by researchers and end users, with clear separation between editable source and published output.

## Implications for the Research Domain

- CIM provides a concrete, open (MIT-licensed code) implementation of layered multimedia structure that can be extended for visual music, independent film, and documentary materials.
- iama.cc demonstrates a lightweight, text-and-catalogue-first web presence that prioritises retrieval (including terminal access) over heavy client-side frameworks.
- Together they support the goal of an Asia-centred, artist-led system in which works carry structured associations for licensing, extension, and research reuse.

## Next Steps (Suggested)

- Extract and document any explicit entity schemas or manifest formats from the `cim` repository's `07_conversation_entity/` folder.
- Map catalogue entries on iama.cc to CIM layer associations where possible.
- Extend daily research routines to track updates to the `cim` and `nonlineari.github.io` repositories.
