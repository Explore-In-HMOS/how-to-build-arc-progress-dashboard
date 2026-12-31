> **Note:** To access all shared projects, get information about environment setup, and view other guides, please visit [Explore-In-HMOS Index](https://github.com/Explore-In-HMOS/hmos-index).
>
> **Catalog:** See this project with related samples on the [catalog website](https://explore-in-hmos.github.io/projects/how-to-build-arc-progress-dashboard/), or [browse all samples](https://explore-in-hmos.github.io/). New here? Read the [introduction article](https://medium.com/huawei-developers/600-open-source-samples-for-building-harmonyos-apps-24bbb370caf6).

# How To Build Arc Progress Dashboard

This HarmonyOS wearable sample demonstrates a compact Arc Progress Dashboard built with ArkTS and ArkUI. The app combines a circular score surface, compact metric cards, an inspect panel, component observation, attribute updates, and a lightweight bench window in one believable watch-sized workflow.

# Preview

<div>
  <img src="screenshots/1.png" width="24%" />
  <img src="screenshots/2.png" width="24%" />
  <img src="screenshots/3.png" width="24%" />
</div>

# Use Cases

- Display an arc-style activity or readiness score on a round wearable screen
- Observe component layout and draw completion from the UI layer
- Track compact inspection state on-device without leaving the main flow
- Open a small bench dialog window for extra UI verification
- Validate a round-screen layout using scroll-safe content areas

# Technology

## Stack

- **Languages**: ArkTS, ArkUI
- **Frameworks**: HarmonyOS Stage Model
- **Tools**: DevEco Studio, Hvigor
- **Libraries**:
	- `@kit.ArkUI`
	- `@ohos.app.ability.UIAbility`
	- `@ohos.window`

## Required Permissions

- ohos. permission. SYSTEM_FLOAT_WINDOW

# Directory Structure

```
entry/
|   src/
|       main/
│   module.json5
│
├───ets
│   ├───entryability
│   │       EntryAbility.ets
│   │
│   ├───entrybackupability
│   │       EntryBackupAbility.ets
│   │
│   └───pages
│           Index.ets

```

# Constraints and Restrictions

## Supported Device

- Huawei Watch 5
- HarmonyOS smart wearables
- Round-screen wearable layouts are the primary target

# License
**How to Build Arc Progress Dashboard** is distributed under the terms of the MIT License. See the [LICENSE](LICENSE) for more information