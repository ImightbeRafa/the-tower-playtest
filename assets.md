# Ashen Veil asset register

The starting point is Steady Orbit, 282edcb. Only the two binary glTF packages below are new runtime asset files. The game makes no requests to outside asset hosts.

## Material scans

`tower/public/quarry.glb` contains eight tileable materials. Each has a diffuse, OpenGL normal and roughness JPEG. Source maps came from the 1K set. The roughness maps and denim were encoded at 512 pixels. Other maps are 1024 pixels. Source images were repacked using FFmpeg. Code in `surfaces.ts` balances their original color against the in-game tints. The authors released the assets under [Poly Haven’s CC0 terms](https://polyhaven.com/license).

| Material | Source | Author credits |
| --- | --- | --- |
| Stone | [Medieval Blocks 02](https://polyhaven.com/a/medieval_blocks_02) | Rob Tuytel |
| Timber | [Medieval Wood](https://polyhaven.com/a/medieval_wood) | Rob Tuytel |
| Fabric | [Denim Fabric 03](https://polyhaven.com/a/denim_fabric_03) | colormass, Rico Cilliers |
| Field | [Sparse Grass](https://polyhaven.com/a/sparse_grass) | Amal Kumar |
| Road | [Mossy Cobblestone](https://polyhaven.com/a/mossy_cobblestone) | Sơn Nguyễn |
| Plaster | [Rough Plaster 03](https://polyhaven.com/a/rough_plaster_03) | Rob Tuytel |
| Dirt | [Stony Dirt Path](https://polyhaven.com/a/stony_dirt_path) | eye-candy.xyz |
| Rock | [Rock Wall 04](https://polyhaven.com/a/rock_wall_04) | Dario Barresi, Charlotte Baglioni |

## Character package

`tower/src/cast.glb` uses original project meshes, equipment, skin weights and authored clips built with Codex. Mixamo joint names identify equivalent bones. No Mixamo animation or mesh was imported. The Surveyor player meshes come from an editable Blender 5.2 scene created with Python and Codex. A new ImageGen waxed fabric map supplies clothing texture and bump detail. The reference illustration and Blender source are excluded from the playable build. Three.js, GLTFLoader and GLTFExporter use the [MIT license](https://github.com/mrdoob/three.js/blob/r170/LICENSE).

## In-engine work

Afterlight adds project-authored hanging bells, memorial stonework, caster effects, a skill display and procedural bell sounds.

Resonance adds original project-authored crests, cloth detailing, skill icons, blade trails, spell geometry, pickup particles and synthesized combat sounds.

Waybell adds procedural grass, a watercourse and splash rings, weathered stone shading, a cast-bronze bell puzzle, animated spike grate and synthesized metal sounds. All are authored in the project.

Stormcloth adds original Blender hair and face geometry, four simulated garment panels, revised town portraits, moving attacks, airborne evasion and a timed parry. The shared model now has ten looks and seventeen animations. Guard and deflection sounds are synthesized in the browser.

Broken Halo rebuilds the surveyor, townspeople and bell keepers with original project-authored geometry, vertex paint, textile textures and lighting. The 3D package contains ten looks and sixteen clips. An original AI-generated concept image guided the design and is excluded from the runtime. The assets use the project's existing animation skeleton.

The earlier Iron Vigil playtest added original walk, sprint, backhand and heavy cut animation, traveler equipment, silverleaf, hinged chests, lantern shafts and synthesized combat and pickup cues. That earlier package contained eight looks and sixteen clips.

Architecture, guild notices, stall signs, foliage, ground wear, embroidery, the cloudy sky, fog, the lantern and sentry breath were generated in project code with Codex. No external audio, fonts, character scans or music were added in this pass. The older cast remains available with the legacyRig query switch. Comparison screenshots are development evidence and excluded from the game build.

Foundry adds project-authored weapon and apparel variants, jump and kick poses, a character viewer, bronze heron fountains, ruined cistern masks, garden hens, inventory icons and procedural weapon, creature and fountain sounds. No third-party music or new external assets were used.

Sunspire adds project-authored arcades, gilded astronomical machinery, market decorations, undercity windows, enemy equipment and attack warnings, inventory icons, a field guide and equipment finishes. All new meshes, effects and icons are generated in project code.

Forgefall adds project-authored combat clips in cast.glb, outfit variations, procedural spillway water, salvage markers, lantern mechanisms and SVG survey maps.

Vigil Road adds original SVG line art for the prologue and guide, procedural memorial and gate decorations, and in-game text dialogue.
