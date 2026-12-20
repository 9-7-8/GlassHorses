# Horse Genetics System Implementation Guide

**For**: Game Programmer
**Version**: 2.0
**Status**: Authoritative — supersedes v1.0

**See also**: RenderingPipelineSpecification.md (full pipeline context), NewGenesModdingGuide.md (modder-facing guide), DualVersionSpecification.md (platform architecture).

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Data Structures](#2-data-structures)
3. [File System Layout](#3-file-system-layout)
4. [Startup Sequence](#4-startup-sequence)
5. [Breeding Algorithm](#5-breeding-algorithm)
6. [Birth Pipeline](#6-birth-pipeline)
7. [Coat Compositor](#7-coat-compositor)
8. [Emitter Resolution](#8-emitter-resolution)
9. [Real-Time Rendering](#9-real-time-rendering)
10. [Mod Loading](#10-mod-loading)
11. [Production Checklist](#11-production-checklist)

---

## 1. Architecture Overview

### The Core Principle Change from v1.0

The old system baked a single `coat.png` at birth and loaded it as a static texture at runtime. **This no longer exists.** The coat is never stored as a single permanent PNG.

Instead, the genetics system produces three outputs at birth, all via the compositor running in a Web Worker, and a fourth pipeline runs live every frame in Grazing Mode and Detail View.

```
BIRTH (runs once, in Web Worker):
  Genome + Epigenetics
       ↓
  TraitResolver → HorseTraits
       ↓
  ┌────────────────────────────────────────────────┐
  │ Birth Pipeline                                 │
  │  ├─ A: Atlas Thumbnail Bake  → 128px PNG       │
  │  │     (no bloom, no emitters, permanent)      │
  │  ├─ B: Running Sprite Bake   → 256px spritesheet│
  │  │     (cartoon shader, bloom if emitters,     │
  │  │      permanent, never updated)              │
  │  └─ C: Coat Compositor       → 1024px textures │
  │        (colour map + normal map, stored to     │
  │         disk, reloaded at runtime)             │
  └────────────────────────────────────────────────┘
       ↓
  Paths written to SQLite horse record

RUNTIME (runs every frame in Grazing Mode / Detail View):
  Load 1024px colour + normal maps from disk
       ↓
  Apply to Three.js PBR material on live 3D mesh
       ↓
  Layer runtime overlays at priority 255 (scars, clothing)
       ↓
  Instantiate emitters from HorseTraits
```

### Key Principles

- **No single static coat PNG.** The coat is a 1024px colour map + 1024px normal map stored to disk. These are loaded into Three.js materials at runtime, not displayed directly.
- **The compositor is a pure function.** Given identical genome + epigenetics, it always produces identical output. `Math.random()` is called only during breeding when epigenetics are first resolved.
- **Genes produce traits; the renderer consumes traits.** Genes do not write to the screen. They write to a trait bag. The compositor, the sprite baker, and the emitter system all read from the trait bag.
- **Emitters are a first-class birth output.** A gene can produce emitter attachments alongside coat layers. These are resolved at birth from epigenetic values and stored in the horse record.
- **Three distinct baked outputs, one live output.** Atlas thumbnail, running sprite, and coat textures are baked at birth and stored. The real-time render uses the stored textures on a live 3D mesh every frame.

---

## 2. Data Structures

### 2.1 Horse Record (SQLite)

The horse record replaces the old horse JSON file. All persistent horse data lives in SQLite. Filesystem paths to baked assets are stored as columns.

```javascript
// SQLite schema (mirrors web PostgreSQL schema)
// horses table — relevant columns shown
{
  id:               "horse_abc123",
  genome:           "{ ... }",          // JSON string — full genome + epigenetics
  proportions:      "{ ... }",          // JSON string — morph target values
  landmarkVersion:  3,                  // landmark file version at birth

  // Baked asset paths (Electron: AppData-relative paths)
  atlasSheet:       "atlas/sheet_4.png",
  atlasIndex:       "{ sheet: 4, x: 384, y: 128 }",  // JSON string
  spriteSheet:      "sprites/horse_abc123.png",
  coatColourMap:    "coats/horse_abc123_colour.png",
  coatNormalMap:    "coats/horse_abc123_normal.png",
  detailFrame:      null,               // generated lazily on first Detail View click

  // Emitter attachments resolved at birth
  emitterAttachments: "[ ... ]"         // JSON string — see Section 2.4
}
```

### 2.2 Genome JSON (stored in `genome` column)

```json
{
  "genes": {
    "base_extension": {
      "alleles": ["base_extension_E", "base_extension_e"],
      "epigenetics": {
        "pigmentRestriction": 88
      }
    },
    "base_grey": {
      "alleles": ["base_grey_G", "base_n"],
      "epigenetics": {
        "greyingSpeed": 62,
        "greyingAge": 41
      }
    },
    "mod_mystic_unicorn": {
      "alleles": ["mod_mystic_unicorn_H", "base_n"],
      "epigenetics": {
        "hornLength": 74,
        "hornGlow": 55,
        "glowIntensity": 80
      }
    }
  }
}
```

There is no `finalCoat` field. There is no top-level `alleles` array. The genome is genes only — allele lookup happens via `alleleDB` at runtime.

### 2.3 Gene Definition (JS Module)

```javascript
module.exports = {
  name: "extension",
  prefix: "base",
  priority: 0,
  alleles: ["base_extension_E", "base_extension_e", "base_n"],

  epigenetics: {
    pigmentRestriction: { noisePercent: 5, defaultRange: [70, 95] }
  },

  // Paints a layer onto the 1024px colour compositor.
  // Must be a pure function — no Math.random(), no side effects.
  // ctx.myEpigenetics values are already resolved numbers (0–100).
  alterCoat: (ctx) => {
    // Returns an overlay object or null
  },

  // Optional. Paints a layer onto the 1024px normal map compositor.
  // Same purity rules as alterCoat.
  alterNormal: (ctx) => {
    // Returns a normal map overlay or null
  },

  // Optional. Returns emitter attachments for this gene.
  // Math.random() is NOT permitted here — use epigenetic values for variation.
  // Called once at birth; result stored in horse record.
  alterEmitter: (ctx) => {
    // Returns an array of EmitterAttachment objects, or null
    return [
      {
        hostLandmark: "poll",
        hostType:     "landmark",
        offset:       [0, 0.1, 0],
        emitterDef:   "glow_solar.json",
        scale:        ctx.myEpigenetics.glowIntensity / 100
      }
    ];
  }
};
```

### 2.4 EmitterAttachment (stored in `emitterAttachments` column)

Emitter attachments are resolved at birth and stored. The emitter system reads these at scene construction time — it does not re-run `alterEmitter` every time a horse loads.

```json
[
  {
    "geneSource":   "mod_mystic_unicorn",
    "hostLandmark": "poll",
    "hostType":     "landmark",
    "offset":       [0, 0.1, 0],
    "emitterDef":   "mods/mystic/emitters/glow_solar.json",
    "scale":        0.80
  },
  {
    "geneSource":   "mod_mystic_unicorn",
    "hostAnchor":   "horn_tip",
    "hostType":     "appendage",
    "offset":       [0, 0.05, 0],
    "emitterDef":   "mods/mystic/emitters/spark_horn.json",
    "scale":        0.55
  }
]
```

`scale` is a resolved number (0.0–1.0), not a formula. The epigenetic calculation happens in `alterEmitter` at birth and the resulting scalar is stored. The emitter system applies it as a multiplier to `maxParticles` and `spawnRate`.

### 2.5 HorseTraits (Runtime, Not Stored)

`HorseTraits` is the intermediate output of `TraitResolver`. It is computed from the genome whenever a horse is loaded into a scene. It is never stored — it is always derived.

```javascript
{
  // Coat traits (fed to compositor)
  coatLayers: [
    { priority: 0,   type: "baseColour",  params: { red: 180, black: 20 } },
    { priority: 100, type: "greyFade",    params: { speed: 62, age: 41  } }
  ],

  // Normal map traits (fed to normal compositor)
  normalLayers: [
    { priority: 200, type: "scaleProfile", params: { region: "body" } }
  ],

  // Morph target values (fed to Three.js morphTargetInfluences)
  morphTargets: {
    legLength:   0.9,
    neckLength:  1.1,
    highWithers: 0.4
  },

  // Resolved emitter attachments (fed to EmitterSystem at scene entry)
  // This is a runtime convenience copy of the stored emitterAttachments,
  // with the emitterDef JSON already loaded.
  emitters: [ /* EmitterAttachment objects with loaded def */ ]
}
```

### 2.6 Compositor Context (`ctx`)

Every `alterCoat`, `alterNormal`, and `alterEmitter` function receives the same `ctx` object:

```javascript
{
  geneName:       "base_grey",
  myAlleles:      [ { id: "base_grey_G", locusSymbol: "G", ... } ],
  myEpigenetics:  { greyingSpeed: 62, greyingAge: 41 },   // resolved numbers only
  landmark:       (name) => /* returns UV coords for coat, world pos for emitters */,
  region:         (name) => /* returns UV region bounds */,
  alleleDB:       { /* full allele registry */ }
}
```

`Math.random()` is **never** called inside `alterCoat`, `alterNormal`, or `alterEmitter`. All variation is already baked into `myEpigenetics`.

---

## 3. File System Layout

```
AppData/GlassHorses/
├── coats/
│   ├── horse_abc123_colour.png    ← 1024px colour map (baked at birth)
│   └── horse_abc123_normal.png    ← 1024px normal map (baked at birth)
├── sprites/
│   └── horse_abc123.png           ← 256px cartoon spritesheet (baked at birth)
├── atlas/
│   ├── sheet_0.png                ← 2048px atlas sheet (128px thumbnails)
│   ├── sheet_1.png
│   └── atlasIndex.json            ← { horseId: { sheet, x, y } }
├── detail/
│   └── horse_abc123.png           ← 1024px detail frame (generated lazily)
├── imposters/
│   └── horse_abc123_angle0.png    ← regenerated on each Grazing Mode entry
└── mods/
    └── mystic/
        ├── mod.json
        ├── genes/
        │   └── unicorn.js
        └── emitters/
            └── glow_solar.json

[Game install directory]/
├── src/
│   ├── genetics/
│   │   ├── loader.js              ← alleleDB generation + gene registry
│   │   ├── breeding.js            ← breed() + blendEpigenetics()
│   │   ├── traitResolver.js       ← genome → HorseTraits
│   │   ├── compositor.js          ← HorseTraits → colour + normal map PNGs
│   │   ├── spriteBaker.js         ← HorseTraits → cartoon spritesheet PNG
│   │   ├── atlasBaker.js          ← HorseTraits → 128px thumbnail → atlas slot
│   │   └── emitterResolver.js     ← HorseTraits → EmitterAttachment[]
│   └── index.js                   ← startup sequence
├── genes/                         ← core genes (prefix: "base")
│   ├── base_extension.js
│   ├── base_agouti.js
│   ├── base_champagne.js
│   ├── base_cream.js
│   ├── base_grey.js
│   └── base_splash.js
└── alleleDB.json                  ← AUTO-GENERATED at startup
```

There is no `horses/` folder of JSON files. Horse data lives in SQLite. There is no `coats/` folder in the game install directory — coat PNGs live in AppData alongside the other baked assets.

---

## 4. Startup Sequence

Startup generates `alleleDB.json` and builds the in-memory gene registry. This is unchanged from v1.0 except that mod gene folders are now in `AppData/GlassHorses/mods/` rather than a `mods/` folder next to the game source.

**`src/genetics/loader.js`**:

```javascript
const fs   = require('fs').promises;
const path = require('path');

async function generateAlleleDB(appDataPath) {
  const alleleDB    = {};
  const geneRegistry = {};

  // 1. Load core genes from game install directory
  await loadGeneDirectory(
    path.join(__dirname, '../../genes'),
    'base',
    alleleDB,
    geneRegistry
  );

  // 2. Load modded genes from AppData mods folder
  const modsPath = path.join(appDataPath, 'mods');
  let modDirs = [];
  try {
    modDirs = await fs.readdir(modsPath, { withFileTypes: true });
  } catch (e) {
    // No mods folder yet — fine
  }

  for (const dir of modDirs.filter(d => d.isDirectory())) {
    const genesPath = path.join(modsPath, dir.name, 'genes');
    try {
      await loadGeneDirectory(genesPath, dir.name, alleleDB, geneRegistry);
    } catch (e) {
      // No genes subfolder in this mod — fine
    }
  }

  // 3. Register universal null allele
  alleleDB['base_n'] = {
    prefix: 'base', name: 'null', locusSymbol: 'n', id: 'base_n'
  };

  // 4. Write alleleDB to disk for inspection / debugging
  await fs.writeFile(
    path.join(__dirname, '../../alleleDB.json'),
    JSON.stringify(alleleDB, null, 2)
  );

  return { alleleDB, geneRegistry };
}

async function loadGeneDirectory(dirPath, prefix, alleleDB, geneRegistry) {
  let files;
  try {
    files = await fs.readdir(dirPath, { withFileTypes: true });
  } catch (e) {
    return; // Directory doesn't exist
  }

  for (const file of files.filter(f => f.name.endsWith('.js'))) {
    const genePath = path.join(dirPath, file.name);
    const gene     = require(genePath);
    const fullPrefix = prefix === 'base' ? 'base' : `mod_${prefix}`;

    // Validate required fields
    if (!gene.name || !gene.prefix || gene.priority === undefined || !gene.alleles) {
      throw new Error(`Gene at ${genePath} is missing required fields`);
    }
    if (gene.prefix !== prefix && gene.prefix !== `mod_${prefix}`) {
      throw new Error(`Gene prefix mismatch in ${genePath}: expected "${prefix}", got "${gene.prefix}"`);
    }

    // Register alleles
    for (const alleleId of gene.alleles) {
      if (alleleId === 'base_n') continue; // null allele registered globally
      if (alleleDB[alleleId]) {
        throw new Error(`Allele collision: "${alleleId}" already registered. Check mod prefixes.`);
      }
      alleleDB[alleleId] = {
        prefix:      fullPrefix,
        name:        gene.name,
        locusSymbol: alleleId.split('_').pop(),
        id:          alleleId
      };
    }

    // Register gene
    const registryKey = `${fullPrefix}_${gene.name}`;
    geneRegistry[registryKey] = gene;
  }
}

module.exports = { generateAlleleDB };
```

---

## 5. Breeding Algorithm

Breeding is the **only place** `Math.random()` is permitted in the genetics system. Both allele inheritance and epigenetic noise are resolved here, at birth, before any rendering occurs.

**`src/genetics/breeding.js`**:

```javascript
function breed(parent1Genome, parent2Genome, geneRegistry) {
  const offspringGenes = {};

  // Union of all gene loci present in either parent
  const allGeneKeys = [...new Set([
    ...Object.keys(parent1Genome.genes),
    ...Object.keys(parent2Genome.genes)
  ])];

  for (const geneKey of allGeneKeys) {
    const p1 = parent1Genome.genes[geneKey] ?? nullGeneData(geneKey, geneRegistry);
    const p2 = parent2Genome.genes[geneKey] ?? nullGeneData(geneKey, geneRegistry);

    // Each allele slot independently inherited from a random parent
    const allele1 = randomAllele(Math.random() < 0.5 ? p1 : p2);
    const allele2 = randomAllele(Math.random() < 0.5 ? p1 : p2);

    offspringGenes[geneKey] = {
      alleles:     [allele1, allele2],
      epigenetics: resolveEpigenetics(p1.epigenetics, p2.epigenetics, geneRegistry[geneKey])
    };
  }

  return { genes: offspringGenes };
}

function randomAllele(parentGeneData) {
  // Pick one of the two alleles at random from this parent's gene slot
  return parentGeneData.alleles[Math.random() < 0.5 ? 0 : 1];
}

function resolveEpigenetics(epi1, epi2, geneDef) {
  if (!geneDef?.epigenetics) return {};
  const result = {};

  for (const [trait, def] of Object.entries(geneDef.epigenetics)) {
    // Inherit value from whichever parent has it, or use midpoint
    const base = epi1[trait] !== undefined ? epi1[trait]
               : epi2[trait] !== undefined ? epi2[trait]
               : (def.defaultRange[0] + def.defaultRange[1]) / 2;

    // Apply noise — Math.random() is permitted here and only here
    const noise = (def.noisePercent / 100) * (Math.random() * 2 - 1);
    result[trait] = Math.max(0, Math.min(100, base * (1 + noise)));
  }

  return result;
}

function nullGeneData(geneKey, geneRegistry) {
  // A parent that doesn't have a gene locus gets null alleles + default epigenetics
  const geneDef = geneRegistry[geneKey];
  const epigenetics = {};
  if (geneDef?.epigenetics) {
    for (const [trait, def] of Object.entries(geneDef.epigenetics)) {
      epigenetics[trait] = (def.defaultRange[0] + def.defaultRange[1]) / 2;
    }
  }
  return { alleles: ['base_n', 'base_n'], epigenetics };
}

module.exports = { breed };
```

---

## 6. Birth Pipeline

When a foal is born, the birth pipeline runs in a **Web Worker** via OffscreenCanvas. The main thread never blocks. When all three bakes are complete, the results are sent to the main process via IPC for disk write, and the horse record is inserted into SQLite.

**`src/genetics/birthPipeline.js`** (runs in Web Worker):

```javascript
async function runBirthPipeline(horse, alleleDB, geneRegistry, landmarkData) {
  // 1. Resolve genome → HorseTraits
  const traits = resolveTraits(horse.genome, alleleDB, geneRegistry, landmarkData);

  // 2. Run coat compositor → 1024px colour map + normal map
  const { colourMap, normalMap } = await runCoatCompositor(traits, landmarkData);

  // 3. Bake running sprite → 256px cartoon spritesheet
  //    Bloom pass active only if horse has emitter traits
  const spriteSheet = await bakeRunningSprite(traits, colourMap, normalMap, landmarkData);

  // 4. Bake atlas thumbnail → 128px single frame, no bloom
  const thumbnail = await bakeAtlasThumbnail(traits, colourMap, normalMap, landmarkData);

  // 5. Resolve emitter attachments → stored in horse record
  const emitterAttachments = resolveEmitters(traits, geneRegistry);

  // 6. Send all results to main process for disk write + SQLite insert
  postMessage({
    type: 'BIRTH_COMPLETE',
    horseId:           horse.id,
    colourMap,         // ArrayBuffer (PNG bytes)
    normalMap,         // ArrayBuffer (PNG bytes)
    spriteSheet,       // ArrayBuffer (PNG bytes)
    thumbnail,         // ArrayBuffer (PNG bytes)
    emitterAttachments // Array of EmitterAttachment objects
  });
}
```

**Main process handler** (`src/index.js`):

```javascript
worker.on('message', async (msg) => {
  if (msg.type !== 'BIRTH_COMPLETE') return;

  const { horseId, colourMap, normalMap, spriteSheet, thumbnail, emitterAttachments } = msg;

  // Write baked assets to disk
  const coatColourPath = `coats/${horseId}_colour.png`;
  const coatNormalPath = `coats/${horseId}_normal.png`;
  const spritePath     = `sprites/${horseId}.png`;

  fs.writeFileSync(resolveAppData(coatColourPath), Buffer.from(colourMap));
  fs.writeFileSync(resolveAppData(coatNormalPath), Buffer.from(normalMap));
  fs.writeFileSync(resolveAppData(spritePath),     Buffer.from(spriteSheet));

  // Insert thumbnail into atlas, get slot back
  const atlasSlot = await insertAtlasThumbnail(horseId, thumbnail);

  // Insert horse record into SQLite
  db.prepare(`
    INSERT INTO horses (id, genome, proportions, landmarkVersion,
                        atlasSheet, atlasX, atlasY,
                        spriteSheet, coatColourMap, coatNormalMap,
                        emitterAttachments)
    VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
  `).run(
    horseId,
    JSON.stringify(horse.genome),
    JSON.stringify(horse.proportions),
    horse.landmarkVersion,
    atlasSlot.sheet,
    atlasSlot.x,
    atlasSlot.y,
    spritePath,
    coatColourPath,
    coatNormalPath,
    JSON.stringify(emitterAttachments)
  );
});
```

---

## 7. Coat Compositor

The coat compositor runs in the Web Worker during birth. It is a pure function — same genome + epigenetics always produces identical output.

The compositor runs at **1024×1024 always**. It is never resolution-aware. Downsampling for lower-resolution uses (running sprites, atlas thumbnails) happens after compositor completion via Lanczos filtering.

**`src/genetics/compositor.js`** (simplified):

```javascript
async function runCoatCompositor(traits, landmarkData) {
  // Two canvases: colour map and normal map
  const colourCanvas = new OffscreenCanvas(1024, 1024);
  const normalCanvas = new OffscreenCanvas(1024, 1024);
  const colourCtx    = colourCanvas.getContext('2d');
  const normalCtx    = normalCanvas.getContext('2d');

  // Base normal map from surface profile
  paintBaseNormalMap(normalCtx, traits.surfaceProfile);

  // Apply coat layers in priority order
  for (const layer of traits.coatLayers) {
    applyCoatLayer(colourCtx, layer, landmarkData);
  }

  // Apply normal map layers in priority order
  for (const layer of traits.normalLayers) {
    applyNormalLayer(normalCtx, layer, landmarkData);
  }

  // Export both to PNG ArrayBuffers
  const colourMap = await colourCanvas.convertToBlob({ type: 'image/png' })
    .then(blob => blob.arrayBuffer());
  const normalMap = await normalCanvas.convertToBlob({ type: 'image/png' })
    .then(blob => blob.arrayBuffer());

  return { colourMap, normalMap };
}
```

### Coat Layer Stack

Layers are applied in ascending priority order. Within the same priority, alphabetical by gene name. This matches the gene priority system in `RenderingPipelineSpecification.md`.

| Priority | Layer |
|----------|-------|
| 0 | Base coat colour |
| 10 | Point overlay (legs, mane, tail colour) |
| 20 | Dun markings |
| 30 | Roan stipple |
| 50 | Tobiano patches |
| 60 | Overo patches |
| 70 | Splash markings |
| 80 | Grey fade |
| 90 | Shading multiply |

Priority 255 (runtime overlays — scars, clothing) is **not** composited at birth. It is applied dynamically at runtime in Grazing Mode and Detail View only. See Section 9.

---

## 8. Emitter Resolution

Emitter attachments are resolved at birth by calling `alterEmitter` on every gene in the genome that defines it. The results are stored in the horse record and loaded at scene construction time.

**`src/genetics/emitterResolver.js`**:

```javascript
function resolveEmitters(genome, alleleDB, geneRegistry, modPaths) {
  const attachments = [];

  for (const [geneKey, geneData] of Object.entries(genome.genes)) {
    const geneDef = geneRegistry[geneKey];
    if (!geneDef?.alterEmitter) continue;

    const ctx = buildCtx(geneKey, geneData, alleleDB);
    const result = geneDef.alterEmitter(ctx);
    if (!result) continue;

    for (const attachment of result) {
      // Resolve emitterDef path relative to the gene's mod folder
      const resolvedPath = resolveEmitterDefPath(attachment.emitterDef, geneKey, modPaths);

      attachments.push({
        geneSource:   geneKey,
        hostLandmark: attachment.hostLandmark ?? null,
        hostAnchor:   attachment.hostAnchor   ?? null,
        hostType:     attachment.hostType      ?? 'landmark',
        offset:       attachment.offset        ?? [0, 0, 0],
        emitterDef:   resolvedPath,  // absolute path stored in record
        scale:        Math.max(0, Math.min(1, attachment.scale ?? 1.0))
      });
    }
  }

  // Enforce hard limits
  if (attachments.length > 5) {
    console.warn(`Horse has ${attachments.length} emitter attachments; capping at 5.`);
    attachments.length = 5;
  }

  return attachments;
}
```

### Emitter Validation at Birth

Before storing emitter attachments, the resolver validates each one:

- `hostLandmark` must exist in the current landmark file (if `hostType` is `landmark`)
- `hostAnchor` must exist in the referenced appendage/mane/tail attachment manifest (if `hostType` is not `landmark`)
- `emitterDef` path must resolve to a readable JSON file
- `scale` clamped to 0.0–1.0
- Total attachments per horse capped at 5
- Total `maxParticles` across all attachments must not exceed 200

Validation failures at birth are logged as warnings and the offending attachment is dropped. The horse is born without that emitter rather than crashing. (Contrast with allele collisions at startup, which are hard crashes.)

---

## 9. Real-Time Rendering

At runtime in Grazing Mode and Detail View, the stored coat textures are loaded from disk and applied to the Three.js PBR material on the live 3D mesh.

**`src/rendering/horseRenderer.js`** (sketch):

```javascript
async function buildHorseSceneEntity(horseRecord, scene, emitterSystem, landmarkSystem) {
  // 1. Load base mesh and apply morph targets
  const mesh = await loadBaseMesh();
  applyMorphTargets(mesh, JSON.parse(horseRecord.proportions));

  // 2. Load baked coat textures from disk and apply to material
  const colourTexture = await loadTexture(resolveAppData(horseRecord.coatColourMap));
  const normalTexture = await loadTexture(resolveAppData(horseRecord.coatNormalMap));

  mesh.material = new THREE.MeshStandardMaterial({
    map:         colourTexture,
    normalMap:   normalTexture,
    // ... other PBR parameters
  });

  // 3. Attach appendages, mane, tail, forelock
  const attachedModels = await attachAppendagesAndMane(mesh, horseRecord, landmarkSystem);

  // 4. Apply runtime overlays at priority 255 (scars, clothing)
  //    These are not baked — applied dynamically each frame
  applyRuntimeOverlays(mesh, horseRecord.runtimeOverlays ?? []);

  // 5. Instantiate emitters from stored attachments
  const emitterAttachments = JSON.parse(horseRecord.emitterAttachments ?? '[]');
  for (const attachment of emitterAttachments) {
    emitterSystem.instantiate(attachment, mesh, landmarkSystem, attachedModels);
  }

  return { mesh, attachedModels };
}
```

### Runtime Overlay System

Runtime overlays (scars, clothing) are composited dynamically at priority 255 in Grazing Mode and Detail View. They are not stored as separate textures — they are re-applied each time the horse enters a scene.

```javascript
function applyRuntimeOverlays(mesh, overlays) {
  // Overlays are applied as additional texture passes or canvas compositing
  // on top of the loaded coatColourMap, in priority 255 layer
  // Details of blending implementation TBD
}
```

**Running mode**: Runtime overlays are never reflected in running sprites. The sprite was baked at birth without overlays and is never updated.

---

## 10. Mod Loading

Mod loading is integrated into the startup sequence in Section 4. The key differences from v1.0:

- Mod gene folders live in `AppData/GlassHorses/mods/[modname]/genes/`
- Emitter definition JSONs live in `AppData/GlassHorses/mods/[modname]/emitters/`
- The `geneRegistry` (in-memory) stores the full gene module including `alterEmitter`
- Allele collision at startup is still a hard crash

### Mod Gene Validation at Load Time

In addition to allele collision checking, the loader validates:

```javascript
function validateGene(gene, filePath) {
  if (typeof gene.name     !== 'string') throw new Error(`${filePath}: missing name`);
  if (typeof gene.prefix   !== 'string') throw new Error(`${filePath}: missing prefix`);
  if (typeof gene.priority !== 'number') throw new Error(`${filePath}: missing priority`);
  if (!Array.isArray(gene.alleles))      throw new Error(`${filePath}: alleles must be array`);
  if (!gene.alleles.includes('base_n'))  throw new Error(`${filePath}: alleles must include base_n`);

  if (gene.alterCoat    && typeof gene.alterCoat    !== 'function')
    throw new Error(`${filePath}: alterCoat must be a function`);
  if (gene.alterNormal  && typeof gene.alterNormal  !== 'function')
    throw new Error(`${filePath}: alterNormal must be a function`);
  if (gene.alterEmitter && typeof gene.alterEmitter !== 'function')
    throw new Error(`${filePath}: alterEmitter must be a function`);
}
```

---

## 11. Production Checklist

### Required Files to Create

```
□ src/genetics/loader.js           [Provided above — updated for Electron paths]
□ src/genetics/breeding.js         [Provided above]
□ src/genetics/traitResolver.js    [Build: genome + alleleDB → HorseTraits]
□ src/genetics/compositor.js       [Provided above — skeleton]
□ src/genetics/spriteBaker.js      [Build: HorseTraits → cartoon spritesheet via cartoon shader]
□ src/genetics/atlasBaker.js       [Build: HorseTraits → 128px thumbnail → atlas slot]
□ src/genetics/emitterResolver.js  [Provided above]
□ src/genetics/birthPipeline.js    [Provided above — Web Worker entry point]
□ src/rendering/horseRenderer.js   [Provided above — skeleton]
□ src/index.js                     [Startup sequence + IPC main process handler]
□ genes/base_extension.js          (priority: 0)
□ genes/base_agouti.js             (priority: 0)
□ genes/base_champagne.js          (priority: 50)
□ genes/base_cream.js              (priority: 50)
□ genes/base_grey.js               (priority: 100)
□ genes/base_splash.js             (priority: 255)
```

### Required Core Genes (Priority Order)

```
□ base_extension.js    priority 0    — base colour (E/e)
□ base_agouti.js       priority 0    — point restriction (A/a)
□ base_champagne.js    priority 50   — champagne dilution
□ base_cream.js        priority 50   — cream dilution
□ base_grey.js         priority 100  — progressive greying (alterCoat only, no alterEmitter)
□ base_splash.js       priority 255  — splash white pattern
```

### SQLite Schema

```sql
CREATE TABLE horses (
  id                  TEXT PRIMARY KEY,
  genome              TEXT NOT NULL,        -- JSON
  proportions         TEXT NOT NULL,        -- JSON
  landmark_version    INTEGER NOT NULL,
  atlas_sheet         INTEGER,
  atlas_x             INTEGER,
  atlas_y             INTEGER,
  sprite_sheet        TEXT,                 -- AppData-relative path
  coat_colour_map     TEXT,                 -- AppData-relative path
  coat_normal_map     TEXT,                 -- AppData-relative path
  detail_frame        TEXT,                 -- AppData-relative path, nullable (lazy)
  emitter_attachments TEXT DEFAULT '[]',    -- JSON array
  runtime_overlays    TEXT DEFAULT '[]',    -- JSON array (scars, clothing)
  created_at          INTEGER NOT NULL      -- Unix timestamp
);
```

### Test Cases

```
□ Startup generates alleleDB.json with no collisions
□ Breed two horses → readable genome, epigenetics resolved as numbers
□ Birth pipeline produces: colourMap PNG, normalMap PNG, spriteSheet PNG, thumbnail PNG
□ Emitter attachments written to SQLite for a gene with alterEmitter
□ Horse loaded into scene → coat textures applied to Three.js material correctly
□ Horse loaded into scene → emitters instantiated at correct landmark positions
□ Mod gene in mods/mystic/genes/ → auto-registers alleles, alterEmitter callable
□ Duplicate allele IDs across mods → hard crash at startup with clear error message
□ Gene with alterEmitter returning > 5 attachments → capped at 5 with warning
□ Gene with alterCoat calling Math.random() → should be caught in testing (no enforcement mechanism)
```

### Implementation Priority

```
1. HIGH:   loader.js + startup + alleleDB (2 hours)
2. HIGH:   breeding.js + resolveEpigenetics (1 hour)
3. HIGH:   traitResolver.js — genome → HorseTraits (2 hours)
4. HIGH:   compositor.js — HorseTraits → colour + normal map PNGs (4–6 hours)
5. HIGH:   birthPipeline.js + IPC write + SQLite insert (2 hours)
6. MEDIUM: atlasBaker.js + atlas slot management (2 hours)
7. MEDIUM: spriteBaker.js + cartoon shader integration (4–6 hours)
8. MEDIUM: emitterResolver.js + emitter validation (2 hours)
9. MEDIUM: horseRenderer.js — load textures, apply to Three.js material (2 hours)
10. LOW:   Runtime overlays (scars, clothing) at priority 255 (3 hours)
11. LOW:   Emitter system Three.js instantiation (see RenderingPipelineSpec Section 9)
```

### Success Criteria

```
✅ Startup generates alleleDB.json (no collisions)
✅ E/e × A/a → readable bay horse genome with resolved epigenetics
✅ Birth pipeline → colourMap + normalMap + spriteSheet + thumbnail (all valid PNGs)
✅ Paths written to SQLite horse record
✅ Horse in Grazing Mode → coat textures loaded from disk, applied to 3D mesh
✅ Horse with emitter gene → emitters instantiated at correct anchors
✅ Mod in mods/mystic/genes/ → alleles auto-registered, alterEmitter stored and callable
✅ Duplicate alleles → startup crash with error naming the collision
```

**Total implementation time**: ~25–30 hours for an experienced Node.js / Three.js developer.

---

*The old v1.0 `calculateBirthCoat() → coats/*.png` pattern is fully replaced. There is no single coat PNG. Coat output is two files (colour map + normal map) consumed by the Three.js PBR material system, not displayed directly.*