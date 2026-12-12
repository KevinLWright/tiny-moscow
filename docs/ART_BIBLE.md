# Tiny Moscow — Art Bible (Draft 0.1)

**Status:** experimental specifications. This is a living guide, not a locked production standard.

## Intended look

- Rich, handcrafted side-scrolling pixel art.
- Straight-on street elevation with subtle depth through separate layers.
- Warm, believable daylight and natural colors.
- Accurate, recognizable architectural features over decorative inventions.
- Consistent edges, pixel density, shadows and object proportions.

## First reference: One World Café

Details to verify against photographs:

- Green standing-seam metal roof with distinctive sloping and stepped silhouette.
- Wooden facade, window groupings and central double-door arrangement.
- Patio barriers, blue umbrellas, Pride flag and bicycle racks.
- Exposed-aggregate sidewalk, curb and the Sixth Street corner.
- Functional streetlights, signs and traffic signals, rather than decorative substitutions.
- Adjacent-building boundaries and correct placement of trees.

Do not assume an AI concept image is architectural ground truth. Compare every new version with independently sourced references.

## Proposed layer order

1. Distant background (sky, distant buildings, scenery).
2. Architecture (fixed exterior, roof, facade, doors, glazing).
3. Midground props (patio, planters, signs).
4. Characters and interactive objects.
5. Foreground props and occluders (trees, bikes, close-up objects).
6. Lighting/weather/ambient effects as appropriate.

## Proposed production constraints — subject to prototype testing

- Base viewport: **640 × 360** at 16:9, landscape.
- Pixel rendering: nearest-neighbor when integer scaling is appropriate.
- Character height: approximately **48 native pixels**.
- Doors: approximately **60 native pixels**, *but verify against real scale before finalization*.
- Establish a real-world architectural scale after measuring One World; do not commit to pixels per meter yet.
- Final assets: transparent PNG plus editable source file if available.
- Animation and scene data: separate from static facade art.

**Important:** Generated concept illustrations contain painted pixel detail but may not obey a consistent native pixel grid. Simply shrinking an image does not make it a production-ready sprite. We will test actual pixel density and redraw or clean parts as needed.

## Approval checklist

- [ ] Building geometry matches references.
- [ ] Key details and materials are accurate.
- [ ] No invented street signs, architecture, or distant landmarks.
- [ ] Scale aligns with neighboring assets.
- [ ] Foreground/background layers separate correctly.
- [ ] Transparent edges and pixel-grid quality checked at native scale.
- [ ] Works in portrait-device landscape orientation and at common mobile sizes.
- [ ] Provenance, permissions and contributor credits documented.

## Future decisions

Precise world scale, player animations, palette swatches, lighting/shadow convention, camera zoom, sprite naming, and art-source format are **not yet finalized**.
