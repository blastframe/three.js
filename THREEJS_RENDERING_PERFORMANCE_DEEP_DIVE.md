# Three.js Rendering Performance Deep Dive

## How Three.js Stays Fast in JavaScript, WebGL and WebGPU, and What a Custom Animation Player Can Learn From It

### 1. Executive Summary

This study dissects the Three.js renderer at the source level (revision `8b06406b`, version `0.185.0`, `dev` branch, analyzed 2026-08-21). The headline findings:

1. **Three.js ships two completely different renderer architectures in one package.** The classic `WebGLRenderer` (`src/renderers/WebGLRenderer.js` + `src/renderers/webgl/*`) is an immediate-mode state machine: per-object JS orchestration, per-call GL state emission guarded by a "current value" cache, per-material program cache keyed by ~40 scalar parameters. The new "common" architecture (`src/renderers/common/Renderer.js` + a pluggable `Backend`) — used by `WebGPURenderer` with either a real WebGPU backend (`src/renderers/webgpu/WebGPUBackend.js`) or a WebGL2 fallback backend (`src/renderers/webgl-fallback/WebGLBackend.js`) — is a **retained, versioned, dependency-tracked renderer** that was built from the ground up (June 2024, #28650) around the WebGPU object model. Nearly all of the interesting performance engineering lives in the common architecture; the classic renderer is included for backwards compatibility and still matters for the WebGL-only deployment path.

2. **The central trick of the common renderer is the `RenderObject` + `NodeMaterialObserver` incremental-update model.** Every visible object+material+render-context+lights combination maps (through a WeakMap-chain `ChainMap`) to a persistent `RenderObject`. Before each draw, `NodeMaterialObserver.needsRefresh()` classifies the object as `NONE`, `SHARED`, or `FULL` by comparing version counters (world matrix, material snapshot, geometry attribute ids/versions, drawRange, morph influences, instancing/batching texture versions, light-map versions). A static scene with plain materials then costs *one* matrix `.equals()` per object per frame and **no binding, no pipeline, no node work** (`Renderer.js:3859-3897`, `NodeMaterialObserver.needsRefresh`). This was introduced as a targeted performance fix in PR #34162 (merged 2026-08-06, ~2 weeks before this analysis): "This PR is not only a functional fix… it's also a performance improvement since we don't issue a full refresh per node material builder when we only need the shared UBOs to be updated."

3. **Everything is cached structurally, not by identity, wherever the GPU object is expensive.** Shader *code* is the key for `GPUShaderModule`s (`Pipelines.programs.{vertex,fragment,compute}: Map<code, ProgrammableStage>`). Pipeline identity is `stageVertex.id + ',' + stageFragment.id + ',' + getRenderCacheKey(renderObject)` where the state key is a join of ~29 material/renderer/geometry scalars (`WebGPUBackend.getRenderCacheKey`) — so two objects sharing a material and geometry share one `GPURenderPipeline`. Bind-group *layouts* are cached by `hashString(JSON.stringify(entries))` across all bind groups (`WebGPUBindingUtils._bindGroupLayoutCache`); `GPUBindGroup`s are cached per (texture-id-list, summed-texture-versions) pair; **samplers** are cached by a filter/wrap/anisotropy string key; **texture views** are cached per (width, height, layers, mipCount, baseMip). Uniform buffers upload only *dirty ranges* (snapshot-compare per uniform in `UniformsGroup.update()`, then merged contiguous `writeBuffer` calls in `WebGPUBindingUtils.updateBinding` — PR #33813).

4. **Pipeline creation is kept out of the animation frame by two mechanisms.** (a) In steady state it never happens: `Pipelines._needsRenderUpdate` early-outs on a 25-field state diff, and the render-object cache key only changes on structural material/geometry/lighting change. (b) When it must happen, `createRenderPipeline` runs *synchronously* with a `pushErrorScope('validation')` and the object simply **is not drawn until the pipeline resolves** (`Pipelines.isReady` guard in `_renderObjectDirect`), or, via `renderer.compileAsync()` / `compileComputeAsync()`, the whole scene is pre-walked with `createRenderPipelineAsync`, an async node-graph build (`buildAsync`) and `yieldToMain()` between objects so precompilation doesn't freeze the page.

5. **Render bundles are a first-class retained-mode citizen.** A `BundleGroup` (a `Group` with `static = true` and a `version` counter) is recorded into a `GPURenderBundle` once; while its `version` is unchanged and the context is unchanged, the renderer **skips traversing its entire subtree** (`_projectObject` short-circuit) and replays the bundle with a single `executeBundles()` call per pass. Invalidation is deliberately coarse: `bundleGroup.version !== renderBundleData.version` (set `needsUpdate = true` to bump). Cost: bundles can't use viewport changes or occlusion queries inside them, and the WebGL fallback backend ignores them (draws objects normally).

6. **On the WebGL side, the entire optimization budget is "don't call GL again."** `WebGLState` mirrors every mutable GL state point in closure variables (`currentProgram`, `currentBlendSrc/Dst/Equation`, `currentColorMask`, `currentDepthFunc`, `currentStencil*`, `currentBoundTextures[slot]`, …) and only emits `gl.*` calls on change. Uniform `setValue` implementations keep a per-uniform value cache and skip `gl.uniform*v` when equal; matrices compare through pooled `Float32Array`s. VAOs are cached per (geometry, program, material, wireframe) and bound only on change. Attribute buffers are allocated once (`texStorage`-style: `bufferData` once, `bufferSubData` after) and *update ranges are merged in place* before upload (a GC-conscious merge loop explicitly commented as a measured improvement). Textures are shared across `Texture` objects with identical parameter cache keys (refcounted), with `texStorage2D` allocation once and `texSubImage2D` updates thereafter. Programs are cached per material in a `Map<cacheKey, WebGLProgram>` plus a global `programsMap`, with shader *stages* (compiled `GLSL` → `WebGLShaderStage`) deduplicated in a refcounted `WebGLShaderCache`.

7. **GPU-side, the common renderer exploits: MSAA with `GPUStoreOp.Discard` for non-stored multisampled buffers; `Load`/`Clear` chosen per attachment per frame; reversed-Z via `EXT_clip_control` (WebGL) / native coordinate handling; hardware occlusion queries with a two-buffer resolve (QUERY_RESOLVE buffer + fresh MAP_READ buffer, async `mapAsync` result consumed next frame); timestamp query pools with a fixed 2048-entry query set and async resolution; GPU compare-function depth textures for PCF shadows (WebGL path); multi-draw emulation for `BatchedMesh` (native `WEBGL_multi_draw` when available, per-draw uniform `_gl_DrawID` when not); indirect draw (`drawIndirect`/`drawIndexedIndirect`) exposed via `geometry.indirect`; and an always-on internal HalfFloat `frameBufferTarget` + separate output pass for tone mapping/color space on canvas rendering.**

8. **What Three.js does *not* do (and where a custom animation renderer can go further):** no persistent command-buffer/queue-level caching (a new `GPUCommandEncoder` per render context per frame); no indirect *dispatch/draw count* workflows beyond the opt-in `IndirectStorageBufferAttribute`; no GPU-driven culling (occlusion is query-based and opt-in per object; frustum culling is CPU); no cluster/visibility compute in core (only an example TSL module, `ClusteredLightsNode`); no texture-resident animation data by default (morp/skinning/instancing data round-trips through CPU buffers); pipeline *layouts* are recreated per pipeline (a `createPipelineLayout` per new `GPURenderPipeline`); bind groups are per-render-object shared but recreated whenever *any* texture identity/version in the group changes; and shader compilation, while async-capable, still happens on the main thread (node build) with `yieldToMain()` pacing rather than workers.

9. **The most transferable ideas for a custom animation player** (detailed in §28–§31): (a) retained draw objects with *version-counter-diffed* refresh classification (NONE/SHARED/FULL) so an unchanged frame is nearly free per object; (b) structural cache keys (shader code, state-vector, layout entries) with refcounted GPU objects instead of identity-keyed maps; (c) dirty-range uniform/attribute upload with range merging; (d) per-frame vs per-render vs per-object *deduplication scopes* for update callbacks (Three.js `NodeUpdateType.FRAME/RENDER/OBJECT` + `renderId`/`frameId`); (e) render-bundle/retained-subtree replay with a single `version` counter as the invalidation signal; (f) precompilation as an explicit API that walks the same scene graph so cache keys match the render path; (g) on WebGL, a full state-mirror to suppress redundant calls; (h) treating "static" as a first-class scene-graph flag that unlocks the cheapest code path.

---

### 2. Repository Revision and Methodology

| Item | Value |
|---|---|
| Repository | `https://github.com/blastframe/three.js` (fork of `mrdoob/three.js`) |
| Branch | `arena/01a02496-three-js` (branched from `dev`) |
| Commit SHA | `8b06406bfbde7b6ecd41f3f3b7d657d61d44d230` ("FBXLoader: Use global `URL` instead of `window.URL`. (#34328)") |
| Package version | `0.185.0` (`package.json`) |
| Date of analysis | 2026-08-21 |
| Entry points studied | `src/Three.WebGPU.js`, `src/Three.WebGPU.Nodes.js` (WebGPU/common), `src/Three.WebGL.js` (classic `WebGLRenderer`) |

**Method.** Every claim below was traced to source in this revision. For a handful of historical questions (Phase 17) I deepened the local shallow clone to 5,502 commits of `dev` and inspected commit messages, and used the GitHub API (`gh pr view`) for PR #34162 ("Introduce refresh types for render objects", merged 2026-08-06) and #33813 ("Merge update ranges if possible", merged 2026-06-15) where the PR body explains intent. No benchmark was executed in this environment (no browser GPU); consequently **all performance conclusions are labeled Observed (source) or Inferred (consequence)** — none are Measured. Where Three.js itself documents a measured motivation in a comment (e.g. the in-place update-range merge in `WebGLAttributes.updateBuffer`), it is quoted and treated as upstream-measured.

**Notation.** `Observed` = directly in source. `Inferred` = strong performance consequence. `Measured` = evidenced by a benchmark (upstream or this study). `Recommended` = proposed for your player.

---

### 3. Renderer Architecture

#### 3.1 The two architectures

```
src/
├── Three.WebGL.js                → classic WebGLRenderer (self-contained, ~20,000 lines w/ webgl/*)
├── Three.WebGPU.js               → common Renderer + WebGPUBackend (+ WebGLBackend fallback)
├── Three.WebGPU.Nodes.js         → same, but node-materials-only (BasicNodeLibrary)
├── renderers/
│   ├── WebGLRenderer.js          ← CLASSIC: IIFE-style closure renderer (3,762 lines)
│   ├── webgl/                    ← classic support modules (WebGLState, WebGLPrograms,
│   │                               WebGLProgram, WebGLShaderCache, WebGLBindingStates,
│   │                               WebGLAttributes, WebGLTextures, WebGLUniforms,
│   │                               WebGLUniformsGroups, WebGLObjects, WebGLRenderLists,
│   │                               WebGLLights, WebGLShadowMap, WebGLClipping, …)
│   ├── common/                   ← NEW: backend-agnostic renderer (17k lines)
│   │   ├── Renderer.js           (4,002 — frame driver)
│   │   ├── Backend.js            (interface: init, beginRender, draw, createPipeline…)
│   │   ├── RenderList(s).js      (per scene+camera retained lists, pooled render items)
│   │   ├── RenderObject(s).js    (per object+material+context+lights retained draw objects)
│   │   ├── Pipelines.js          (shader-stage + pipeline caches, refcounted)
│   │   ├── Bindings.js           (bind-group lifecycle, per-frame dirty update)
│   │   ├── Attributes.js, Geometries.js
│   │   ├── Textures.js, Sampler.js, SampledTexture.js, Storage*.js
│   │   ├── RenderContext(s).js   (per attachment-state retained pass context)
│   │   ├── RenderBundle(s).js, BundleGroup.js
│   │   ├── Lighting.js           (one LightsNode per scene, WeakMap-cached)
│   │   ├── ClippingContext.js    (cacheKey = "id:intersections:unions")
│   │   ├── Animation.js          (rAF loop, NodeFrame.frameId++)
│   │   ├── Info.js, QuadMesh.js, Background.js, CanvasTarget.js
│   │   └── nodes/NodeManager.js  (node-graph build cache, per-render-object)
│   ├── webgpu/                   ← WebGPU Backend + utils + WGSLNodeBuilder
│   │   ├── WebGPUBackend.js      (3,285)
│   │   ├── WebGPURenderer.js     (entry; getFallback → WebGLBackend)
│   │   ├── utils/ (WebGPUPipelineUtils, WebGPUBindingUtils, WebGPUAttributeUtils,
│   │   │           WebGPUTextureUtils, WebGPUTimestampQueryPool, WebGPUUtils, …)
│   │   ├── nodes/WGSLNodeBuilder.js (2,753 — node graph → WGSL)
│   │   └── descriptors/          (resettable GPU* descriptor objects, reused per frame)
│   └── webgl-fallback/           ← WebGL2 Backend implementing the common Backend interface
│       ├── WebGLBackend.js       (2,945)
│       ├── utils/ (WebGLState, WebGLTextureUtils, WebGLAttributeUtils, …)
│       └── nodes/GLSLNodeBuilder.js
└── materials/nodes/manager/NodeMaterialObserver.js  ← the incremental-update monitor
```

Observed: `WebGPURenderer`'s constructor (`WebGPURenderer.js:53-107`) picks `WebGPUBackend` and registers `getFallback: () => new WebGLBackend(parameters)`; `Renderer.init()` (`Renderer.js:784-860`) calls `backend.init(renderer)` and on failure invokes `_getFallback(error)` and re-inits — so the *same* `Renderer` object (same caches, same scene walk) runs on either backend. The classic `WebGLRenderer` shares **no** code with the common architecture (its `webgl/*` modules are distinct re-implementations; e.g. two `WebGLState` files: `src/renderers/webgl/WebGLState.js` (1,370 lines, classic) and `src/renderers/webgl-fallback/utils/WebGLState.js` (1,507 lines, fallback, adds `hardwareClippingPlanes` and `setMRTBlending`)).

#### 3.2 Common-architecture boundaries

```text
Scene/Object model (Object3D, Mesh, InstancedMesh, BatchedMesh, Sprite, LOD, Group, BundleGroup, Light)
    │  scene.updateMatrixWorld()            (only if scene.matrixWorldAutoUpdate)
    ▼
Scene traversal — Renderer._projectObject() (Renderer.js:3246)
    │  visible → layers.test(camera.layers) → frustumCulled/intersectsFrustum(frustum)
    │  LOD.update(camera)  •  Light → renderList.pushLight()
    │  BundleGroup → subtree traversed ONLY if bundle version changed (short-circuit)
    ▼
Render-list construction — RenderList (per scene+camera+lights, ChainMap-retained)
    │  renderItems array REUSED across frames (getNextRenderItem overwrites fields)
    │  push → opaque | transparentDoublePass | transparent (transmission+DoubleSide)
    │  z from boundingSphere→world→projScreen (only when sortObjects)
    ▼
Sorting — painterSortStable / reversePainterSortStable (groupOrder, renderOrder, z, id)
    │  (skipped when sortObjects === false)
    ▼
RenderObject construction/reuse — RenderObjects.get(object, material, renderContext, lightsNode)
    │  ChainMap[object, material, renderContext, lightsNode] → RenderObject (WeakMap chain)
    │  hit: update camera/clipping refs; geometry swap? ; material version / needsUpdate →
    │       dispose+recreate OR version-only bump
    ▼
Node/material/shader preparation — NodeMaterialObserver.needsRefresh()
    │  NONE | SHARED | FULL
    │  FULL:   nodes.updateBefore + geometries.updateForRender + nodes.updateForRender + bindings.updateForRender
    │  SHARED: nodes.updateBefore + nodes.updateForRender + bindings.updateSharedForRender
    │  NONE:   nothing (still: pipelines.updateForRender → state-diff early-out)
    ▼
Bindings — Bindings._update(bindGroup): per-binding updateGroup/update();
    │  uniform dirty-range upload; texture generation change → bind-group recreate;
    │  sampler key change → recreate; storage attribute swap → recreate
    ▼
Pipeline selection — Pipelines._needsRenderUpdate (25-field diff) → cache hit
    │  key = stageVertex.id + ',' + stageFragment.id + ',' + getRenderCacheKey(ro)
    │  miss: shader-module dedup (by code) + GPURenderPipeline (sync or async) + isReady gate
    ▼
Backend — WebGPUBackend.draw() / WebGLBackend.draw()
    │  currentSets cache: setPipeline/setBindGroup/setVertexBuffer/setIndexBuffer on change only
    │  stencil ref / blend constant cached; occlusion query bracketing; multi-draw (BatchedMesh)
    ▼
WebGPU / WebGL implementation
    │  WebGPU: GPURenderPassEncoder (one pass per render context), executeBundles, draw*/draw*Indirect
    │  WebGL2: immediate GL calls, state-mirror suppression, VAO bind, bufferSubData
    ▼
GPU command submission
    WebGPU: queue.submit([encoder.finish()]) per render context (WebGPUBackend.finishRender)
    WebGL:  implicit (GL is immediate; no queue)
Post-frame cleanup
    RenderList.finish() (lightsNode.setLights; null out stale render items)
    Lighting.finishRender (restore lights array); nodeFrame.renderId restored
    info autoReset happens in Animation.start (per frame), not per render()
```

Observed details worth noting:

- **`RenderList` is keyed by `[scene, camera, lighting]`** (`RenderLists.get`), retained in a `ChainMap` (nested WeakMaps — no string hashing of object identities, no GC of unreachable entries beyond WeakMap semantics). Stale-list cleanup: lists unused for >10 frames are `clear()`ed (null out render item references) and removed from the `_activeLists` bookkeeping set (`RenderLists.update`).
- **`RenderContext` is keyed by a string** `count:format:type:samples:depthBuffer:stencilBuffer-mrtId-callDepth` (`RenderContexts.get`) — retained indefinitely (small). Its own cache key (used by the WebGPU render-pass descriptor cache) is `hashArray([activeCubeFace, activeMipmapLevel, ...textures.id])`.
- **`RenderObject` chain keys are `[object, material, renderContext, lightsNode]`** — so the *same mesh drawn to two targets or under two light sets* gets distinct render objects (correct, since pipelines/bindings differ), but the *same* render object (and its bindings, pipelines, shader stages) is reused across frames.

#### 3.3 Where the classic renderer differs structurally

Classic `WebGLRenderer.render()` (`WebGLRenderer.js:1630-1830`): same traversal (`projectObject`, 1853) and same pooled render items (`WebGLRenderLists.getNextRenderItem`), but there is **no RenderObject**: each render item goes straight into `renderObject()` → `renderBufferDirect()`, which per call does `setProgram()` (parameter object rebuilt each call via `programCache.getParameters`, then cached by string key), `state.setMaterial`, `bindingStates.setup` (VAO), and the draw. There is no refresh classification; instead every per-object cost is "compare cached GL state, emit if different" plus per-object matrix math (`object.modelViewMatrix.multiplyMatrices(camera.matrixWorldInverse, object.matrixWorld)` + normal matrix, executed unconditionally per object per frame).

---

### 4. One Frame, End to End

#### 4.1 WebGPU path (common `Renderer` + `WebGPUBackend`)

Entry: `renderer.render(scene, camera)` → `_renderScene(scene, camera, useFrameBufferTarget = true)` (`Renderer.js:1499`, `1657`).

1. **Frame buffer target selection.** `_getFrameBufferTarget()` (`Renderer.js:1564`): when rendering to the canvas (no `setRenderTarget`), the scene renders into a retained internal `RenderTarget` (`_frameBufferTargets.get(canvasTarget)`), allocated once per canvas, `type: outputBufferType` (default `HalfFloatType`), with the canvas's samples/depth/stencil. Observed comment at `_renderOutput` (`Renderer.js:1962`): tone mapping and color space conversion "is done in a separate render pass and not inline to achieve more correct results" — i.e., a **fullscreen quad output pass** (`_quadCache` per output texture, fragment node swapped only when `getOutputCacheKey()` = `toneMapping + currentColorSpace + xr.isPresenting` changes) runs after the scene pass. `needsFrameBufferTarget` (getter, `Renderer.js:2612`) is false when an external `output` pipeline (RenderPipeline) is driving, letting post-processing chains render straight to their targets.
2. **State save/restore.** Previous `nodeFrame.renderId`, `_currentRenderContext`, `_currentRenderObjectFunction`, `_handleObjectFunction` saved (supports nested renders: cube faces, transmission, portals). `lighting.beginRender(scene)` pushes the scene's current lights array.
3. **Matrix/frustum prep.** `scene.updateMatrixWorld()` if `matrixWorldAutoUpdate`; `_updateCamera` (reversed-depth / coordinate-system migration only on first use); `_projScreenMatrix = projection × inverse(world)` into a module-scope temp; `_frustum.setFromProjectionMatrix` (module temp). **Cost per frame: two matrix multiplies + frustum extraction — no per-object work yet.**
4. **Viewport/scissor.** `renderContext.viewportValue`/`scissorValue` computed (module temps `_screen`, `_vector4`); booleans `renderContext.viewport = !viewportValue.equals(screen)` so the backend only calls `setViewport`/`setScissorRect` when actually different (`WebGPUBackend.updateViewport` guarded in `beginRender`).
5. **Clipping context** `updateGlobal(scene, camera)` (plane arrays + `cacheKey = id:intersectionCount:unionCount` — cheap string, changes only when plane counts change).
6. **Render list.** `renderLists.update(nodeFrame.frameId)` (stale cleanup); `get(scene, camera, lighting)`; `begin()` (index reset, list `.length = 0` — **no allocations**); `_projectObject` walks the tree (see §5); `finish()` (`lightsNode.setLights(...)` — lights array rebuilt per render, but into reused arrays; stale render items nulled); `sort()` if `sortObjects` (typed comparison on pooled item fields).
7. **Render context fill.** `textures.updateRenderTarget` (only when size changed: `textureNeedsUpdate` diff vs `renderTargetData.width/height`); context gets `textures`, `depthTexture`, `width/height`, `occlusionQueryCount` (from render list), `fullscreenPass = scene.isQuadMesh`.
8. **`backend.beginRender(renderContext)`** (`WebGPUBackend.beginRender`, 882):
   - Occlusion: if `occlusionQueryCount > 0` destroy previous set/buffer, `device.createQuerySet({type:'occlusion', count})`, module-scope `_querySetDescriptor` reset.
   - Render-pass descriptor from `_getRenderPassDescriptor` — **cached** on `renderTargetData.descriptors[renderContext.getCacheKey()]`; rebuilt only when width/height/samples changed or external textures present; per-frame work is `descriptor.reset()` + setting `loadOp`/`storeOp`/`clearValue` on *reused* attachment objects. Load op `Clear` only if `renderContext.clearColor` (i.e. `autoClear` && `autoClearColor`); **`GPUStoreOp.Discard`** for MSAA color/depth/stencil when the target says `storeMultisampled*Buffer === false` (bandwidth save).
   - Timestamp query slot: `initTimestampQuery(RENDER, uid, descriptor)` (2-query window per render context from the global pool).
   - `device.createCommandEncoder(...)` (module-scope descriptor, label reset); `encoder.beginRenderPass(descriptor)`; viewport/scissor if flags set.
9. **Object processing.** `renderList.bundles` → `_renderBundles` → per bundle: if `bundleGPU === undefined || bundleGroup.version !== renderBundleData.version`: `backend.beginBundle` (swap `currentPass` to a `GPURenderBundleEncoder`), render its render list (each object through `_renderObjectDirect`), `backend.finishBundle` (store `bundleGPU`, record `version`); else skip all object work; finally `backend.addBundle` pushes the `GPURenderBundle` into `renderContextData.renderBundles`.
   Then `_renderObjects(opaque)` / `_renderTransparents` (transmissive DoubleSide objects get back+front double pass with `material.side` toggling).
   `_renderObjects` is a tight loop: destructure pooled item, call `_renderObjectFunction` (`renderObject`):
   - `object.onBeforeRender` (user hook),
   - `scene.overrideMaterial` handling (swap in override, copy alphaTest/displacement/etc.),
   - `_handleObjectFunction` = `_renderObjectDirect`:
     - `this._objects.get(...)` (chain-map hit; version/geometry bookkeeping per §3.2),
     - `refreshType = this._nodes.needsRefresh(renderObject)`:
       - **NONE** (static, plain material, unchanged): *zero* node/binding work;
       - **SHARED**: only shared UBO groups updated (`bindings.updateSharedForRender` — iterate bind groups, only bindings with `groupNode.shared === true`);
       - **FULL**: `nodes.updateBefore` (per-node `updateBefore`, deduped by FRAME/RENDER/OBJECT scope via `NodeFrame`), `geometries.updateForRender` (attribute version diff → `backend.updateAttribute`), `nodes.updateForRender` (per-node `update`: matrix copies into UBOs, texture version sync, etc.), `bindings.updateForRender` (per-binding dirty upload / recreate per §7).
     - `pipelines.updateForRender` → `_needsRenderUpdate` diff (25 fields) → usually no-op; else cache/create pipeline.
     - `if (pipelines.isReady(renderObject)) backend.draw(renderObject, info)` — the async-compile gate.
10. **`backend.draw`** (`WebGPUBackend.draw`, 2212): array cameras iterate sub-cameras (layers test, per-view viewport, per-camera-index bind group from a precomputed array); occlusion query begin/end bracketing (deduped per object); `_draw` (2019) does the **state-set suppression**: `currentSets.pipeline/bindingGroups[i]/index/attributes[i]` compared by reference, `setPipeline`/`setBindGroup`/`setIndexBuffer`/`setVertexBuffer` only on change; stencil reference and blend constant cached per render context; then `drawIndexed`/`draw` (or per-draw loop for `BatchedMesh` `_multiDrawStarts/Counts`, or `drawIndirect`/`drawIndexedIndirect` when `geometry.indirect` set).
11. **`backend.finishRender`** (`WebGPUBackend.finishRender`, 1396): `currentPass.executeBundles(renderBundles)` (all bundles of the frame, one call); end last occlusion query; `currentPass.end()`; occlusion results: `resolveQuerySet` → cached QUERY_RESOLVE buffer (by size) → fresh COPY_DST|MAP_READ buffer → `copyBufferToBuffer` → `resolveOccludedAsync` (`mapAsync` awaited, result WeakSet consumed on subsequent frames); **`submit(device, encoder.finish())`** — one queue submission per render context; mipmap generation for changed target textures.
12. **Output pass** (canvas rendering): `setRenderTarget(outputRenderTarget=null)` then `_renderOutput(frameBufferTarget)`: retained `QuadMesh` per output texture (cached, fragment node swapped only when output cache key changes), `autoClear = false`, nested `_renderScene` (the "second render call" — note `_callDepth` participates in the render-context key so nested contexts are distinct), then restore.
13. **Cleanup**: `nodeFrame.renderId` restored, `lighting.finishRender` pops lights array, `_callDepth--`.

**Every-frame vs on-change summary (WebGPU path):**

| Work | Every frame | Only on change |
|---|---|---|
| scene.updateMatrixWorld / camera matrices | yes (when autoUpdate) | — |
| render-list rebuild (traversal, z compute, sort) | yes (pooled items, no alloc) | — |
| lightsNode.setLights | yes (reused arrays) | — |
| per-object needsRefresh matrix .equals | yes | — |
| node/binding updates | only if refreshType ≠ NONE | object transform / material prop / attribute / texture version / lights |
| pipeline state diff | yes (25-field compare) | on diff: pipeline cache lookup/create |
| setPipeline/setBindGroup/setVertex* | only when the reference changed | — |
| uniform buffer uploads | only dirty ranges (snapshot compare) | uniform value change |
| attribute uploads | only `version` bump or DynamicDrawUsage | attribute.needsUpdate / usage |
| texture uploads | only `texture.version` bump | texture.needsUpdate / video frame |
| render pass descriptor build | cached; per-frame: reset + load/store ops | w/h/samples/external change |
| GPUBindGroup recreate | no (unless texture identity/version in group changed) | texture swap |
| GPURenderPipeline create | no (unless 25-field diff or shader code changed) | material/geometry/lighting structural change |
| command encoder + queue.submit | yes (1 per render context) | — |

#### 4.2 WebGL path (classic `WebGLRenderer`)

`render(scene, camera)` (`WebGLRenderer.js:1630`):

1. `_nodesHandler.renderStart` (only if NodeMaterial support compiled in); `output.begin` (WebGLOutput: internal HalfFloat RT **only when tone mapping is enabled** — `useOutput = output !== null && (target===null || XR) && output.begin(...)`; otherwise straight-to-canvas).
2. `scene.updateMatrixWorld()` / camera matrix update (same conditions as common).
3. `currentRenderState = renderStates.get(scene, stackLen); init(camera)` — per-scene state (lights instance, transmission RTs); `state.textureUnits = textures.getTextureUnits()`.
4. `_projScreenMatrix`, `_frustum`; `clipping.init(planes, localClippingEnabled)`.
5. `currentRenderList = renderLists.get(scene, stackLen); init()`; `projectObject` (same traversal shape as common — visible/layers/frustum/groups, pooled render items, `transmissive` list instead of doublePass); `finish()`; `_nodesHandler.updateLights`; `sort()`.
6. `background.addToRenderList`.
7. `info.render.frame++`; `autoReset → info.reset()` (classic resets *inside* render — unlike common, where the animation loop resets).
8. **Shadows**: `shadowMap.render(shadowsArray, scene, camera)` — per light: skipped when `shadow.autoUpdate === false && shadow.needsUpdate === false`; shadow RT created once (on null/type/size change); `shadow.updateMatrices` per rendered light per frame; per-face/cascade render with `MeshDepthMaterial`/`MeshDistanceMaterial` override.
9. `renderScene`: `setupLightsView(camera)` (per-camera light view matrices); clipping global state; viewport; `renderObjects(opaque)` → `renderObjects(transmissive)` → `renderObjects(transparent)`; each `renderObject()`: user hooks, **`object.modelViewMatrix.multiplyMatrices(camera.matrixWorldInverse, object.matrixWorld)` + `normalMatrix.getNormalMatrix(...)` per object**, DoubleSide-transparent double pass, `renderBufferDirect`:
   - `setProgram(camera, scene, geometry, material, object)`: `textures.resetTextureUnits()`; compute `fog/environment/colorSpace/toneMapping/morph/batching/instancing` flags; `needsProgramChange` chain (~18 conditions, all cheap scalar/identity compares); if unchanged → reuse `materialProperties.currentProgram`; else `getProgram` → `programCache.getParameters(...)` (builds a ~40-field parameters object each time — Observed allocation per *program change*, not per object) → `programCacheKey` string → `materialProperties.programs` Map hit (per material) else `acquireProgram` (compile + link, shader stages deduped in `WebGLShaderCache`).
   - **Refresh cascades**: `state.useProgram(program)` returns `true` only on actual change → sets `refreshProgram/Material/Lights`; `material.id !== _currentMaterialId` → `refreshMaterial`; camera change → `refreshMaterial/Lights`; light-probe-grid volume change per object → `refreshMaterial`.
   - Camera uniforms (`projectionMatrix`, `viewMatrix`, `cameraPosition`, `logDepthBufFC`, `isOrthographic`) uploaded **only when `refreshProgram || camera changed`**.
   - `state.setMaterial(material, frontFaceCW)`: cull/flipSided/blending/depth/stencil/polygonOffset/alphaToCoverage — each "set only if different" (§11).
   - `bindingStates.setup(object, material, program, geometry, index)`: VAO per (geometry, program, material, wireframe) from `bindingStates[geometry.id]`; `bindVertexArray` only on state change; attribute version diff → `setupVertexAttributes` (enable/pointer/divisor) only then.
   - `attributes.update(index, ELEMENT_ARRAY_BUFFER)` (version diff → `bufferData`/merged-`bufferSubData`), draw mode, `BatchedMesh` multi-draw (extension or per-draw `_gl_DrawID` uniform), `renderInstances` for `InstancedMesh`.
   - **Uniform upload**: `getUniformList(materialProperties)` (cached `seqWithValue` list, invalidated on program change) → `WebGLUniforms.upload(gl, seq, values, textures)` — each uniform's `setValue` compares its per-uniform cache and skips the GL call when unchanged; texture uniforms go through `setTexture2D/3D/Array/Cube` which only `uploadTexture` when `texture.version` changed (and only `bindTexture` when the slot's cached texture identity changed).
10. After all lists: `state.buffers.depth.setTest(true)/setMask(true)`, `color.setMask(true)`, `setPolygonOffset(false)` (restore).
11. `textures.updateMultisampleRenderTarget` (blit resolve) + `updateRenderTargetMipmap` (only when minFilter needs mips) for the current RT; `output.end` (copy-to-canvas quad) if `useOutput`; `onAfterRender`.

**Every-frame vs on-change (classic WebGL):**

| Work | Every frame | Only on change |
|---|---|---|
| traversal, sort, per-object modelView/normalMatrix | yes | — |
| program parameter rebuild | no — only when `needsProgramChange` | material version/lights/env/fog/clipping/instancing/skinning/morph/toneMapping/colorspace/batching |
| `gl.useProgram` | no — state mirror | program change |
| material state (blend/depth/stencil/cull…) | no — state mirror | value change |
| VAO bind | no — state mirror | (geometry, program, material) change |
| uniform GL calls | no — per-uniform value cache | value change |
| texture bind/upload | no — slot identity + version diff | texture change |
| buffer upload | no — version diff | attribute.needsUpdate |
| shadow re-render | no — per-light autoUpdate/needsUpdate | light/shadow change (matrices per rendered light per frame) |
| light uniforms (lit materials) | yes (WebGLLights state rebuilt every render; `state.version` bumped per render) | — |

#### 4.3 The WebGL fallback backend (`webgl-fallback/`) on the common architecture

Same `_renderScene` flow as 4.1 (identical traversal, render lists, render objects, observer, pipelines module), but the backend translates to immediate WebGL2:

- `WebGLBackend.draw()` (`WebGLBackend.js:1094`): per draw — `_bindUniforms` (per-binding `setValue` into the program's uniform/UBO slots, with the classic-style value caches in `utils/WebGLState.js`/`WebGLAttributeUtils.js`), `state.setMaterial(material, frontFaceCW, hardwareClippingPlanes)`, `state.useProgram(programGPU)` (state mirror), **VAO from `vaoCache[_getVaoKey(attributes)]`** — a *structural* key over the attribute list (shared across objects), index buffer, draw mode, occlusion queries via `gl.ANY_SAMPLES_PASSED` (created per query, results polled in `resolveOccludedAsync`), `BatchedMesh` via `WEBGL_multi_draw` when `hasFeature('WEBGL_multi_draw')` else per-draw uniform.
- **`needsRenderUpdate() { return false; }` and `getRenderCacheKey() { return '' }`** (`WebGLBackend.js:1360-1386`) — the fallback never invalidates its "pipeline": in WebGL, blend/depth/stencil/etc. are dynamic state set per draw, so the program is created once per (shader code, attribute layout) and never re-created. Observed comment: the cache key is not computed "because [state] is set dynamically".
- Compute is emulated with **transform feedback** (`_getTransformFeedback`, `beginCompute/compute/finishCompute`), so TSL compute shaders work on the fallback.
- BundleGroups render as normal objects (no `GPURenderBundle` exists in WebGL) — Observed: "the group can technically be rendered but without any performance improvements" (`BundleGroup.js` doc).

**Inferred**: the fallback exists so `WebGPURenderer` code (node materials, render pipelines, post-processing) runs unchanged on WebGL2 devices; the cost is per-draw uniform binding and state emission (like classic) inside a retained object model.

---

### 5. Scene Traversal, Culling and Render Lists

**Traversal** (`Renderer._projectObject`, common, `Renderer.js:3246-3400`; classic `projectObject`, `WebGLRenderer.js:1853` — nearly identical shape):

- Order of checks (cheapest first): `object.visible === false` → `object.layers.test(camera.layers)` (bitwise) → per-type: `isGroup` (groupOrder = renderOrder; `ClippingGroup` → nested `ClippingContext`), `isLOD` (`autoUpdate → lod.update(camera)`), `isLight` (push into render list for lights), `isSprite` / `isMesh` / `isLine` / `isPoints` → **`!object.frustumCulled || object.intersectsFrustum(frustum)`** (bounding-sphere vs 6 planes; `_frustum`/`_frustumArray` are module-scope temps refreshed once per render call).
- Sort z: only when `sortObjects === true`, project the bounding-sphere center (computed lazily: `if (geometry.boundingSphere === null) geometry.computeBoundingSphere()`) through `_projScreenMatrix` into `_vector4.z`.
- Multi-material meshes emit one render item per group (`group.materialIndex`), each checked for `material.visible`.
- **BundleGroup short-circuit** (common only): when the object `isBundleGroup` and the backend supports bundles, children are traversed into a *dedicated* render list keyed by `[bundleGroup, camera, lighting]`; if `renderBundleData.bundleGPU !== undefined && bundleGroup.version === renderBundleData.version`, **the entire subtree is never visited** and only `pushBundle({bundleGroup, camera, renderList})` runs. `Observed`.
- Lights: collected into `renderList.lightsArray` (push, no de-dup — one entry per light per render); `finish()` calls `lightsNode.setLights(lighting.enabled ? lightsArray : _emptyArray)` (frozen empty array). One `LightsNode` per scene is retained in `Lighting._lightsNodeMap` (WeakMap) — the lights *node* and its internal data structures persist across frames; only the light list is refreshed.

**Culling/visibility surface (what actually reduces submitted objects):**

| Mechanism | Where | Cost avoided |
|---|---|---|
| `visible` flag | traversal | subtree |
| `layers` (bitmask) | traversal | object |
| frustum culling (bounding sphere, opt-out via `frustumCulled = false`) | traversal | object |
| `material.visible` | push | render item |
| LOD | traversal picks visible child | child subtrees |
| occlusion queries (opt-in `object.occlusionTest = true`, common+fallback; *not* in classic) | render list count + draw-time `begin/endOcclusionQuery` | draws of fully occluded objects — **one frame late** (results resolved async, applied next frame; `isOccluded` consumed by the app via `renderer`/examples, e.g. `webgpu_occlusion.html`) |
| `BundleGroup.static` | traversal skip | entire static subtree walk |
| `object.static = true` (Object3D) | observer fast path (§7) | per-object refresh work (not the draw) |

Observed: there is **no GPU-driven culling in core** and **no software occlusion in classic**; occlusion queries require a query set created per render context per frame (`WebGPUBackend.beginRender`) and are counted once per object even if it produces multiple render items (`RenderList._lastOcclusionObject` de-dup).

**Render lists**: see §3.2. The de-duplication of work across objects in the list is real: `lightsNode.setLights` runs once; `background.update` once; the per-object cost of pushing is one pooled item field overwrite plus one frustum test.

---

### 6. JavaScript Hot-Path Design

Deliberate JS-overhead techniques found in source, with locations:

1. **Pooled render items** — `RenderList.getNextRenderItem` (common) and `WebGLRenderLists.getNextRenderItem` (classic): the `renderItems` array persists across frames; `begin()` resets only `renderItemsIndex` and list lengths; items are *overwritten in place*. `finish()` nulls out stale items past the index (breaks GC retention of scene objects). `Observed` — this is exactly the "no per-frame render-item allocation" pattern; for an animation player with a stable scene, the pool is effectively the same size every frame and never grows.
2. **Module-scope temporaries** — `Renderer.js`: `_scene`, `_drawingBufferSize`, `_screen`, `_frustum`, `_frustumArray`, `_projScreenMatrix`, `_vector4`, `_shadowSide`; `WebGLRenderer.js`: `_vector3/_vector4`, `_projScreenMatrix`, `_frustum`, `_viewport/_scissor` copies, `_currentClearColor/_currentClearAlpha`; `WebGPUPipelineUtils.js`: `_pipelineLayoutDescriptor`, `_renderPipelineDescriptor`, `_renderBundleEncoderDescriptor`, `_computePipelineDescriptor`; `WebGPUBindingUtils.js`: `_bindGroupDescriptor`, `_bufferDescriptor`, `_viewDescriptor`; `WebGPUAttributeUtils.js`/`WebGPUTextureUtils.js`: `_bufferDescriptor`, `_extent3D`, `_copyExternalImageSourceInfo/_destInfo`; `WebGPUBackend.js`: `_querySetDescriptor`, `_commandEncoderDescriptor`, `_viewDescriptor`, `_blendConstant`, `_clearValue`. **Reused descriptor objects are reset with `.reset()` after each GPU call** (custom `descriptors/*` classes exist precisely to be re-entrant). `Observed` — zero allocation per pipeline creation, bind group creation, or buffer write.
3. **`ChainMap`** — nested `WeakMap`s keyed by object references (no `Map` string hashing, no per-lookup key-string construction). The key array itself (`_chainKeys`) is a **module-scope reused array, nulled after each get/set** (`RenderObjects.js:8`, `RenderLists.js:8`, `RenderBundles.js:8`). `Observed`.
4. **`DataMap`** — `WeakMap<Object, {}>` one-level dictionaries for per-object backend data (`this.get(object)` returns the object's data record). Used by `Pipelines`, `Bindings`, `Attributes`, `Textures`, `NodeManager` and the backends' `get()` (backend data). `Observed`.
5. **Version counters instead of deep compares** — `material.version` (bumped by `needsUpdate`/property setters), `BufferAttribute.version`, `InterleavedBuffer.version`, `Texture.version`, `geometry.version` (bumped on attribute swap), `BundleGroup.version`, `Object3D.matrixWorldAutoUpdate` gate. The observer compares ~10 numbers + one `Matrix4.equals` per object per frame (§7). `Observed`.
6. **Numeric IDs** — `RenderObject.id` (module `_id++`), `ProgrammableStage.id`, `BindGroup.id`, `WebGLShaderStage.id`, `Texture.id`, `BufferAttribute.id` — used in cache keys (ints are cheap in `hashArray`/join) and for change detection (`renderObjectData.geometryId !== geometry.id`).
7. **Refcounting (`usedTimes`)** — `Pipeline.usedTimes`, `ProgrammableStage.usedTimes`, `BindGroupLayout.usedTimes`, `WebGLShaderStage.usedTimes`, WebGL texture `webglTextures[key].usedTimes`, `NodeBuilderState.usedTimes`. Decrement at `delete()`; destroy GPU object at 0. `Observed`.
8. **Per-render deduplication** — `NodeFrame.renderId` (increments per `render()` call) and `frameId` (per animation tick): `NodeFrame.updateBeforeNode/updateAfterNode/updateNode` honor `NodeUpdateType.FRAME/RENDER/OBJECT` so a node shared by N objects updates **once** per scope (`NodeFrame.js:147-240`). `NodeMaterialObserver.equals` gates the material snapshot comparison on `materialData._renderId !== renderId` and the geometry attribute scan on `geometryData._renderId !== renderId` — **N objects sharing a material/geometry pay the deep compare once per render call** (PR #33198, "NodeMaterialObserver: Speed up material comparisons"). `Observed`.
9. **Arrays cleared with `.length = 0`** — `RenderList.begin()` (5 arrays), `UniformsGroup.clearUpdateRanges`, `Binding.clearUpdateRanges`, `NodeUniform.updateRanges` (BufferNode), `_cacheKeyValues.length = 0` in `NodeManager.getCacheKey`. `Observed`.
10. **In-place range merge to avoid GC** — `WebGLAttributes.updateBuffer` sorts and merges `updateRanges` in the same array ("to reduce garbage collection between frames, we merge the update ranges in-place", upstream comment) and trims the tail. The WebGPU uniform path (`WebGPUBindingUtils.updateBinding`) assumes "update ranges arrive sorted and non-overlapping" (enforced by `UniformsGroup` pushing one range per uniform in layout order) and merges contiguous runs with *no allocation* (`WebGPUBackend`/`WebGPUBindingUtils`, PR #33813). `Observed`.
11. **Lazy initialization** — `Renderer` subsystems are `null` until `await init()` (`_attributes/_geometries/_nodes/…`); `RenderObject.getAttributes()` builds the attribute array on first use; `UniformsGroup.buffer` allocates on first access; `QuadMesh` geometry is a module singleton; `LightsNode` per scene on first `getNode`; `frameBufferTarget` on first canvas render; PMREM/`_quadCache` entries on first use. `Observed`.
12. **Branch specialization for object types** — `draw()`/`_draw` branch on `isBatchedMesh` / `isInstancedMesh` / `isPoints` / `isLine*` / `isMesh` once per draw; `RenderObject.getDrawParameters` handles the type-specific instance counts. `Observed`.
13. **Avoiding string generation on hot paths** — render-object pipeline keys use stage *ids* (ints) + a state join that is built only on `needsRenderUpdate` (i.e., when something changed), not per draw. `NodeManager.getCacheKey` (scene+lights dynamic key) caches its `hashArray` result per render id in `callHashCache` (per scene+lightsNode) so repeated calls in the same render call return the cached number. `Observed`.
14. **Pooled uniform temp arrays (classic)** — `WebGLUniforms.js` module-scope `mat4array/mat3array/mat2array` (`Float32Array`) for matrix flattening and `arrayCacheF32/I32` (per-length pools) for vector-array flattening, so `setValueM4`/`flatten` never allocate. `Observed`.
15. **`submit()` helper** — `WebGPUUtils.submit(device, command)`: `_commandList[0] = command; queue.submit(_commandList); _commandList[0] = null` — reuses a module-scope array so queue submission allocates nothing. `Observed`.
16. **Event-listener disposal wiring at construction** — `RenderObject` registers `onObjectDispose/onMaterialDispose/onGeometryDispose` once (WeakMap-driven cleanup on `dispose` events) so per-frame code never touches disposal. `Observed`.

**Classification for your player**: items 1–5, 8–10 are *essential* at any scene size (A — directly reusable). Item 7 is useful at large material/scene variety (A). Items 11–16 are useful refinements (A/P2). None are WebGL- or WebGPU-specific in concept.

---

### 7. Caching and Invalidation (comprehensive inventory)

Conventions: "RO" = RenderObject; "BG" = BindGroup (engine class); "GPU*" = native API object.

#### 7.1 Common/WebGPU renderer caches

| # | What is cached | Where | Key | Lifetime | Invalidation | Reuse mechanism | Cleanup | Refcount | Cost avoided |
|---|---|---|---|---|---|---|---|---|---|
| C1 | `RenderObject` | `RenderObjects.chainMaps[passId]` (ChainMap) | `[object, material, renderContext, lightsNode]` | renderer (WeakMap) | object/material/context/lights identity change → new RO; `material.version` bump → version-only or dispose+recreate; `needsUpdate` (dynamic key diff or clipping key change) → same | same object reused every frame; `version` field tracks material | `onDispose` → pipelines.delete + bindings.deleteForRender + nodes.delete + chainMap.delete | via pipelines/bindings/nodes entries | RO construction, event wiring, attribute list build |
| C2 | Render items | `RenderList.renderItems[]` | array index | renderer (list retained per scene+camera) | `begin()` index reset; stale items nulled in `finish()` | field overwrite | `RenderLists.update` clears lists unused >10 frames | no | per-frame item allocation |
| C3 | Render lists | `RenderLists.lists` (ChainMap) | `[scene, camera, lighting]` | renderer | stale after 10 frames (cleared, kept in map) | `begin/finish` per frame | `clear()` nulls refs | no | list allocation |
| C4 | Render context | `RenderContexts._renderContexts` | `count:format:type:samples:depth:stencil-mrtId-callDepth` | renderer | — (state refilled per frame) | viewport/scissor/clear values rewritten | — | no | pass-context object |
| C5 | Node builder state (generated shader code + bindings + update lists) | `NodeManager.nodeBuilderCache` (Map) | `RO.initialCacheKey` = materialCacheKey + dynamicCacheKey | renderer, refcounted by RO | RO disposed → `usedTimes--` → delete at 0 | shader code, `BindGroup[]`, `updateNodes` shared by all ROs with same key | Map delete at 0 | yes (`usedTimes`) | WGSL build (expensive JS), bind group structure build |
| C6 | Programmable stage (GPUShaderModule) | `Pipelines.programs.{vertex,fragment,compute}` (Map) | **shader code string** | renderer, refcounted | unused → `_releaseProgram` at `usedTimes===0` | modules shared across pipelines with same code | Map delete; (GPUShaderModule has no explicit destroy — device-scoped) | yes | shader module creation/compilation |
| C7 | Render pipeline (GPURenderPipeline) | `Pipelines.caches` (Map) | `stageV.id + ',' + stageF.id + ',' + getRenderCacheKey(RO)` (≈29 fields) | renderer, refcounted | 25-field state diff (`WebGPUBackend.needsRenderUpdate`) or new shader code | cache hit → `renderObject.pipeline = pipeline` | `caches.delete` at 0 | yes | `createRenderPipeline` (GPU work + potential validation) |
| C8 | Compute pipeline | same Map | `computeNode.id + ',' + stageCompute.id` | renderer | `computeNode.version` bump | cache hit | same | yes | `createComputePipeline` |
| C9 | Bind group layout (GPUBindGroupLayout) | `WebGPUBindingUtils._bindGroupLayoutCache` (Map) | `hashString(JSON.stringify(entries))` | renderer, refcounted | layout entries differ | shared across all BGs with same entry structure | refcount→0 (layout itself device-scoped; data dropped) | yes (`usedTimes`) | `createBindGroupLayout` |
| C10 | GPUBindGroup | per-BG data (`WebGPUBindingUtils.createBindings`) | `cacheKey` = texture id list; `version` = Σ texture.version (empty key when external/default textures present → no caching) | renderer | texture identity swap (`binding.generation !== texturesTextureData.generation`) or sampler key change → `backend.updateBindings(...)` recreates; texture dispose → `bindingsData.versions = undefined` | uniform-only changes never recreate the group | `deleteBindGroupData` | per-BG map (not global) | `createBindGroup` (GPU object) |
| C11 | GPU sampler | `WebGPUTextureUtils._samplerCache` (Map) | `minFilter-magFilter-wrapS-wrapT-wrapR-anisotropy...` | renderer, refcounted | sampler descriptor change → key change → new | shared across textures with same params | `destroySampler` at 0 | yes | `createSampler` |
| C12 | Texture views | on texture data: `textureData['view-w-h(-layers)-mipCount-baseMip']` | dimension string | texture | texture disposed/recreated (generation) | shared across bind groups sampling same texture config | texture destroy clears | no (owned by texture data) | `createView` |
| C13 | GPU texture | `WebGPUTextureUtils.createTexture` → textureData | `Texture` identity | texture | `texture.version` bump → upload; size/param change → destroy+create (render targets: every version bump) | `Textures.updateTexture` early-out on `textureData.version === texture.version` | `destroyTexture` on dispose | no | texture creation |
| C14 | Default (placeholder) texture | same | — | until image ready | image arrives → `createTexture` + upload | renders with 1×1 default until `version > 0` | replaced | no | upload stalls |
| C15 | GPU buffer for attribute/index | `WebGPUAttributeUtils.createAttribute` → data | `BufferAttribute`/`InterleavedBuffer` identity | attribute | `version` bump or `DynamicDrawUsage` → `updateAttribute` | buffer persists; `mappedAtCreation` initial upload | `destroyAttribute` on dispose | no | `createBuffer` |
| C16 | Uniform buffer (GPUBuffer) | `WebGPUBackend.createUniformBuffer` | `UniformBuffer` identity | renderer (per BG) | content: dirty-range `writeBuffer`; size: recreated | same GPUBuffer across frames | `destroyUniformBuffer` | shared via BGs | buffer creation + full upload |
| C17 | Render pass descriptor + attachment objects | `renderTargetData.descriptors[renderContext.getCacheKey()]` | hash(face, mip, texture ids) | render target | w/h/samples/external change | `descriptor.reset()` + per-frame load/store/clear only | RT dispose | no | `new GPURenderPassDescriptor` + views |
| C18 | Canvas render pass descriptor | `canvasData.descriptor` (+ `samples`) | canvas target | canvas | samples change | same | canvas dispose | no | descriptor build |
| C19 | Render bundle (GPURenderBundle) | per-RenderBundle data | `[bundleGroup, camera, renderContext]` (ChainMap) | renderer | `bundleGroup.version` bump (`needsUpdate`) or new context | `executeBundles` replay; **subtree traversal skipped** | context change → new bundle | no | re-recording draws |
| C20 | Occlusion resolve buffer | `WebGPUBackend.occludedResolveCache` (Map) | byte size | renderer | — (fresh read buffer per frame) | resolve buffer reused | backend dispose | no | `createBuffer` |
| C21 | Timestamp query pool | `backend.timestampQueryPool` per type | type | renderer | pool overflow (2048) → async resolve + reset | fixed 2048 query set + resolve/result buffers | dispose | no | per-frame query set creation |
| C22 | Output quad (`QuadMesh`) | `Renderer._quadCache` (Map) | output `Texture` | renderer | `getOutputCacheKey()` change → fragment node swap + `needsUpdate` | quad + material retained | texture dispose event | no | quad material rebuild |
| C23 | Scene lights node | `Lighting._lightsNodeMap` (WeakMap) | `Scene` | renderer | — | same node every frame | scene GC | no | LightsNode + light data structures |
| C24 | Scene background/fog/environment *nodes* | `NodeManager.cacheLib[type]` (WeakMaps) | background/fog/environment object | renderer | object identity or `backgroundBlurriness` transition (background) | cached node | texture dispose event | no | node construction (pmrem etc.) |
| C25 | Scene+lights dynamic cache key | `NodeManager.callHashCache` (ChainMap) | `[scene, lightsNode]`, per `info.calls` | per render call | render id change | cached `hashArray` result | — | no | hash recompute |
| C26 | Per-RO monitoring snapshot | `NodeMaterialObserver.renderObjects` (WeakMap) + module WeakMaps `_materialCache/_geometryCache/_textureCache/_lightsCache` | RO / material / geometry / texture | renderer | version counters; dispose events bump `_version` | shared across ROs; per-render dedup | module WeakMaps (GC) | no | deep material/geometry compares |
| C27 | Wireframe index | `Geometries` data per geometry | geometry + wireframe | geometry | wireframe off | shared across ROs | geometry dispose | no | wireframe index build |
| C28 | Camera index bind groups (array cameras) | per-camera data `indexesGPU` | camera + count | renderer | camera count change | precomputed per sub-camera index | — | no | per-frame `createBindGroup` |
| C29 | VAO (fallback backend) | `WebGLBackend.vaoCache` (Map) | structural key of attribute list (`_getVaoKey`) | renderer | attribute set change | shared across ROs | — | no | VAO creation |
| C30 | Render target data (textures, depthTexture per mipmap level) | `Textures` data | `RenderTarget` | renderer | size change | `updateRenderTarget` diff | RT dispose | no | depth texture per level |

**Dependency-sensitive invalidation** — Observed, this is the distinctive part:

- `RenderObject.getCacheKey()` splits into a *static* part (`getMaterialCacheKey`: every material property incl. prototype getters — numbers reduced to 0/1 except `side`; texture `mapping` + sampler filters/wraps on WebGPU; geometry layout key incl. morph attribute *ids* and index presence; skeleton bone count; `BatchedMesh` matrix/color texture uuids; instanced object uuid; `context.id`; `receiveShadow`) and a *dynamic* part (`getDynamicCacheKey`: scene+lights key, array-camera count, `contextNode.id/version`, recomputed per draw as cheap ints).
- On `RenderObjects.get` hit: `renderObject.version !== material.version || renderObject.needsUpdate` → if `initialCacheKey !== getCacheKey()` → **full RO disposal + recreation** (new pipelines/bindings); else **`renderObject.version = material.version`** (cheap: the material changed in a way that only affects *values*, not structure — e.g. a scalar inside the 0/1-reduced set that doesn't change codegen, or a texture whose mapping is unchanged).
- The *observer* then does the fine-grained per-draw classification (NONE/SHARED/FULL) — so the system has **three invalidation granularities**: structural (rebuild RO), version (re-check), per-draw (diff values).
- `needsGeometryUpdate` compares `geometry.id` + per-attribute `id`/`data.uuid` — swapping a *buffer attribute object* (same name) invalidates the RO's attribute list without structural rebuild.

**Retention model verdict (answer to the prompt's question):** Three.js's common renderer is effectively a **retained renderer with a hybrid of version counters (material/geometry/attribute/texture/bundle), structural identity keys (shader code, state vectors, layout entries, texture param strings), and a per-object monitor that diffs a small set of value snapshots**. It is *not* a full dependency graph (no "recompute only the affected shader node" — a material change that affects codegen rebuilds the whole node build for that key; but a value-only change touches only the affected UBO ranges).

#### 7.2 Classic WebGL caches

| Cache | Where | Key | Invalidation | Notes |
|---|---|---|---|---|
| Shader stages | `WebGLShaderCache.shaderCache` (Map) + per-material `materialCache` (Map→Set) | GLSL code string | refcount via per-material set; `usedTimes--` at 0 → delete | `Observed` dedup of compiled `WebGLShaderStage` |
| Programs | `WebGLPrograms.programsMap` (Map, global) + `materialProperties.programs` (Map per material) | `getProgramCacheKey` ≈ [shaderID or custom stage ids] + defines + ~40 params + booleans + `customProgramCacheKey` | material `__version`, lights version, env/fog/clipping/instancing/skinning/morph/toneMapping/colorspace/batching flags | `acquireProgram`/`releaseProgram` refcounting in the global map |
| Material properties | `WebGLProperties` (WeakMap) | material | material dispose | holds `programs`, `uniforms`, `currentProgram`, `__version`, `lightsStateVersion`, envMap, fog, flags |
| VAOs | `WebGLBindingStates.bindingStates[geometry.id][key]` | (geometry, program, material, wireframe/morph) | program/material change; attribute version diff → re-setup (not re-create) | bind only on state change |
| GL buffers | `WebGLAttributes` data per attribute | attribute identity | size change → delete+create; `version` → `updateBuffer` (full or merged ranges) | `Observed` orphan-free: reallocation only on size change |
| Uniform values | per-program uniform objects (closure `cache` arrays) | uniform location | value compare per `setValue` | skip GL call on equality |
| UBO buffers | `WebGLUniformsGroups.buffers` (Map) + `updateList` | `uniformsGroup.id` | **once per frame per group** (`updateList[id] !== frame`); per-uniform `__cache` partial `bufferSubData` | `Observed` "update UBO once per frame" |
| Textures | `WebGLTextures.webglTextures` (Map) + per-texture `__cacheKey` | 14-param string (wraps, filters, anisotropy, formats, colorSpace…) | param change → key change → new GL texture (refcount old); `__version` → `uploadTexture` | shared GL textures across `Texture` objects; `texStorage2D` once, `texSubImage2D` after |
| FBOs/renderbuffers | `WebGLObjects` per render target | RT identity | size/type change | dispose events |
| Shadow maps | per-light `shadow.map` | light | size/type change | `autoUpdate/needsUpdate` gate the *render*, not the allocation |
| State mirror | `WebGLState` closure vars | — | set-only-if-different | §11 |

**Version/generation counters found (answer to special Q22):** `material.version`, `__version` (classic materialProperties), `BufferAttribute.version`, `InterleavedBuffer.version`, `Texture.version`, `__version` (classic texture), `source.version`/`dataReady` (TextureSource), `geometry.version` (classic), `lights.state.version` (classic, per render), `BundleGroup.version`, `NodeBuilderState` via `RO.initialCacheKey`, `ComputeNode.version`, `skeleton` updates, `renderContext`-level `occlusionQueryIndex`, `nodeFrame.frameId/renderId`, observer `_renderId` dedup tokens, texture `generation` (common, tracks underlying GPU texture recreation), `UniformsGroup._updateRangeCache`/`_addedIndices`, `RenderObject.attributesId` (attribute id map), `clippingContext.cacheKey`.

**Pooled/recycled objects (Q23):** render items (both renderers), `_chainKeys`, `_commandList` (submit), module temp matrices/vectors/colors (`_projScreenMatrix`, `_vector4`, `_shadowSide`, `_blendConstant`, `_clearValue`, `_size`…), `arrayCacheF32/I32` (classic uniform flattening), `mat2/3/4array`, descriptor objects (`descriptors/*` with `.reset()`), `_lightsCache.lightsData` array (reused per render id), `LightsNode` builtin light arrays, `UniformsGroup.values` snapshot array, `WebGLUniformsGroups.__cache`, `_multiDrawStarts/Counts` (BatchedMesh, reused Int32Arrays), shadow-map module temps (`_shadowMapSize`, `_viewportSize`), PMREM ping-pong RTs, `Background` quad. `Observed`.

**Memory-for-speed trades (Q24):** retained ROs/bindings/pipelines for all (object, material, context, lights) combinations ever seen (until disposed — no LRU eviction in `Pipelines.caches`); retained render lists for 10+ frames; `nodeBuilderCache` keyed by full material+dynamic key (multiple entries for the same material under different light/env states); per-texture view caches; sampler cache; `webglTextures` map (GL texture sharing); HalfFloat internal frame buffer (2× color bandwidth vs UInt8, opt-out via `outputBufferType`); transmission render target (full-scene extra pass) when transmission materials exist; `BatchedMesh` matrices *texture* (memory for draw reduction); per-light shadow maps; `occludedResolveCache`; timestamp pools (2048 entries). `Observed`.

---

### 8. Geometry, Attributes and GPU Buffers

**Representation** (`BufferGeometry`/`BufferAttribute`/`InterleavedBuffer`): attribute arrays stay on the CPU; the renderer lazily mirrors them to GPU buffers. Key facts (common architecture, `Geometries.js` + `Attributes.js` + backend utils):

- `RenderObject.getAttributes()` resolves the attribute *set* once per RO: for each node-declared attribute (from the built shader), look up `geometry.getAttribute(name)` or the node's own attribute; records `attributesId` (attribute `id`, or `data.uuid` for interleaved) and the `vertexBuffers` set (interleaved buffers shared by all their attributes). `Observed` — the *set* of buffers is what the backend uploads and what the pipeline's vertex buffer layout is built from (`WebGPUPipelineUtils.createRenderPipeline` → `attributeUtils.createShaderVertexBuffers(RO)`).
- `Attributes.update(attribute, type)` (per draw, called from `Geometries.updateForRender` only on FULL refresh): create on first sight (`VERTEX/INDEX/STORAGE/INDIRECT`); else upload iff `data.version < attribute.version || usage === DynamicDrawUsage`. **`DynamicDrawUsage` attributes (e.g. `InstancedMesh.instanceMatrix` when animated) upload every draw; `StaticDrawUsage` attributes upload only on `version` bump.** `Observed`.
- **WebGPU upload path** (`WebGPUAttributeUtils`):
  - Create: `mappedAtCreation: true`, then `new array.constructor(buffer.getMappedRange()).set(array)` — **initial upload without a queue round-trip**; stride padding to 4-byte multiple (`paddedItemSize`), `vec3` storage attributes padded to `vec4` (WGSL limitation — the attribute is *mutated* to the padded layout); 8/16-bit ints upconverted to 32-bit (index `0xffff → 0xffffffff` primitive-restart fix).
  - Update: full `queue.writeBuffer(buffer, 0, array, 0)` when no update ranges, else **per-range** `writeBuffer` (attributes are *not* range-merged — only uniforms are; `Observed`), then `clearUpdateRanges()`.
- **WebGL path** (classic `WebGLAttributes`): allocate on first sight or size change (`gl.createBuffer` + `bufferData`); update: full `bufferSubData` or **sorted, in-place-merged** update ranges → one `bufferSubData` per merged range (upstream comment: measured improvement for update-range-heavy apps).
- **Index buffers**: typed-array type drives `GPUIndexFormat.Uint16/Uint32` (WebGPU) / `gl.UNSIGNED_SHORT/INT` (WebGL); wireframe replaces the index with a cached wireframe index attribute (`Geometries.initGeometry`, shared per geometry+wireframe, `Observed`).
- **Draw ranges/groups**: `RO.getDrawParameters()` computes `vertexCount/firstVertex/instanceCount/firstInstance` from `drawRange ∩ group  (index.count | position.count)`, with `rangeFactor = 2` for wireframe meshes; reuses the `drawParams` object (no allocation).
- **Instancing**: `InstancedBufferGeometry.instanceCount`, `InstancedMesh.count` (clamped ≥ 0; `instanceCount === 0` → drawParams null → skip draw), `InstancedBufferAttribute` divisor set at VAO/vertex-buffer-layout level (WebGL: `setupVertexAttributes`; WebGPU: vertex buffer layout `stepMode: 'instance'` in `WebGPUAttributeUtils.createShaderVertexBuffers`).
- **Interleaved buffers**: one GPU buffer per `InterleavedBuffer`; multiple attributes share it; the version tracked is `data.version`.
- **Morph targets**: in the node system, morph *data* is uploaded as textures (per-morph-target `DataTexture` stack — `MorphTextureNode`), influences as uniforms/storage; `RenderObject.getGeometryCacheKey` includes morph attribute **ids** (so morph data changes rebuild only when the attribute set changes, while influence changes are value-level updates). `InstancedMesh.morphTexture` (per-instance morph influences) is version-tracked by the observer.
- **Skinning**: `Skinning.js` (TSL): small skeletons → bone matrices in a **UBO** (`getBoneMatrices` via uniform group); large skeletons → **bone texture** (`skeleton.boneTexture`, `getBoneTextureMatrices` via `texelFetch`/`textureLoad`). Both paths recompute on `skeleton.update()` — which the node's `updateBefore` triggers; the UBO/texture then uploads via the normal versioned path. `Observed`.
- **Indirect draw**: `BufferGeometry.setIndirect(indirect, indirectOffset)` with `IndirectStorageBufferAttribute` (an `Int32BufferAttribute` storage attribute); `WebGPUBackend._draw` calls `drawIndexedIndirect(buffer, offset)` / `drawIndirect`; `RO.getIndirectOffset()` may return an *array* of offsets (multiple indirect draws per RO, e.g. `webgpu_struct_drawindirect.html`). `Observed` — this is the only indirect-draw facility in core; it is opt-in and not used by built-in systems (no indirect *dispatch* count workflow in core beyond compute `dispatchSize` accepting an `IndirectStorageBufferAttribute` in `Renderer.compute`).

**When does Three.js move per-object repetition into instance data (Q19, §8 answer)?** Observed answer: (1) `InstancedMesh` — one geometry, one material, `instanceMatrix` (+ optional `instanceColor`) buffer, one instanced draw; per-object transform is instance data, not a new object/draw. (2) `BatchedMesh` — one *merged* geometry with per-object matrices stored in a **texture** (`_matricesTexture`, 4 texels per matrix) read by `drawIndex`/`gl_DrawID` in the vertex shader, plus `_multiDrawStarts/_multiDrawCounts` (per-object draw calls on the CPU loop, or native multi-draw on WebGL when `WEBGL_multi_draw` is available), and an indirect texture for per-object vertex counts. So Three.js offers **two** degrees of repetition compression: instance attributes (uniform transform per object, shared vertex data) and batching (shared vertex data + per-object matrix lookup + per-object draw parameters). Note `BatchedMesh` still costs one draw call per object (CPU-emulated multi-draw) — it does *not* collapse to one draw.

**Transferability**: the versioned-attribute + dirty-range upload model and the "static vs dynamic usage decides per-frame upload" rule are directly reusable (A). The matrices-as-texture trick for batching is a WebGL-era technique that remains valid on WebGPU (texture load) but is less necessary than a storage buffer (C — a storage buffer of matrices is the more natural WebGPU form; Three.js's WebGPU path in `Batch.js` actually uses `textureLoad` on the matrices texture even there).

---

### 9. Materials, Shaders and Program Reuse

#### 9.1 WebGPU/common: node system → shader code

- **Node graph per material.** A material (classic or TSL) is compiled by `NodeBuilder.build()` (3,465 lines, `src/nodes/core/NodeBuilder.js`) into: WGSL code strings (`vertexShader`, `fragmentShader`, `computeShader`), `nodeAttributes` (attribute declarations), `bindings` (`BindGroup[]` with `Binding` entries: uniform buffers, sampled textures, samplers, storage buffers, storage textures), and three *update lists* (`updateNodes`, `updateBeforeNodes`, `updateAfterNodes`) — nodes that implement `update`/`updateBefore`/`updateAfter` (matrix copies, texture version syncs, UBO writes).
- **Cache**: `NodeManager.nodeBuilderCache` keyed by `RO.initialCacheKey` (structural material key + dynamic scene/lights key), refcounted by ROs (C5). Shader code is only regenerated when the *key* changes — i.e., when a material property that affects codegen changes (side, presence of maps, UV channel, morph target count, instancing/batching flags, light counts via the dynamic key, clipping plane counts, etc.). Value-only changes (a color, an opacity, a matrix) do **not** regenerate code — they flow through the update lists into UBOs.
- **Shader deduplication**: at the stage level (`Pipelines.programs` by code string, C6) and at the pipeline level (C7) — two different materials that compile to the same code (common: e.g. `MeshBasicMaterial` with vs. without fog can differ, but identical configurations across many materials/objects) share one `GPUShaderModule` and one `GPURenderPipeline` per state vector. `Observed`.
- **Material variants** are *not* precompiled permutations (unlike classic's `#define`-driven program set); instead the node system emits the code that matches the exact configuration, and the pipeline cache absorbs the combinatorics. The combinatorics are bounded by: `side` (3), blending (material blending enum), `transparent` flag, alphaToCoverage, depth/stencil write/test/func, sampleCount, color space/format (per context), depth format, topology (primitive type + wireframe), frontFaceCW (negative scale!), geometry layout key, clipping key, light set (via dynamic key: light count/type/versions), fog, environment. Each *distinct combination* that is actually drawn costs one pipeline creation; the rest hit the cache.
- **`WGSLNodeBuilder`** (2,753 lines): maps node ops to WGSL; notable efficiency decisions: `subgroups` builtin enabled only when the feature exists (`hasFeature('subgroups')`, line 1869); `float32-filterable` check for filterable float sample types (line 2527); `clip-distances` for hardware clipping (line 2531 — `hardwareClipping` on the builder state means the fragment shader has no software clip test); texture functions emit `textureSampleBias/Grad/Lod` variants only as needed; builtins cached per stage.
- **Bind groups are built once per node-builder state** (`NodeBuilderState.bindings`), then *shared* by every RO using that state (refcounted through `Bindings._createBindings` per-BG `usedTimes`). Per-frame, `Bindings._update` walks the bindings and updates *values* (dirty UBO ranges, texture views) without touching the GPU objects unless the *generation* (texture identity), sampler key, or storage attribute identity changed (C10).
- **Uniform grouping**: `UniformGroupNode` with `shared` flag — shared groups (e.g. lights, environment, time) are one UBO updated once per render (deduped by `renderId` in `NodeFrame`/observer), per-object groups (model/view matrices, per-material values) are per-RO UBOs. The SHARED refresh type exists precisely to push *only* the shared groups when nothing per-object changed (§7).

#### 9.2 Classic WebGL: defines-driven programs

- `WebGLPrograms.getParameters` builds the parameters object; `getProgramCacheKey` joins: shader id (or custom stage ids), `defines` (name/value pairs), ~40 parameter scalars (precision, outputColorSpace, envMap mode + cubeUV height, all UV channel assignments, alphaTest, …), booleans (instancing, batching + color, morph targets/normals/colors + count, skinning, fog, clipping counts, tone mapping, light presence flags, …), `customProgramCacheKey`.
- Shader assembly (`WebGLProgram.js`): precision header, `SHADER_TYPE`/`SHADER_NAME` defines, custom defines, attribute/uniform declarations, then the `ShaderLib`/`ShaderChunk` GLSL (with `#ifdef`-guarded blocks per variant — this is where "shader permutations" physically live: one big template with compile-time branches, and the *program key* picks the branch set).
- Compilation: `createShader`/`compileShader` (synchronous), error extraction with line highlighting (`getShaderErrors`), `createProgram`/`attach`/`link`, uniform locations captured into the `WebGLUniforms` tree. Programs are refcounted (global `programsMap` + per-material map) and released on material dispose. `Observed`.
- **Per-frame cost when nothing changes**: `setProgram`'s `needsProgramChange` chain (≈18 cheap compares) + `useProgram` (state mirror) + `getUniformList` (cached) + per-uniform value compares. No string building, no parameter object, no allocation. `Observed`.

#### 9.3 Shader-level performance techniques (Phase 10 sampling)

Observed in source (both GLSL `src/renderers/shaders/ShaderChunk/*` and TSL `src/nodes/*`):

- **GPU-compare shadow sampling (WebGL)**: PCF shadow maps use depth textures with `compareFunction = LessEqualCompare` (`WebGLShadowMap.js:247-252`) so `textureProj` performs hardware compare — no manual 2×2 PCF loop in the common path; VSM shadows use a two-pass (depth capture → RG16F blur) approach.
- **Environment maps**: CubeUV (PMREM) sampling with mip-based roughness lookup (`envMapMode` in program params; `CubeUVReflectionMapping`); PMREM prefiltering done offline-ish in `PMREMGenerator` (blur ping-pong passes, GGX) — **runtime env sampling is a single mip-selected texture fetch, no runtime integration**. `Observed`.
- **Color space / tone mapping**: classic does it *inline* in the fragment shader (per-material, when rendering to canvas and `toneMapped`); common does it in a *separate output pass* over the HalfFloat intermediate (`_renderOutput`) — more bandwidth (extra full-screen read/write) but correct compositing with post-processing and per-target control. `Observed` trade, documented in the code comment.
- **Alpha-to-coverage** for MSAA materials (`alphaToCoverage` in pipeline state); **polygon offset** mapped to `depthBias` (WebGPU pipeline state; triangles only).
- **Vertex-side work**: model/view/normal matrices as UBO uniforms (per-object), instanced/batched matrix fetch in the vertex stage, morph blending in the vertex stage, displacement map sampling in the vertex stage (common) — the fragment stage receives already-transformed positions/normals.
- **Clipping**: global planes via UBO array in the shader (fragment discard / `clip-distances` hardware when available on WebGPU); `ClippingContext.cacheKey` (`id:intersections:unions`) is part of the pipeline key, so plane *count* changes change the pipeline, plane *values* do not. `Observed`.
- **Texture-sample reduction**: anisotropy via sampler (maxAnisotropy only for linear filters); `textureSize()` cached as const in generated code (`toConst()` in `Batch.js`); `mipLevelCount`/`baseMipLevel` fixed at view creation.
- **MRT**: common supports MRT via `setMRT` (per-target formats, `BlendMode` per target, per-target clear values — `mrt.getClearColor(name)`); classic via `drawBuffers` (`currentDrawbuffers` cache).
- **Transmission**: the classic renderer renders a full extra scene pass into a mipped HalfFloat RT (`renderTransmissionPass`, sized by `transmissionResolutionScale`). The common renderer's core handling is the back/front **double pass** for DoubleSide transmissive objects (`_renderTransparents` + `transparentDoublePass` list); the "scene behind the glass" is a *node-level* feature (`material.backdropNode`, e.g. `webgpu_backdrop.html`) rather than a core render target. `Observed` — transmission is the most expensive per-frame GPU technique in core; in the common path the cost scales with the number of DoubleSide transmissive objects (two passes each).

**Do not assume clever math is faster (per the prompt):** e.g., the VSM blur is *more* GPU work than PCF but buys quality at sampling time; the separate output pass *costs* bandwidth vs inline tone mapping; CubeUV PMREM trades a one-time generation cost for one mip fetch per sample. The source-level evidence for the *why* is in code comments and PRs (e.g., #34162, #33813 quoted above).


---

### 10. WebGL Renderer Deep Dive (classic)

Architecture recap: one giant closure (`function WebGLRenderer(...)`) with sub-modules `state`, `textures`, `attributes`, `bindingStates`, `programs` (WebGLPrograms), `objects`, `lights`, `shadowMap`, `clipping`, `background`, `capabilities`, `extensions`, `info`, `renderLists`, `renderStates`. Everything is a function-closure cache — no classes — which is the pre-2024 design.

**Program lifecycle**: `getProgram(material, scene, object)` (`WebGLRenderer.js:2180`):
1. `programCache.getParameters(...)` — new parameters object (allocation on program *selection*, which is rare in steady state).
2. `programCacheKey = getProgramCacheKey(parameters)` — string join.
3. `materialProperties.programs.get(key)` hit → early-out if `currentProgram === program && lightsStateVersion === lights.state.version` (only `updateCommonMaterialProperties` bookkeeping).
4. Miss → `programCache.getUniforms(material)` (clone of UniformsLib), `onBeforeCompile(parameters)`, `acquireProgram` (compilation), `programs.set(key, program)`.
5. Light uniforms are wired to `lights.state.*` references (arrays of light structs + shadow matrices + shadow maps) — the material's uniform *values* are the same array objects the lights module fills each frame, so lighting updates are reference sharing, not copying. `Observed`.

**Draw**: `renderBufferDirect` (§4.2) — note the draw-count math (`drawRange ∩ group`, wireframe `rangeFactor=2`) is duplicated in the common `RO.getDrawParameters` (same semantics).

**Multi-draw**: `WebGLBufferRenderer`/`WebGLIndexedBufferRenderer` get a `renderMultiDraw` method when the `WEBGL_multi_draw` extension exists (`gl.multiDrawElementsEXT`/`gl.multiDrawArraysEXT`), used by `BatchedMesh` (one API call for all objects) and by progressive shadow cascades when possible.

**UBOs**: `WebGLUniformsGroups` — `gl.createBuffer(UNIFORM_BUFFER)` per `UniformsGroup` (global, binding-point allocated from a pool), `update()` once per frame per group with per-uniform `__cache` partial `bufferSubData` — the *same* dirty-snapshot idea as the common `UniformsGroup`, independently implemented. `Observed`.

**Context loss**: `_isContextLost` guard in `render()`; `resetState()` clears the state mirror and textures (`WebGLRenderer.resetState`).

**What the classic renderer does that the common one does not** (and vice versa):
- Classic: per-object `modelViewMatrix`/`normalMatrix` CPU math (needed because GLSL takes them as uniforms); per-draw state emission with mirror; `EXT_clip_control` reversed-Z; `WEBGL_multi_draw`; inline tone mapping; per-light shadow *render* with `autoUpdate` gating; `updateMultisampleRenderTarget` blit; UBO extension path.
- Common (WebGPU backend): render bundles, occlusion query sets, timestamp pools, storage textures/buffers, indirect draw, compute, `GPUStoreOp.Discard` for MSAA, external texture import (XR), array cameras via per-camera bind groups + layered targets, HalfFloat internal target always (for canvas), separate output pass.

---

### 11. WebGL State-Change Avoidance (the "set only if different" inventory)

All in `src/renderers/webgl/WebGLState.js` (classic) and `src/renderers/webgl-fallback/utils/WebGLState.js` (fallback; superset with `hardwareClippingPlanes`, `setMRTBlending`):

| GL state | Cached as | Emission condition |
|---|---|---|
| `gl.useProgram` | `currentProgram` | identity change; returns `true` on change (drives uniform refresh cascades) |
| `gl.bindFramebuffer` (FR/DRAW/READ) | `currentBoundFramebuffers[target]` | identity change per target |
| `gl.drawBuffers` (MRT) | `currentDrawbuffers` (WeakMap per framebuffer) | list inequality |
| `gl.colorMask` | `currentColorMask` (+ `locked` during MSAA resolve) | value change && !locked |
| `gl.clearColor` | `currentColorClear` (Vector4 equals) | value change |
| `gl.depthMask` | `currentDepthMask` | value change && !locked |
| `gl.depthFunc` | `currentDepthFunc` (+ `currentReversed` remap via `ReversedDepthFuncs`) | value change |
| `gl.clearDepth` | `currentDepthClear` | value change |
| `gl.clipControlEXT` (reversed-Z) | `currentReversed` | value change |
| stencil mask/func/ref/ops/clear | `currentStencilMask/Func/Ref/FuncMask/Fail/ZFail/ZPass/Clear` | per-value change |
| `gl.enable/disable(DEPTH_TEST, CULL_FACE, SAMPLE_ALPHA_TO_COVERAGE, BLEND…)` | `enable(id)` checks `gl.isEnabled(id)` each call (one GL query) — cheaper than tracking more state | on difference |
| `gl.frontFace` | `currentFlipSided` | change |
| `gl.cullFace` | `currentCullFace` | change |
| blend equation/factors (RGB+Alpha) | `currentBlending/Equation/Src/Dst/EquationAlpha/SrcAlpha/DstAlpha` | 7-value comparison in `setBlending` |
| `gl.blendColor` | `currentBlendColor/Alpha` (+ premultipliedAlpha flag) | change |
| `gl.lineWidth` | `currentLineWidth` | change |
| `gl.polygonOffset` | `currentPolygonOffsetFactor/Units` | change |
| `gl.activeTexture` + `gl.bindTexture` | `currentTextureSlot` + `currentBoundTextures[webglSlot]` | slot change / texture identity change per slot |
| `gl.pixelStorei` (flipY, premultiply, colorspace, alignment) | set at upload time only (not per-draw state) | per texture upload |
| VAO bind | `currentState` (per geometry+program+material binding state) | state object change |
| vertex attributes (enable/pointer/divisor) | `needsUpdate` (attribute version diff) + `forceUpdate` | version diff |
| index buffer bind | inside binding-state setup / `attributes.get(index)` | buffer change |

`Observed`. The fallback `WebGLState` adds: `setMRTBlending` (per-target blend state for MRT, with the same compare-and-set pattern) and clip-distance slots for hardware clipping planes.

**WebGPU counterpart**: the *same* goal is achieved structurally — state is baked into the `GPURenderPipeline` (blend, depth, stencil, cull/frontFace, samples, alphaToCoverage, depth bias, topology), so there is no per-draw state emission at all; the only per-draw "state" is the `currentSets` reference cache (`pipeline`, `bindGroups[i]`, `index`, `attributes[i]`, stencil ref, blend constant — `WebGPUBackend._draw`). **Lesson: on WebGPU the state-mirror pattern is replaced by pipeline caching + reference-equality set-suppression; both are the same idea ("don't re-issue what hasn't changed") at different API layers.**

**Which WebGL-era techniques remain valuable in WebGPU?** (Q9/Q10 synthesis, details in §25)
- *Obsolete in WebGPU*: program switching as a state concept (still exists as `setPipeline` but reference-cached), per-uniform `gl.uniform*` value caching (replaced by UBO dirty ranges — *stronger*), texture-unit round-robin + slot caching (replaced by bind groups), `pixelStorei` handling (replaced by `copyExternalImageToTexture`/flipped views), VAO identity caching (replaced by per-slot `setVertexBuffer` reference caching — the VAO is now just a vertex buffer layout in the pipeline).
- *Still valuable conceptually*: version-counter attribute upload with dirty ranges (exists in both), "allocate once, subupdate after" for buffers and textures (both), per-frame dedup of shared data (lights/UBO once per frame — both), state-mirror *discipline* (on WebGPU it applies to `setBlendConstant`/`setStencilReference` and viewport/scissor).
- *More important in WebGPU*: structural caching (shader code, layouts, views, samplers) because GPU objects are persistent; and pipeline *diversification control* (the 29-field state key is where permutations are born — keeping it tight is the WebGPU analog of keeping program keys tight).

---

### 12. WebGPU Renderer Deep Dive

(Backend mechanics; the renderer-level flow is §4.1.)

**Device/canvas** (`WebGPUBackend.init`, 174): `requestAdapter({powerPreference, featureLevel: 'compatibility', xrCompatible})`; **all supported features requested** (`Object.values(GPUFeatureName)` filtered by `adapter.features.has`) — Observed: the backend maxes out opportunistic features rather than requesting a minimal set; `compatibilityMode = !device.features.has('core-features-and-limits')` disables MSAA in compatibility mode (`renderer._samples = 0`); `device.lost` → `renderer.onDeviceLost` (rendering gated by `_isDeviceLost`), `device.onuncapturederror` → `renderer.onError`. The canvas context is `configure()`d during `init()` with `alpha` from parameters, a `toneMappingMode` of `'extended'` only when `outputType === HalfFloatType`, and the format defaulting to the device's preferred format ("other formats may incur overhead" — Observed doc comment, `WebGPUBackend.js:73`).

**Render passes** (`_getRenderPassDescriptor`, 670): per-target descriptor cache keyed by `renderContext.getCacheKey()` (texture ids + face + mip); attachment *objects* reused across frames; `descriptor.reset()` (module-level descriptor with resettable color-attachment array); per-frame only `loadOp/storeOp/clearValue` are rewritten. External textures (XR) force per-frame view creation (they change per frame) — `_hasExternalTexture` check. MSAA: `msaaTexture`/`msaaTextures[face]` as the pass view with `resolveTarget` into the final view when `resolveColorBuffer`; **`storeOp = Discard` when `storeMultisampled*Buffer === false`** (the depth-only MSAA case: discard the resolved color/depth writeback bandwidth). `Observed`.

**Draw path** (`draw`/`_draw`, 2212/2019): reference-cached sets (§11 WebGPU counterpart); **occlusion query bracketing** (begin on first draw of an `occlusionTest` object, end before the next different object — a query spans an object's *whole* draw list, deduped by `_lastOcclusionObject`); array cameras: per sub-camera viewport (set only on the pass encoder — bundles can't set viewports, Observed comment) + per-camera-index bind group from a precomputed array (created once per camera count). `Observed`.

**Bundles** (§4.1 step 9 + C19): `pipelineUtils.createBundleEncoder(renderContext)` creates a `GPURenderBundleEncoder` (label = renderContext id; the bundle is only valid for that label/state — which is why the chain key includes the render context); `finishBundle` stores the GPU bundle; `finishRender` replays *all* bundles of the pass in one `executeBundles` call. Invalidation: `bundleGroup.version` (bumped by `needsUpdate = true`) or missing GPU bundle. `Observed`.

**Compute** (§16). **Timestamps** (§21). **Textures** (§17).

**What the WebGPU backend does *not* cache** (Observed gaps, also opportunities):
- a new `GPURenderPipeline`'s **layout is recreated per pipeline** (`device.createPipelineLayout` in `createRenderPipeline`) — layouts per *layout key* are shared, but pipeline layouts (the array of them) are not;
- **no persistent command buffer**: a fresh `GPUCommandEncoder` + `queue.submit` per render context per frame (the WebGPU spec's persistent buffers feature is unused);
- **no queue-level batching** across render contexts (each nested render submits separately — e.g., scene + output pass + each post-processing effect = separate submissions);
- **no `GPUQueue`-side precompiled command reuse**;
- **occlusion query sets are created/destroyed every frame** (per render context) rather than a persistent pool sized to the max;
- **bind groups are per-engine-BindGroup**, not shared across render objects with identical (layout, resources) — the texture-keyed cache is inside each BG's data; two ROs sharing a BG object share one GPUBindGroup (they do share the *engine* BG because bindings come from the shared `NodeBuilderState`), but two *different* BGs with identical contents don't merge;
- **no texture subimage update for CPU DataTextures beyond full copy** (`_copyBufferToTexture` copies the whole image per mip; array textures support per-`layerUpdates` partial layer copies — Observed, that's the one partial path).

---

### 13. Pipelines and Async Compilation

**Sync path (steady-state first use of a new material):**

1. `Pipelines._needsRenderUpdate(RO)` → true (new RO or state diff).
2. Stage lookup: `programs.vertex.get(nodeBuilderState.vertexShader)` — miss → `new ProgrammableStage(code, 'vertex', name)` + `backend.createProgram` → `device.createShaderModule({code, label})` (module-scope `_shaderModuleDescriptor` reused). `Observed`: **shader modules are per unique code string** — the most aggressive dedup in the system.
3. Pipeline cache: `caches.get(stageV.id + ',' + stageF.id + ',' + stateKey)` — hit → done (no GPU work). Miss → `new RenderObjectPipeline` + `backend.createRenderPipeline(RO, promises=null)`.
4. `WebGPUPipelineUtils.createRenderPipeline`: build descriptor (bind group layouts from cached layouts, vertex buffer layouts, blend/depth/stencil/primitive/multisample from material+context, `createPipelineLayout`), then:
   ```js
   device.pushErrorScope('validation');
   pipelineData.pipeline = device.createRenderPipeline(_renderPipelineDescriptor);
   device.popErrorScope().then(err => {
     if (err) { pipelineData.error = true; error(...); this._reportShaderDiagnostics(stages, label); }
   });
   ```
   `Observed`: the creation call itself is synchronous (the browser may still block briefly), but *validation errors* are captured asynchronously via the error scope; `pipelineData.error` permanently suppresses draws of that RO (fail-safe, no infinite retry) and `_reportShaderDiagnostics` fetches `module.getCompilationInfo()` per stage for actionable WGSL diagnostics.
5. **Draw gating**: `_renderObjectDirect` calls `pipelines.isReady(RO)` → `backend.get(pipeline).pipeline !== undefined`. A brand-new pipeline whose sync creation returned a valid object draws immediately; if the browser deferred validation, the error path marks it and it never draws (logged). In `compileAsync` mode (below), the pipeline is *absent* until the async promise resolves — so first frames after a material change **skip the object** instead of stalling. `Observed` — this is how "pipeline creation out of the hot path" works in the render path: it's not that creation is fast, it's that *missing* is handled by skipping.

**Async path (`compileAsync(scene, camera, targetScene, onProgress)`, `Renderer.js:902`):**

- Re-runs the *same* scene walk (`_projectObject` into the *same* render list cache — the code explicitly notes "Use sceneRef for render list to ensure lightsNode matches between compileAsync and render" and "This ensures cache keys match between compileAsync and render"), but with `_handleObjectFunction = _createObjectPipeline`.
- `_createObjectPipeline`: when `_compilationPromises !== null`, **queues work items** (no pipeline work during the walk — the walk itself allocates nothing beyond the normal render list).
- Then sequentially per item: `await _nodes.getForRenderAsync(RO)` (node build with `buildAsync()` — yields to the main thread between shader *functions/stages* — Observed in `NodeBuilder.buildAsync`, "yields to main thread between shader stages"), node/binding updates (guarded by `_isPreCompiling` flag so no state leaks), `pipelines.getForRender(RO, pipelinePromises)` → `createRenderPipelineAsync` promises → `await Promise.all`, `onProgress(ProgressEvent)`, `await yieldToMain()` (one macrotask per object — "Yield between objects to allow animation frames").
- Result: shader *code generation*, WGSL validation (via `getCompilationInfo`-style diagnostics on failure), and `GPURenderPipeline` creation all happen **before the object is ever drawn**, with a bounded main-thread footprint. `compileComputeAsync` does the same for compute nodes (PR history: introduced with #32551).
- `Renderer.compile` is an alias for `compileAsync`; the example `webgpu_compile_async.html` demonstrates prewarming a scene.

**Pipeline failure/diagnostics** (both paths): `pipelineData.error` flag + `error()` log + `_reportShaderDiagnostics` (per-stage `getCompilationInfo()`, async) — Observed; no automatic recovery (the RO stays broken until its key changes).

**First-frame critical path consequence** (§22): with `compileAsync` used at load, the first *drawn* frame has zero pipeline creation; without it, each newly-seen (material-state) combination costs one sync `createRenderPipeline` + (possibly) shader module creation on its first frame, and that object is skipped until ready — for a few frames if the browser defers.

---

### 14. Bind Groups, Uniforms and Resource Binding

**Bind group lifecycle** (engine level, backend-agnostic — `Bindings.js`):

- Each node-builder state produces `BindGroup[]` (named groups: e.g. `material`, `lights`, `common`, `camera`, `cameraIndex`, per-texture groups, `shared` UBO groups). `BindGroup` = `{name, bindings[], id}`.
- `Bindings._createBindings` (once per BG object, refcounted): per binding — `isUniformBuffer` → `backend.createUniformBuffer` (GPU buffer with `UNIFORM|COPY_DST`); `isSampledTexture` → `textures.updateTexture(texture)` (ensure GPU texture exists); `isSampler` → `textures.updateSampler` (sampler cache); `isStorageBuffer` → `attributes.update(attribute, STORAGE|INDIRECT)`. Then `backend.createBindings(BG, bindings, '', 0)` → layout (C9) + first `GPUBindGroup` (C10).
- `Bindings._update(BG)` (per draw, on FULL/SHARED refresh): per binding:
  1. `nodes.updateGroup(binding)` → for uniform groups: `UniformsGroup.update()`-style snapshot compare (`updatedGroup === false` → skip entirely);
  2. `isStorageBuffer`: `attributes.update` (version gate) + **attribute identity change → `needsBindingsUpdate`** (new GPUBindGroup — a *different* storage buffer must be re-bound);
  3. `isUniformBuffer`: `binding.update()` true (dirty ranges recorded) → `backend.updateBinding` (merged `writeBuffer`) — **the GPUBindGroup is NOT touched**: the GPU buffer already points at the same `GPUBuffer`; contents were updated out-of-band. `Observed` — this is why a uniform change costs a range upload and nothing else.
  4. `isSampledTexture`: `binding.update()` (version sync) → if changed: `textures.updateTexture` (upload), then **`binding.generation !== textureData.generation` → `needsBindingsUpdate`** (the *texture object behind the binding changed* — e.g. swap to another texture, or the GPU texture was recreated). `texturesTextureData.bindGroups.add(BG)` tracks reverse refs for dispose. Then the BG cache key accumulates `texture.id + ','` and `version += texture.version` — **external textures or default (placeholder) textures force `cacheBindings = false`** (no GPUBindGroup caching at all for that BG — video/XR textures change every frame).
  5. `isSampler`: `update()` → sampler key change → `needsBindingsUpdate`.
  6. Storage textures with `mipmapsAutoUpdate`: `needsMipmap` flag → `backend.generateMipmaps` at the right time (after store).
  - If `needsBindingsUpdate`: `backend.updateBindings(BG, bindings, cacheKey, version)` → `WebGPUBindingUtils.createBindings` re-runs: **cache hit iff `versions[cacheKey] === version`** → else `createBindGroup` (fresh `GPUBindGroup` with cached views/samplers/buffers). `Observed`.

**Tracing "a typical uniform change" (the prompt's question):**

Scenario: one `color` of one material changes.
- Classic WebGL: `material.version++` → next `setProgram`: `needsProgramChange`? A color is *not* in the program key (it's a uniform value) → no program change. Uniform `setValueV3f`: `cache[0] !== v.x || …` → `gl.uniform3f` once. **Cost: 1 GL call.**
- WebGPU/common: `material.version++` → `RenderObjects.get`: `renderObject.version !== material.version` → dynamic key unchanged → **`renderObject.version = material.version`** (no rebuild). `_renderObjectDirect`: observer `needsRefresh`: not static → `equals()`: material snapshot compare → `color` differs → `materialData._version++` → RO data version mismatch → **FULL** refresh. FULL: `nodes.updateForRender` → the color's `UniformNode.update` copies r,g,b into the material UBO's `Float32Array` at its offset and `addUpdateRange(offset, 3)`; `bindings.updateForRender` → BG update → `binding.update()` true → `backend.updateBinding` → **one `queue.writeBuffer` of 12 bytes** (merged with any contiguous dirty ranges). **GPUBindGroup unchanged. Pipeline unchanged. No GL/GPU object churn.** `Observed`.

Scenario: the material's *map* is swapped for another texture of the same size.
- WebGPU: `equals()` texture compare (`value.id !== mtlValue.id || value.version !== …`) → FULL. `binding.update()` → texture generation differs → `needsBindingsUpdate` → cache key changes (new `texture.id`) → **one `createBindGroup`** (cheap GPU object; views are cached per dimension on each texture's data). The old GPUBindGroup is dropped (no explicit destroy — device-managed GC; Observed: `updateBindings` overwrites `bindingsData.group`).
- Classic: `setTexture2D` sees new `__cacheKey`? No (same params) → same GL texture? The GL texture is keyed by params, not by source — `__webglTexture` is *reused* and `texSubImage2D` re-uploads the new image into it. **Cost: one texture upload, zero GL object creation.** `Observed` — classic shares GL textures across source changes with identical parameters, which WebGPU does *not* do (each `Texture` object owns its GPU texture; sharing happens at the *view* level).

**Shared uniform groups**: `UniformGroupNode.shared = true` → the UBO is updated via `updateSharedForRender` on SHARED refreshes and deduped per render id (NodeFrame) — one upload per frame regardless of how many ROs use the group (e.g. the lights group). `Observed`.

**Dynamic vs static bindings**: WebGPU's dynamic offsets are *not used* anywhere in the backend (Observed — no `offset` field in any `setBindGroup` call). All "dynamism" is achieved by (a) UBO content updates, (b) bind group recreation on resource identity change, (c) per-camera *precomputed bind groups* (array cameras). This is a deliberate architectural choice: keep GPU objects immutable, pay small object creation for identity changes, keep the per-frame path allocation-free.

---

### 15. WebGPU Render Bundles

**Where they exist in Three.js:** `BundleGroup` (user-facing `Group` subclass) → `RenderList.pushBundle` → `Renderer._renderBundles/_renderBundle` → `RenderBundles` (ChainMap `[bundleGroup, camera, renderContext]` → `RenderBundle` holder) → `WebGPUBackend.beginBundle/finishBundle/addBundle` → `GPURenderBundleEncoder` → `executeBundles`.

**When created:** on the first render of a bundle group in a given (camera, context), or whenever `bundleGroup.version !== renderBundleData.version` (`_bundleNeedsUpdate`). The recorded content: all draws of the subtree *exactly as encoded* (pipeline, bind groups, vertex/index buffers, draw parameters — no viewports, no queries, no per-draw state calls that a bundle encoder doesn't support).

**What is reused:** the `GPURenderBundle` object itself — replayed via `executeBundles` each frame at zero JS draw-encoding cost. Additionally, while the bundle is valid, **the subtree is never traversed** (`_projectObject` short-circuit, §5) — so culling, z-computation, render-item pooling and observer work for the whole subtree are skipped. `Observed`.

**Invalidation rules (exact):** `renderBundleData.bundleGPU === undefined` (first time / disposed) OR `bundleGroup.version !== renderBundleData.version`. `version` bumps only via `bundleGroup.needsUpdate = true` (setter) — there is **no automatic invalidation** for material/attribute/texture changes inside the bundle. Consequences (Observed from the code):
- A *static* bundle (`static = true`, the default) whose objects' transforms change will replay *stale* draws unless the app bumps `needsUpdate` — this is the contract: "The structure is assumed to be static and does not change. E.g. no new objects are added to the group. If a change is required, an update can still be forced by setting the needsUpdate flag."
- The observer's fast path also recognizes bundles: `isBundle = renderObject.bundle !== null && bundle.static === true && data.version === bundle.version` → returns SHARED/NONE without full comparison (`NodeMaterialObserver.needsRefresh`). `Observed`.
- Interactions: **changing uniforms inside a bundle is fine** (UBO contents are referenced by the bundle's bind groups and updated out-of-band — the bundle replays with the new UBO contents); **changing a camera is not representable** (bundle encodes no camera-dependent state beyond what's in bind groups/pipeline — camera matrices live in the per-object UBO, which *is* updated out-of-band, so a moving camera *does* work for transforms; what *doesn't* work is viewport/scissor changes mid-bundle and occlusion queries — both Observed limitations with explicit comments/warnings).
- The bundle key includes the **render context** (attachment state) — the same BundleGroup under two render targets has two bundles. `Observed`.

**What scene types benefit:** large, structurally static geometry clusters (environment furniture, vegetation chunks, static props) rendered with the same material/geometry — exactly the "mostly the same from frame to frame" workload of an animation player. The `webgpu_performance_renderbundle.html` example measures the delta. **What prevents broader use:** (1) the coarse `needsUpdate` contract (any per-object animation inside the bundle requires bumping the version → full re-record, including re-traversal — there is no *partial* bundle invalidation); (2) no viewport/queries inside; (3) the WebGL fallback ignores bundles entirely; (4) `BundleGroup` can't contain lights (doc comment).

**Why bundles reduce JS/API overhead (Inferred, from structure):** a bundle of N draws replaces N × (`_draw` reference compares + draw calls) with 1 × `executeBundles` entry, and replaces the subtree traversal + N × observer checks + N × render-item operations with 1 version compare. The GPU-side benefit is minor (same encodings); the CPU-side benefit is the real one — matching Three.js's overall CPU-first optimization strategy.

---

### 16. WebGPU Compute

**Representation:** `ComputeNode` (`src/nodes/gpgpu/ComputeNode.js`) wraps a TSL function; `renderer.compute(computeNodes, dispatchSize)` / `computeAsync` drive the path: `Nodes.updateForCompute` (node updates), `Pipelines.getForCompute` (compute pipeline cache, C8), `Bindings.getForCompute/updateForCompute` (per-version bind group rebuild — Observed: compute BGs are recreated when the compute node's *version* changes), `backend.compute(computeGroup, computeNode, bindings, pipeline, dispatchSize)`.

**Dispatch** (`WebGPUBackend.compute`, 1889): `beginCompute` (per group: one compute pass encoder per compute *group* of nodes — nodes can be grouped to share a pass), `encoder.dispatchWorkgroups(x, y, z)` or **`encoder.dispatchWorkgroupsIndirect(indirectBuffer, offset)`** when `dispatchSize` is an `IndirectStorageBufferAttribute`. Compute pass end, then submit happens with the enclosing render context (compute is encoded into the same command encoder flow — `beginCompute`/`finishCompute` pair around the pass). `Observed`.

**Storage resources:** `StorageBufferAttribute` / `StorageInstancedBufferAttribute` (bound as read-only storage, or read-write storage in compute stages — `WebGPUBindingUtils._createLayoutEntries`: `COMPUTE` + `READ_WRITE/WRITE_ONLY` → `GPUBufferBindingType.Storage`); `StorageTexture`/`StorageArrayTexture`/`Storage3DTexture` (storage textures with `store` binding; mipmap generation via `WebGPUTexturePassUtils` after store); atomic fragment access via storage buffers (`isAtomic` → `Storage` binding in fragment stage — Observed comment: "Atomic buffers require a read_write storage binding. Per the WGSL spec this is only valid in the fragment stage").

**GPU-residency:** compute output feeds rendering **without CPU readback** by design — the examples (`webgpu_compute_particles*.html`, `webgpu_compute_cloth.html`, `webgpu_compute_rasterizer.html`, `webgpu_tsl_vfx_*.html`) bind compute-write storage buffers directly as vertex inputs, and storage textures as frame inputs to the next compute/render. Readback exists (`ReadbackBuffer`, `mapAsync` on COPY_DST|MAP_READ buffers in `WebGPUAttributeUtils` ~line 403/450, `webgpu_multiple_rendertargets_readback.html`) but is an explicit opt-in.

**Where built-in systems actually use compute (Observed):** core renderer systems **do not** — shadows, transmission, PMREM, environment, background are all render-pass based. Compute appears in: (1) the public API (`renderer.compute`), (2) TSL examples/addons: GPGPU sorting (`examples/jsm/gpgpu/BitonicSort.js`, `CountingSort.js`), `GPUComputationRenderer` (jsm, WebGL2-oriented but TSL-compat), **`ClusteredLightsNode`** (`examples/jsm/tsl/lighting/ClusteredLightsNode.js` — one thread per cluster builds light lists into storage buffers, called from `updateBefore`, `renderer.compute(this._compute)`), Gaussian splatting (`examples/jsm/objects/GaussianSplat.js`), and many VFX/particle/rasterizer examples. So: **the compute *infrastructure* is complete and cache-correct; compute *usage* is example-driven, not core.** `Observed`.

**Indirect dispatch/draw:** supported (`dispatchWorkgroupsIndirect`, `drawIndirect`/`drawIndexedIndirect`, `IndirectStorageBufferAttribute` with offset arrays). `Observed` — but no core system uses GPU-written draw/dispatch *counts* (e.g., no GPU-side culling that writes indirect draw args).

**Lessons for animation workloads (Recommended):** the binding/pipeline model is ready for GPU-resident animation (skeletal update in compute, particle/secondary motion in compute, procedural deformation into storage buffers) — the missing piece Three.js doesn't provide is *core* integration (e.g., a `SkinnedMesh` whose bone updates run in compute). For a custom player, the portable pattern is: compute writes a storage buffer (matrices/positions/indirect args) → render stage reads it → no CPU round-trip; cache the compute pipeline by node version exactly like `Pipelines.getForCompute`; group compute nodes sharing a pass.

---

### 17. Textures and Memory Bandwidth

**Runtime renderer techniques (both backends):**

1. **Delayed upload / placeholder**: common `Textures.updateTexture` — if `texture.version === 0` (no image yet) → `createDefaultTexture` (1×1) so the object can render immediately; the real texture is created+uploaded when `version > 0` and `image.complete`. Classic: same idea (`__version` vs `version`), uploads on first bind after the image arrives. `Observed`.
2. **Versioned subresource updates**: common: `textureData.version === texture.version` early-out (C13); WebGPU upload = `queue.copyExternalImageToTexture` (HTMLImage/VideoFrame/ImageBitmap — **GPU-to-GPU, no CPU read of pixels**) or `_copyBufferToTexture` (CPU typed arrays). Classic: `texStorage2D` once + `texSubImage2D` on version bump; `ImageBitmap` skips `pixelStorei` setup. `Observed`.
3. **Video textures**: classic `updateVideoTexture` checks `video.readyState` + currentTime change per bind (frame-level dedup); `VideoTexture` bumps `needsUpdate` per *video frame* via `requestVideoFrameCallback` (falling back to a per-renderer-update check when rVFC is unsupported — `src/textures/VideoTexture.js`), so WebGPU uploads exactly once per new video frame. `Observed`.
4. **Mipmap generation**: on upload when `generateMipmaps` and no manual mips (WebGPU: `backend.generateMipmaps` → blit chain in a one-off command encoder, `WebGPUTexturePassUtils`; classic: `gl.generateMipmap`); render-target mipmaps generated per frame only when the filter needs them (`updateRenderTargetMipmap`); **storage textures**: `mipmapsAutoUpdate` with `needsMipmap` flag deferred to after store (`Bindings._update`). `Observed`.
5. **Sampler caching** (WebGPU only, C11): keyed by filter/wrap/anisotropy string; refcounted; anisotropy honored only for linear-linear-linear (else nearest per comment). Classic: no samplers — `texParameter` per bind (state-mirrored).
6. **Texture view caching** (WebGPU, C12): per dimension string on the texture data — views are created once per (w, h, layers, mipCount, baseMip) and shared across all bind groups.
7. **Texture sharing**: classic shares GL textures across `Texture` objects with identical 14-parameter cache keys (refcounted, `Observed`); WebGPU shares *views/samplers* but each `Texture` has its own GPU texture (generation-tracked).
8. **MSAA**: separate multisampled color textures + resolve targets; `storeOp = Discard` for non-stored buffers (bandwidth); `updateMultisampleRenderTarget` blit (classic); XR external MSAA textures handled per face.
9. **Array/3D/cube**: `layerUpdates` per-layer partial upload for array textures (common, `Observed` — the one true partial texture update path); cube via per-face copy; 3D via full copy; compressed (KTX2) via `_copyCompressedBufferToTexture` with `GPUTexelCopyTextureInfo` per mip/layer.
10. **External video/XR**: `importExternalTexture` per frame (explicitly uncached — "External textures can change every frame, so their descriptors must not be cached", Observed comment), plus `copyElementImageToTexture` for `HTMLTexture` (DOM elements painted onto the canvas — Chrome 138+/150+ API paths, `Observed`).
11. **Color space**: sRGB formats used natively (`RGBA8UnormSRGB` etc.) so the GPU does the decode; `premultiplyAlpha`/`flipY` handled in the copy call, not CPU conversion (WebGPU); classic uses `UNPACK_*` pixel store + `UNPACK_COLORSPACE_CONVERSION_WEBGL` when primaries differ. `Observed`.

**Asset-delivery techniques (separate from runtime, per the prompt):**

- **KTX2/Basis** (`examples/jsm/loaders/KTX2Loader.js`): KTX2 container + Basis Universal WASM transcoder (`basis_transcoder.wasm`); `detectSupport(renderer)` picks the best GPU-native compressed format (ETC2/ASTC/BPTC tier per `WebGLCapabilities`/features) *at load time* — runtime cost is then just `texSubImage2D`/`copyExternalImageToTexture` of already-compressed blocks. `Observed`.
- **Draco/meshopt** (`examples/jsm/loaders/DRACOLoader.js`, `MeshoptDecoder`): WASM decoders for compressed geometry; meshopt also provides vertex cache/overlay optimization at *asset* level (decoder is bundled, `#32696` upgraded to v1.0). `Observed`.
- **glTF texture handling**: `GLTFLoader` maps `image` → `Texture` with `colorSpace` from the sampler; KTX2/Draco/meshopt are plugged via loader extensions. Runtime cost is identical to any texture. `Observed`.
- **ImageBitmap** usage in loaders (e.g. `ImageBitmapLoader`) to offload decode; the upload fast-paths above then avoid a second CPU pass.

**Bandwidth-relevant verdicts (Inferred):** the biggest texture-bandwidth wins in this codebase are (a) HalfFloat internal target only when needed (opt-out via `outputBufferType: UnsignedByteType` — documented in the Renderer options), (b) MSAA discard stores, (c) GPU-direct image copies (no CPU pixel reads), (d) compressed textures, (e) mipmap generation only on change, (f) the transmission pass's `transmissionResolutionScale` (Observed: the transmission RT is scaled by that factor — a deliberate bandwidth/quality knob).

---

### 18. Render Passes, MSAA, MRT and Attachment Reuse

**Pass creation**: one `GPURenderPassEncoder` per `renderContext` per `render()` call (`beginRender`), ended in `finishRender`; nested renders (cube faces, transmission, post effects, output pass) each create their own context+pass. There is **no pass merging across render calls** (each `render()` submits its own encoder — Observed). Within one pass, Three.js avoids:
- **Redundant clears**: `loadOp = Clear` only for attachments whose `renderContext.clearColor/clearDepth/clearStencil` flags are set (autoClear && autoClearX); otherwise `Load`. A mid-render `renderer.clear()` sets the flags for the *next* pass. For MSAA targets with `storeMultisampled*Buffer = false`, the corresponding `storeOp = Discard` — the resolved buffer is never written back (Observed). For fullscreen passes over external textures, the previous external content need not be loaded (`clearExternalColor`, Observed comment).
- **Redundant passes**: the output (tone map/color space) pass exists only for canvas output (or when tone mapping is active in classic); rendering to an RT skips it (`isToneMappingState` = `getRenderTarget() ? false : true`, Observed in `NodeManager`).
- **Resolve/copy operations**: MSAA resolve is done by the GPU as part of the pass (`resolveTarget`) — no explicit blit for color (classic's `updateMultisampleRenderTarget` blits only when there's no `WEBGL_multisampled_render_to_texture`; WebGPU always resolves in-pass); `copyFramebufferToTexture`/`copyTextureToTexture` exist for explicit copies (e.g. `webgpu_video_frame.html`, post-processing captures) and are encoder-based (no CPU involvement).
- **Attachment reuse**: the pass *descriptor* and attachment *objects* are cached per (target, context key) and mutated in place (`reset()` + load/store/clear only) — Observed C17.
- **MRT**: per-target formats/blending (`BlendMode` per target, `MaterialBlending` fallback to material blending — Observed), per-target clear values (`mrt.getClearColor(name)`), `drawBuffers` state (classic, WeakMap-cached) / multiple color attachments (WebGPU).
- **Depth/stencil**: depth format chosen from capabilities (`WebGPUUtils.getCurrentDepthStencilFormat` — `depth32float`/`depth24plus` with stencil variants); reversed-Z via pipeline depth compare functions (WebGPU) / `EXT_clip_control` (WebGL); polygon offset → `depthBias` (triangles only, Observed).
- **Transient resources**: the transmission RT, output RT, PMREM RTs, and post-processing ping-pong RTs are allocated lazily per scene/camera and retained (no per-frame allocation); `RenderTarget` objects themselves are user-managed (explicit dispose).

**What can be borrowed (Recommended, detail in §28/§31):** the *attachment state as a cache key* (context key = texture ids + face + mip) so descriptor objects are stable; the *flag-driven load/store ops* (make clear/discard an explicit per-attachment decision, not a blanket clear); *in-pass resolve* with discard for depth-only MSAA; *separate output pass* only when a linear-space intermediate is actually needed; and the *one command encoder per logical pass, submitted once* discipline.

---

### 19. Instancing, Batching and Draw Reduction

**The full draw-reduction stack (Observed, with mechanisms):**

| Level | Mechanism | Draw calls | Vertex data | Per-object CPU |
|---|---|---|---|---|
| 0 | One `Mesh` per object | N | per-object geometry upload | full (traversal + observer + draw) |
| 1 | `InstancedMesh` | 1 (or per material) | one geometry, `instanceMatrix` (16 float/obj) + optional `instanceColor` | per-object matrix *write* into the buffer (app code), one buffer upload |
| 2 | `BatchedMesh` | N (multi-draw) or 1 (native `WEBGL_multi_draw`/indirect) | one merged geometry; matrices in a **texture** (4 texels/matrix), per-object vertex counts in an **indirect texture** + `_multiDrawStarts/Counts` | per-object `setMatrix`/`setColor` writes into typed arrays → texture uploads |
| 3 | `BundleGroup` (WebGPU) | N encoded once | as 1/2 | traversal skipped while version unchanged |
| 4 | `LOD`, frustum culling, `visible`, `layers`, occlusion (opt-in) | − | − | per-object test |

- `InstancedMesh` specifics: `instanceMatrix = InstancedBufferAttribute(Float32Array(count*16), 16)`, `usage` from the attribute (app sets `DynamicDrawUsage` for animated instances — which the observer then *forces* a FULL refresh every frame for that object, Observed `hasDynamicInstancing`), `computeBoundingSphere` over instances for culling, `count` clamped to [0, count] with 0 → skip draw (`getDrawParameters` returns null).
- `BatchedMesh` specifics: `addObject(geometry, matrix)` merges geometry (remap indices, apply matrix to positions/normals/UVs, record per-object `_multiDrawStarts/_multiDrawCounts`), matrices/colors stored in `DataTexture`s (`_matricesTexture`, `_colorsTexture`) that are uploaded on `version` bump; the vertex shader fetches the matrix with `drawIndex`/`_gl_DrawID` (`Batch.js` TSL / `batching_pars_vertex.glsl`); `getMatrix/setMatrix` read/write the texture's CPU array directly (no per-object objects beyond the merged geometry). `Observed`.
- **Instancing + morph**: `InstancedMesh.morphTexture` (per-instance morph influences texture) — version-tracked by the observer (Observed).
- **Skinning + instancing**: supported combination (`webgpu_skinning_instancing.html`); bone data via UBO/texture per §8.
- **Sort order**: instances/batches are single render items — they sort *as one* (z of the bounding sphere); per-instance depth order is the GPU's job (depth test). `Observed`.

**Answer to the prompt's question (when does Three.js move repetition into instance data?):** when the app chooses `InstancedMesh`/`BatchedMesh` — the renderer provides *zero* automatic mesh merging or instance conversion. The renderer's job is to make both cheap: one instanced draw, version-gated buffer/texture upload, per-instance matrix fetch in the vertex stage, bounding-sphere culling over the whole set. `Observed`.

**Transferability (Recommended):** the *representation* (instance attribute buffer; matrices-as-data) is directly portable. For an animation player the stronger form is a **storage-buffer** instance list + **indirect draw count** (GPU-side culling can zero out invisible instances without a CPU pass) — Three.js has the pieces (storage attributes, `drawIndirect`, `IndirectStorageBufferAttribute`) but no core system that writes the indirect args on the GPU.

---

### 20. Animation and Incremental Frame Updates

This is the section the study is built around. The **true incremental-update model** of the common renderer, traced for each scenario (steady state: scene of static meshes + a few animated ones, plain materials, no nodes):

Preliminaries: `nodeFrame.frameId++` per animation tick; `renderId = info.calls` per `render()` call; each RO has a monitor snapshot (worldMatrix clone, material version, geometry id+version, drawRange, morph influences, instance/batch texture versions, bundle version, light-map versions, environment intensity/rotation, center).

1. **Only camera transform changes.**
   - Scene: full traversal + render list rebuild (pooled items) + sort. (Culling re-runs; z values recomputed.)
   - Per object: observer `equals()`: **worldMatrix unchanged** (camera doesn't touch it) → material snapshot (per-render dedup: compared once for the shared material) → geometry (per-render dedup) → all equal → `NONE` (or `SHARED` on the first render id — to push shared UBOs once).
   - Camera-dependent data: `camera` UBO (per-object? no — the *camera* uniform group is shared; its `updateBefore` runs once per render scope via `NodeFrame` dedup) → **one UBO range upload** (view/projection). Pipeline: `needsRenderUpdate` false (camera not in state key — Observed: the 29-field key has no camera fields; frontFaceCW excepted, which is object-scale-based). Bindings: shared group updated once.
   - GPU: same binds (reference cache hits), same draws.
   - **Net cost: traversal + list + 1 shared UBO upload + draws.** No per-object CPU beyond one `Matrix4.equals` per object (the worldMatrix compare — cheap: 16-float loop with early exit).
2. **Only one object's transform changes.** Same as (1) + for that object: `equals()` fails at worldMatrix → **FULL** → its per-object UBO (modelViewMatrix etc.) range upload → its draws. All other objects: NONE. `Observed` — the *only* per-object cost in the whole frame is its own matrix upload.
3. **Only material color changes (one material, M objects).**
   - `material.version++` → every RO of that material: `RenderObjects.get` sees version bump, dynamic key unchanged → `version = material.version` (no rebuild).
   - Observer: per-render material snapshot compare (once for the material) → `_version++` → all M ROs mismatch → **FULL** for all M (the material data is shared, so the compare is paid once, but each RO's per-object UBO receives the color).
   - Net: M × (per-object UBO range upload of the color) — if the color lives in the *shared* material UBO group, the upload is one range and all M ROs see it (the observer still returns FULL, which is the conservative path — Observed: refresh classification is per-RO, update lists are per-RO).
4. **Only one uniform changes (node material).** That RO (and any RO sharing the same material object) get FULL; the `UniformNode.update` writes the value into the UBO array + `addUpdateRange`; `Bindings._update` merges contiguous dirty ranges → minimal `writeBuffer` calls; GPUBindGroup untouched. `Observed`.
5. **Only one vertex attribute range changes** (`attribute.addUpdateRange`/`needsUpdate`).
   - `attribute.version++` → RO's `needsGeometryUpdate`? That checks *attribute identity* (id/uuid), not version — so no RO rebuild. Observer geometry section (per-render dedup for the geometry): attribute version differs → `geometryData._version++` → RO mismatch → FULL → `geometries.updateForRender` → `Attributes.update` (version gate) → `WebGPUAttributeUtils.updateAttribute`: **per-range writeBuffers** (the app's update ranges) → draws. `Observed`.
6. **Only a texture frame changes** (`texture.needsUpdate = true`, e.g. a frame sequence or video).
   - `texture.version++` → `Textures.updateTexture` uploads (GPU copy) → binding update: texture *generation unchanged* (same GPU texture) → **no GPUBindGroup recreation**; the bind group's cached key/version changes (`versions[cacheKey] !== version`) — Observed: `createBindings` compares `bindingsData.versions[cacheKey] === version`; a version change **does** create a new GPUBindGroup even though the view is identical. (This is slightly more churn than necessary — the view cache makes it cheap; noted as an Inferred inefficiency/choice.)
   - RO: observer texture compare (`value.version !== mtlValue.version`) → FULL (but only node/binding updates; the texture upload already happened).
7. **Skeletal animation.** Skinned ROs are **always FULL** (`hasAnimation = object.isSkinnedMesh`, Observed — the observer short-circuits to FULL before any compare). Per draw: `skeleton.update()` in updateBefore (recompute bone UBO/texture from `bone.matrixWorld` — CPU), UBO/texture upload (version bump), draw. No special path beyond forced FULL. `Observed`.
8. **Morph-target animation.** Non-skinned morphed mesh: observer compares `morphTargetInfluences` element-wise (per RO) → mismatch → FULL → influence UBO range upload (and morph *texture* update only when the morph data itself changed — version-gated). Instanced morphs: `morphTexture.version` compare. `Observed`.
9. **Thousands of instances, transforms changing.** `InstancedMesh` with `DynamicDrawUsage` instance matrix: observer `hasDynamicInstancing` → **FULL every frame**; `Attributes.update` uploads the *whole* instance buffer every draw (no range merge for attributes); one draw call. CPU cost scales with N only in the app's matrix writes; renderer cost is O(1) draws + one buffer upload. `Observed`. (If the app instead used `StaticDrawUsage` + `needsUpdate` per batch, it could upload only dirty ranges — the machinery exists.)
10. **Nothing changes, another frame is requested.**
    - Traversal + list + sort (the irreducible cost of the retained-list design — Observed: there is *no* "scene unchanged → skip traversal" fast path; `BundleGroup` is the only structural escape).
    - Per object: observer `equals()` all pass → NONE (matrix compare is the per-object cost).
    - Shared UBOs: updated once per render id (the SHARED-on-new-renderId rule ensures the shared groups are pushed at least once per render — e.g. camera/time values).
    - Pipelines: state-diff no-op. Draws: reference-cached binds, draw calls emitted (GPU still renders — the app asked for a frame).
    - **Net: traversal + N × Matrix4.equals + a few shared UBO range writes + N draw encodes.** No allocations (pooled items, reused descriptors, WeakMap hits). This is the cheapest frame the architecture produces. `Observed`.

**Verdict (Inferred):** for an animation player whose scenes are 90% static, the per-object steady-state cost is one 16-float equality plus a couple of integer compares — the architecture was explicitly shaped for this (PR #34162's motivation, the `static` flag, the bundle traversal skip, per-render dedup #33198). The residual costs (full traversal, per-object monitor compare, draw encoding) are the natural floor of a retained JS renderer; the only way below it is render bundles (traversal skip) or moving to a more coarsely-retained model.

---

### 21. CPU/GPU Synchronization and Stall Avoidance

**Stall sources and Three.js's mitigations (Observed unless noted):**

| Stall risk | Three.js behavior |
|---|---|
| Synchronous shader compilation (classic) | `gl.compileShader` is blocking in the classic renderer; no `compileAsync`/`linkProgram` fallback used (WebGL2's async compile APIs are **not** used — Observed absence). Mitigation: program caching + `prepareMaterial`/`compile()` prewalk (synchronous, app-driven). |
| Sync pipeline creation (WebGPU) | `createRenderPipeline` called synchronously on first use, but (a) the object is skipped until `isReady`, (b) validation errors captured via `pushErrorScope` without blocking, (c) `compileAsync` moves creation to `createRenderPipelineAsync` + `yieldToMain` pacing. |
| Node-graph build (JS, heavy) | `build()` sync in render path; `buildAsync()` in compile path (yields between stages); `getForRenderDeferred` provides a *queued, sequential, non-blocking* build for the render path (public, currently un-wired in core — Observed: only `compileAsync` calls `getForRenderAsync`). |
| GPU→CPU readback (occlusion) | Fresh `MAP_READ` buffer per frame (never mapped twice — the old one is destroyed after `mapAsync` resolves); results applied on a *subsequent* frame (one-frame latency by design); the resolve path is async and non-blocking (`resolveOccludedAsync` awaits `mapAsync` outside the frame). |
| Timestamp query readback | Fixed pool (2048 queries), single resolve+copy per resolve cycle, `mapAsync` with a `pendingResolve` guard (concurrent callers share one in-flight resolve; if the buffer is still mapped → return last value). `Observed` — a clean pattern for periodic GPU metrics. |
| Readback buffers (user) | `ReadbackBuffer` (common) allocates a `COPY_DST|MAP_READ` buffer, `mapAsync`, callback — non-blocking; `webgpu_multiple_rendertargets_readback.html`. |
| Texture upload stalls | All uploads are queue-side (`copyExternalImageToTexture`/`writeBuffer`/`texSubImage2D`) — never `readPixels`; initial attribute upload via `mappedAtCreation` (synchronous map at creation — a one-time stall, Observed); classic `texImage2D`/`texSubImage2D` can block on large CPU sources (Inferred, standard GL behavior). |
| Pipeline/buffer *recreation* | Buffers: reallocated only on size change (classic) — never per frame; render-target textures: destroyed+recreated on version bump (common `isRenderTarget` path, Observed) — a deliberate correctness choice (content is invalid anyway). |
| Framebuffer reads | `readRenderTargetPixels` (classic) is synchronous by design (documented API); not used by any core per-frame system. |
| Image decode | `image.complete` checks + default-texture placeholders avoid upload stalls; `ImageBitmap` decodes off the upload path. |
| GPU error handling | `device.onuncapturederror` → `renderer.onError` (async, non-blocking); pipeline validation error scopes; shader diagnostics fetched async. Device loss: `device.lost` → `onDeviceLost` → `_isDeviceLost` gates rendering (frames are dropped, no crash). `Observed`. |
| Promise-based GPU ops | `compileAsync`/`compileComputeAsync` are the only long-running promise paths; they're explicitly *outside* the frame (app-called) and yield per object. |

**Patterns worth adopting (Recommended):** (1) *fail-open with skip* (missing pipeline → skip the object, keep rendering) instead of blocking; (2) *one-frame-latency readback* (occlusion) — never block a frame on GPU results; (3) *fixed query pools with shared in-flight resolve* (timestamps); (4) *error scopes for async validation* so a bad shader degrades to a log, not a freeze; (5) *device-loss gating* (drop frames rather than throw).

---

### 22. Startup and First-Frame Performance

**First-frame critical path (WebGPU, canvas target, no `compileAsync`):**

```
await renderer.init()
├── requestAdapter (powerPreference, compatibility feature level, xrCompatible)
├── requestDevice (ALL supported features — max opportunistic features, Observed)
├── canvas context configuration (format from outputType/preferredFormat, alpha, usage)
├── subsystem construction (NodeManager, Animation, Attributes, … — cheap JS objects)
└── Animation.start() → first rAF

render(scene, camera)  [first frame]
├── _getFrameBufferTarget → RenderTarget creation → GPU texture+depth creation (MSAA views if antialias)
├── traversal → render list build
├── per new (material-state):
│   ├── NodeBuilder.build()  ← JS-heavy: node graph → WGSL strings (synchronous, main thread)
│   ├── createShaderModule ×2 (GPU-side validation may defer)
│   ├── createBindGroupLayout (cached by entries)
│   ├── createBindGroup(s) + createUniformBuffer(s) + first UBO writeBuffer
│   └── createRenderPipeline  ← GPU work (validation); object skipped until ready
├── attribute buffers: mappedAtCreation upload (synchronous CPU→GPU copy at creation)
├── textures: GPU texture create + copyExternalImageToTexture (async queue)
├── background (if any: PMREM if equirect → several blur passes!)
├── pass encode + submit
└── output pass: quad material build (NodeMaterial) + its pipeline + draw
```

**What can move earlier / async (Observed mechanisms + Inferred suggestions):**
- `compileAsync(scene, camera)` before the first `render()`: moves node build + pipeline creation off the first frame entirely (the example `webgpu_compile_async.html` is the canonical usage).
- `compileComputeAsync` for compute-heavy loads.
- Texture preload: `texture.needsUpdate` after the image is ready; the default-texture placeholder means the first frame renders even with pending images.
- Environment/PMREM: `PMREMGenerator.fromEquirectangular` is itself a multi-pass render (Observed: `_fromEquirectangular` → cubeUV RT + blur passes) — do it at load, not first frame.
- `yieldToMain` pacing (compile path) bounds main-thread occupancy — Inferred: the same pacing could be applied to first-frame geometry uploads for huge scenes (Three.js does not; attribute creation is a synchronous `mappedAtCreation` burst).
- Inferred gaps: no *worker-based* shader build (the node build is main-thread-only), no *shader precompilation across documents* (no `GPUShaderCache`/pipeline-cache persistence — WebGPU's `GPUPipelineCache` API is **not used**; Observed absence), no *deferred attribute upload* (first upload is synchronous).

**Startup vs steady-state verdict (Inferred):** first frame ≈ (scene traversal + Σ per-unique-material node builds + Σ pipeline creations + full geometry/texture upload) — dominated by node build + pipeline creation for diverse scenes, by upload bandwidth for asset-heavy scenes. Everything else in the renderer is designed so that *frame 2 onward* never pays for any of it.

---

### 23. Resource Lifetime and Memory Management

**Lifecycle per resource class (Observed):**

- **Geometry/attributes**: `BufferGeometry` (user-owned) → RO attribute list (cached per RO) → GPU buffer (created on first draw of that attribute; `destroyAttribute` on RO dispose → `attributes.delete` → backend destroy + `info.destroyAttribute`). Attribute `dispose` event → RO clears its attribute cache (`onGeometryDispose`); geometry `dispose` → RO disposed (full pipeline/binding teardown). WeakMap-based, so *unused* ROs are GC-eligible, and their refcounts drop to zero → GPU objects released. `Observed`.
- **Programs/pipelines**: refcounted (`usedTimes`); released at 0 → cache entry deleted; GPU objects: shader module has no explicit destroy (device-scoped, Inferred: relies on device GC — a *memory-hold* trade), pipeline likewise (no `pipeline.destroy()` call in source — Observed absence; `deleteBindGroupData` removes backend data but GPU pipeline objects are not explicitly destroyed).
- **Bind groups**: engine BGs refcounted via `Bindings` data (`usedTimes`); GPUBindGroups are *overwritten* (old ones dropped, device-GC'd) — no explicit destroy (Observed).
- **Samplers**: refcounted, `destroySampler` at 0 (explicit `sampler.destroy()` — Observed in `_releaseSampler`).
- **Textures**: `textureData` per `Texture` (WeakMap); `onDispose` → `_destroyTexture` → backend `destroyTexture` (explicit `texture.destroy()`) + bind-group reverse refs invalidated (`bindingsData.versions = undefined` on each BG referencing it — Observed: this is the dispose-driven bind-group invalidation). Default textures replaced, not double-freed.
- **Render targets**: `updateRenderTarget` size diff → `texture.needsUpdate` → destroy+recreate (GPU) on version bump; depth textures per mipmap level retained in `depthTextureMips`; RT `dispose` event → cleanup. MSAA side-textures (`msaaTexture(s)`) created lazily, destroyed with the texture.
- **Shadow maps**: per light, retained; disposed with the light's shadow RT (user/scene teardown).
- **Compute resources**: compute node → pipeline (refcounted) + BGs (recreated per version, old ones dropped); storage buffers via the attribute path.
- **Temporary/readback buffers**: occlusion read buffers are *deliberately fresh per frame* (never mapped twice — Observed); resolve buffers pooled by size; timestamp buffers fixed-pool; `ReadbackBuffer` user-managed; UBOs retained for the renderer's life (per BG).
- **Weak references throughout**: `DataMap` (WeakMap), `Lighting._lightsNodeMap` (WeakMap), observer module caches (WeakMap), `currentDrawbuffers` (WeakMap) — the entire per-object metadata layer is GC-eligible, so scene teardown doesn't require explicit renderer-side cleanup for *most* objects (explicit `dispose()` events still accelerate it). `Observed`.

**Deliberate memory-for-speed trades (Q24, consolidated):** retained ROs for every (object, material, context, lights) tuple ever seen; 10-frame render-list retention; node-builder cache per structural key (multiple entries per material across light/env states); per-texture view caches; sampler cache; classic `webglTextures` sharing map; HalfFloat internal frame target (default `outputBufferType: HalfFloatType`, opt-out documented); transmission RT (scaled by `transmissionResolutionScale`); per-light shadow maps; batched matrices/color textures; timestamp pools; GPU objects not explicitly destroyed (pipelines/shader modules/bind groups) — Inferred: bounded by scene lifetime, freed at device loss/renderer dispose.

**Eviction policies found (Observed):** render lists (>10 frames stale → cleared); nothing else — pipelines, node builds, textures, VAOs (fallback) are *never* evicted while referenced, and never LRU-evicted while unreferenced (WeakMap GC is the only eviction). For a long-lived player with churning materials, this is a *retention risk* (Inferred) — Three.js trades memory for hit-rate determinism.

---

### 24. The Small Things That Add Up

Concrete micro-optimizations found in source (≥20, all Observed unless marked):

1. **Pooled render items** (`RenderList.renderItems`, `WebGLRenderLists.renderItems`) — zero per-frame item allocation.
2. **Module-scope `_chainKeys` arrays** nulled after each WeakMap-chain lookup — no key allocation in the hottest cache path.
3. **`submit()` reuses a module `_commandList` array** — queue submission allocates nothing.
4. **Resettable GPU descriptor objects** (`src/renderers/webgpu/descriptors/*` with `.reset()`) — pipeline/bind-group/buffer/texture/query creation reuses one descriptor each.
5. **`mappedAtCreation` initial attribute upload** — first GPU buffer fill without a queue submission.
6. **In-place update-range merge** (WebGL attributes; "to reduce garbage collection between frames" — upstream comment).
7. **Contiguous-range merge for uniform `writeBuffer`** (WebGPU, PR #33813; zero-allocation loop).
8. **Per-render dedup of material/geometry deep compares** (`_renderId` tokens in the observer; PR #33198) — N objects sharing a material pay the snapshot compare once.
9. **`NodeFrame` update scopes** (FRAME/RENDER/OBJECT) — shared nodes (lights, camera, time) update once per scope, not per object.
10. **Per-render id cache of the scene+lights dynamic key** (`callHashCache`) — `hashArray` paid once per render per scene.
11. **`_lastOcclusionObject` dedup** — one occlusion query per object even with multiple material groups.
12. **`_addedIndices` set in `UniformsGroup`** — one update range per uniform per cycle, no duplicates.
13. **`_quadCache` for the output pass** — the tone-map quad + material persist; fragment node swapped only when the output cache key changes.
14. **Frozen `_emptyArray`** for `lightsNode.setLights([])` — no empty-array allocation when lighting is disabled.
15. **`_scene` module-scope fallback Scene** — non-scene `render(scene)` targets don't allocate a scene.
16. **`_shadowSide` lookup table** (FrontSide↔BackSide swap for shadow passes) — no per-call branching.
17. **`_protoKeysCache`** (WeakMap per constructor) in `RenderObject.getKeys` — material prototype getter enumeration cached after first key build.
18. **Texture view cache per dimension string** (`view-w-h-…`) — `createView` once per config.
19. **Sampler cache by parameter string** — `createSampler` once per (filter, wrap, anisotropy) set.
20. **Bind-group layout cache by `hashString(JSON.stringify(entries))`** — `createBindGroupLayout` shared across all structurally identical groups.
21. **Programs keyed by shader *code string*** (WebGPU stages) / **`WebGLShaderStage` dedup** (classic) — compiled shader objects shared across materials.
22. **`descriptor.reset()` on render-pass descriptors** + attachment-object reuse — no per-frame `GPURenderPassDescriptor`/attachment allocation.
23. **`currentSets` reference cache in `WebGPUBackend._draw`** — `setPipeline/setBindGroup/setVertexBuffer/setIndexBuffer/setStencilReference/setBlendConstant` only on identity change.
24. **`needsGeometryUpdate` id-based attribute tracking** (`attributesId`) — attribute *object* swap detection without array compares.
25. **`_frameBufferTargets` retained per canvas** — the internal HalfFloat target is created once, resized in place.
26. **Camera-index bind groups precomputed per array camera** (`cameraData.indexesGPU`) — no per-frame `createBindGroup` for view indices.
27. **`RenderList.finish()` nulling of stale items** — breaks GC retention of scene objects from previous frames.
28. **Classic: `mat2/3/4array` + `arrayCacheF32/I32` pools** — matrix/vector uniform flattening never allocates.
29. **Classic: `updateList[id] !== frame` UBO once-per-frame gate** — UBOs with N consuming materials upload once.
30. **`_htmlTextures` shared `onpaint` callback** — one paint listener for all HTMLTextures, per-element `changedElements` filtering.
31. **`getDrawParameters` reuses `this.drawParams`** — draw-range math allocates nothing per draw.
32. **`_viewDescriptor` reuse in pass-descriptor building** (per-attachment view descriptors reset between attachments).
33. **`warnOnce`** — one-time warnings (e.g., PCFSoftShadowMap deprecation) so the hot path doesn't repeatedly build warning strings.
34. **`info.autoReset` in the animation loop** (common) vs in-render (classic) — the reset (counter zeroing of ~20 counters) is once per frame, not per render call.

---

### 25. WebGL vs WebGPU Architecture (side-by-side)

| Concern | WebGL path (classic / fallback) | WebGPU path | Transferable lesson |
|---|---|---|---|
| Shader compilation | Sync `compileShader`/`linkProgram` per program miss; no async API used; `compile()` is a sync prewalk | `createShaderModule` (deferred validation via error scope); `createRenderPipelineAsync` + `buildAsync` + `yieldToMain` in `compileAsync` | Precompile as an explicit, scene-walking API; treat missing pipeline as "skip this object", never as a stall |
| Pipeline state | No pipelines: state set per draw via mirror; "program" = compiled shader pair keyed by ~40 params | State baked into `GPURenderPipeline`; identity = stages + ~29-field state key + geometry layout + clipping key | State that *cannot change per draw* belongs in the pipeline object; what changes per draw belongs in UBOs/buffers |
| Uniforms | Per-uniform `setValue` value cache → `gl.uniform*v` on change; UBO extension: once-per-frame partial `bufferSubData` | UBOs with per-uniform snapshot compare → dirty **ranges** → merged `writeBuffer`; bind group never touched | The dirty-range model dominates per-value GL calls at scale; keep the snapshot compare (it's what makes the range list small) |
| Bindings | Texture units (round-robin) + slot identity cache; VAO per (geometry, program, material) | Bind groups (cached per texture-key/version); layouts cached by entries; views/samplers cached; reference-cached `setBindGroup` per slot | Identity changes (texture swap) should be the *only* thing that recreates a binding object; value changes never should |
| Geometry | VAO + `bufferData` once + merged-range `bufferSubData`; wireframe index cached | Vertex buffer layouts in the pipeline; `mappedAtCreation` first upload; per-range `writeBuffer`; stride padding; `DynamicDrawUsage` = upload-every-draw rule | Make "static vs dynamic" a *usage flag* that the renderer consults, not a convention; version counters gate everything else |
| Texture uploads | `texStorage2D` once + `texSubImage2D` on version bump; GL texture sharing by param key; `pixelStorei` per upload | `copyExternalImageToTexture` (GPU-side, no CPU pixels); per-texture GPU texture + cached views; `layerUpdates` partial array upload | Never read pixels on the CPU in the hot path; allocate the texture once, subupdate after; partial *layer* updates are the cheap video/array path |
| Instancing | `drawArraysInstanced`/`drawElementsInstanced`; instance attribute divisor in VAO | Same draw calls + instance step mode in vertex buffer layout; `BatchedMesh` multi-draw / indirect | Instancing is cheap in both; the differentiator is *where per-instance data lives* (attribute vs texture vs storage buffer) and *draw count* (1 vs N vs indirect) |
| State caching | Full GL state mirror (closure variables) | Pipeline + `currentSets` reference cache + viewport/scissor diff flags | Same principle, different layer: "compare before emit" — on WebGPU compare *object identities*, on WebGL compare *values* |
| Render passes | Implicit (FBO binds via mirror); MSAA resolve via blit or in-target; tone map inline | Explicit `GPURenderPassEncoder` per context; in-pass `resolveTarget`; per-attachment `loadOp/storeOp` incl. `Discard`; separate HalfFloat output pass | Model the framebuffer as data (attachments with load/store policy), not as global state; `Discard` is free bandwidth |
| Compute | Transform feedback (fallback only) | Full compute passes, storage buffers/textures, indirect dispatch | GPU-residency for animation is only possible on the compute path; the binding/pipeline caching model ports directly |
| Render bundles | Not available (fallback draws objects normally) | `GPURenderBundle` per static subtree; traversal skipped while valid | A `version` counter on a subtree is a complete invalidation model for "static geometry clusters" |
| Queries | `ANY_SAMPLES_PASSED` (fallback) | Occlusion query sets (per-frame) + timestamp pools (fixed 2048, async resolve) | One-frame-latency query results; fixed pools; never block on `mapAsync` inside a frame |
| Readback | `readRenderTargetPixels` (blocking, user API) | `mapAsync` on fresh buffers; `ReadbackBuffer`; occlusion/timestamp async paths | Allocate a fresh MAP_READ buffer per readback; share one in-flight resolve promise |
| MSAA | Renderbuffer/texture multisample + blit resolve (or EXT) | Multisampled textures + in-pass resolve + `storeOp.Discard` for non-stored | Depth-only MSAA with color discard is the common "MSAA but don't pay for it" case |
| MRT | `drawBuffers` (state-cached per FBO) | Multiple color attachments, per-target blend/clear | Per-target policy as data; classic's MRT is stateful and fiddlier — a reason to prefer the explicit-attachment model even on WebGL2 |

**How Three.js redesigned for WebGPU rather than translated (the prompt's core question):** the classic renderer's unit of work is *"emit GL calls for one object"*; the common renderer's unit of work is *"keep a persistent draw object consistent with its world, then encode it"*. The translation would have kept per-draw state emission (which the *fallback backend does* — it's essentially a translation: `needsRenderUpdate() === false`, per-draw `setMaterial`/`useProgram`, VAO cache). The *WebGPU* backend instead: (1) moved all state that is constant across a material's lifetime into the pipeline object; (2) moved all state that changes per frame into UBOs with dirty-range uploads; (3) replaced the state mirror with object-identity caching; (4) replaced texture units with cached bind groups; (5) added bundle/occlusion/compute/indirect capabilities that have no WebGL analog; (6) made async pipeline creation a first-class mode with a scene-walking precompiler. The fallback's existence proves the point: the *same* common frontend runs on WebGL2 with per-draw state — the architecture is backend-agnostic, but only the WebGPU backend exploits the retained-model fully. `Observed`.

---

### 26. What Three.js Uses From WebGPU (feature matrix, this revision)

Device init requests **every feature the adapter reports** (`WebGPUBackend.init`), so the practical matrix is "used in code paths" vs "available but unused":

| Feature | Status in Three.js | Where | Notes |
|---|---|---|---|
| `core-features-and-limits` | Required (compatibility-mode detector) | `init` | `compatibilityMode = !has(...)` disables MSAA |
| `timestamp-query` | **Required by the inspector path** — `trackTimestamp` gated on it; timestamp pools allocate per type | `WebGPUTimestampQueryPool` | Fixed 2048-query sets; render + compute pools |
| `float32-filterable` | Opportunistic | `WebGPUBindingUtils` sample-type selection, `WGSLNodeBuilder` | Filterable float textures only when present |
| `subgroups` | Opportunistic | `WGSLNodeBuilder` (compute builtins) | Enables subgroup_size builtin in compute |
| `clip-distances` | Opportunistic | `WGSLNodeBuilder` (`hardwareClipping`) | Hardware clip planes instead of fragment discard |
| `OVR_multiview2` | Opportunistic (XR) | `XRManager` | Multiview render targets when `multiview` option set |
| `bgra8unorm-storage` | Not explicitly referenced | — | Storage textures use RGBA-family formats from `getTextureFormatGPU` (BGR8Unorm storage would be a win on some GPUs — Inferred unused) |
| `depth-clip-control` | Not referenced (reversed-Z uses compare funcs, not clip control) | — | — |
| `shader-f16` | Not referenced | — | HalfFloat textures are format-level, not shader-level; Inferred unused |
| `rg11b10ufloat-renderable` | Implicit via format table (RG11B10UFloat for 101111) | `WebGPUTextureUtils` format mapping | Only selected if the format is renderable (feature-dependent) |
| `shader-float64`, `post-declaration-shader-aliases`, `pipeline-subgroups`, etc. | Requested if present, unused | — | Feature-maximal device request (Observed design choice) |

**Limits**: `parameters.requiredLimits` passthrough (user can raise `maxTextureDimensions`, `maxBindGroups`, …) — Observed.

**Canvas formats**: chosen from `context.getPreferredFormat()` family with `alpha`/`outputType` handling (see `WebGPUUtils`/`updateSize` → context configuration) — Observed: the renderer prefers the device's format to avoid a final copy.

**Verdict (Observed):** Three.js uses the *core + timestamp-query* surface aggressively, `float32-filterable`/`subgroups`/`clip-distances`/`OVR_multiview2` opportunistically, and leaves the rest of the feature space requested-but-unused. Compute, storage textures/buffers, indirect draw, occlusion, bundles, external textures, array cameras/layered targets are all *used in API surface and examples*; none are used by core built-in systems except occlusion/timestamp plumbing.

---

### 27. What Three.js Does Not Yet Exploit (opportunities, not flaws)

Framed per the prompt — genuine opportunities for a custom animation renderer, not defects to be mocked:

1. **No `GPUPipelineCache` usage** — shader/pipeline compilation is re-done per page load. A persistent pipeline cache (browser-supported) would cut first-frame cost for repeat visits. `Observed` absence.
2. **No persistent command buffers / `GPUQueue` precompilation** — every render context encodes fresh; a static scene's command stream is rebuilt in JS every frame. `Observed`.
3. **No GPU-driven culling** — frustum culling is CPU; occlusion is opt-in, one-frame-late, and per-object. A compute pass writing indirect draw args (the pieces exist: `IndirectStorageBufferAttribute`, `dispatchWorkgroupsIndirect`, `drawIndirect`) is the obvious next step, especially for an animation player with stable static geometry. `Observed` absence of any core system doing this.
4. **No GPU-resident skeletal/morph animation** — skinning updates run on the CPU (`skeleton.update()` in `updateBefore`); the compute path could own bone matrices for large rigs. `Observed`.
5. **No cluster lighting / GPU light culling in core** — only the `ClusteredLightsNode` example; core lighting is analytical with per-light shader loops (bounded by max lights in the node build). `Observed`.
6. **Pipeline layout not cached per layout-set** — `createPipelineLayout` per new pipeline (layouts themselves are shared; the layout *array* is not). Small, repeated GPU object creation. `Observed`.
7. **Bind groups recreated on texture *version* bump even when the view is unchanged** (the (key, version) cache means a same-texture re-upload creates a new GPUBindGroup — cheap due to view caching, but avoidable with a view-identity key). `Observed`.
8. **Occlusion query sets created/destroyed every frame** instead of a sized pool (the timestamp pool shows the pattern they already use elsewhere). `Observed`.
9. **No worker-based node build** — shader codegen is main-thread; `buildAsync` yields but doesn't parallelize. `Observed`.
10. **No partial *texture* subimage updates for 2D CPU textures** (only array-layer `layerUpdates`); `copyExternalImageToTexture` is whole-image. `Observed`.
11. **No explicit `pipeline.destroy()`/`module.destroy()`** — memory holds until device loss (bounded, but notable for long sessions with material churn). `Observed`.
12. **No "scene unchanged → skip traversal" path** — the irreducible per-frame cost is the full walk; `BundleGroup` is the only structural escape hatch. `Observed`.
13. **`BatchedMesh` still costs one CPU draw per object** (multi-draw extension or loop); the indirect-texture path exists (`_indirectTexture`) but the WebGPU backend's `_draw` uses the CPU `_multiDrawStarts/Counts` loop (the `webgpu_struct_drawindirect` example shows the indirect alternative). `Observed`.
14. **First attribute upload is a synchronous `mappedAtCreation` burst** — a startup stall for huge geometry; no deferred/queued alternative. `Observed`.
15. **No `shader-f16`/storage-BGRA optimizations** (see feature matrix) — bandwidth micro-wins left on the table. `Inferred`.

For a *custom animation renderer with a predictable workload*, items 1–4 and 12 are the high-value gaps: your content is known at build time, so pipeline cache, static command streams, GPU culling, and GPU animation are all *structurally* easier than in a general engine.

---

### 28. Transferable Wisdom for My Player

Classification key: **A** = directly reusable · **B** = reusable principle, different implementation · **C** = WebGPU-specific opportunity · **D** = WebGL fallback lesson · **E** = Three.js-specific · **F** = counterproductive.

| # | Three.js mechanism | Class | Why (for an animation player) |
|---|---|---|---|
| T1 | Retained draw objects (RO) with WeakMap-chain keys [object, material, context, lights] | B | Your "objects" are timeline entities; the *pattern* (persistent per-draw-state object, identity-keyed, refcounted) ports directly — the keys change, the retention doesn't |
| T2 | Refresh classification NONE/SHARED/FULL via version-diffed observer | A | Your workload is *more* static than Three.js's worst case; the same 3-state machine with fewer FULL triggers is pure win (PR #34162 is recent — this is Three.js's current frontier) |
| T3 | Per-render vs per-frame vs per-object dedup scopes (`renderId`/`frameId`, `NodeUpdateType`) | A | Shared resources (time, camera, track data) should update once per scope, not per consumer |
| T4 | Structural cache keys: shader code → module; state vector → pipeline; layout entries → layout; param string → sampler/view | A | The single most reusable idea. Key GPU objects by *what determines them*, not by who first asked for them |
| T5 | Dirty-range UBO/attribute upload with snapshot compare + range merge | A (WebGL D) | Works on both backends; the merge is the part people miss |
| T6 | Render bundles with a single `version` counter as invalidation | A (WebGPU C) | Static geometry clusters in your player are exactly `BundleGroup`'s use case; on WebGL, emulate with retained draw batches (no API object) |
| T7 | `static` flag on objects/subtrees enabling the cheapest path | A | Your timeline knows which objects are static *by construction* — make that a compile-time/renderer flag, not a runtime guess |
| T8 | Precompilation API that walks the *same* scene graph so cache keys match render | B | Your player can do better: precompile at *asset load* with known material sets (no scene walk needed) |
| T9 | Skip-don't-stall on missing pipeline (`isReady` gate) | A | Universal; also apply to textures (default-texture placeholders — Three.js does this too) |
| T10 | State mirror on WebGL (set-only-if-different) | D | If your player keeps a WebGL path, this is non-negotiable; on WebGPU it degenerates to object-identity caching |
| T11 | Version counters everywhere (material/attribute/texture/bundle) + `needsUpdate` semantics | A | The currency of invalidation; keep them monotonically increasing integers |
| T12 | WeakMap-based per-object metadata (auto-GC on scene teardown) | B | Adopt WeakMaps for renderer-side object data; keep explicit `dispose` events to accelerate GPU release |
| T13 | One-frame-late async readback (occlusion) + fixed query pools + shared in-flight resolve | C | Pattern for any GPU metric or culling feedback in your player |
| T14 | MSAA `storeOp.Discard` for non-stored buffers | C | Free bandwidth for depth-only-MSAA frames |
| T15 | HalfFloat intermediate + separate output pass (with opt-out to UInt8) | B | Quality/bandwidth knob; your player should expose it |
| T16 | `mappedAtCreation` first buffer upload | C | Zero-queue initial geometry fill |
| T17 | Pooled render items + module temps + resettable descriptors | A | The boring 90% — adopt all of it |
| T18 | Matrices-as-texture batching (`BatchedMesh`) | B | Useful on WebGL; on WebGPU prefer storage buffers + indirect (C) — but the *one merged geometry + per-object data* idea is the transferable part |
| T19 | Shadow `autoUpdate/needsUpdate` per-light gating (render the map only when its world changes) | A | Directly applies to your baked/animated shadow setups |
| T20 | Refcounted GPU objects with destroy-at-zero (sampler, shader stage, pipeline, node builder state) | A | Prevents both leaks and premature frees in multi-pass scenes |
| T21 | *Not* doing: no LRU eviction of pipeline caches | F (for you, probably) | Three.js trades unbounded retention for determinism; a player with bounded material sets can do the same — but if your scenes churn materials, add a bounded eviction (Three.js would not, by design) |
| T22 | Two renderers in one package (classic + common) | E | Product strategy, not an engine technique — skip |
| T23 | `featureLevel: 'compatibility'` + all-features device request | C | Pragmatic for broad WebGPU support; a player targeting known hardware could instead request minimal features + specific limits |

**The five ideas that matter most, in order** (Inferred, from the architecture's shape): (1) T4 structural keys; (2) T2 refresh classification; (3) T6/T7 static-subtree retention (bundles + static flag); (4) T5 dirty-range uploads; (5) T9 skip-don't-stall. Everything else is supporting cast.

---

### 29. Optimization Opportunity Matrix

Qualitative values (High/Medium/Low/N-A) unless noted. "Player value" = expected impact on a mostly-static animation workload.

| Technique | Three.js implementation (anchor) | Cost avoided | WebGL | WebGPU | Class | Player value | Complexity | Priority |
|---|---|---|---|---|---|---|---|---|
| Pipeline cache (structural key) | `Pipelines.caches` + `getRenderCacheKey` | pipeline compilation/validation | Medium (program cache) | Very High | B | Very High | Medium | P0 |
| Refresh classification (NONE/SHARED/FULL) | `NodeMaterialObserver.needsRefresh` + `RenderObjectRefreshType` | per-object node/binding/pipeline work | N/A (classic has no equivalent) | Very High | A | Very High | Medium | P0 |
| Retained draw objects + pooled render items | `RenderObjects` ChainMap + `RenderList.renderItems` | JS allocation/GC per frame | High | High | B | High | Low | P0 |
| Dirty-range uniform upload + merge | `UniformsGroup.update` + `WebGPUBindingUtils.updateBinding` | full-buffer uploads, API calls | High (UBO path) | Very High | A | High | Low | P0 |
| Static-subtree bundle replay + traversal skip | `BundleGroup` + `_renderBundles` + `_projectObject` short-circuit | subtree traversal + draw encoding | N/A (emulate: batched replay) | High | A/C | Very High | Medium | P0 |
| Shader-stage dedup by code | `Pipelines.programs` (both renderers) | shader compile | High | Very High | A | High | Low | P0 |
| Bind-group + layout + view + sampler caches | `WebGPUBindingUtils` + `WebGPUTextureUtils` | GPU object creation | N/A | High | B | Medium | Medium | P1 |
| Precompile API (scene walk, async, yielding) | `compileAsync`/`compileComputeAsync` + `yieldToMain` | first-frame stalls | Medium (sync prewalk exists) | Very High | B | High | Medium | P1 |
| Skip-don't-stall gates (`isReady`, default textures) | `Pipelines.isReady`, `createDefaultTexture` | frame stalls | Medium | Very High | A | Medium | Low | P1 |
| Per-scope update dedup (FRAME/RENDER/OBJECT) | `NodeFrame` + `NodeUpdateType` + observer `_renderId` | shared-resource recomputation | High (UBO once/frame) | Very High | A | High | Low | P1 |
| Version counters + `needsUpdate` currency | material/attribute/texture/bundle versions | deep compares, stale uploads | High | Very High | A | High | Low | P1 |
| MSAA discard stores | `storeOp.Discard` on `storeMultisampled*Buffer=false` | resolve/store bandwidth | N/A | High | C | Medium | Low | P1 |
| One-frame-late query readback + pools | occlusion + `WebGPUTimestampQueryPool` | frame stalls | Medium (polling) | High | C | Medium | Medium | P2 |
| `mappedAtCreation` first upload | `WebGPUAttributeUtils.createAttribute` | initial queue round-trip | N/A | Medium | C | Low | Low | P2 |
| State mirror (WebGL path) | `WebGLState` closure caches | redundant GL calls | Very High | N/A | D | Medium (if WebGL kept) | Medium | P1/P2 |
| Texture subupdate + storage-once | `texStorage2D`/`texSubImage2D`; `copyExternalImageToTexture`; `layerUpdates` | full re-uploads | High | Very High | A | High | Low | P1 |
| Matrices-as-data batching + multi-draw | `BatchedMesh` + `WEBGL_multi_draw`/indirect | draw calls | High | Medium (use storage+indirect) | B/C | Medium | High | P2 |
| Shadow autoUpdate gating | `WebGLShadowMap.render` skip | shadow passes | High | High | A | Medium | Low | P2 |
| Refcounted GPU objects | `usedTimes` across pipelines/stages/layouts/samplers | leaks/premature frees | High | High | A | Medium | Low | P1 |
| GPU pipeline cache persistence | *not present* | repeat-visit compile | Medium | Very High | C | High | Medium | P2 |
| GPU-driven culling → indirect draws | *not present* (pieces exist) | CPU culling + draw count | N/A | Very High | C | High (static scenes) | High | P2/P3 |
| Worker-based shader build | *not present* (`buildAsync` yields only) | main-thread jank | High | High | B | Medium | High | P3 |
| `bgra8unorm-storage` / `shader-f16` | *not present* | bandwidth/precision | N/A | Medium | C | Low | Low | P3 |

---

### 30. Top Recommendations (ranked)

**P0 — foundational / high-value (do first):**

1. **Adopt structural GPU-object keys.** Key every expensive GPU object by the exact data that determines it: shader source → module; (stages, state vector, vertex layout, clip config) → pipeline; layout entries → layout; sampler params → sampler; texture dims → view. Refcount everything; destroy at zero. This is the backbone of §7's table C6–C12 and is what makes "many objects, few pipelines" true. (Three.js anchor: `Pipelines.js`, `WebGPUBindingUtils.js`.)
2. **Implement the three-state refresh classification** for your draw objects: NONE (unchanged → only draw), SHARED (only shared resources changed → push shared UBOs), FULL (structural/value change → full update). Gate it on cheap version counters + one matrix compare, with per-render dedup of the expensive compares. (Anchor: `NodeMaterialObserver`, `RenderObjectRefreshType`.)
3. **Make "static" a first-class flag** and give static subtrees a bundle/replay path: a `version` counter, recorded draw stream, traversal skip while unchanged. Even on WebGL, "record once, replay as a cached batch" beats re-walking. (Anchor: `BundleGroup`, `_renderBundles`, `_projectObject`.)
4. **Dirty-range uploads with merge** for all persistent buffers (uniforms, instance data, per-track data): snapshot-compare per slot, record ranges, merge contiguous, one upload call per merged range. (Anchor: `UniformsGroup.update`, `WebGPUBindingUtils.updateBinding`, `WebGLAttributes.updateBuffer`.)

**P1 — strong opportunities:**

5. **Precompile at asset load** (better than Three.js: no scene walk needed — you know the material set): generate shaders, create modules/pipelines asynchronously, yield between units, gate draws on readiness (skip-don't-stall). (Anchor: `compileAsync`, `isReady`.)
6. **Per-scope update dedup**: time/camera/global tracks update once per frame; per-scene resources once per render; per-object data per object. (Anchor: `NodeFrame`, `NodeUpdateType`.)
7. **Version-counter currency**: monotonically increasing integers on materials, geometry, textures, instance sets; `needsUpdate` bumps them; everything else derives invalidation from diffs. (Anchor: all `*.version` fields.)
8. **Pooled, allocation-free frame structures**: render item pool, module temps, resettable descriptors, reused key arrays. (Anchor: §24 items 1–4, 17, 31.)
9. **WebGL path**: full state mirror + program cache + VAO cache + UBO once-per-frame (only if you keep a WebGL backend). (Anchor: `WebGLState`, `WebGLPrograms`, `WebGLBindingStates`, `WebGLUniformsGroups`.)
10. **Refcounted GPU objects + dispose-event acceleration** (WeakMap metadata so teardown is automatic, explicit dispose to free early). (Anchor: `usedTimes` patterns, `Textures` dispose wiring.)

**P2 — useful refinements:**

11. **MSAA discard stores** for depth-only-MSAA targets (WebGPU). (Anchor: `storeOp.Discard`.)
12. **Fixed query pools + one-frame-late async readback** for occlusion/metrics; never map a buffer twice; share in-flight resolves. (Anchor: `WebGPUTimestampQueryPool`, `resolveOccludedAsync`.)
13. **`mappedAtCreation` initial uploads** for geometry (WebGPU). (Anchor: `WebGPUAttributeUtils`.)
14. **Shadow/light-map render gating** (`autoUpdate`/`needsUpdate` per light). (Anchor: `WebGLShadowMap`.)
15. **HalfFloat intermediate + separate output pass with a UInt8 opt-out** for bandwidth-constrained profiles. (Anchor: `_getFrameBufferTarget`, `outputBufferType`.)

**P3 — specialized:**

16. **GPU pipeline cache persistence** (across reloads) — where browser support exists.
17. **GPU-driven culling → indirect draws** for static-heavy scenes (compute writes draw args; render consumes; zero CPU culling).
18. **Worker-based shader codegen** if your node/material system gets heavy.
19. **Storage-format feature adoption** (`bgra8unorm-storage`, `shader-f16`) for bandwidth/precision micro-wins.
20. **Explicit GPU object destruction** (pipelines/modules) on material-set teardown if long-session memory matters.

**Explicit non-recommendations (F):** do *not* port Three.js's dual-renderer package layout (product strategy); do *not* adopt its unbounded pipeline retention without a bound if your material set is unbounded (add eviction — Three.js's choice is right for its API surface, not necessarily for you); do *not* copy the per-frame render-list rebuild unless you've benchmarked it against a diff-based list (for a mostly-static timeline, a *retained* list with incremental insertion may beat rebuild-every-frame — this is where a custom player can beat Three.js, see §30-Special Q27/Q30).

---

### 31. Adaptation Playbook (top techniques, implementation-oriented)

#### 31.1 Retained draw objects with refresh classification

**Technique.** Three.js keeps one `RenderObject` per (object, material, render-context, lights) in a WeakMap-chain; each frame it decides NONE/SHARED/FULL via a version-diffed observer and runs the matching update subset before drawing.

**Source.** `src/renderers/common/RenderObjects.js` (`get`), `src/renderers/common/RenderObject.js` (keys, `needsUpdate`, `getGeometryCacheKey`), `src/materials/nodes/manager/NodeMaterialObserver.js` (`needsRefresh`, `equals`), `src/renderers/common/Renderer.js` (`_renderObjectDirect`, 3859).

**Cost avoided.** Per-object node updates, binding walks, pipeline re-evaluation, and (in the NONE case) everything except the draw encode. For M static objects this collapses their frame cost to M × (one matrix compare + a few int compares).

**Why it matters.** Animation playback is "mostly the same frame": camera moves, a few tracks animate, the rest is static. The per-object steady-state cost is the difference between 4ms and 0.4ms of CPU on a 500-object scene (Inferred from the operation counts — no Three.js measurement is cited).

**Portable principle.** *A draw object is a cache entry whose key is its world-state identity and whose value carries its last-observed versions; the frame's job is a classification, not a rebuild.*

**Suggested player architecture (pseudocode).**
```
DrawObject {
  key: (entityId, materialId, passId, lightSetId)      // identity tuple
  pipelineRef;  bindRefs[];  bufferRefs[]
  lastWorld: mat4;  lastMaterialVersion: u32;
  lastGeoVersion: u32;  lastTrackVersion: u32;  lastLightVersion: u32;
  static: bool
}
frame() {
  for each visible entity e:
    ro = drawObjects.getOrMake(e)                      // identity-keyed map
    ro.lastWorld.copy(e.world)                          // 16-float copy (or compare-in-place)
    cls = classify(ro, e):
      if ro.static && e.trackVersion == ro.lastTrackVersion: return NONE
      if e.materialVersion != ro.lastMaterialVersion:
          if materialStructuralChanged(e.material): REBUILD(ro)
          return FULL
      if e.geometryVersion != ro.lastGeoVersion: return FULL
      if sharedLightVersion != ro.lastLightVersion: return SHARED
      if !ro.lastWorld.equals(e.world): return FULL     // the one per-object compare
      return NONE
    apply(cls, ro)                                      // see invalidation rules
    encode(ro)
}
```

**Invalidation rules (exact).** REBUILD when: material *structural* properties change (shader code inputs: texture slots, flags that change codegen, geometry attribute set, light *count*), pass/target changes, or the entity is removed. FULL when: world matrix, any value-level material property, geometry attribute version, or per-entity track data changes. SHARED when: only global-per-frame resources changed (camera, time, light set *values*). NONE otherwise. Bump the relevant version counters *only* on real writes (never in getters).

**WebGL implementation.** Same classification; FULL also re-runs the state mirror setup (cheap, cached). REBUILD recompiles the program (sync — precompile at load to hide it).

**WebGPU implementation.** As above; SHARED pushes only the shared UBO ranges; FULL pushes per-object UBO ranges + geometry/instance buffers via dirty ranges; the pipeline is looked up by structural key (never by object identity).

**Expected benefit.** Steady-state per-object CPU → O(1) small compares; elimination of the dominant per-frame JS cost for static-heavy scenes. (Inferred; validate with §32 bench B4.)

**Risks/tradeoffs.** (a) Classification can be *too* conservative (Three.js returns FULL for node materials and skinned meshes unconditionally — `hasNode`/`hasAnimation` short-circuit) — if your animated entities are numerous, add value-level checks before declaring FULL. (b) The identity-keyed map retains entries for every combination ever drawn — bound it (evict on entity removal via dispose events). (c) Matrix-copy-then-compare costs a 16-float copy per object; compare-in-place (store the *source* pointer and compare against it) saves the copy if your entity matrices are stable references.

#### 31.2 Structural GPU-object caches with refcounts

**Technique.** Shader code → module map; state vector → pipeline map; layout entries → layout map; sampler params → sampler map; texture dims → view map; all refcounted, destroyed at zero.

**Source.** `Pipelines.js` (`programs`, `caches`, `usedTimes`), `WebGPUBindingUtils.js` (`_bindGroupLayoutCache`, `createBindings`), `WebGPUTextureUtils.js` (`_samplerCache`, view cache), `WebGLShaderCache.js` (classic equivalent).

**Cost avoided.** Every GPU object creation (module compile, pipeline compile+validate, layout, sampler, view) after the first — the classic "2x faster on the second scene with the same materials" behavior is *structural*, not tuned.

**Why it matters.** Pipeline creation is the single most expensive GPU-side operation in a frame; amortizing it to once-per-configuration is the difference between frame-rate stability and material-change hitches.

**Portable principle.** *Key GPU objects by their determinants, not their consumers.*

**Suggested player architecture.**
```
modules:    Map<sha256(codeString), GPUShaderModule>          // refcounted
pipelines:  Map<pipelineKey, GPURenderPipeline>               // refcounted
  pipelineKey = hash(moduleV.id, moduleF.id, stateVector, vertexLayout, clipKey)
layouts:    Map<hash(JSON(entries)), GPUBindGroupLayout>      // refcounted
samplers:   Map<samplerParamString, GPUSampler>               // refcounted
views:      per-texture Map<dimString, GPUTextureView>
```
Build the state vector as a fixed-length int/enum array (not a string join) so hashing is allocation-free; Three.js uses `.join()` of scalars — fine at its scale, but a packed key is cheaper if you have more fields.

**Invalidation rules.** GPU objects are immutable: never invalidate, only *replace* (new key → new object; old refcount drains to zero on consumer teardown). Material dispose → decrement all dependent refcounts.

**WebGL implementation.** Program cache keyed by (shader id, defines, param vector) — Three.js's `getProgramCacheKey` is the template; keep the key *small and flat*.

**WebGPU implementation.** As sketched; add `GPUPipelineCache` persistence (a gap in Three.js, §27.1) by serializing the cache key→pipeline mapping at idle.

**Expected benefit.** Eliminates all post-first-use pipeline/layout/sampler/view creation; material *value* changes never touch these caches. (Inferred.)

**Risks/tradeoffs.** Key construction must be *exhaustive* — a missed field causes silent visual corruption (stale pipeline). Mitigate: include a material "structural hash" computed once per structural change (Three.js's `getMaterialCacheKey` is the exhaustive-list pattern; its `side` special-case — exact value, not 0/1 — is a real bug-class warning).

#### 31.3 Static-subtree replay (bundles / retained batches)

**Technique.** `BundleGroup`: a subtree with a `version` counter; recorded into a `GPURenderBundle` once; replayed while unchanged; *subtree traversal skipped* while valid.

**Source.** `BundleGroup.js`, `Renderer._renderBundles/_renderBundle/_bundleNeedsUpdate` (1393–1483), `WebGPUBackend.beginBundle/finishBundle/addBundle`, `_projectObject` BundleGroup branch (3348–3390).

**Cost avoided.** Traversal + render-item pooling + observer work + draw encoding for the entire subtree — per frame, after the first.

**Why it matters.** Your scenes are assemblies of mostly-static clusters (environments, props, rigs' static parts). This is the only Three.js mechanism that reduces *submitted-object bookkeeping* (not just per-object cost) for stable structure.

**Portable principle.** *A version counter on a structural unit + a recorded draw stream + a skip-while-equal policy is a complete retention model.*

**Suggested player architecture.**
```
StaticCluster {
  version: u32                      // bumped only on structural change
  recorded: GpuRenderBundle | GpuCommandBuffer | BatchRecord   // per (camera-class, target)
  objects: [...]
}
traverse(scene):
  if node.isStaticCluster:
    if cluster.version == recordedVersion[node, cam, target]:
      replay(node); return          // skip children entirely
    record(node); version = cluster.version
```
On WebGL: `BatchRecord` = cached draw call list (VAO, mode, count, program, uniform snapshot refs) — replay without re-walking.

**Invalidation rules.** Bump `version` when: membership changes, an object's *structural* state changes (material swap, geometry swap), or a *static* object animates (the contract: static means static — if it moves, it's not in the cluster). Value-level uniform changes do **not** bump (the recorded stream references the same UBOs/buffers, which update out-of-band — exactly Three.js's behavior, and the reason "changing uniforms inside a bundle is fine").

**WebGPU implementation.** `GPURenderBundleEncoder` per (cluster, render context); note the constraints Three.js hits: no viewport sets, no queries inside bundles, one bundle per context label.

**WebGL implementation.** Cached batch list; optionally `WEBGL_multi_draw` for homogeneous runs.

**Expected benefit.** For a scene that is 70% static structure: ~70% of traversal + bookkeeping cost disappears. (Inferred.)

**Risks/tradeoffs.** (a) Coarse invalidation: one animating object inside the cluster forces full re-record — split clusters at animation boundaries (your timeline knows these at load; Three.js can't, which is why its contract is manual). (b) Memory: one recorded stream per (cluster, camera-class, target) — bound the target set. (c) If clusters are re-recorded often, the *recording* cost can exceed the traversal it saves — measure the cluster churn rate before over-splitting.

#### 31.4 Dirty-range buffer uploads

**Technique.** Per-slot snapshot array; write only changed slots; record `{start,count}` ranges; merge contiguous; one upload per merged range; clear ranges after upload.

**Source.** `UniformsGroup.js` (`update`, `updateNumber/Vector*/Matrix*`, `_addedIndices`, `_updateRangeCache`), `WebGPUBindingUtils.updateBinding` (merge loop), `WebGLAttributes.updateBuffer` (in-place sort+merge), `WebGLUniformsGroups.updateBufferData` (classic UBO once-per-frame gate).

**Cost avoided.** Full-buffer uploads (bandwidth + queue cost) and redundant upload calls (API overhead). A 1KB uniform buffer with 2 dirty slots uploads 32 bytes in one call, not 1KB in N calls.

**Why it matters.** Your per-track/per-object data (matrices, colors, track parameters) is exactly this shape: large persistent buffers, few dirty slots per frame.

**Portable principle.** *The upload unit is the dirty range, not the buffer.*

**Suggested player architecture.**
```
struct RangeBuffer { gpu; cpu: F32; snapshot: F32; ranges: Vec<u64> /*start|count packed*/ }
write(slot, bytes) { if snapshot[slot..] != bytes { copy into cpu+snapshot; ranges.push(slot,len) } }
flush() { sort ranges; merge adjacent/overlapping (in-place);
          for each merged: queue.writeBuffer(gpu, off, cpu.subarray(a,b))   // or bufferSubData
          ranges.clear() }
```
Flush once per buffer per frame (dedup by buffer, not by writer) — this is Three.js's "update UBO once per frame" rule.

**Invalidation rules.** Dirty = slot content differs from snapshot (compare on write, not on flush — Three.js compares at update time via the snapshot array, which is the cheap path). Buffer size change → reallocate (never in steady state).

**WebGL implementation.** Same; `gl.bufferSubData` per merged range; Three.js's in-place merge (no scratch array) is the GC-conscious detail to copy.

**WebGPU implementation.** `queue.writeBuffer(buffer, byteOffset, srcArray, srcOffset, byteLength)` per merged range.

**Expected benefit.** Upload bandwidth proportional to actual change; API calls proportional to merged ranges. (Inferred; Three.js upstream measured the merge benefit for update-range-heavy apps — `WebGLAttributes.updateBuffer` comment.)

**Risks/tradeoffs.** Range bookkeeping cost when *most* of the buffer is dirty (fallback: if `sum(ranges) > 0.5*len`, do one full upload — a rule Three.js does not implement but which is trivially safe). Snapshot memory = 1× buffer size (Three.js pays this too).

#### 31.5 Precompilation that matches the render path

**Technique.** `compileAsync` re-walks the scene with the *same* cache keys as `render`, builds node graphs asynchronously (`buildAsync`, yielding), creates pipelines with `createRenderPipelineAsync`, paces with `yieldToMain` per object, and reports `ProgressEvent`s.

**Source.** `Renderer.compileAsync` (902–1105), `NodeBuilder.buildAsync`, `WebGPUPipelineUtils.createRenderPipeline` (async branch), `yieldToMain`.

**Cost avoided.** First-frame (and first-material-use) stalls: shader codegen + WGSL validation + pipeline creation all precede the first draw of the affected objects; the UI stays responsive during precompile.

**Why it matters.** Timeline scrubbing to a *new* scene/chapter is your version of "first frame of a new material" — a hitch there is visible and unfair.

**Portable principle.** *Precompilation must produce the same cache keys the hot path will; otherwise it compiles nothing useful.*

**Suggested player architecture.** At asset load: for each material×(geometry class)×(pass)×(light-set class) combination the timeline can produce: build shader, create module, create pipeline (async), store under the structural key; chunk the work (N materials per macrotask, or a worker); gate draws on readiness (skip-don't-stall) so a late-arriving pipeline simply appears on a later frame.

**Invalidation rules.** Precompiled entries invalidate exactly as hot-path entries (structural key change). Track a "warmed" set; on scrub-to-cold-scene, queue warming in the background.

**Expected benefit.** No material-use hitch in steady state; bounded precompile time (yielded). (Inferred; Three.js's `webgpu_compile_async.html` demonstrates the pattern.)

**Risks/tradeoffs.** (a) Key mismatch between precompile and render is the classic failure — audit every field of the pipeline key in both paths (Three.js's comments about `sceneRef`/`frameBufferTarget` matching are scar tissue). (b) Precompiling *too much* (all permutations) wastes startup — Three.js precompiles what the scene actually draws; you can precompile what the *timeline* actually plays (a better oracle).

---

### 32. Suggested Benchmarks for My Player

Each test pairs with a recommendation; all are targeted (per the prompt), runnable in a browser with the Performance panel + WebGPU timing queries (the Three.js-style timestamp pool is the instrumentation template).

| # | Bench | Proves | Method |
|---|---|---|---|
| B1 | Pipeline cache hit vs miss | P0-1/31.2 | Same scene, (a) 30 unique materials, (b) 1 material shared by 30 meshes; measure first-frame pipeline creation time (timing queries around a forced-draw of each) and steady-state frame CPU |
| B2 | Bind-group reuse vs recreation | P0/31.2 | Animate a material's *uniform* for 1000 frames (expect 0 bind-group creations — verify via counter); then swap its *texture* once (expect 1 creation); count `createBindGroup` calls |
| B3 | Partial vs full buffer upload | P0-4/31.4 | 10K-instance matrix buffer; dirty 10 random instances/frame; measure upload bytes (instrument `writeBuffer` length) and frame CPU vs a full-upload baseline |
| B4 | Static scene: 0 / 1 / 100 moving objects | P0-2/31.1 | 500-object static scene; baseline (all static), 1 object animating, 100 animating; measure per-frame JS time (rAF delta) and classify the deltas against the NONE/FULL counts (expose the counters) |
| B5 | Bundle/replay vs re-traverse | P0-3/31.3 | 5,000-object static cluster; (a) full traversal every frame, (b) version-gated replay; measure CPU + draw-encode time over 600 frames |
| B6 | 1,000 meshes vs 1 instanced mesh vs 1 batched | §19 | Same total triangles; measure frame time, draw calls (info counter), CPU |
| B7 | 10,000-frame allocation profile | P0-8 | Static scene rendered 10k frames; heap snapshot delta after warmup (expect ~0 with pooled items; any growth reveals a leak path) |
| B8 | Precompile on/off first frame | P1-5/31.5 | Cold scene: first-frame time with/without precompile; also "time to stable 60fps" after a scene switch |
| B9 | WebGL state cache effect | P1-9 (WebGL path) | 200 objects alternating 2 materials (state churn) vs 200 objects 1 material; count GL calls (hook `gl`) and measure frame time delta |
| B10 | MSAA discard store | P2-11 | MSAA scene with depth-only-MSAA target; bandwidth proxy = frame GPU time (timing queries) with/without discard |
| B11 | Scrubbing benchmark (your workload!) | §20/Q27 | Jump to N random timestamps in a long timeline (cold chapters); measure worst-case frame after each jump (hitch) with precompile-warmed vs cold |
| B12 | Query readback latency | P2-12 | Occlusion on 1,000 objects; measure the frame count from query issue to result application (expect 2, i.e. one-frame-late) and that no frame exceeds budget while pending |

**Instrumentation to build first (from Three.js's own patterns):** per-frame counters (draws, pipeline creations, bind-group creations, buffer uploads [bytes], texture uploads, query results); a timestamp-query pool (copy `WebGPUTimestampQueryPool`'s structure — fixed set, resolve+copy, async map, shared in-flight promise); and the renderer `info` object (Three.js's `Info.js` is a 542-line template: `render.calls`, `render.frameCalls`, `memory.*`, `programs`/`geometries`/`textures` create+destroy counts).

---

### 33. Source Map

| Subsystem | File(s) | Key classes/functions | Why it matters |
|---|---|---|---|
| Frame driver (common) | `src/renderers/common/Renderer.js` | `render`, `_renderScene`, `_renderObjects`, `_renderObjectDirect`, `_projectObject`, `_renderBundles`, `compileAsync`, `init`, `_getFrameBufferTarget`, `_renderOutput` | The whole frame, end to end; where every subsystem is called |
| Retained render objects | `src/renderers/common/RenderObject(s).js` | `get` (ChainMap hit logic), `getCacheKey/getMaterialCacheKey/getDynamicCacheKey`, `getGeometryCacheKey`, `needsUpdate`, `getDrawParameters` | The cache identity + structural key machinery |
| Incremental update | `src/materials/nodes/manager/NodeMaterialObserver.js` | `needsRefresh` (NONE/SHARED/FULL), `equals` (the diff), `getRenderObjectData`, `refreshUniforms` | The heart of per-object cost control |
| Node build cache | `src/renderers/common/nodes/NodeManager.js` | `getForRender` (cache by `initialCacheKey`), `getForRenderAsync/Deferred`, `getCacheKey` (scene+lights), `updateBefore/ForRender/After` | Shader codegen amortization |
| Node update scopes | `src/nodes/core/NodeFrame.js` | `updateNode/updateBeforeNode/updateAfterNode`, `NodeUpdateType` | Per-frame/render/object dedup |
| Pipelines | `src/renderers/common/Pipeline(s).js`, `RenderObjectPipeline.js`, `ProgrammableStage.js` | `getForRender` (stage dedup + pipeline cache), `_needsRenderUpdate`, `isReady`, `usedTimes` | Shader-module/pipeline caching + refcounts |
| Bindings | `src/renderers/common/Bindings.js`, `BindGroup.js`, `Binding.js`, `nodes/NodeUniform.js`, `nodes/NodeUniformBuffer.js`, `Uniform(sGroup).js`, `Buffer.js` | `_update` (per-binding update/recreate decision), `updateSharedForRender`, `update()` (snapshot compare), `addUniformUpdateRange` | Uniform dirty-range model |
| Geometry/attributes | `src/renderers/common/Geometries.js`, `Attributes.js` | `updateForRender`, `update` (version gate + DynamicDrawUsage rule), wireframe index | Buffer lifecycle |
| Textures | `src/renderers/common/Textures.js` + backend texture utils | `updateTexture` (version early-out, default texture, generation), `updateRenderTarget`, dispose wiring | Upload gating + reverse refs |
| Render lists | `src/renderers/common/RenderList(s).js` | `begin/finish`, `getNextRenderItem` (pooling), sorts, stale-list cleanup | Traversal output, zero-alloc |
| Bundles | `src/renderers/common/RenderBundle(s).js`, `BundleGroup.js` | `version`/`needsUpdate`, `_bundleNeedsUpdate`, traversal short-circuit | Static-subtree retention |
| Lighting | `src/renderers/common/Lighting.js` (+ `src/nodes/lighting/LightsNode.js`) | per-scene LightsNode, begin/finishRender save-restore | Shared light state |
| WebGPU backend | `src/renderers/webgpu/WebGPUBackend.js` | `init` (device/features), `beginRender/finishRender` (pass, queries, submit), `draw/_draw` (set caching, multi-draw, indirect), `needsRenderUpdate`, `getRenderCacheKey`, bundles, compute, `resolveOccludedAsync` | The WebGPU translation of everything |
| WebGPU pipeline utils | `src/renderers/webgpu/utils/WebGPUPipelineUtils.js` | `createRenderPipeline` (sync+async, error scopes), bundle encoders, descriptor construction | Pipeline creation mechanics |
| WebGPU binding utils | `src/renderers/webgpu/utils/WebGPUBindingUtils.js` | layout cache, bind-group cache (key+version), `updateBinding` (range merge), view cache, samplers | GPU binding object economy |
| WebGPU attribute utils | `src/renderers/webgpu/utils/WebGPUAttributeUtils.js` | `createAttribute` (mappedAtCreation, padding), `updateAttribute` (ranges) | Buffer upload mechanics |
| WebGPU texture utils | `src/renderers/webgpu/utils/WebGPUTextureUtils.js` | `createTexture/updateTexture` (copy paths, layerUpdates), samplers, mipmaps, MSAA buffers | Texture upload mechanics |
| Timestamps | `src/renderers/webgpu/utils/WebGPUTimestampQueryPool.js` (+ `common/TimestampQueryPool.js`) | fixed pool, allocate, `resolveQueriesAsync` | GPU instrumentation pattern |
| WGSL build | `src/renderers/webgpu/nodes/WGSLNodeBuilder.js` (+ `src/nodes/core/NodeBuilder.js`) | `build/buildAsync`, feature-gated builtins (subgroups, clip-distances, float32-filterable), code emission | Shader codegen + its async mode |
| Classic renderer | `src/renderers/WebGLRenderer.js` | `render`, `projectObject`, `renderScene/renderObjects/renderObject`, `renderBufferDirect`, `getProgram/setProgram`, `prepareMaterial` | The immediate-mode baseline |
| Classic state | `src/renderers/webgl/WebGLState.js` | all `current*` mirrors, `setMaterial`, `useProgram` | WebGL state-change suppression |
| Classic programs | `src/renderers/webgl/WebGLPrograms.js`, `WebGLProgram.js`, `WebGLShaderCache.js` | `getParameters/getProgramCacheKey`, shader assembly, stage dedup | Program caching |
| Classic attributes/binding | `src/renderers/webgl/WebGLAttributes.js`, `WebGLBindingStates.js` | `updateBuffer` (in-place range merge), VAO cache | Buffer/VAO economy |
| Classic uniforms | `src/renderers/webgl/WebGLUniforms.js`, `WebGLUniformsGroups.js` | per-uniform value caches, temp pools, UBO once-per-frame | Uniform economy |
| Classic textures/objects/lights/shadows/clipping | `src/renderers/webgl/WebGLTextures.js`, `WebGLObjects.js`, `WebGLLights.js`, `WebGLShadowMap.js`, `WebGLClipping.js` | `__cacheKey` sharing, `__version` gating, `autoUpdate` shadow gating, plane cache keys | The classic texture/light/shadow paths |
| WebGL fallback backend | `src/renderers/webgl-fallback/WebGLBackend.js` (+ `utils/*`, `nodes/GLSLNodeBuilder.js`) | `draw` (per-draw state, VAO cache, multi-draw, occlusion queries), `needsRenderUpdate()===false`, transform-feedback compute | How the common frontend maps onto WebGL2 |
| Instancing/batching | `src/objects/InstancedMesh.js`, `src/objects/BatchedMesh.js`, `src/nodes/accessors/Batch.js`, `src/nodes/accessors/Skinning.js` | instanceMatrix/instanceColor, `_matricesTexture/_multiDrawStarts/_indirectTexture`, matrix-as-texel fetch, bone UBO/texture | Repetition compression |
| Compute | `src/nodes/gpgpu/ComputeNode.js`, `Renderer.compute`, `WebGPUBackend.compute`, `IndirectStorageBufferAttribute` | dispatch (direct/indirect), storage bindings | GPU-resident work |
| Post/output | `src/renderers/common/PostProcessing.js`, `RenderPipeline.js`, `QuadMesh.js`, `Background.js`, `CanvasTarget.js`, classic `WebGLOutput.js` | output pass, effect passes, quad caching | Frame composition |
| Metrics | `src/renderers/common/Info.js` (+ classic `WebGLInfo.js`) | counters, memory stats, autoReset | Instrumentation template |
| Shaders | `src/renderers/shaders/ShaderLib.js`, `ShaderChunk/*` (e.g. `batching_pars_vertex.glsl.js`), `src/nodes/lighting/*`, `src/nodes/accessors/*` | GLSL templates, TSL lighting/shadow/skinning nodes | The generated code itself |
| Assets (loaders) | `examples/jsm/loaders/KTX2Loader.js`, `DRACOLoader.js`, `libs/meshopt/*`, `GLTFLoader.js` | transcoder + `detectSupport`, WASM decoders | Asset-side compression |
| Examples (behavioral evidence) | `examples/webgpu_*.html` (compute_*, occlusion, performance_renderbundle, struct_drawindirect, lights_clustered, compile_async, storage_buffer) | usage of every advanced path | What the API surface is for |

---

### 34. Recommended Reading Order (shortest path to understanding the renderer)

For another engineer (assumes JS fluency, basic GL concepts):

1. **`src/renderers/common/Renderer.js` — `_renderScene` + `_renderObjectDirect` + `_projectObject`** (~15 min). The frame skeleton; you can't optimize what you haven't seen called.
2. **`src/renderers/common/RenderObjects.js` + `RenderObject.js`** (read `get`, the three cache-key methods, `needsUpdate`). Understand *what* is retained and *by what key*.
3. **`src/materials/nodes/manager/NodeMaterialObserver.js` — `needsRefresh` + `equals`** (the money file). The NONE/SHARED/FULL machine.
4. **`src/renderers/common/Pipelines.js` + `WebGPUPipelineUtils.js`** (`getForRender`, `createRenderPipeline` both branches). How shaders become pipelines, and how that's kept off the hot path.
5. **`src/renderers/common/Bindings.js` + `WebGPUBindingUtils.js` + `UniformsGroup.js`** (`_update`, `createBindings`, `updateBinding`, `update`). The uniform/bind-group economy.
6. **`src/renderers/webgpu/WebGPUBackend.js` — `beginRender/finishRender/draw/_draw/needsRenderUpdate/getRenderCacheKey`**. The WebGPU translation; see the pass, the set-caching, the state key.
7. **`src/renderers/common/RenderList.js` + `RenderLists.js`** (10 min). The pooling you'll copy.
8. **`src/renderers/common/RenderBundle(s).js` + `BundleGroup.js`** (5 min). The static-subtree idea.
9. **`src/nodes/core/NodeFrame.js` + `NodeBuilder.js` (skim `build`/`buildAsync`)**. The node system's update scopes and async build.
10. **Classic renderer contrast (only if you keep WebGL): `WebGLState.js` (skim the `current*` vars) + `WebGLPrograms.js` (`getProgramCacheKey`) + `WebGLAttributes.js` (`updateBuffer`) + `WebGLUniforms.js` (setValue caches).** How the same goals are met with an immediate API.
11. **`WebGPUTimestampQueryPool.js` + `WebGPUAttributeUtils.js` + `WebGPUTextureUtils.js`** (upload/creation mechanics) as reference material.
12. **Examples as behavioral specs:** `webgpu_performance_renderbundle.html`, `webgpu_occlusion.html`, `webgpu_compile_async.html`, `webgpu_compute_particles.html`, `webgpu_mesh_batch.html`.

Time budget: ~2 focused hours for 1–7 (the performance core), ~1 more for 8–12.

---

## Appendix A — Answers to the 30 Special Questions

(Explicit, as required. "Observed" = source evidence; "Inferred" = consequence.)

1. **10 most important reasons Three.js avoids drowning in JS overhead.**
   (1) Retained `RenderObject`s keyed by identity chains (WeakMaps) — no per-frame object creation (§7-C1).
   (2) The NONE/SHARED/FULL refresh classification — per-object steady-state work is one matrix compare (§20).
   (3) Pooled render items + module-scope temps + resettable descriptors — zero-allocation frame path (§24).
   (4) Per-render/per-frame/per-object update dedup (`NodeFrame` scopes, observer `_renderId`) — shared data updates once (§6.8, §7).
   (5) Structural shader/pipeline caching by code + state vector — compilation amortized to once-per-configuration (§7-C6/C7).
   (6) Version counters as the invalidation currency — no deep compares in steady state (§7).
   (7) Dirty-range uniform/buffer uploads — CPU→GPU traffic proportional to change (§14, §31.4).
   (8) Bind-group/layout/sampler/view caches by structural keys — GPU object creation amortized (§14, §24).
   (9) `BundleGroup` traversal skip for static subtrees — the only mechanism that removes *objects* from the frame's work, not just their cost (§5, §15).
   (10) Skip-don't-stall: missing pipelines skip the object; async precompile with `yieldToMain` keeps the main thread free (§13).

2. **10 most important GPU-side techniques.**
   (1) `GPURenderPipeline`-baked state (blend/depth/stencil/cull/samples) — no per-draw state emission.
   (2) Reference-cached `setPipeline/setBindGroup/setVertex*` per pass (`currentSets`).
   (3) `mappedAtCreation` initial buffer fills (no queue round-trip).
   (4) Merged-range `writeBuffer` uploads.
   (5) MSAA in-pass `resolveTarget` + `storeOp.Discard` for non-stored buffers.
   (6) Per-attachment `loadOp/storeOp` policy (no blanket clears; `Clear` only on flags).
   (7) GPU-external image copy (`copyExternalImageToTexture`) — zero CPU pixel reads.
   (8) Occlusion query sets with two-buffer async resolve (one-frame-late results).
   (9) Fixed timestamp-query pools with async resolve (GPU instrumentation without stalls).
   (10) `GPURenderBundle` replay for static subtrees + `executeBundles` batching.
   (Compute, indirect draw, storage textures exist but are example-driven — see Q16.)

3. **What does Three.js do only once (not every frame)?**
   Node-graph build per structural key (C5); shader modules per code string (C6); pipelines per state vector (C7); bind group layouts per entry set (C9); samplers per param set (C11); texture views per dimension (C12); GPU buffers per attribute (size-gated); render-target textures (version-gated); VAOs per (geometry, program) [classic/fallback]; output quad per target (C22); LightsNode per scene (C23); frameBufferTarget per canvas (C25); shadow maps per light (size/type-gated); camera-index bind groups per camera array (C28). `Observed`.

4. **What does it do only when a material changes?**
   Distinguish: *value* change (color, opacity, matrices) → `material.version++` → RO version bump (no rebuild) → observer FULL → dirty UBO ranges only. *Structural* change (map presence, side, flags that affect codegen, UV channel, morph count, instancing) → `getCacheKey()` diff → RO **dispose + recreate** (new pipelines/bindings via the structural caches — module/pipeline *creation* only if the key is new) (§7, §14 scenarios). Classic: value → uniform `setValue`; structural → `needsProgramChange` → `getProgram` (program compile only on cache miss). `Observed`.

5. **Only when geometry changes?**
   Attribute *object* swap → `needsGeometryUpdate` (id-based) → RO `setGeometry` (attribute list rebuilt, version-gated uploads). Attribute *content* (`version` bump) → observer geometry section (per-render dedup) → FULL → `Attributes.update` → range/full upload. Geometry *structure* (attribute set, morph ids, index presence) → `getGeometryCacheKey` change → RO recreation. `Observed`.

6. **Only when a texture changes?**
   `Textures.updateTexture` early-out on `textureData.version === texture.version`; on bump: GPU upload (copy), mipmap gen if configured; binding update: GPUBindGroup recreated iff texture *generation* changed or the (key, version) cache misses; samplers only on param change; views only on dimension change. Video: per-frame version bump (frame-level). `Observed`.

7. **When nothing relevant changes between two frames?**
   Full traversal + pooled render list rebuild + sort (irreducible, no skip-path); per object: monitor snapshot compare → NONE (one `Matrix4.equals` + int compares); shared UBOs pushed once per render id (SHARED rule); pipeline state-diff no-op; reference-cached binds; draw encodes; one `queue.submit` per render context. No allocations (pools, WeakMaps, module temps). Static `BundleGroup`s additionally skip their subtrees. `Observed` + `Inferred` (cost shape).

8. **What state does WebGLRenderer cache to avoid redundant GL calls?**
   §11 table: program, framebuffers (3 targets), drawBuffers, color mask/clear, depth mask/func/clear/reversed, stencil (8 values), flipSided, cullFace, blending (7 values + color + premult flag), line width, polygon offset, texture slot + per-slot texture identity, VAO state, vertex attribute versions. Plus per-uniform value caches and per-material program map. `Observed`.

9. **WebGL-era techniques still valuable in WebGPU?**
   Version-counter buffer upload with dirty ranges (stronger on WebGPU); allocate-once/subupdate-after for buffers+textures; per-frame dedup of shared uploads (UBO once/frame); state-mirror *discipline* (applies to `setBlendConstant`/`setStencilReference`/viewport on WebGPU); program-key tightness (as pipeline-state-key tightness); texture param-key sharing (reborn as sampler/view caches). `Observed`/`Inferred`.

10. **WebGL techniques that disappear because WebGPU gives a better abstraction?**
    `useProgram` as state (→ `setPipeline` object identity); per-uniform `gl.uniform*` + value caches (→ UBO dirty ranges); texture units + slot caching (→ bind groups); `pixelStorei` upload state (→ copy options); VAO identity caching (→ vertex buffer layouts in the pipeline + per-slot buffer identity); `blitFramebuffer` resolve (→ in-pass `resolveTarget`); `drawBuffers` state (→ attachments). `Observed`.

11. **How does Three.js keep pipeline creation out of animation hot paths?**
    (a) Steady state: it never happens — `needsRenderUpdate` 25-field diff + RO cache key early-outs. (b) First use: sync creation with async validation error scope; the object is *skipped* until `isReady` (fail-open). (c) Explicit prewarm: `compileAsync` → `createRenderPipelineAsync` + `buildAsync` (yields) + `yieldToMain` pacing + `ProgressEvent`s, walking the same scene so keys match. `Observed`.

12. **How aggressively are WebGPU bind groups cached/reused?**
    Layouts: shared globally by entries hash. GPUBindGroups: cached per (texture-id-list, Σ texture versions) *inside each engine BindGroup*; engine BindGroups themselves are shared across all ROs using the same node-builder state (refcounted). Uniform-only changes: zero recreation. Texture version bump: recreation (cheap — views/samplers/buffers cached). External/default textures: never cached (per-frame). Dynamic offsets: never used. `Observed`.

13. **How aggressively are GPU buffers updated partially?**
    Uniforms: per-uniform snapshot compare → ranges → contiguous merge → minimal `writeBuffer` (very aggressive). Attributes: per-range `writeBuffer`, *no* merge (less aggressive — one write per range). Textures: whole-image copy, except array `layerUpdates` (per-layer). UBOs (classic): once-per-frame with per-uniform partial `bufferSubData`. `Observed`.

14. **Where are temporary JS allocations explicitly avoided?**
    §24 (34 items): pooled render items, `_chainKeys` reuse, `_commandList` reuse, resettable GPU descriptors, module temp matrices/vectors/colors, `arrayCacheF32/I32` + `mat*array` pools, in-place range merge ("reduce garbage collection" comment), `_addedIndices` dedup, frozen `_emptyArray`, `_quadCache`, `callHashCache`, `getDrawParameters` reuse, `warnOnce`. `Observed`.

15. **How does Three.js use render bundles, and when are they genuinely useful?**
    `BundleGroup` (static flag + version) → recorded into `GPURenderBundle` per (group, camera, context); replayed via `executeBundles`; **subtree traversal skipped** while version unchanged; uniforms inside a bundle still update (out-of-band UBOs); viewports/queries not allowed inside; invalidation is manual (`needsUpdate`). Genuinely useful for large, structurally static, same-material clusters (environments/props); not useful for animated content (re-record cost), multi-viewport content, or WebGL. `Observed` + `Inferred` (benefit shape).

16. **How much compute is actually leveraged?**
    The infrastructure is complete and cache-correct (pipeline cache by node version, storage buffers/textures, indirect dispatch, pass grouping, `computeAsync`). Core systems use *none* (shadows/transmission/PMREM/environment are render-pass based). Compute appears in the public API and examples/addons (GPGPU sorts, particles, cloth, rasterizer, `ClusteredLightsNode`, Gaussian splatting). `Observed`.

17. **Meaningful indirect GPU workflows? Where can my engine go further?**
    Yes, but opt-in: `drawIndirect`/`drawIndexedIndirect` via `geometry.indirect` (`IndirectStorageBufferAttribute`, multi-offset arrays; example `webgpu_struct_drawindirect`), `dispatchWorkgroupsIndirect`, and `BatchedMesh`'s indirect *texture* (CPU-emulated multi-draw in the backend). No core system writes GPU-driven draw/dispatch counts (no GPU culling). **Your engine can go further:** a compute pass that writes indirect draw args for static geometry (frustum + occlusion on GPU), zeroing invisible objects without a CPU pass — the primitives all exist in Three.js; the integration doesn't. `Observed` + `Recommended`.

18. **What data stays GPU-resident?**
    All geometry/instance/batch matrix data (never read back); shadow maps (GPU→GPU sampling); transmission RT (GPU→GPU); PMREM/env maps (GPU→GPU); compute outputs (storage buffers/textures consumed directly by later stages in the examples); render-target contents (in-pass resolve/copy). CPU round-trips exist only for: user readback (`readRenderTargetPixels`/`ReadbackBuffer`), occlusion/timestamp results (async), and CPU-driven updates (matrices/uniforms/attributes/textures — by design). `Observed`.

19. **Thousands of repeated objects?**
    `InstancedMesh` (1 draw, instanceMatrix buffer, `DynamicDrawUsage` forces per-frame upload) and `BatchedMesh` (1 merged geometry + matrices-as-texture + per-object draw params; multi-draw on WebGL, CPU loop on WebGPU). Plus `BundleGroup` for static clusters and `LOD`/culling to reduce the set. No automatic merging — the app chooses the representation. `Observed`.

20. **Shader/material explosion?**
    Three layers: (a) shader *code* dedup by string (one module per unique code); (b) pipeline cache by (stages + ~29-field state vector + geometry layout + clip key) — permutations are absorbed, not pre-generated; (c) node-build cache by structural material key (refcounted) so codegen itself is amortized. The classic path does the same with ~40-param program keys + defines. What's *not* there: a global bound on pipeline count (unbounded retention — a memory trade, §23) and no cross-load persistence (`GPUPipelineCache` unused). `Observed`.

21. **Caches keyed structurally (not by object identity)?**
    Shader modules (code), pipelines (state vector), bind-group layouts (entries hash), samplers (param string), texture views (dimension string), classic GL textures (14-param string), VAOs in the fallback (attribute structural key), render contexts (attachment-state string), the classic program cache (param vector). The *RO* and *bind-group* caches are identity-keyed (correctly — they're per-consumer); the *GPU object* caches are structural. `Observed`.

22. **Generation/version counters to avoid deep compares?**
    `material.version`, `BufferAttribute.version` (+`InterleavedBuffer.version`), `Texture.version`, `geometry.version`, `BundleGroup.version`, `ComputeNode.version`, observer `_version`/`_renderId` tokens, `lights.state.version` (classic, per render), `textureData.generation` (GPU-texture identity), `renderObject.version` (RO-side material version), `materialProperties.__version` (classic), `nodeFrame.frameId/renderId`, `callHashCache.callId`, `clippingContext.cacheKey`, `RO.attributesId` (attribute ids). `Observed`.

23. **Pooled/recycled objects to reduce GC?**
    Render items (both renderers), `_chainKeys`, `_commandList`, all module-scope temps (`_projScreenMatrix`, `_vector4`, `_shadowSide`, `_blendConstant`, `_clearValue`, `_size`, …), resettable `GPU*Descriptor` objects, `arrayCacheF32/I32`, `mat2/3/4array`, `_lightsCache.lightsData`, `UniformsGroup.values` snapshot, `WebGLUniformsGroups.__cache`, `BatchedMesh._multiDraw*` Int32Arrays, shadow module temps, PMREM ping-pong RTs, background quad. `Observed`.

24. **Deliberate memory-for-speed trades?**
    Retained ROs/bindings/pipelines/node-builds for every combination ever seen (no LRU); 10-frame render-list retention; per-texture view caches; sampler cache; classic shared-GL-texture map; HalfFloat internal frame target (opt-out documented); transmission RT (scaled by `transmissionResolutionScale`); per-light shadow maps; batch matrices/color textures; fixed timestamp pools (2048); GPU objects (pipelines/modules/bind groups) never explicitly destroyed (device-scoped). `Observed`.

25. **Render-pass/attachment wisdom to borrow?**
    Attachment state as a cache key (stable descriptor objects, in-place mutation); flag-driven `loadOp`/`storeOp` (clear only on demand, `Discard` for non-stored MSAA); in-pass resolve; separate HalfFloat output pass only when linear intermediate needed (and skippable for RT targets); one encoder + one submit per logical pass; per-target MRT policy (blend/clear) as data. (§18.) `Observed`.

26. **Texture/bandwidth techniques for animation playback?**
    GPU-direct image copy (no CPU pixels); version-gated uploads (a static frame sequence with a *stable* texture per frame = zero re-uploads after warm); array `layerUpdates` for frame-atlas/video-like partial uploads; mipmap gen on change only; compressed textures (KTX2/Basis) at load; HalfFloat-vs-UInt8 intermediate knob; `transmissionResolutionScale`; MSAA discard stores. For sprite-sheet/flipbook animation specifically: one texture + per-object UV/region data (a uniform or instance attribute) beats N textures — the version-gating makes a *shared* animated texture cheap (one upload per frame regardless of consumer count). `Observed` + `Recommended`.

27. **Timeline scrubbing / rapid random frame access?**
    Three.js has no scrubbing concept, but its machinery defines the cost model: scrubbing to a cold material set = pipeline creation (mitigate: `compileAsync` prewarm of all timeline material sets at load — your oracle is better than Three.js's scene walk); scrubbing to a cold *camera* = traversal + cull re-eval (unavoidable, but cheap with pooled lists); scrubbing within warm state = the "nothing changes" frame (§A7) plus the changed-object FULL paths; the one-frame-late occlusion means a scrub shows stale-occlusion for one frame (acceptable, or gate occlusion off during scrubs); render bundles replay immediately (their recorded streams are camera-independent *unless* the camera is in the key — note bundles are keyed per camera, so scrubbing between cameras needs the per-camera bundle). `Inferred` from the mechanisms.

28. **Systems to move to WebGPU compute in my renderer (even though Three.js doesn't)?**
    (1) Frustum/occlusion culling → indirect draw args for static geometry (highest value for your workload); (2) skeletal animation (bone matrix update from bind poses + timeline data) for large rigs; (3) morph blending for high-target counts; (4) instance sorting/clustering (BitonicSort/CountingSort exist in `examples/jsm/gpgpu` — use them); (5) light clustering (`ClusteredLightsNode` is the template); (6) secondary motion/curves (cloth-lite, hair, flags) into storage buffers; (7) procedural texture animation (storage-texture ping-pong — `webgpu_compute_texture_pingpong` is the template). The binding/pipeline caching model (§16) is already correct for all of these. `Observed` (availability) + `Recommended` (usage).

29. **WebGPU surface Three.js leaves underused?**
    `GPUPipelineCache` (persistence), persistent command buffers, `bgra8unorm-storage`/`shader-f16` (bandwidth/precision), GPU-driven indirect *counts* (no GPU culling), explicit `destroy()` of pipelines/modules (memory hygiene), worker-offloaded shader codegen (still main-thread), partial 2D texture subimage updates (only array-layer), `depth-clip-control` (reversed-Z via compare funcs instead), dynamic bind offsets (never used — by design, §14). (§27.) `Observed`.

30. **Which Three.js lessons get *more* powerful because my workload is more predictable?**
    (1) **Precompilation** — Three.js precompiles *what the scene draws*; you precompile *what the timeline plays* (known at build) → zero cold materials, ever. (2) **Static clustering** — Three.js needs a manual `BundleGroup` + `static` flag + `needsUpdate` contract; your timeline *knows* which objects are static per chapter → automatic clusters, no manual contract, and you can split clusters exactly at animation boundaries. (3) **Render lists** — Three.js rebuilds every frame (no scene-changed fast path); a diff-based retained list (insert/remove/move on track changes) is cheaper for you because changes are *known events*, not discovered by comparison. (4) **Dirty ranges** — your track data writes are *known per frame* (the timeline tells you which tracks are active) → you can pre-compute the range list without snapshot comparison (skip the compare Three.js needs). (5) **Scrubbing** — with a known timeline you can pre-warm per-chapter pipeline/bundle sets and keep them resident (Three.js has no chapter concept). (6) **Culling** — static geometry + known cameras-per-chapter enables build-time or compute-time culling tables that a general engine cannot assume. (7) **Memory** — bounded material/geometry sets (known at build) make unbounded-caching *safe* for you where it's a risk for a general engine — you get Three.js's determinism without its retention tail. `Inferred` (from the mechanism analysis + your stated workload).

---

*End of study. All source references are against commit `8b06406bfbde7b6ecd41f3f3b7d657d61d44d230` of `blastframe/three.js` (`dev`, version `0.185.0`), analyzed 2026-08-21. Line numbers refer to that revision.*
