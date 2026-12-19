# How To Build 3D Material Lighting

HarmonyOS smart watch codelab that turns a procedural 3D watch dial (disc, bezel ring, 12 markers, two hands, flattened glass dome) into a small material and lighting studio. The home screen shows the dial in `Component3D` with a one-finger orbit and three buttons: Material (presets steel, ceramic, lume; roughness, metallic, emissive sliders; cull mode; glass blend), Light (directional or spot, intensity, color) and Texture (checker texture on/off, nearest or linear filter, repeat, mirror or clamp wrap). An HDR label shows whether the display reports an HDR format; on HDR displays emissive output is boosted. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with three `NavDestination` pages |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | ArkGraphics 3D (`Scene`, `SceneResourceFactory`, metallic-roughness materials, lights, `Sampler`, custom and cube/sphere geometry), ArkGraphics 2D (`hdrCapability`), ArkUI (`Component3D`, `display`) |
| Permissions | None |
| Assets | `entry/src/main/resources/rawfile/textures/checker.png` |
| Tested on | Huawei Watch 5, DevEco Studio simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Checks `SystemCapability.ArkUi.Graphics3D`, inits the scene, `Component3D` preview, pan orbit, nav buttons, route map |
| `entry/src/main/ets/pages/MaterialPage.ets`, `LightingPage.ets`, `TexturePage.ets` | Option chips and sliders that call `SceneManager` setters |
| `entry/src/main/ets/services/SceneManager.ets` | Singleton: `Scene.load()`, environment, camera orbit, lights, materials, dial assembly, sampler and all setters; holds the current `materialState`, `lightState`, `textureState` |
| `entry/src/main/ets/services/DialGeometry.ets` | Custom geometry for the dial disc and bezel ring (positions, normals, UVs) |
| `entry/src/main/ets/services/DisplayService.ets` | `queryHdrSupport()` from `display.getDefaultDisplaySync().hdrFormats` |
| `entry/src/main/ets/constants/StudioConstants.ets` | Dimensions, camera and light values, `HDR_EMISSIVE_BOOST`, option lists |
| `entry/src/main/ets/utils/RotationUtils.ets`, `ColorUtils.ets` | Quaternion and orbit math; `ResourceColor` to scene color |
| `entry/src/main/ets/components/` | `OptionChipRow`, `ParamSlider` |

## How the scene works

- The scene is built once by `SceneManager.getInstance().init()` and shared by all pages; sub-pages only call setters, so the state survives navigation.
- Roughness and metallic live in `material.factor.y` and `.z` of the dial's `MetallicRoughnessMaterial`; setters copy the other components.
- One mesh per shape; markers share `markerMesh` and every part uses `materialOverride` (dial, trim, glass).
- The spot light is created disabled and only kept if the runtime returns `LightType.SPOT`; switching light type toggles `enabled`.
- `Component3D` needs a device or simulator image with 3D scene support; without `SystemCapability.ArkUi.Graphics3D` the page shows an error text instead.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
