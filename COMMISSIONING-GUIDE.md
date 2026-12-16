# Initializing a fixture's NFC tag

Do this once per fixture, after its firmware has been updated (see the [README](README.md)). It sets up the fixture's NFC tag so the UNRIVAL app can read, configure and track it.

The screenshots are from Android, app version 2.1.95. iPhone works the same way.

## Before you start

- A phone with NFC and the UNRIVAL app.
- Fixture firmware that supports NFC. See the tables in the [README](README.md).
- The fixture **powered off**. Steps 1 to 4 run with the power off. Only Step 5 needs it on.
- The fixture's serial number label within reach. The app asks for it before the first step.
- One fixture at a time. Keep other fixtures out of NFC range.

## 1. Scan the fixture

1. On the **Home** tab, tap **Scan a Fixture**.
2. A **Ready to Scan** sheet opens. Hold the back of the phone flat on the fixture's NFC tag until the sheet closes by itself.
3. A new tag shows **Invalid Tag**. Tap **Initialize Tag**. Only fixtures listed in **Explore Fixtures** can be initialized. **Supported fixtures and firmware** opens the list of fixtures and the firmware each one needs.

<img src="Assets/commissioning-guide/home.png" alt="Home screen with Scan a Fixture" width="240"> <img src="Assets/commissioning-guide/ready.png" alt="Ready to Scan sheet" width="240">

<img src="Assets/commissioning-guide/invalid.png" alt="Invalid Tag screen with Try Again and Initialize Tag" width="400">

If the fixture's settings open instead, the tag is already initialized and you're done. Don't initialize it again.

If **Ready to Scan** never finds the tag, or Step 1 keeps failing later on, reset the tag with [Danger Zone](#danger-zone-resetting-a-tag) first.

## 2. Open the setup wizard and enter the serial number

1. After tapping **Initialize Tag**, hold the phone on the tag again. **Let's Setup Your Tag** opens.
2. Tap the blue **Step 1: Prepare Tag**. **Before You Start** asks you to turn the fixture off. Turn it off and tap **Continue**.
3. On **Barcode Entry**, tap **Scan with Camera** and center the label's barcode, or tap **Manual Entry**, type the serial number and tap **Confirm**.
4. Step 1 starts right away. Hold the phone still on the tag until **Step 1** turns green.

<img src="Assets/commissioning-guide/wizard-new.png" alt="Let's Setup Your Tag with Step 1 highlighted" width="240"> <img src="Assets/commissioning-guide/before.png" alt="Before You Start: turn the fixture off" width="400">

<img src="Assets/commissioning-guide/barcode.png" alt="Barcode Entry with Scan with Camera and Manual Entry" width="240"> <img src="Assets/commissioning-guide/manual.png" alt="Manual Entry of the serial number" width="240">

> [!TIP]
> Every step opens the **Ready to Scan** sheet. Hold the phone flat on the tag and keep it still until the sheet closes and the step turns green. If you move the phone too early, tap the same step again.

## 3. Run Steps 2 to 5

1. Tap the next blue step and hold the phone on the tag until it turns green. Do **Step 2: Create Tag**, **Step 3: Initialize Tag** and **Step 4: Save Serial Number** this way, with the fixture off.
2. Before Step 5, **power the fixture on** and let it finish booting.
3. Tap **Step 5: Set Time**, tap **Continue**, and hold the phone on the tag.
4. When all five steps are green, tap **×** to close the wizard.

<img src="Assets/commissioning-guide/step1-done.png" alt="Step 1 done, Step 2 next" width="240"> <img src="Assets/commissioning-guide/step4-done.png" alt="Steps 1 to 4 done, Step 5 next" width="240"> <img src="Assets/commissioning-guide/done.png" alt="All five steps done" width="240">

<img src="Assets/commissioning-guide/step5.png" alt="Step 5: Set Time, the fixture should be powered on" width="400">

## 4. Check the result

Tap **Scan a Fixture** again and hold the phone on the tag. The fixture's settings open instead of **Invalid Tag**. The fixture is ready to use with the app.

## If something goes wrong

| Problem | What to do |
| --- | --- |
| A step doesn't turn green | The phone lost the tag during the write. Hold the phone flat and still on the tag and tap the same step again. Every step can be repeated. |
| Ready to Scan stays open | The phone hasn't found the tag. Move it slowly over the tag area and pause. The NFC antenna is near the top edge on iPhone and near the top or center of the back on most Android phones. |
| The wizard opens with steps already ticked | The tag was partly set up earlier. Carry on from the blue step. The app asks for the serial number again first. |
| You closed the wizard before all five steps were green | Tap **Scan a Fixture**, then **Initialize Tag**. The finished steps come back ticked. |
| The camera doesn't open | The barcode scanner needs camera permission. Allow it in the phone's settings, or use **Manual Entry**. |
| Step 5 fails | Make sure the fixture is powered on and fully booted, then try again. |
| A yellow firmware note appears | The fixture needs NFC firmware. Update it using the [README](README.md) tables. |
| Step 1 keeps failing, or Ready to Scan never finds the tag | The tag isn't in the CHAUVET format or its data is corrupted. Reset it with [Danger Zone](#danger-zone-resetting-a-tag), then start again from Scan a Fixture. |

## Danger Zone: resetting a tag

Use this when a tag can't be initialized: a scan never reads it, or Step 1 keeps failing. That means the tag isn't in the CHAUVET format or its data is corrupted. Danger Zone wipes the tag so you can initialize it from Step 1. It's available to everyone, with no Developer Mode or passcode needed.

1. Go to **More** > **Settings**, scroll to the bottom and tap **Danger Zone**.
2. Tap **Continue** on the warning.
3. Tap **Deprepare Tag**, then **Continue**. Hold the phone on the tag until it finishes. The **Log** box shows the result.
4. Tap **Clear Tag**, then **Clear**. Hold the phone on the tag until it finishes.
5. Go back to **Home**, tap **Scan a Fixture**, then **Initialize Tag**, and run the five steps again.

<img src="Assets/commissioning-guide/settings.png" alt="Settings, Danger Zone at the bottom" width="360"> <img src="Assets/commissioning-guide/dz-warn.png" alt="Danger Zone warning" width="360"> <img src="Assets/commissioning-guide/dz-tools.png" alt="Danger Zone tools: Deprepare Tag and Clear Tag" width="360">

<img src="Assets/commissioning-guide/dz-deprep.png" alt="Deprepare Tag confirmation" width="360"> <img src="Assets/commissioning-guide/dz-clear.png" alt="Clear Tag confirmation" width="360">

> [!WARNING]
> Danger Zone erases everything on the tag. Only use it on a tag that can't be initialized normally.
