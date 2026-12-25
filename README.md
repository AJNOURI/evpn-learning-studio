# EVPN Learning Studio

A question-driven learning atlas for EVPN, VXLAN and IP fabric engineering, focused on Arista EOS and the target virtual lab image cEOS 4.37.0F ARM64.

**Understand the mechanism. Predict the behavior. Verify the state.**

- [Knowledge Atlas (HTML)](index.html) — offline-capable interactive edition, v0.2.
- [Editable Markdown source](EVPN-Mastery-Atlas.md) — questions, explanations, CLI, evidence and curriculum roadmap.
- [Build script](build_atlas.py) — standard-library Python, no dependencies.

The Atlas connects conceptual models to EVPN Visual Lab exploration, LAN engineering experiments and real observations. Its five initial cards distinguish official vendor documentation, protocol standards, illustrative models, and pending lab validation. Exact version/platform behavior and local experiment results have not been independently established. Configuration fragments are educational, not deployable instructions.

## Build and view

```sh
python3 build_atlas.py
```

Open `index.html` in a browser. The page needs no dependencies or network requests to function; external source links need internet. The same file is suitable for GitHub Pages from the root of `main`.

Update the Markdown first, rebuild the HTML, and review both changes together. Publish only public-safe educational examples; do not include private data, production configurations or raw captures.

Status: v0.2 educational preview; local lab validation and visual acceptance pending. The roadmap is proposed, not implemented.
