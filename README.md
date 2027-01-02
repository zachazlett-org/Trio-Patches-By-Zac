# Trio Patches

Optional changes for [Trio](https://github.com/nightscout/Trio), the open-source automated insulin delivery app for iOS. Each `.patch` file adds one feature and is applied when the app is built.

## ⚠️ Warning: do your own testing

**These are unofficial, personal modifications. They are not made, reviewed or supported by the Trio team.**

Trio delivers insulin, and most of these patches change how its alarms behave. An alarm that is silent, late or missed can lead to serious injury or death.

- **Use them at your own risk.** There is no warranty of any kind. You are responsible for reading, building and testing the code you run.
- **Test every alarm you rely on, on your own phone,** before you depend on it. Test with the phone locked, on silent, in every Focus you use, in your car, and with your own pump and sensor.
- **Test again** after every Trio update, iOS update or patch change.
- **Keep a backup.** Leave your sensor maker's own alarms on, or have another way to be alerted, at least until you have finished testing.
- **A successful build is not proof that a patch works.** It only shows that the code compiles.
- These patches are not medical advice. Talk to your care team about your alarm settings.

## Compatible versions

| Trio version | Status |
|---|---|
| **1.1.0** (`main`, commit `3491b2b`) | Written for this version. All nine patches apply and build together. |
| **1.1.0.21** (`dev`, commit `fec2b96`) | All except `treatments_glucose.patch` apply together. Not built or tested. |
| **1.1.0.32** (`dev`, commit `cae0c29`) | All except `carplay_alarms.patch` and `treatments_glucose.patch` apply together. Not built or tested. |
| Any other version | Not checked. A patch may fail to apply, or apply and behave differently. |

Checked on January 1, 2027. Trio 1.1.0 needs iOS 17.6 or later.

### What has been tested

By one user, on their own iPhone. That is not proof that it works on yours.

| Feature | Status |
|---|---|
| Home Screen pod timer | Tested |
| Return Home after 5 minutes | Tested |
| Alarm test buttons, with sound and with Vibrate Only | Tested |
| Alarm sound through the car with CarPlay | Tested in a car |
| Silence After Dismissing (adjustable time) and Vibrate While Silenced | Tested |
| Vibrating alarms in the Live Activity on the Lock Screen | Tested |
| Vibrate Only alarms with CarPlay connected: the alarm shows on the car's screen and plays its sound | Tested with CarPlay |
| Silence Everything: required Sleep Focus setup, turning alarms back on from the red bell, and Sleep Focus ending it | Tested |
| Silence Everything: Urgent Low vibrating, and alarms sounding again when it ends | **Not tested.** Don't rely on it until you have tested it. |
| Vibrate While Snoozed | Tested |
| Current glucose on the Treatments screen | **Not tested.** |
| Stopping a vibrating alarm with an AirPods swipe or press | **Not tested.** |
| Alarms on Apple Watch | **Not tested.** Don't rely on it until you have tested it on your own watch. |

The automated tests included in seven of the patches have not been run.

## The patches

| File | What it does |
|---|---|
| [`home_screen_pod_timer.patch`](#home-screen-pod-timer) | Shows the grace period left on an expired pod |
| [`return_home_after_5_min.patch`](#return-home-after-5-minutes) | Reopens Trio on the Home Screen after 5 minutes away |
| [`alarm_test_buttons.patch`](#alarm-test-buttons) | Adds test buttons to each glucose alarm |
| [`carplay_alarms.patch`](#carplay-alarms) | Plays alarms through the car when CarPlay is connected |
| [`vibration_alarms.patch`](#vibration-alarms) | Adds a Vibrate Only option to alarms |
| [`silence_duration.patch`](#silence-duration) | Lets you choose how long a dismissed alarm stays silent |
| [`snooze_vibration.patch`](#snooze-vibration) | Lets alarms vibrate during Snooze All Alarms |
| [`silence_everything.patch`](#silence-everything) | Silences every alarm for a set time, behind Face ID |
| [`treatments_glucose.patch`](#treatments-glucose) | Shows your current glucose at the top of the Treatments screen |

There is also an optional build file, [`build_trio.yml`](#restart-the-build-when-github-has-no-mac), which restarts the build by itself when GitHub has no Mac free. It isn't a patch and is installed differently.

---

### Home Screen pod timer

`home_screen_pod_timer.patch`

**Function**
- After a pod expires, the Home Screen shows "Grace" and the time left instead of "Replace pod". "Replace pod" appears once the grace period is over.
- The timer text is colored: green normally, orange in the last 8 hours before expiration, and red once expired.
- VoiceOver reads the grace period aloud.

**Purpose:** An expired pod can keep delivering insulin for a limited time. "Replace pod" doesn't tell you whether you have seven hours or ten minutes.

**Design theory**
- The colors match Trio's Dexcom sensor countdown, so both timers read the same way.
- It only changes the display. Pump control, expiration and pump alarms are untouched.
- The 8-hour grace period is a fixed number that matches Omnipod and Medtrum. It isn't read from the pump, so don't rely on it for a pump with a different limit.

---

### Return Home after 5 minutes

`return_home_after_5_min.patch`

**Function:** If Trio has been in the background for 5 minutes or more, it reopens on the Home Screen. Pages, pop-ups and tabs left open are closed.

**Purpose:** Opening Trio should show your current glucose and loop status, not a settings page you left open hours ago.

**Design theory**
- It acts only when you reopen the app, and never while you are using it.
- Closing a page this way is the same as cancelling it. Nothing is saved, sent or delivered, so anything you hadn't saved is lost.
- Pump, sensor and service screens are never closed, because you could be in the middle of a pod change or sensor pairing.
- A page just opened by a shortcut stays open.

---

### Alarm test buttons

`alarm_test_buttons.patch`

**Function**
- Each glucose alarm's page gets **Test Now** and **Test in 10 Seconds**. The delay gives you time to lock the phone.
- A pop-up first reminds you to test with every Focus you use, and has Start and Cancel buttons.
- The page also warns you if the real alarm wouldn't sound right now, for example because it is snoozed, turned off or outside its day or night window.

**Purpose:** To find out whether an alarm will reach you before you need it.

**Design theory**
- A test uses Trio's real alarm code, not a copy, so the sound, Focus override, notification and banner are the ones a real alarm uses.
- The title starts with "TEST" so nobody mistakes it for a real low or high.
- Dismissing a test never snoozes a real alarm, and a test can't start while a critical alarm is active.
- It is a self-contained module, so it can be added to another alarm page with one line.
- It tests how the alarm reaches you, not whether Trio detects a low or high correctly.

---

### CarPlay alarms

`carplay_alarms.patch`

**Function:** When CarPlay is connected, Trio also plays the alarm sound itself, so it comes through the car's speakers.

**Purpose:** While CarPlay is connected, iOS mutes notification sounds from apps that aren't CarPlay apps. Without this patch, an alarm can arrive silently while you drive.

**Design theory**
- It only adds sound. The normal notification, banner and system alarm are unchanged.
- It respects your choices: snoozed or muted alarms, and alarms with sound turned off, stay quiet.
- iOS can hide the CarPlay connection from an app in the background until that app plays audio. Trio plays up to a second of silence, then checks. Music and navigation keep playing.
- Critical alarms play before and after the iOS system alarm, because the system alarm can interrupt Trio's audio.
- Trio has to be running for this to work.

---

### Vibration alarms

`vibration_alarms.patch`

**Function**
- Adds a **Vibrate Only** switch to glucose alarms and device alarms.
- Urgent Low Glucose doesn't get the option.
- Turning it on shows a warning that you won't hear the alarm.
- A vibrating alarm still shows its name and details in a pop-up notification.
- It also shows in Trio's Live Activity on the Lock Screen, in the Dynamic Island and on Apple Watch, until you dismiss it or it no longer applies.
- It reaches Apple Watch as a notification even while you are using your phone.
- With Trio open on the watch, every alarm from the phone now shows there, including alarms with a sound.
- With AirPods connected, a stem **swipe** stops the vibration and dismisses a glucose alarm for its usual time. A stem **press** only stops the vibration.

**Purpose:** To be alerted discreetly in meetings, classes or theaters without turning an alarm off.

**Design theory**
- Urgent Low is left out on purpose, so it can't be made vibrate-only by accident.
- You always have to confirm the warning. Turning Vibrate Only off goes back to sound, never to a fully silent alarm.
- iOS vibrates for a notification only if it has a sound, so Trio uses a silent sound file. If that file can't be created, the default sound plays, because too loud is safer than unnoticed.
- For alarms set to override silence and Focus, Trio also vibrates the phone itself for about 10 seconds while it is running.
- While CarPlay is connected, a Vibrate Only alarm plays its sound instead. In testing, iOS blocked vibration there and didn't show the alarm on the car's screen, so it would have been missed. It plays the tone last chosen for that alarm and behaves like any alarm with a sound, so keep `carplay_alarms.patch` too. Alarms silenced with Vibrate While Silenced stay quiet in the car.
- With no sound, the alarm has to be easy to see. The Live Activity shows it in place of the glucose chart and keeps your current glucose in view.
- Live Activity alerts use a silent sound file too. If iOS ignores it, you may hear the default alert tone.
- iOS sends a notification to the watch only when the phone is locked or its screen is off. While you are using the phone, Trio sends vibrating alarms to its watch app directly. This needs the Trio watch app installed and works best with a Trio complication on the watch face. A copy that arrives more than 5 minutes late is dropped.
- Apple Watch doesn't support silent notification sounds for this, so it may chime unless it is in Silent Mode.
- A Focus can still hold these alerts back unless it allows Trio.
- Your iPhone's own vibration settings still apply. If haptics are off in iOS, you may feel nothing.
- iOS doesn't send AirPods gestures to an app in the background, so Trio looks for what they cause: a volume change (swipe), or other audio starting or stopping (press). iOS may not report these reliably.
- **With AirPods connected, any volume change counts as a swipe,** including the iPhone's volume buttons, from about 2 to 12 seconds after an alarm starts. Changing the volume then can dismiss a glucose alarm, such as Low Glucose.
- A press still plays or pauses your audio. A phone call can look like a press, so a press never dismisses an alarm.
- Pump and sensor alarms are never dismissed this way. Urgent Low vibrating during Silence Everything can't be stopped this way.
- The swipe needs AirPods Pro 2, AirPods Pro 3 or AirPods 5 with the Wireless Charging Case. It does nothing if the volume is already at its limit.

---

### Silence duration

`silence_duration.patch`

**Function**
- Adds **Silence After Dismissing** under Notifications. Trio normally silences a dismissed alarm for a fixed 15 minutes.
- **Urgent Low Glucose:** None, 5, 10 or 15 minutes.
- **All Other Alarms:** None, or 5 minutes to 2 hours.
- **Vibrate While Silenced**, one switch for each: the notification still arrives during the silence, but only vibrates.

**Purpose:** Fifteen minutes is too long for some situations and too short for others. A stubborn high may need an hour, while a low may need another alert in five minutes.

**Design theory**
- Until you change something, everything works as it does in the original app.
- Urgent Low has its own setting with a 15-minute maximum, so a longer choice for other alarms can't affect it.
- Vibrating reminders never extend the silence. When it ends, a glucose alarm sounds again at the next reading if you are still out of range.
- Critical device alarms are never silenced by this setting.
- Snooze All Alarms is separate and unchanged.

**Know before you use it**
- **Vibrate While Silenced needs `vibration_alarms.patch`.** Without it, the notification shows but doesn't vibrate.
- **The 15-minute limit covers dismissing an Urgent Low, not every snooze.** The 1, 3 and 6 hour buttons on a notification are part of the original app and can still snooze it for longer.
- A pump or sensor alarm that only vibrated during the silence may not sound afterward, because that depends on the device sending it again.

---

### Snooze vibration

`snooze_vibration.patch`

**Function**
- Adds a **Vibrate While Snoozed** switch to the Snooze Alerts page.
- With it on, alarms that Snooze All Alarms would have silenced still show and vibrate, without a sound.
- You can change the switch during a snooze. The snooze still ends at the same time.

**Purpose:** To quiet Trio in a meeting or a theater without missing an alarm completely.

**Design theory**
- It is off by default, and Snooze All Alarms then works as it does in the original app.
- Alarms that sound through the snooze still sound, such as critical pump alarms and Urgent Low with Override Silence & Focus on.
- Dismissing a vibrating alarm quiets it for the usual time. After that it vibrates again if it still applies.
- A glucose alarm that only vibrated sounds at the next reading after the snooze ends, if it still applies.

**Know before you use it**
- **It needs `vibration_alarms.patch`.** Without it, alarms show but don't vibrate.
- **With CarPlay connected, you won't feel or hear these alarms.** iOS blocks vibration there.
- An alarm with its sound turned off shows but doesn't vibrate.
- A pump or sensor alarm that only vibrated may not sound afterward, because that depends on the device sending it again.

---

### Silence Everything

`silence_everything.patch`

> ⚠️ **This is the most dangerous patch here.** While it is on, Trio won't sound any alarm, including a blocked or empty pump. If you silence Urgent Low too, nothing in Trio warns you of a severe low. Use it only while you check your glucose another way.

**Function**
- Adds a red **Silence Everything** button under Notifications, below Snooze All Alarms.
- Silences every Trio alarm for 15 minutes, 30 minutes, 1 hour, 2 hours or 3 hours. That includes the ones Snooze All Alarms lets through.
- Each time, it asks **"Silence Urgent Low Too?"** By default Urgent Low vibrates instead. It vibrates again every 15 minutes while the low lasts.
- Needs Face ID or Touch ID. The passcode isn't accepted.
- The bell on the Home Screen turns red and counts down. Tap it to turn alarms back on early, without Face ID. The Silence Everything page has the same button.
- Turning on Sleep Focus ends it. You can't use Silence Everything until you have set that up (see below).

**Purpose:** For the rare time when no alarm may sound at all, such as a funeral, an exam or a performance.

**Design theory**
- It is hard to turn on by accident and easy to turn off. The red bell asks before it turns alarms back on, so a stray tap doesn't sound an alarm.
- Sleep Focus has to be set up first, so a silence you forgot about doesn't last into the night.
- Alarms are held back, not thrown away. One that is still going on when the silence ends sounds then, even if iOS has suspended Trio.
- Silencing Urgent Low is chosen each time and never remembered.
- With CarPlay connected, Urgent Low plays its sound instead of vibrating, because iOS blocks vibration there. If you silenced it too, it stays silent in the car.
- It can't start while a meal reminder is set, because not eating after a bolus is dangerous.
- Snooze All Alarms is separate and unchanged.

**Set up Sleep Focus once**

iOS doesn't tell apps which Focus is on, so you have to connect them:

1. Open iPhone Settings, then Focus, then Sleep.
2. Tap Add Filter and choose Trio.
3. Turn on Keep Alarms On, then tap Add.
4. Turn Sleep on with the Silence Everything page open. When it says "Set up", turn Sleep off again.

Trio can't tell if you remove the filter later, so keep it there.

**Know before you use it**
- **Don't rely on Sleep Focus to end the silence until you have tested it.** iOS can skip Focus filters while an app is closed. Trio checks again whenever it holds an alarm back, but check the bell before you go to sleep.
- A vibration is easy to miss, especially if the phone isn't on you.
- It can't silence your sensor maker's app, a pump or pod that beeps, or alarms the Trio watch app raises itself.
- The alarm test buttons don't work during the silence.

---

### Treatments glucose

`treatments_glucose.patch`

**Function**
- Shows your current glucose at the top of the Treatments screen, next to insulin on board, carbs on board and the forecast.
- Colors it like the dots in the chart below: green in range, purple when high, red when low.
- Shows `--` once the latest reading is 12 minutes old.

**Purpose:** To see your glucose while you enter carbs or a bolus, without going back to the Home Screen.

**Design theory**
- It only changes what is shown. The bolus calculation is the same.
- An old reading is hidden, as on the Home Screen, so you don't dose from it by mistake.
- It has no unit, because the forecast beside it shows one and space is tight. The badges sit closer together and shrink if they don't fit.

**Know before you use it**
- It works with Trio 1.1.0 only. The `dev` version has changed this row.

## Files changed by each patch

**New** means the patch adds the file. All other files are part of Trio, and the patch edits them. Several patches edit the same file, but in different places, so they still work in any combination.

### `home_screen_pod_timer.patch`

1 file, 0 new

- `Trio/Sources/Modules/Home/View/Header/PumpView.swift`

### `return_home_after_5_min.patch`

3 files, 2 new

- `Trio/Sources/Modules/Home/View/HomeRootView+ReturnHome.swift` (**New**)
- `Trio/Sources/Modules/Home/View/HomeRootView.swift`
- `TrioTests/ReturnHomeTests.swift` (**New**)

### `alarm_test_buttons.patch`

6 files, 3 new

- `Trio/Sources/Modules/AlarmTest/AlarmTester.swift` (**New**)
- `Trio/Sources/Modules/AlarmTest/View/AlarmTestSection.swift` (**New**)
- `Trio/Sources/Modules/GlucoseAlerts/View/GlucoseAlertEditorView.swift`
- `Trio/Sources/Services/Alerts/AlertColdStartReplay.swift`
- `Trio/Sources/Services/Alerts/GlucoseAlertCoordinator.swift`
- `TrioTests/AlarmTesterTests.swift` (**New**)

### `carplay_alarms.patch`

4 files, 2 new

- `Trio/Sources/Services/Alerts/CarAlarmAudio.swift` (**New**)
- `Trio/Sources/Services/Alerts/CriticalAlertAlarmScheduler.swift`
- `Trio/Sources/Services/Alerts/TrioAlertManager.swift`
- `TrioTests/CarAlarmAudioTests.swift` (**New**)

### `vibration_alarms.patch`

23 files, 5 new

- `LiveActivity/Views/LiveActivityAlarmView.swift` (**New**)
- `LiveActivity/Views/LiveActivityView.swift`
- `Trio Watch App Extension/Alarms/WatchAlarms.swift`
- `Trio Watch App Extension/Alarms/WatchNotificationHandler.swift`
- `Trio Watch App Extension/State/WatchState.swift`
- `Trio/Resources/Sounds/vibrate_only_silence.caf` (**New**)
- `Trio/Sources/Application/TrioApp.swift`
- `Trio/Sources/Models/GlucoseAlerts/DeviceAlertSeverityConfig.swift`
- `Trio/Sources/Models/GlucoseAlerts/GlucoseAlert.swift`
- `Trio/Sources/Models/WatchMessageKeys.swift`
- `Trio/Sources/Modules/DeviceAlarms/View/DeviceAlarmEditorView.swift`
- `Trio/Sources/Modules/DeviceAlarms/View/DeviceAlarmsRootView.swift`
- `Trio/Sources/Modules/GlucoseAlerts/View/Components/AlarmAudioSection.swift`
- `Trio/Sources/Modules/GlucoseAlerts/View/GlucoseAlertEditorView.swift`
- `Trio/Sources/Modules/GlucoseAlerts/View/GlucoseAlertsRootView.swift`
- `Trio/Sources/Services/Alerts/AlarmVibration.swift` (**New**)
- `Trio/Sources/Services/Alerts/GlucoseAlertCoordinator.swift`
- `Trio/Sources/Services/Alerts/TrioAlertManager.swift`
- `Trio/Sources/Services/Alerts/TrioUserNotificationAlertScheduler.swift`
- `Trio/Sources/Services/Alerts/WatchAlarmRelay.swift` (**New**)
- `Trio/Sources/Services/LiveActivity/LiveActivityAttributes.swift`
- `Trio/Sources/Services/LiveActivity/LiveActivityManager.swift`
- `TrioTests/AlarmVibrationTests.swift` (**New**)

### `silence_duration.patch`

11 files, 3 new

- `Trio/Sources/Modules/AlarmSilence/AlarmSilenceView.swift` (**New**)
- `Trio/Sources/Modules/Settings/SettingItems.swift`
- `Trio/Sources/Modules/Settings/View/Subviews/NotificationsView.swift`
- `Trio/Sources/Router/Screen.swift`
- `Trio/Sources/Services/Alerts/AlarmSilence.swift` (**New**)
- `Trio/Sources/Services/Alerts/AlertColdStartReplay.swift`
- `Trio/Sources/Services/Alerts/GlucoseAlertCoordinator.swift`
- `Trio/Sources/Services/Alerts/TrioAlertManager.swift`
- `Trio/Sources/Services/Alerts/TrioModalAlertScheduler.swift`
- `Trio/Sources/Services/Alerts/TrioUserNotificationAlertScheduler.swift`
- `TrioTests/AlarmSilenceTests.swift` (**New**)

### `snooze_vibration.patch`

6 files, 2 new

- `Trio/Sources/Services/Alerts/GlucoseAlertCoordinator.swift`
- `Trio/Sources/Services/Alerts/SnoozeVibration.swift` (**New**)
- `Trio/Sources/Services/Alerts/TrioAlertManager.swift`
- `Trio/Sources/Services/Alerts/TrioModalAlertScheduler.swift`
- `Trio/Sources/Views/SnoozeAlertsSheetView.swift`
- `TrioTests/SnoozeVibrationTests.swift` (**New**)

### `silence_everything.patch`

10 files, 5 new

- `Trio/Sources/Modules/Home/View/HomeRootView+MealPanel.swift`
- `Trio/Sources/Modules/Settings/View/Subviews/NotificationsView.swift`
- `Trio/Sources/Modules/TotalSilence/TotalSilenceView.swift` (**New**)
- `Trio/Sources/Services/Alerts/KeepAlarmsOnFocusFilter.swift` (**New**)
- `Trio/Sources/Services/Alerts/TotalSilence.swift` (**New**)
- `Trio/Sources/Services/Alerts/TrioAlertManager.swift`
- `Trio/Sources/Services/Alerts/TrioModalAlertScheduler.swift`
- `Trio/Sources/Services/Alerts/TrioUserNotificationAlertScheduler.swift`
- `Trio/Sources/Services/Alerts/UrgentLowVibration.swift` (**New**)
- `TrioTests/TotalSilenceTests.swift` (**New**)

### `treatments_glucose.patch`

1 file, 0 new

- `Trio/Sources/Modules/Treatments/View/ForecastChart.swift`

### Files edited by more than one patch

Check these first if a Trio update causes a conflict.

| File | Patches |
|---|---|
| `Trio/Sources/Modules/GlucoseAlerts/View/GlucoseAlertEditorView.swift` | `alarm_test_buttons`, `vibration_alarms` |
| `Trio/Sources/Modules/Settings/View/Subviews/NotificationsView.swift` | `silence_duration`, `silence_everything` |
| `Trio/Sources/Services/Alerts/AlertColdStartReplay.swift` | `alarm_test_buttons`, `silence_duration` |
| `Trio/Sources/Services/Alerts/GlucoseAlertCoordinator.swift` | `alarm_test_buttons`, `vibration_alarms`, `silence_duration`, `snooze_vibration` |
| `Trio/Sources/Services/Alerts/TrioAlertManager.swift` | `carplay_alarms`, `vibration_alarms`, `silence_duration`, `snooze_vibration`, `silence_everything` |
| `Trio/Sources/Services/Alerts/TrioModalAlertScheduler.swift` | `silence_duration`, `snooze_vibration`, `silence_everything` |
| `Trio/Sources/Services/Alerts/TrioUserNotificationAlertScheduler.swift` | `vibration_alarms`, `silence_duration`, `silence_everything` |

## How to use the patches

1. Put the `.patch` files you want in the `patches` folder of your Trio fork.
2. Build Trio as usual. The build applies every patch in the folder.
3. Test your alarms before relying on the new build.

To remove a feature, delete its patch file and build again.

The patches don't depend on each other to apply, so you can use any combination. Vibrate While Silenced and Vibrate While Snoozed also need `vibration_alarms.patch`, or you won't feel them.

If a patch doesn't fit your version of Trio, the build stops. In [zachazlett-org/Trio](https://github.com/zachazlett-org/Trio), the build log names the patch. Remove or update that patch. Don't force it to apply.

## Restart the build when GitHub has no Mac

[`build_trio.yml`](build_trio.yml)

GitHub sometimes has no Mac free, and the build fails after waiting 15 minutes. This file replaces Trio's own build file and starts the build again by itself when that happens. It is optional, and the patches work without it.

**Function**
- Starts a new build about a minute after a build fails because it couldn't get a Mac.
- Gives up after 40 retries, about 11 hours if every wait is 15 minutes. To change that, edit the number after `MAX_RETRIES`.
- Doesn't retry any other failure, such as an error in the code or a certificate problem. Those need fixing first.
- Shows the retry number in the build's name, for example "Build Trio (main) retry 3".

**Install it**
1. In your Trio fork on GitHub, open `.github/workflows/build_trio.yml`.
2. Replace everything in it with the contents of the `build_trio.yml` here, and commit.
3. Start **4. Build Trio** as usual. Leave the retry number at 0.

**Good to know**
- It is Trio 1.1.0's build file with only the retry added. Don't use it with another version, because Trio's own build file may have changed.
- If you have edited your build file, copy the retry parts over instead, or you will lose your edits. They are the `retry` input at the top, the `run-name` line, the `retry_missing_runner` job and the two changed lines in the `missing_runner` job.
- To stop the retries, cancel the build that is waiting. If GitHub starts another one anyway, cancel that too.
- Retries work only for builds you start by hand on GitHub, not on Codemagic.
- It is not a patch, so putting it in the `patches` folder does nothing.
- The retry has been used for real builds in [zachazlett-org/Trio](https://github.com/zachazlett-org/Trio), whose build file also has changes for its patches. This version, without those changes, has not been run.
