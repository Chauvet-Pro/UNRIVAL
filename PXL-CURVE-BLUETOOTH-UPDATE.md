# Updating the COLORado PXL Curve 1 and Curve 5

You need the fixture, your phone with the UNRIVAL app, and the fixture firmware from the [table in the README](README.md#user-content-fixtures-that-need-firmware-updates-and-bluetooth-module-firmware).

**1. Update the fixture firmware**

Install the firmware from the README table, following the procedure in the fixture's user manual.

**2. Download the Bluetooth module firmware to your phone**

1. In the app, go to **More** > **Help** > **NFC Compatibility Help** and pick your fixture.

<img src="Assets/pxl-curve-guide/nfc-help.png" alt="NFC Compatibility Help screen listing COLORado PXL Curve 1 and Curve 5" width="300">

2. Tap **Start Bluetooth Hardware Upgrade**.

<img src="Assets/pxl-curve-guide/curve-start.png" alt="Curve 1 wizard: update to firmware V1.00.011, then Start Bluetooth Hardware Upgrade" width="300">

3. Tap **Download File to Phone** and save the file. If you already saved it for another fixture, tap **Skip (Already Downloaded)**.

<img src="Assets/pxl-curve-guide/download.png" alt="Step 1: Download Firmware File screen" width="300">

**3. Connect your phone to the fixture's WiFi hotspot**

1. Power on only **one** fixture. With several on, the app can't tell which one it is upgrading.
2. On the fixture, open the **Service** menu and select **Activate Hotspot**.
3. In the app, tap **Connect to HF-LPT270**, or join the **HF-LPT270** network in your phone's WiFi settings and tap **Check WiFi Connection**.

<img src="Assets/pxl-curve-guide/wifi.png" alt="Step 2: Check WiFi Connection screen" width="300">

**4. Upload the Bluetooth module firmware**

The app opens the module's upgrade page. Choose the file you saved in step 2 and upload it. Keep the app open and stay near the fixture until the upload finishes, then tap **I've Finished Uploading — Verify**.

**5. Restart the fixture and check the result**

1. Wait 30 seconds, then power the fixture off.
2. Power it on and let it finish resetting.
3. Wait 30 seconds, power it off, then power it on and let it reset again.
4. On the fixture display, press and hold **MENU**, enter passcode **1414**, and check that **BLE Filename Info** reads `NW20388_LPT270_XINGDI_V1.0.8_20260722`.

If it reads anything else, the upgrade failed. Tap **Restart Upgrade** in the app and go through steps 2 to 5 again.

**6. Initialize the tag**

In the app, use **Scan a Fixture** to scan the tag. You will see **Invalid Tag**. Tap **Initialize Tag** and follow the [tag setup guide](COMMISSIONING-GUIDE.md).
