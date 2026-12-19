# QUIET CLOCK — Editorial Android Widget

A native Kotlin Android clock widget built with `RemoteViews`. The current composition follows the supplied square editorial reference: date and BLE temperature masthead, clock and observance panels on the left, daily line on the right, and a dotted month timeline at the bottom.

## Build

The project uses Android Gradle Plugin 8.5.2, Gradle 8.7 and JDK 17. The GitHub Actions workflow builds a debug APK:

1. Extract this archive.
2. Upload the **contents** of the `SparshClockWidget` folder to the root of your GitHub repository (not the enclosing folder).
3. Open **Actions → Build APK → Run workflow**.
4. Download the `quiet-clock-apk` artifact from the completed run. The APK is `app-debug.apk`.

You can also open the project in Android Studio and run `assembleDebug`.

## Widget

Add Quiet Clock from the Android widget picker and resize it to a square area of approximately 4×4 home-screen cells. The layout scales with the available dimensions. The widget is intentionally designed around the supplied square reference rather than a generic rectangular clock.

The time is a native `TextClock`, so Android updates it without a per-minute alarm. Date, occasion, daily line and month progress are refreshed at date/time changes and around midnight.

## Bluetooth temperature

The displayed temperature comes only from a connected, saved BLE sensor. No phone battery or weather estimate is substituted.

Supported GATT profiles:
- Environmental Sensing service `0x181A`, Temperature characteristic `0x2A6E`.
- Health Thermometer service `0x1809`, Temperature Measurement characteristic `0x2A1C`.
- Xiaomi LYWSD03MMC stock firmware data characteristic.

The app checks service and characteristic compatibility after connecting. Devices that only advertise temperature and do not expose a compatible GATT characteristic may not work with this reader. The sensor screen supports scanning, selecting, connecting, disconnecting and forgetting a saved device.

Android 12+ requires Bluetooth Scan and Connect permissions. Android 11 and earlier use the legacy Bluetooth and location permission model.

## Daily content

- Observances are sourced from the offline calendar in `Occasions.kt`. Fixed dates and computed dates work beyond the lunar-festival table; movable dates are currently listed for 2026–2027.
- Daily lines are selected from the bundled offline `MarginLibrary.kt`. Entries distinguish sourced quotations, paraphrases, retellings and original reflections. No line is presented as a direct quotation unless the entry is marked as one.
- Monthly progress shows the current day against the number of days in the month. Completed days are highlighted in the dotted timeline.

## Important limitations

- This is a single square reference-matched widget layout, not yet a separate compact 2×2 / wide 4×2 / large 4×3 layout selector.
- BLE refresh is periodic and best-effort under Android background execution limits. Battery optimization or OEM task management can delay refreshes.
- A debug APK is not a signed Play Store release.
