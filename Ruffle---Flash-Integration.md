dirplayer-rs uses [Ruffle](https://ruffle.rs) — an open-source Flash
Player runtime — to render and script Flash (`.swf`) cast members
embedded in Director movies. Each Flash member becomes a Ruffle
instance hosted in a hidden `<div>`; pixels are read back and
composited into the dirplayer canvas so the SWF appears as a regular
Director sprite. ActionScript ↔ Lingo is bridged via a set of
JavaScript shims that mirror Director's Flash Lingo API on top of
Ruffle's player object.

> ⚠ **Custom Ruffle fork required.** The Lingo↔Flash bridge depends on
> patches we maintain in [`ruffle/core/src/avm1/object.rs`](../blob/main/ruffle/core/src/avm1/object.rs),
> [`ruffle/core/src/avm1/activation.rs`](../blob/main/ruffle/core/src/avm1/activation.rs),
> and [`ruffle/core/src/player.rs`](../blob/main/ruffle/core/src/player.rs):
> a `triggerLingoCallbackOnScript` extern that fires from
> `ExternalInterface.call`, `__dirplayer_ref_N` object handle storage
> on `_root` so AS-returned objects can be re-resolved by Lingo, and
> dirplayer-specific player methods extending the AVM1 ExternalInterface
> shape. **Stock Ruffle (the official browser extension, a generic
> `ruffle.js` script tag, etc.) is not API-compatible** — primitive
> `getVariable` may still work, but `setCallback`, callable
> `FlashObjectRef`s, and method chaining will silently break. See
> [Polyfill / Embedding → Co-existence with an external Ruffle](Polyfill---Embedding)
> for what to do on pages that already have a Ruffle loaded.

This page documents:

- The architectural roles of each side (Ruffle, JS bridge, WASM)
- Every Lingo Flash API we forward to Ruffle (and how)
- The ActionScript-side `lingo` callback machinery
- Frame buffer compositing
- Per-page configuration knobs you'll likely touch

For setup details (where Ruffle is loaded from, `data-ruffle-url`,
`__dirplayerFlashConfig`), see the [Polyfill / Embedding](Polyfill---Embedding)
wiki page.

---

## Architecture

```
                ┌─────────────────────────────────────────────────────┐
                │                Lingo movie                          │
                │   sprite(N).getVariable("/:foo")                    │
                │   member("clip").goToFrame(5)                       │
                │   sprite.fooMethod(arg1, arg2)   ← Flash methods    │
                └─────────────────────────────────────────────────────┘
                                       │ Lingo bytecode
                                       ▼
   ┌────────────────────────────────────────────────────────────────────┐
   │           dirplayer-rs WASM  (vm-rust/src/...)                     │
   │  ┌─────────────────────────────┐                                   │
   │  │ sprite.rs       gotoFrame,  │                                   │
   │  │                 stop, play, │   wasm-bindgen externs,           │
   │  │                 hitTest, …  │   resolved to window.ruffle*      │
   │  │ flash_object.rs getVariable │                                   │
   │  │                 setVariable │                                   │
   │  │                 callFunction│                                   │
   │  │                 (FlashObject│                                   │
   │  │                  property   │                                   │
   │  │                  chains)    │                                   │
   │  └─────────────────────────────┘                                   │
   └────────────────────────────────────────────────────────────────────┘
                                       │ window.ruffle* JS bridge
                                       ▼
   ┌────────────────────────────────────────────────────────────────────┐
   │         flashPlayerManager.ts  (JS bridge)                         │
   │  per-instance map: (cast_lib, cast_member) → FlashInstance         │
   │   - hidden <div> + Ruffle <player>                                 │
   │   - canvas frame capture loop                                      │
   │   - SWF signature scan (FWS / CWS / ZWS), strip Director header    │
   │   - GetVariable / SetVariable / TGotoFrame / Call / hitTest…       │
   └────────────────────────────────────────────────────────────────────┘
                                       │ Ruffle's selfhosted API
                                       ▼
   ┌────────────────────────────────────────────────────────────────────┐
   │                       Ruffle player                                │
   │  AS1 / AS2 / AS3 SWF runtime, Canvas2D renderer (forced)           │
   │  XMLSocket → window.dirplayerResolveSocketUrl → ws-tcp proxy       │
   └────────────────────────────────────────────────────────────────────┘
                                       │ canvas.getContext('2d').getImageData
                                       ▼
   ┌────────────────────────────────────────────────────────────────────┐
   │   WASM frame buffer  ─►  rendering.rs → BitmapManager              │
   │     player.flash_frame_buffers.insert((cast_lib, cast_member),     │
   │                                        bitmap_ref)                 │
   │   composited as a regular sprite by the score renderer             │
   └────────────────────────────────────────────────────────────────────┘
```

Two reasons we render Ruffle off-screen and copy pixels in:

1. **Director compositing** — Flash members are sprites, ink modes apply,
   they may be rotated/skewed, occluded by other sprites, etc. We need
   the rendered frames as raw RGBA so the score renderer can run them
   through the same pipeline as bitmaps.
2. **Ruffle's WebGL renderer can't be read back from another WebGL
   context.** We force `renderer: "canvas"` so we can use
   `getImageData()`. Performance cost is real but acceptable.

---

## Lingo APIs we forward to Ruffle

All bindings live in [src/services/flashPlayerManager.ts](../blob/main/src/services/flashPlayerManager.ts).
The WASM side declares matching `wasm_bindgen` externs (mostly in
[vm-rust/src/player/handlers/datum_handlers/sprite.rs](../blob/main/vm-rust/src/player/handlers/datum_handlers/sprite.rs)
and [.../flash_object.rs](../blob/main/vm-rust/src/player/handlers/datum_handlers/flash_object.rs)).

### Frame / playback control

These are exposed on the **sprite** datum (`sprite(N).gotoFrame(2)`,
`sprite(N).stop()`, …), as well as on the Flash member directly.

| Lingo call | JS bridge | Ruffle op | Notes |
|---|---|---|---|
| `gotoFrame frame` | `ruffleGoToFrame(castLib, castMember, frame)` | `player.GotoFrame(frame - 1)` | Director frames are 1-based, Ruffle/AVM 0-based — bridge subtracts 1 |
| `stop` / `hold` | `ruffleStop(...)` | `player.StopPlay()` | |
| `play` / `resume` | `rufflePlay(...)` | `player.Play()` | |
| `rewind` | `ruffleRewind(...)` | `player.Rewind()` | |
| `isPlaying` | `ruffleIsPlaying(...)` | `player.IsPlaying()` | |
| `frameCount` | `ruffleGetFrameCount(...)` | `player.TotalFrames` | |
| `currentFrame` | `ruffleGetCurrentFrame(...)` | `player.CurrentFrame + 1` | Director-side rebased to 1 |
| `callFrame frame` | `ruffleCallFrame(...)` | `player.CallFrame(frame - 1)` | |
| `findLabel "name"` | `ruffleFindLabel(...)` | scan via `GetVariable("_root._currentlabel")` | |
| `hitTest x, y` | `ruffleHitTest(...)` | bounding-box hit test | Coordinate space matches sprite rect |

### Variable get/set (AS1/AS2 timeline vars)

| Lingo | JS | Ruffle |
|---|---|---|
| `sprite(N).getVariable("/:foo")` | `ruffleGetVariable(cl, cm, path)` | `player.GetVariable(path)` |
| `sprite(N).setVariable("/:foo", v)` | `ruffleSetVariable(cl, cm, path, value)` | `player.SetVariable(path, value)` |

The path syntax is Flash's classic timeline notation (`/:varname`,
`level0:foo`, `_root.foo`, `myMC.bar`, …). The bridge does light path
normalisation via `translateLevel0()` so `_level0/whatever` is rewritten
into the form Ruffle understands.

### `getFlashProperty` / `setFlashProperty`

Director's numeric Flash-property accessors are mapped to AS1 globals:

| # | Property | Notes |
|---|---|---|
| 0 / 1 | `_x` / `_y` | |
| 2 / 3 | `_xscale` / `_yscale` | |
| 4 | `_currentframe` | get-only |
| 5 | `_totalframes` | get-only |
| 6 / 7 | `_alpha` / `_visible` | |
| 8 / 9 | `_width` / `_height` | |
| 10 | `_rotation` | |
| 11 | `_target` | get-only |
| 12 | `_framesloaded` | get-only |
| 13 | `_name` | |
| 14 | `_droptarget` | get-only |
| 15 | `_url` | get-only |
| 16 | `_highquality` | |
| 17 | `_focusrect` | get-only |
| 18 | `_soundbuftime` | |
| 19 | `_quality` | get-only |
| 20 / 21 | `_xmouse` / `_ymouse` | get-only |

Internally `getFlashProperty(target, propNum)` is rewritten to
`GetVariable("<target>:<propName>")` (or `/:<propName>` if `target` is
empty). Get-only props are silently dropped on `setFlashProperty`.

### `tellTarget` / `endTellTarget`

| Lingo | JS bridge | Implementation |
|---|---|---|
| `tellTarget "/myMC"` … `end tellTarget` | `ruffleTellTarget(cl, cm, target, action)` | The bridge rewrites contained gotoFrame/stop/play/setVariable calls into target-prefixed Ruffle ops; classic AS1 `tellTarget` semantics. |

### `callFunction` / Flash methods

ExternalInterface-style invocation of an AS-side function:

```lingo
result = sprite(N).fooMethod(1, "two", [3, 4])
```

→ `ruffleCallFunction(cl, cm, "fooMethod", argsXml)`. Args are encoded as
`flash:` XML (the same format Director's official Flash Asset Xtra used)
and decoded inside Ruffle. The return value is unwrapped: strings,
numbers, booleans become Lingo primitives; objects become a
`FlashObjectRef` for further property access.

### Property chains via `FlashObjectRef`

When Ruffle returns an object reference (e.g. `_root.someMC`), the WASM
side wraps it in a `FlashObjectRef` carrying the path string. Lingo
property access (`flashObj.x`, `flashObj.foo.bar`) walks the path one
hop at a time:

- `FlashObjectDatumHandlers::get_prop` calls
  `ruffleGetVariable(cl, cm, "<path>.<prop>")` and decides the result
  type at runtime (string / int / float / bool / nested object).
- `FlashObjectDatumHandlers::call` calls `ruffleCallFunction` with the
  full dotted path.

The `__ruffle_path:` marker (visible in `FlashObjectRef.to_string()`)
is how Lingo `string(flashObj)` reports the inspector form.

### `setCallback(flashObj, "asMethod", "lingoHandler", lingoTarget)`

Registers a callback so that **ActionScript can call Lingo back**
(via Flash's `ExternalInterface.call("asMethod", …)`). Implementation:

1. Lingo invokes `sprite(N).setCallback(...)`.
2. WASM (sprite.rs) calls `ruffleRegisterLingoCallback_dirplayer(cl,
   cm, asMethod, lingoHandler, target_kind, target_id)`.
3. The JS bridge stores the mapping and registers an
   `ExternalInterface.addCallback(asMethod, fn)` inside Ruffle,
   where `fn` packages the AS args as base64-JSON and posts them to
   `window.triggerLingoCallbackOnScript(...)`.
4. `triggerLingoCallbackOnScript` is a thin shim that decodes and
   forwards into the WASM-exported
   [`trigger_lingo_callback_on_script`](../blob/main/vm-rust/src/lib.rs#L778),
   which finds the script by `(cl, cm)` and runs the handler with the
   decoded args.

---

## Frame buffer ↔ Director sprite

`flashPlayerManager.startFrameCapture()` runs a `requestAnimationFrame`
loop that reads pixels from Ruffle's internal canvas via
`ctx.getImageData()` and pushes the RGBA bytes to WASM. The WASM side
([vm-rust/src/lib.rs](../blob/main/vm-rust/src/lib.rs#L643)) keeps a small map:

```rust
player.flash_frame_buffers: HashMap<(i32, i32), BitmapRef>
```

When `(cast_lib, cast_member)` already has an associated `BitmapRef`,
the existing bitmap is updated in place (so the `Bitmap` ID is stable
and the texture cache can keep its entry). Otherwise a new bitmap is
allocated.

The score renderer
([rendering.rs](../blob/main/vm-rust/src/rendering.rs)) and the WebGL2 pipeline
([rendering_gpu/webgl2/mod.rs](../blob/main/vm-rust/src/rendering_gpu/webgl2/mod.rs))
treat this entry as a regular bitmap source for the sprite — so ink,
blend, rotation, and skew all work on Flash sprites the same way they
work on bitmap sprites.

---

## SWF signature handling

Director embeds the raw SWF inside its own cast-member chunk, sometimes
with a small header prefix. Before handing data to Ruffle, the bridge
scans the first bytes for the SWF magic `FWS` / `CWS` / `ZWS` and
slices from that offset. If no signature is found, the load is aborted
with a warning — Ruffle would fail anyway.

This handles legacy Director files that wrap the SWF data; the Director
Xtra used to do the same scan.

---

## XMLSocket / network plumbing

Ruffle's AS sockets (XMLSocket, the `Socket` AS3 class, ActionScript
`SOCKET` events) are routed through dirplayer's
**socket proxy bridge**, not opened directly:

1. AS calls `XMLSocket.connect("host", port)`.
2. Ruffle's `socketProxy` config (set on every Ruffle instance from
   [`getSocketProxyConfig()`](../blob/main/src/services/flashPlayerManager.ts#L99))
   maps `(host, port)` → a WebSocket URL.
3. Ruffle opens that WebSocket; a server-side TCP relay forwards bytes
   to the original target.

The same `socketProxy` array is used by dirplayer's own Multiuser Xtra
sockets via `window.dirplayerResolveSocketUrl`. See
[Polyfill / Embedding → `socketProxy`](Polyfill---Embedding#socketproxy).

The JS-side `fetchRewriteRules` ([applyFetchRewrite()](../blob/main/src/services/flashPlayerManager.ts#L44))
also intercepts `fetch()` calls to rewrite host/port — used when a SWF
hard-codes URLs that aren't reachable from the dev page.

---

## Currently implemented vs. not yet

### ✅ Implemented

- `gotoFrame`, `stop`, `play`, `rewind`, `hold`, `callFrame`,
  `isPlaying`, `frameCount`, `currentFrame`, `findLabel`
- `getVariable`, `setVariable` (timeline `/:` paths and target-prefixed)
- `callFunction` / dotted method invocation, with ExternalInterface-XML
  argument encoding
- Numeric `getFlashProperty` / `setFlashProperty` (props 0–21)
- `tellTarget` / `endTellTarget`
- `setCallback` (AS → Lingo callback registration)
- `hitTest` (bounding-box)
- Frame buffer capture → Director compositing (ink, blend, rotation,
  skew supported via the bitmap path)
- Multiple Flash instances per movie keyed on `(cast_lib, cast_member)`
- SWF magic detection (FWS / CWS / ZWS)
- XMLSocket via `__dirplayerFlashConfig.socketProxy`
- Fetch rewrites via `__dirplayerFlashConfig.fetchRewriteRules`
- Loading-state gate
  ([`isFlashLoading`](../blob/main/src/services/flashPlayerManager.ts#L734)) so the
  WASM frame loop knows to wait for a Flash instance to come up before
  scripting it

### ⚠ Partial

- **`hitTest`** is bounding-box only — Director's `hitTest` returned
  `0` (transparent) / `1` (frame) / `2` (drawing) / `3` (clickable
  shape); we always return a single boolean.
- **Numeric Flash properties 22+** (extended set in MX2004) are not
  mapped — the bridge silently no-ops on unknown `propNum`.
- **`tellTarget`** rewrites are limited to the subset of inner
  commands we forward; complex AS1 dialects with computed targets
  may not match Director's exact resolution.

### ❌ Not implemented

- **AS3-only ExternalInterface argument types beyond JSON-able
  primitives** — for example AS3 `ByteArray`, MovieClip references
  passed as arguments, etc. Strings / numbers / booleans / arrays /
  plain objects work.
- **`stageToFlash` / `flashToStage`** coordinate transforms — these
  haven't come up in the games we run; raise an issue with a
  reproducer if you hit one.
- **`viewScale`, `originMode`, `streamMode`, `loop`,
  `actionsEnabled`, `bufferSize`, `imageEnabled`, `static`** member
  properties — most are no-ops; we always render with `autoplay: on`,
  `unmuteOverlay: hidden`, `splashScreen: false`.
- **Direct WebGL renderer for Flash content** — we force Canvas2D so
  we can read pixels back. A future fast path would render Ruffle to
  a separate WebGL FBO and texture-share with dirplayer's GL context.

---

## Files of interest

| File | Role |
|---|---|
| [src/services/flashPlayerManager.ts](../blob/main/src/services/flashPlayerManager.ts) | Whole JS bridge: instance lifecycle, frame capture, every `window.ruffle*` shim |
| [vm-rust/src/player/handlers/datum_handlers/sprite.rs](../blob/main/vm-rust/src/player/handlers/datum_handlers/sprite.rs) | Flash sprite Lingo methods (`gotoFrame`, `getVariable`, `callFunction`, `setCallback`, …) |
| [vm-rust/src/player/handlers/datum_handlers/flash_object.rs](../blob/main/vm-rust/src/player/handlers/datum_handlers/flash_object.rs) | `FlashObjectRef` property/method access — bridges chained AS1/AS2 object references |
| [vm-rust/src/lib.rs](../blob/main/vm-rust/src/lib.rs) | `trigger_lingo_callback_on_script` (AS → Lingo callback entry point) + Flash frame buffer ingestion |
| [polyfill/src/standalone.tsx](../blob/main/polyfill/src/standalone.tsx) | Polyfill init: loads Ruffle relative to the polyfill script (or `data-ruffle-url`) |

---

## Debugging tips

- **Set `__dirplayerFlashConfig.logLevel = "info"` or `"debug"`** to
  get Ruffle's own log output mixed into the console (see
  [Polyfill / Embedding](Polyfill---Embedding#loglevel)).
- **Loading state** — if Lingo accesses a Flash sprite before its SWF
  has finished initialising, the bridge sets a `flashAccessBeforeReady`
  flag so the next frame waits. Check `isFlashLoading()` from the
  console to see if anything's still pending.
- **Frame capture not running?** Ensure the SWF actually rendered a
  canvas (Ruffle creates `<canvas>` inside the player's shadow root or
  light DOM). The bridge looks in both; if neither has a canvas after
  500 ms, capture won't start.
- **`__vm` console helpers** — see
  [Debug Console Commands](Debug-Console-Commands). There's no
  Flash-specific helper yet; if you need one (e.g. dump current
  Flash instance state), file an issue.