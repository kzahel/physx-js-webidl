# feat/batch-transform-readback

Proposal for fabmax/physx-js-webidl + fabmax/PhysX: add a batch
transform readback API that collapses N boundary crossings per frame
(one per active body) into a single wasm call that writes packed
poses into a caller-provided `Float32Array`.

## Patches

Both apply against fabmax/PhysX (the submodule under `PhysX/`):

- `0001-webidl-add-PxScene_writeActiveTransforms-for-batch-t.patch`
  the feature itself. One IDL line, one inline impl next to
  `PxScene_getActiveActors`, and one `EXPORTED_RUNTIME_METHODS`
  tweak so callers can reach `HEAPF32` / `HEAPU32` / `_malloc` /
  `_free` from JS.

- `0002-emscripten-silence-lifetime-safety-warnings-on-em-5..patch`
  unrelated build hygiene — em++ 5.x emits
  `-Wlifetime-safety-*-tu-suggestions` on stock PhysX headers and
  PhysX's `-Werror` breaks the build. The pinned Docker toolchain
  (em 4.0.19) doesn't emit these warnings so this patch is a no-op
  there. Skip if you stay on 4.0.19.

## Usage from JS

```js
const scratch = PhysX._malloc(maxBodies * 8 * 4);
// ... every frame:
const n = PhysX.SupportFunctions.prototype.PxScene_writeActiveTransforms(
  scene, scratch, maxBodies
);
const f32 = PhysX.HEAPF32, u32 = PhysX.HEAPU32;
const base = scratch >>> 2;
for (let i = 0; i < n; i++) {
  const o = base + i * 8;
  const ptrBits = u32[o];              // actor pointer, reinterpreted
  const mesh = ptrToMesh.get(ptrBits); // preindexed Map<ptr, meshIdx>
  if (mesh === undefined) continue;
  // positions: f32[o+1..o+3], quaternion: f32[o+4..o+7]
}
```

Stride is 8 floats per body: `[ptrAsFloat, px, py, pz, qx, qy, qz, qw]`.
The stored pointer is a stable per-actor ID (PhysX never moves actor
allocations), so a Map built at spawn time continues to resolve for the
life of the body.

## Caveat

The current impl guards `actors[i]->is<PxRigidDynamic>()` and `continue`s
on non-dynamics, but still returns the total slot count — a non-dynamic
active actor would leave a stale row. Scenes with only dynamic bodies
(the common `eENABLE_ACTIVE_ACTORS` case) are unaffected. For mixed
scenes it'd be cleaner to pack-and-return the real count, or zero the
pointer slot so JS `continue`s.

## Measured benefit

Apple M4 Pro, Chromium 147, PhysX 5.6.1 rebuilt locally with em 5.0.4.
Grid of N×N×5 dynamic boxes falling onto a static plane, fixed 60 Hz,
InstancedMesh render, 180-frame recording window.

| bodies | stock sync (ms) | batch sync (ms) | speedup |
|-------:|----------------:|----------------:|--------:|
|    500 |           0.153 |           0.082 |   1.87× |
|   1125 |           0.583 |           0.096 |   6.10× |
|   2000 |           0.926 |           0.105 |   8.82× |
|   3125 |           1.227 |           0.134 |   9.16× |
|   4500 |           1.541 |           0.169 |   9.12× |
|   6125 |           1.854 |           0.211 |   8.81× |
|   8000 |           2.499 |           0.287 |   8.70× |
|  10125 |           3.294 |           0.333 |   9.90× |

Stock per-frame work = `getActiveActors` + N × (`getGlobalPose` +
`t.p.{x,y,z}` + `t.q.{x,y,z,w}`) ≈ 11N boundary crossings and ~5N
short-lived JS wrappers. Batch is 1 crossing + one typed-array scan —
the JS-side loop stays in the same order of magnitude regardless of
body count. The sublinear growth of the batch column (~4× cost for
20× bodies) is mostly raw CPU work; boundary overhead is effectively
gone.

Expected to matter more on phones / slower JS engines where each
crossing is proportionally more expensive.
