# Allergy Care

Smart wearable (HarmonyOS watch) app for daily allergy management on one scrollable page with four sections: pollen risk (Low, Mid, High buttons; High publishes a local notification, other levels cancel it), a 30-minute medication timer backed by a system reminder, a symptom intensity slider, and a guided breathing exercise (inhale, hold, exhale in 4-second steps with a pulsing circle and preset haptics). Pollen level and symptom score persist in Preferences. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page; MVVM with an `@Observed` view model passed to child components as `@ObjectLink` |
| SDK | Compatible HarmonyOS 5.0.0(12), target 6.0.1(21) (`build-profile.json5`) |
| Kits | ArkUI, Ability Kit, ArkData (`preferences`), Background Tasks Kit (`reminderAgentManager`), Notification Kit, Sensor Service Kit (`vibrator`), Basic Services Kit |
| Permissions | `ohos.permission.VIBRATE`, `ohos.permission.PUBLISH_AGENT_REMINDER` |
| Bundle name | `com.hmosdemos.wearable.allergy_care` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `AllergyHealthPage` (`List` of sections) and the `PollenSection`, `MedicationSection`, `SymptomSection`, `BreathingSection` components; `triggerHaptic` calls `vibrator.startVibration` with preset effects `watch_soft_heavy` / `watch_soft_light` |
| `entry/src/main/ets/viewmodel/AllergyViewModel.ets` | State and timers: pollen, symptom level, medication countdown, breathing cycle and pulse |
| `entry/src/main/ets/services/StorageService.ets` | Singleton over Preferences file `allergy_prefs` (keys `pollen_level`, `symptom_level`) |
| `entry/src/main/ets/services/ReminderService.ets` | Publishes and cancels a `REMINDER_TYPE_TIMER` reminder (notification id 100) |
| `entry/src/main/ets/services/NotificationService.ets` | Publishes and cancels the high pollen alert (notification id 1) |
| `entry/src/main/resources/base/element/` | Strings and colors referenced with `$r` |

## How the timers work

- The medication countdown in the view model is UI only (`setInterval`, 1 s); the real alert is the system reminder published at the same time, which fires even when the app is closed. Reset clears both.
- Breathing uses two intervals (4 s step, 1.5 s pulse); `stopBreathing()` and `stopMedication()` run in `aboutToDisappear`. Clear any new timer there too.
- Notification text is hard-coded in English in the services, not in string resources.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch; reminders, notifications and haptics need a real device. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Persist user state through `StorageService`, not `AppStorage`.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
