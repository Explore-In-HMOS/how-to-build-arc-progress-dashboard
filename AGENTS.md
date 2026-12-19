# How To Build Arc Progress Dashboard

Smart wearable (HarmonyOS watch) codelab: a compact readiness dashboard on one page with two tabs. Dash shows a ring `Progress` with the score, whose label color is changed at run time through an `AttributeUpdater` (green at 80 and above, amber below), metric cards and a Bench button that creates and shows a `TYPE_DIALOG` window with `window.createWindow`. Inspect lists the last tab, the last observed tap (`UIObserver.on('didClick')`), the latest layout/draw event of the card (`UIInspector.createComponentObserver('arc_dashboard_card')`) and whether the bench window is open. Switching to Dash adds 3 to the score. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | Target HarmonyOS 6.0.0(20), compatible 5.1.0(18) (`build-profile.json5`) |
| Kits | ArkUI (`AttributeUpdater`, `UIInspector`, `UIObserver`, `window`) |
| Permissions | `ohos.permission.INTERNET` (declared; the app makes no network calls) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `ScoreLabelUpdater`, observers in `aboutToAppear`, `openBenchWindow()`, tab header, Dash and Inspect builders |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Template ability, loads `pages/Index` |

## Notes for changes

- The component observer is bound to the id `arc_dashboard_card`; keep `.id(...)` and `createComponentObserver(...)` in step.
- The observers registered in `aboutToAppear` are never turned off, and the bench window is created without content (`setUIContent` is not called) and never destroyed; `benchWindowOpened` blocks a second open. Add cleanup if you extend either.
- `AttributeUpdater.attribute` is only set after the `Text` it is bound to through `.attributeModifier(...)` is built.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
