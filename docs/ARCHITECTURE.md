# Technical Architecture — Initial Proposal

**Status: draft; nothing here is implemented yet.**

## Target

A free-to-host, browser-based side-scrolling exploration game playable on mobile and desktop. The initial release is entirely client-side.

## Proposed stack

- HTML/CSS/JavaScript with ES modules.
- Phaser for canvas rendering, camera movement, animation and input.
- JSON to describe buildings, layers and interactions.
- Transparent PNG sprites with editable art sources retained.
- GitHub for source control and issues; GitHub Pages for public deployment.

We will pin exact dependency versions when implementing the prototype. Avoid introducing a backend until gameplay actually requires one.

## Data separation

Game code must not contain hardcoded storefront art coordinates or puzzle solutions. Define an independently importable scene for each street segment and an asset package for each building.

```text
src/
assets/
  buildings/
    one-world-cafe/
  props/
  characters/
world/
concepts/
references/
docs/
tools/
tests/
```

## Future scene editor

A simple browser-based scene editor should ultimately support loading images, adjusting positions and layer order, previewing the player scale, and exporting scene JSON. Build it incrementally, not as a second game before the first storefront exists.

## Mystery security

The game engine and public puzzle mechanics can be open source. Active mystery answers, prize verification and redemption secrets cannot safely reside in publicly served JS/JSON or Git history. When needed, isolate validation in a separately deployed service with restricted access. Never put secrets in the public repository.

## Performance and accessibility

- Mobile landscape first, responsive desktop second.
- Assets loaded only as needed.
- Pixel scaling tested at real device resolutions.
- Keyboard and touch controls; adjustable movement speed.
- High-contrast and readable interface.
- No unnecessary accounts or analytics in early prototypes.
