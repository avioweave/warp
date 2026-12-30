# AvioWeave Warp

<img src="icon.svg" width="72" height="72" alt="icon" align="right">


See the `project-naming` convention:
this name passed a quick collision check but hasn't been signed off.

AvioWeave Warp: a web mesh editor with shared-UV base meshes (sculpted-prim style) and a grouped-basic-prims mode.

Part of the [AvioWeave](https://github.com/avioweave) family. Tracked issues:
[avioweave/avioweave#6-#8](https://github.com/avioweave/avioweave/issues?q=is%3Aissue+%5BWarp%5D).

## Vision
Inspired by Second Life sculpted prims: several base shapes can share one vertex/edge/face
layout and UV map, so one texture or material painted once works across shapes and across
LOD levels — not literally SL's sculpt-map-as-image approach, but the shared-topology idea.
Ships a small family of base meshes with that property, plus a second, simpler editing mode:
grouped basic prims (box/cylinder/sphere/etc.) with no shared-UV constraint, for anyone who
wants plain prim building instead of organic shapes.

Output feeds [Wardrobe](https://github.com/avioweave/wardrobe),
[Hangar](https://github.com/avioweave/hangar), [People](https://github.com/avioweave/people),
and general scene building.
