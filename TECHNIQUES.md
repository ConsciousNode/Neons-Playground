# Techniques: the visual tricks in Neon's Playground

A lift catalogue for the studio's own projects (art passes, demoscene-style visuals). Each entry names the trick, the
file, and the line numbers where it lives in `builds/` (as delivered; hashes in `MANIFEST.md`). Line numbers are for
finding things, not a claim about quality: nothing here was audited.

**When you lift something, follow the studio rule: inline it, and label it** with a provenance comment naming this
repo, the file and the lines, plus any change you made.

## GPU (WebGL fragment shaders on a full-screen quad)

| trick | file | lines |
|---|---|---|
| Raymarched signed-distance fractals: Mandelbulb, Menger sponge, gyroid, KIFS, warped torus, Apollonian gasket | `hyperion_offline.html` | `sdMandelbulb` 431, `sdMenger` 447, `sdGyroid` 465, `sdKIFS` 475, `sdApollonian` 516 |
| Scene union, normals from the distance field, the march loop with palette shading | `hyperion_offline.html` | `mapScene` 532, `calcNormal` 545, `renderRay` 555 |
| Full-screen quad + shader compile boilerplate (reusable for any of these) | `hyperion_offline.html` | `compileShader` 621, quad 637 |
| Procedural planet: 3D simplex noise + fBm terrain, ray-sphere hit, clouds and rings | `solaris.html` | `snoise` 201, `fbm` 241, `hitSphere` 253, `terrainH` 263 |
| Black hole: bent light rays, procedural accretion disk, lensed starfield | `gargantua_offline.html` | `sampleSky` 385, `sampleDisk` 414, `main` 450 |
| Cheap value noise and fBm (2D) for skies and disks | `gargantua_offline.html` | `hash21` 355, `noise2` 361, `fbm` 372 |

**Provenance note:** the simplex noise in `solaris.html` (lines 196-240: `mod289`, `permute`, `taylorInvSqrt`,
`snoise`) matches the well-known webgl-noise implementation by Ian McEwan (Ashima Arts) and Stefan Gustavson, which
is MIT-licensed. It isn't labelled in the file. If you lift it, credit them as well as this repo.

## CPU pixel fields (a grid simulated in typed arrays, drawn with `ImageData`, upscaled)

| trick | file | lines |
|---|---|---|
| Gray-Scott reaction-diffusion with a 9-point Laplacian | `morphogen_offline.html` | `stepPDE` 448 |
| Height field to normals to Blinn-Phong lighting ("3D relief" from any 2D field) | `morphogen_offline.html` | `renderField` 490 |
| Stable fluids: semi-Lagrangian advection, pressure projection, vorticity confinement | `aetherflow_offline.html` | `advect` 338, `project` 370, `applyVorticity` 409, `stepFluid` 543 |
| Liquid crystal Q-tensor relaxation with active flow | `nematic_offline.html` | `stepNematic` 394 |
| Topological defect detection by winding number around each grid cell | `nematic_offline.html` | `detectDefects` 494 |
| Crossed-polarizer interference colours (Michel-Lévy) from an orientation field | `nematic_offline.html` | `renderOptical` 533 |
| Complex domain colouring: phase as hue, log-modulus rings, conformal grid, relief | `holomorph_offline.html` | `phaseColor` 479, `shadePixel` 489, `renderFrame` 536 |
| Riemann zeta by an accelerated alternating series | `holomorph_offline.html` | weights 283, `evalZeta` 370 |
| Stereographic projection: wrap a plane onto a lit sphere | `holomorph_offline.html` | sphere branch in `renderFrame` 553 |
| 2D Schrödinger wave packets, walls, measurement collapse | `quanta_offline.html` | `addWavePacket` 476, `stepSimulation` 629, `measureCollapse` 660, `renderField` 685 |

## Particles and agents (thousands of points, Canvas 2D)

| trick | file | lines |
|---|---|---|
| Physarum slime mould: agents sense, turn and deposit trail; trail diffuses and decays | `physarum_offline.html` | `seedAgents` 436, `stepSim` 558, `render` 643 |
| Chladni plate: sand driven toward the nodal lines of a standing-wave pattern | `cymatica_offline.html` | `chladni` 357, `stepSand` 423 |
| Strange attractors integrated with RK4, drawn as fading 3D ribbons | `attractor_offline.html` | `rk4Step` 408, `advanceRibbons` 460, `render` 487 |
| N-body galaxies: disk set-up, merging, supernova bursts, 3D camera | `genesis_offline.html` | `diskBasis` 409, `spawnGalaxy` 420, `stepPhysics` 582, `renderCosmos` 713 |
| Cosmic-web filaments built procedurally, rendered as point clouds | `cosmogony_offline.html` | `buildUniverse` 405, `renderUniverse` 591 |
| Evolving creatures: genome, mutation, feeding, population graph | `biolume.html` | `createGenome` 622, `stepSim` 773, `renderPopGraph` 1278 |

## Geometry and projection

| trick | file | lines |
|---|---|---|
| 4D polytopes (tesseract, 24-cell, 16-cell), Clifford torus, Hopf fibration; 4D rotation and projection | `tesseract_offline.html` | builders 393-513, `rotate4D` 568, `render` 613 |
| Hyperbolic tiling of the Poincaré disk: Möbius maps, geodesic arcs, reflection | `poincare_offline.html` | `applyMobius` 366, `geodesicCircle` 391, `reflectAcrossGeodesic` 402, `buildTiling` 445 |
| Powers-of-ten zoom: one camera through scale layers, each drawn procedurally (quarks, atom, DNA, neuron, Earth, Solar System, Milky Way, cosmic web) | `omniverse_offline.html` | `layerParams` 489, draw functions 503-870 |
| 2D ray optics: segment/circle intersection, refraction by wavelength (dispersion) | `photonica_offline.html` | `intersectSegment` 597, `castRay` 661, `traceRay` 740, `refractBand` 849 |
| Spacetime warp grid bent by gravity wells | `kepler9.html` | `warpPoint` 1299, `renderWarpGrid` 1334 |

## Sound (Web Audio, all generated)

Almost every build has the same small pattern: a few oscillators into a low-pass filter whose cutoff follows the
simulation (defect count, cursor phase, biomass). Simplest copies: `morphogen_offline.html` `toggleAudio` 588,
`nematic_offline.html` 778. Kepler-9 goes much further (notes from orbits, an oscilloscope: `renderOscilloscope` 1656).

## The house style

The later builds share one UI kit: frosted-glass panels, a preset row, a "0-DEP OFFLINE" badge, PNG export, an ambient
drone and a gallery mode on H. Neon arrived at it on its own. `morphogen_offline.html` has the smallest clean copy
(CSS at the top, wiring near the bottom).
