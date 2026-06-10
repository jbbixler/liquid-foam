# Liquid Foam

A dependency-free, **buildless WebGL2 field of liquid-glass bubbles** for the
web: a whole surface of drifting, merging metaballs shaded as a colour-tinted
glass sheet that refracts a living backdrop — with chromatic aberration, a
Fresnel rim and a specular hotspot. Your cursor carries a clear **pocket**
through the foam. Fully tunable, and great as an ambient hero background.

No bundler, no framework, no dependencies. One ESM import — and the whole look
is driven by a small config object.

Part of the [Liquid Glass](https://github.com/jbbixler/liquid-glass) collection
of three glass effects (CSS engine · WebGL droplet · WebGL foam).

```js
import { createLiquidFoam, PRESETS } from "./src/liquid-foam.js";

const foam = createLiquidFoam({ canvas, config: PRESETS.Mercury });
foam.update({ coverage: 0.22 });   // live-tune any knob
```

See [`index.html`](./index.html) for a runnable playground with live sliders and
presets.

## API

`createLiquidFoam(options)` → `{ update(partial), config, destroy() }`

| Option | Type | Description |
| --- | --- | --- |
| `canvas` | `HTMLCanvasElement` | Canvas the foam renders into (fills its box). |
| `config?` | `Partial<Config>` | Look overrides (see below). |
| `onUnsupported?` | `() => void` | Called when WebGL2 is unavailable; the canvas is hidden. |

### Config — the knobs

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `coverage` | `0.15` | 0.05–0.35 | Fraction of the view the foam liquid covers. |
| `bubbleScale` | `1` | 0.5–2 | Overall bubble size multiplier. |
| `pocketScale` | `0.075` | 0.03–0.16 | Radius of the clear pocket the cursor carries (fraction of the short side). |
| `driftScale` | `1` | 0–3 | Idle motion liveliness. |
| `tint` | `[0.16, 0.42, 1.0]` | each 0–1 | Glass tint colour (RGB). |
| `tintAmount` | `0.3` | 0–1 | How strongly the tint mixes into the refracted backdrop. |

`PRESETS` ships five ready-made looks: `Electric Blue`, `Mercury`, `Acid`,
`Magma`, and `Dense Foam`. Helpers `tintToHex` / `hexToTint` bridge a colour
picker to the float-triple tint.

## How it works

A single fullscreen WebGL2 fragment shader. A drifting lattice of metaballs is
merged with a smooth-minimum into one gooey foam body; its signed-distance field
gives a per-pixel surface normal, which is used to refract a procedural backdrop
(magnify + bend + chromatic split), tint it, and add a Fresnel rim and specular
hotspot. The cursor subtracts a circular pocket from the field so the foam parts
around it. No images or extra passes required.

## Browser support

Runs anywhere **WebGL2** does. When it's missing, `onUnsupported` fires and the
canvas hides.

## License

[MIT](./LICENSE) © Jared Bixler
