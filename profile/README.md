# MarrowMC

Marrow is a standalone native Minecraft modding ecosystem written in Blood. It attaches directly to unmodified vanilla Minecraft `26.4.1` (JDK 25 FFM) with no Forge, NeoForge, Fabric, Quilt, ASM, or Mixin.

[Website](https://marrowmc.com) · [Docs](https://marrowmc.com/docs) · [Download](https://marrowmc.com/download/) · [Submit a mod](https://marrowmc.com/submit/) · [Contributing](https://github.com/MarrowMC/marrow/blob/main/CONTRIBUTING.md) · [Discord](https://discord.gg/Pjcg2AEC5M)

This page is the single source of truth for what each repository owns, where shared code lives, and where to file issues and pull requests.

## Ecosystem map

| Project | Tier | Status | Owns |
| --- | --- | --- | --- |
| [`MarrowMC/marrow`](https://github.com/MarrowMC/marrow) | Core | Public, active | Loader, native runtime, SDK v3, shared Blood libraries (`packages/`), UI kits (`kits/`), `marrow` CLI, JDK 25 FFM host (`host/src/`), `Renderpearl` / `MRHI` renderer (Vulkan, Metal 3), host-side shader and perf engines, and `marrowmc.com` (`site/`). |
| [`MarrowMC/vessel`](https://github.com/MarrowMC/vessel) | Core mod | Public, active | Performance suite: umbrella `vessel` pack plus 10 Blood feature modules under `mods/` (terrain, entity culling, HUD cache, batching, startup, sim, and 4 MIT ports), module config, and `bench/ab_parity.json`. |
| [`MarrowMC/bloodstream`](https://github.com/MarrowMC/bloodstream) | Core mod | Public, active | Thin client-side shader mod: unpaused `B` drawer (`Packs`, `Tune`, `FX`, `Photo`, `Perf`), hotkeys, hover preview, split-screen/profiler/toast overlays, and `bloodstream.*` config sync via `marrow.Save`. |
| [`MarrowMC/echo`](https://github.com/MarrowMC/echo) | Core library | Public, preview | Capability-free (`caps: []`) Blood library (`packages/echo`) for in-game catalogs, guides, lessons, rules, and HUD/panel composition, plus `tools/echo_index` and example apps (`examples/`). |
| [`MarrowMC/jei`](https://github.com/MarrowMC/jei) | Core port | Public, active | Active unofficial MIT port of Just Enough Items: item/recipe browser, search, `R`/`U` lookups, `JEIP01` bookmarks, recipe-tree calculator UI, and `[+]` transfer/ghost-slot UI. |
| **EBI (Enough Bloody Items)** | Core mod | Planned (no repo yet) | Planned native JEI/NEI-style rewrite led by [@AdityaVG13](https://github.com/AdityaVG13). No `MarrowMC/ebi` repository exists yet; use `MarrowMC/jei` for active viewer bugs today. |
| [`MarrowMC/registry`](https://github.com/MarrowMC/registry) | Infra | Public, active | Immutable JSON catalog (`mods/`, `packs/`, `shaders/`, `runtime.json`) with BLAKE3-256 hashes, validation (`scripts/validate.ts`), trusted CI `.clot` builds, and the `feed/v1` branch. |
| [`MarrowMC/ligament`](https://github.com/MarrowMC/ligament) | Multiplayer | Public, early | P2P-first "Play together" tunnel, live signed shared-pack sync, and a self-hosted UDP `relay` (keeps nothing on disk). Crypto is unaudited; no official public relay yet. |
| **Marrow Launcher** | Desktop app | Pre-release, private | Desktop UI for instances, packs, accounts, game/runtime installs, updates, and one-off "send a copy" links. Core contributors file issues there; others can use `MarrowMC/marrow` until release. |
| `MarrowMC/<mod>` | Unofficial ports | Public, active | One repo per unofficial port (for example [`enderio`](https://github.com/MarrowMC/enderio), [`mekanism`](https://github.com/MarrowMC/mekanism), [`refinedstorage`](https://github.com/MarrowMC/refinedstorage), [`laserio`](https://github.com/MarrowMC/laserio), [`theoneprobe`](https://github.com/MarrowMC/theoneprobe), [`controlling`](https://github.com/MarrowMC/controlling), [`modmenu`](https://github.com/MarrowMC/modmenu); see [all repos](https://github.com/orgs/MarrowMC/repositories)). |
| [`MarrowMC/.github`](https://github.com/MarrowMC/.github) | Org meta | Public, active | This guide, default `CONTRIBUTING.md`, issue forms, and PR template shared across `MarrowMC` repos. |

## Key boundaries

### Renderer, shaders, and performance (`marrow` vs `vessel` vs `bloodstream`)

- **`marrow` owns GPU and JVM execution.** It holds `Renderpearl` / `MRHI`, the native Metal 3 backend, `Mc264Hooks`, and the shader engine: `BloodstreamEngine`, `BloodstreamSpirv`, `BloodstreamZip*` (`BSZP` v1 `.zip` runner), `BloodstreamStatePacket` (`BSV2`), `host/src/mc264/shaders/bs/`, `packages/core/glsl`, and the built-in 14 Signature Shaders, 30 classic presets, and Look loader (`packages/engine/gpu/shader_*.blood`).
- **`bloodstream` owns the shader UI and config only.** It is a thin SDK v3 client mod that renders the `B` drawer and overlays, handles hotkeys, and syncs `bloodstream.*` settings to `marrow`. It does not compile GLSL or run render passes.
- **`vessel` owns Blood-side perf policy and modules.** Its 10 modules (`perf_terrain`, `entitycull`, `hudcache`, `perf_batch`, `badopt`, `dynamicfps`, `perf_startup`, `c2me`, `ferrite`, `perf_sim`) own module policy and config, and its render modules enable hook bits `40..44`. Live `26.4.1` host hooks and bridges (`Mc264RenderAccelHooks`, `Mc264TerrainHooks`, `Mc264SceneHooks`, `RenderAccelState`, `Renderpearl*Accel`, `TerrainSwOccluder`, `EntityCullBridge`, `HudCacheBridge`) live in `marrow` and stay off on bare Marrow until those hook bits are active. On `26.4.1`, `dynamicfps` computes a frame limit that `marrow` has no call to apply yet, and `c2me` omits `.ChunkGen` (`SimHost`-only).

### Recipes and item browsing (`marrow` vs `jei` vs EBI)

- **`marrow` owns shared recipe data, solving, and wire codecs.** `packages/game/craft` provides `RecipeIndex`, `AutocraftSolver`, tag/shaped matching, and the `MRC2` loader (`.clot` slot 11; vanilla recipes exported by `Mc264VanillaCatalog`). `packages/game/net/screen_session.blood` and `packages/game/storage` own the `marrow:recipe_transfer` and `marrow:ghost_set` codecs and server-side transfer helper; `packages/engine/layout` owns `ExclusionSet`.
- **`jei` owns the active viewer UI.** It handles search, categories, overlays, bookmarks, and `calc.blood` (which delegates solving to `craft.AutocraftSolver`).
- **EBI is the planned native replacement.** Once `MarrowMC/ebi` is created, it should build on the same `craft`, `MRC2`, `marrow:recipe_transfer`, `marrow:ghost_set`, and `ExclusionSet` contracts instead of duplicating them.

### Guides, UI, and shared libraries (`marrow` vs `echo`)

- **`marrow` owns engine, SDK, and widget primitives.** `packages/core/*`, `packages/engine/*`, `packages/game/*`, `packages/sdk` (including cross-mod IPC `Core.service_*` in `service_bus.blood`), `kits/vanilla`, and `kits/studio` live here.
- **`echo` ships a pure-Blood preview today.** `packages/echo` (`caps: []`, no Marrow or Minecraft dependency) provides a typed catalog and cross-pack extensions, articles and named lesson steps (authored diagrams), authored recipe/material choices (`recipes.blood`), local project checklists, pure rule evaluation, additive block-inspection bindings (`inspection.blood`), `echo.Panel`, `echo.Signal<T>`, and `echo.HudProfile`. `tools/echo_index` indexes and previews JSON content offline; `examples/fieldguide` and `examples/inspector` are example consumers, not required screens.
- **`echo` planned scope (not shipped yet).** Isolated 3D interactive lessons (ponder-style), server-authoritative questbooks and team progress, pack-author Studio, production/spatial planning, and schema-driven settings and replaceable menus remain on its roadmap.

### Distribution, launching, and multiplayer (`marrow` CLI vs `registry` vs Marrow Launcher vs `ligament`)

- **`marrow` CLI owns local build, install, and store operations.** Commands such as `install`, `play`, `add`, `sync`, `pack`, `fuse`, `dev`, and `mcp` manage the shared BLAKE3 layer store and support `--plan` / `--json` for consent prompts. `marrow` also holds `packages/agent/launcher` (metadata, provisioning, and PrismLauncher helpers for CLI/E2E) and in-game server-join pack sync (`marrow:pack_sync` / `MPS1` in `Mc264PackSync`).
- **`registry` owns the public catalog and trusted `.clot` builds.** Authors host source-only `.marrow` archives on GitHub, Codeberg, or GitLab. Registry CI validates entries, compiles `clot-*` layers (`windows-x86_64`, `linux-x86_64`, `macos-arm64`), and publishes `feed/v1` (using `marrow`'s `site/scripts/gen_registry.ts`), served at `https://marrowmc.com/registry/v1/*`.
- **Marrow Launcher owns the desktop player experience.** It covers desktop UI, instances, accounts, packs, updates, `marrow://` confirmation screens, and one-off "send a copy" pack links (alongside `marrowmc.com`). Nothing installs or updates without explicit user consent.
- **`ligament` owns "Play together" transport and live shared-pack sync.** Its packages (`wire`, `reach`, `relay`, `together`, `share`, `ligament`) connect peers directly over UDP with encrypted fallback through a self-hosted `relay`. Only signed mod IDs, versions, and hashes travel between peers; mod files still come from `registry`. It draws no UI, does not speak Minecraft's protocol, and does not handle "send a copy" links.

### Unofficial mod ports (`MarrowMC/<mod>`)

- Each `MarrowMC`-maintained port lives in its own repository, is labeled unofficial, and imports only verified permissive upstream licenses (`MIT`, `BSD-2-Clause`, `BSD-3-Clause`, `Apache-2.0`, `CC0-1.0`, `Unlicense`).
- Community mods listed in `MarrowMC/registry` live in their authors' own repos and may use any exact SPDX ID in [`ALLOWED_LICENSES`](https://github.com/MarrowMC/registry#allowed-licenses).
- File mod-specific bugs in `MarrowMC/<mod>`. If a port is blocked by a missing SDK op, capability, or `26.4.1` host hook, file that gap in `MarrowMC/marrow` instead of adding a workaround in the port.

## Where does this bug or PR go?

| Issue or change | Repository |
| --- | --- |
| Missing SDK op, capability, ABI/loader bug, or `26.4.1` host hook (`Mc264*Hooks`, `MRHI`, Metal 3) | [`MarrowMC/marrow`](https://github.com/MarrowMC/marrow) |
| `marrow` CLI (`fuse`, `dev`, `mcp`, `drive`, `install`, `add`, `play`, `sync`, `pack`, `doctor`) | [`MarrowMC/marrow`](https://github.com/MarrowMC/marrow) |
| Crash or glitch in `BloodstreamEngine`, `BloodstreamZip*`, SPIR-V, GLSL lowering, or built-in presets | [`MarrowMC/marrow`](https://github.com/MarrowMC/marrow) |
| Shader `B` drawer UI, hotkeys, split-screen wipe/toast, or `bloodstream.*` config sync | [`MarrowMC/bloodstream`](https://github.com/MarrowMC/bloodstream) |
| Host-side `Renderpearl` accel bug (`Renderpearl*Accel`, `TerrainSwOccluder`, `EntityCullBridge`, `HudCacheBridge`) | [`MarrowMC/marrow`](https://github.com/MarrowMC/marrow) |
| Terrain, entity-cull, HUD-cache, batching, or sim perf policy, `mods/*` logic, or Vessel config | [`MarrowMC/vessel`](https://github.com/MarrowMC/vessel) |
| Recipe lookup, `MRC2` graph, `AutocraftSolver` math, or `marrow:recipe_transfer` / `marrow:ghost_set` codecs | [`MarrowMC/marrow`](https://github.com/MarrowMC/marrow) (`craft`, `net`, `storage`) |
| Recipe viewer UI, search, bookmarks, or `[+]` button behavior | [`MarrowMC/jei`](https://github.com/MarrowMC/jei) (later EBI) |
| Guide/catalog library, lessons, checklists, `echo_index`, or planned ponder/questbook/Studio | [`MarrowMC/echo`](https://github.com/MarrowMC/echo) |
| Mod/pack/shader listing, `validate.ts`, CI `.clot` build, or `feed/v1` publish | [`MarrowMC/registry`](https://github.com/MarrowMC/registry) |
| `marrowmc.com` pages, docs, or `site/scripts/gen_registry.ts` | [`MarrowMC/marrow`](https://github.com/MarrowMC/marrow) (`site/`) |
| P2P tunnel, invites, live shared-pack sync (`together`), or self-hosted UDP `relay` | [`MarrowMC/ligament`](https://github.com/MarrowMC/ligament) |
| In-game server-join pack sync (`marrow:pack_sync` / `MPS1`) or `marrow sync` verification | [`MarrowMC/marrow`](https://github.com/MarrowMC/marrow) |
| Desktop launcher UI, instances, accounts, install/update UX, or "send a copy" links | Marrow Launcher (pre-release, private repository; core contributors file issues there, others can use `MarrowMC/marrow` until release) |
| Port-specific dupe, recipe, block/item, or UI bug | `MarrowMC/<mod>` (plus `MarrowMC/marrow` if a host/SDK primitive is missing) |

Report security vulnerabilities privately via [MarrowMC/marrow security advisories](https://github.com/MarrowMC/marrow/security/advisories/new), never in a public issue.

## Where shared code lives (deduplication rule)

- **Engine, ABI, SDK, wire, and CLI -> `MarrowMC/marrow`:** Put shared codecs, math, simulation primitives, host hooks, and general tooling in `packages/core/*`, `packages/engine/*`, `packages/game/*`, `packages/sdk`, `host/`, or `cli/`.
- **Reusable Minecraft-native UI widgets -> `MarrowMC/marrow` `kits/`:** Put container/machine controls in `kits/vanilla`, dark-slate drawers/overlays/inspectors in `kits/studio`, and anchoring or exclusion math in `packages/engine/layout`.
- **Mod-level guide, documentation, and questbook tooling -> `MarrowMC/echo`:** Put typed cross-pack catalogs, lessons, checklists, authored inspection bindings, and `echo_index` here (keep general build, pack, and E2E tooling in the `marrow` CLI).
- **Mod-specific gameplay -> the mod repo:** Keep single-mod content and screens in `MarrowMC/<mod>`. Promote a helper upward only when a second repository needs it.

## Current overlaps to watch

- **Custom UI widgets vs `kits/`:** `bloodstream/widgets.blood` and `echo/examples/fieldguide/ui.blood` draw beveled widgets directly on `marrow.Ui` instead of using `kits/studio` or `kits/vanilla` (`sdk_widgets.blood`). Inside `marrow`, both kits also still keep legacy `widgets.blood` beside `sdk_widgets.blood`.
- **HUD layout helpers:** `echo` (`layout.blood`, `hud.blood`) defines zero-dependency `Panel`, `Insets`, and `Widget.place` alongside `marrow`'s `packages/engine/layout` (`rect.blood`, `anchor.blood`). Keep `echo` focused on standalone `HudProfile` policy, and reuse `marrow`'s `layout` in Marrow-coupled mods.
- **`echo` vs `marrow` and existing ports:** `echo`'s optional block-inspection card overlaps `theoneprobe`; its authored `recipes.blood` and planned production planning sit next to `craft` and `jei`/EBI; its planned searchable settings, mod-list, and menu screens (plus keybind checks) sit next to `modmenu`, `controlling`, and `marrow`'s `builtin_ui.blood`; its planned questbooks sit next to `packages/game/progress` (`AdvTree`, capped at 4 parents). `echo` also pins Marrow `0.3.6` and lists separate-mod provider binding as open, while `marrow` `main` now ships `Core.service_*` (`packages/sdk/service_bus.blood`).
- **Host-side shader and perf splits:** `bloodstream` and `vessel` repo summaries sound standalone, while live `26.4.1` shader passes and `Renderpearl` acceleration live in `marrow`. `vessel/java/hostcore/` also retains a retired, non-building Java perf suite (including older `VesselCullBridge` and `VesselHudCacheBridge`).
- **Mirrored contracts and legacy names:** `registry/scripts/validate.ts` mirrors capability labels from `packages/core/manifest/caps.blood` and `.clot`/`MMET` constants, and `registry/shaders/*.json` mirrors built-in Signature Shader slugs from `packages/engine/gpu/shader_presets.blood`. Shared transfer types in `marrow` (`JeiTransfer*`, `apply_jei_recipe_transfer`) still carry `Jei` names; reuse or rename them for EBI rather than forking.

---

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT. Maintained independently by MarrowMC ([hello@marrowmc.com](mailto:hello@marrowmc.com)).
