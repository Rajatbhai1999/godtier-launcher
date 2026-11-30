# God-Tier Launcher

A fast, good-looking Android home screen (launcher) with pages, folders, gestures, an easy mode for all ages, and a calm "good vibes" side.
Built with Kotlin and Jetpack Compose. Works on Android 10 or newer (minSdk 29, targets Android 16 / API 36).

## Two editions
Pick one in Android Studio under Build Variants, or download both from the cloud build.

| | Play edition | Pro edition |
|---|---|---|
| Package name | com.example.godtierlauncher | com.example.godtierlauncher.pro |
| Everything on the home screen, folders, easy mode, kids mode, vibes, themes, widgets, gestures, search | Yes | Yes |
| Lock screen, recent apps and system notifications by gesture (Accessibility) | No | Yes |
| Dynamic island and pull-down panel over other apps | No | Yes |
| Custom lock layer (experimental) | No | Yes |
| Hides notifications from ghost apps | No | Yes |

Both can be installed at the same time. Use **Pro** for your own phone, **Play** if you plan to publish.

## Get the APK without Android Studio (GitHub cloud build)
You only need a web browser and a free GitHub account.
1. Create a new private repository on github.com.
2. Upload **GodTierLauncher-AndroidStudio-project.zip** to the repository (Add file > Upload files). Do not unzip it. Commit.
3. Add the build file: Add file > Create new file, name it exactly `.github/workflows/build-apk.yml`, paste the contents of **build-apk.yml**, commit.
4. Open the **Actions** tab. The "Build APK" run starts by itself (or choose Run workflow). It takes about 6 minutes.
5. When the run is green, open it, scroll to **Artifacts**, and download **GodTierLauncher-APKs**. Unzip it.
6. Install `pro/release/app-pro-release.apk` (fastest, all features). The debug APKs are a fallback.
7. If a step shows a red cross, open it and copy the lines starting with `e:` (or "What went wrong") to get help.

To update the app later, upload a new zip with the same file name. The build starts again by itself.

## Build with Android Studio (optional)
1. Install the current stable Android Studio and open the GodTierLauncher folder. Wait for Gradle sync.
2. Build Variants > proRelease > Build > Build APK(s).
3. APK: `app/build/outputs/apk/pro/release/app-pro-release.apk`

Tools used: Android Gradle plugin 8.13, Gradle 8.13, Kotlin 2.1.20, JDK 17.
**Always judge smoothness on a release build.** Debug builds of Compose apps feel slow on every phone.

## Install and first launch
1. Tap the APK. If asked, allow "Install unknown apps" for the app you opened it from.
2. If you see "App not installed", uninstall any older copy first, then install again.
3. Open the app. A setup checklist offers Allow buttons for: default home app, Accessibility (Pro), notification access, display over other apps (Pro), modify system settings. Everything is optional, and you can reopen it from Customize.
4. Press Home and choose God-Tier Launcher as your Home app, then tap Always.
5. OPPO / realme / OnePlus (ColorOS): also allow unrestricted background use and auto-launch in App info, and in Recents pull down on the launcher card and tap the lock icon. If Accessibility or Notification access switches itself off, turn it on again.

## Using it
**Home screen**
- Swipe sideways for pages (up to 5). The clock and widgets live on page 1.
- Tap **Customize** (top right) or long-press the clock area to change everything.
- The search bar finds apps (initials work, for example "ytm"), solves sums like `12*8+4` (tap the answer to copy it), and has a "Search the web" button. Choose the search engine in Customize, or hide the bar.
- A "Suggested now" row learns which apps you open at which time of day.

**Icons**
- Long-press an icon to pick it up and drag it. Other icons slide aside. Hold it at the left or right edge to move it to the next page (on the last page this makes a new page). Drag near the top or bottom to scroll.
- Long-press and let go without moving to open the icon's menu: add to dock (up to 4), favorite, hide as a ghost app, mark as distracting, add to folder, move to page, and the app's own shortcuts (shortcuts need God-Tier Launcher to be your default home app).
- Customize has "Sort icons: most used first" and "A to Z".
- Folders: icon menu > Add to folder. Tap a folder to open, rename or delete it. Long-press an app inside to take it out.

**Gestures in the clock area**
- Tap: hear the time, greeting and the day's message. Double-tap: lock screen (Pro). Long-press: Customize.
- Draw a swipe (up, down, left, right), a circle or a V. Customize > Gestures lets you choose the action for each, separately for home and lock screen. Defaults: up = recent apps (Pro), down = quick panel, circle = ghost apps, V = flashlight.
- **Draw-a-letter gestures:** Customize > Record a new gesture. Draw a shape, then choose an action or any installed app. Your gestures are checked before the built-in ones.

**Quick panel** (gesture action "Quick panel"): media, ring and alert volume, brightness, flashlight, and a notification list you can dismiss from (needs Notification access).

**Ghost apps:** hide an app from its menu. Draw a circle in the clock area to reveal hidden apps (asks for your phone PIN or fingerprint). They hide again when you leave the launcher.

**Focus mode:** mark apps as distracting, then start 25 or 50 minutes from Customize. Those apps disappear and their notifications are snoozed until it ends. "Mindful pause" adds a calm 3-second moment before opening a distracting app.

**Easy mode and kids mode**
- Easy mode: big icons, big names, only your favorites, big Phone / Family / Help buttons (they open the dialer, nothing is called until you press call). Set the numbers in Customize. The Help number follows your region by default.
- Kids mode: easy mode with Customize and long-press menus locked. The "Parents" button leaves it using your phone PIN or fingerprint. It locks the launcher only. Use Android screen pinning too for a fully locked phone.
- Text size: 100%, 125% or 150%.

**Good vibes:** a greeting, a new kind message every day and a mood check-in card; a guided Breathe circle; calm themes (Sunrise, Ocean, Forest, Lavender, Calm night); soft haptic taps.

**Look:** animated aurora background (colors follow the calm theme; turn it off to show your own wallpaper), thin gradient clock with the date, glass cards, bouncy icons. Icon shapes: squircle, circle, square, hexagon. Icon packs (Nova / ADW / Apex style) are supported.

**Widgets:** Customize > Add widget. They appear in a row under the clock on page 1.

**Backup:** Customize > Share settings backup, then Restore backup from clipboard on any phone.

**Languages:** English and Hindi (Settings > Apps > God-Tier Launcher > Language). Gesture and action names and a few pop-ups are still English.

**Accessibility and speed:** Reduce motion and High contrast in Customize. Reduce motion also turns on by itself on low-memory phones and when system animations are off. Low-memory phones get smaller icons. Big screens get more grid columns.

## Pro-only extras
- **Dynamic island:** a black pill that follows your camera cutout and shows the song that is playing (display-only). Needs notification access and "display over other apps".
- **Pull-down panel over any app:** a small handle under the status bar. Swipe down on it for the quick panel. Tap outside to close.
- **Custom lock layer (experimental):** a gesture screen above the system lock. Swipe up still asks for your normal PIN or fingerprint. It may not start on every phone, so it is off by default.
- **Double tap to wake** cannot be done by an app. Use your phone's own setting (OPPO: Settings > Home screen, Lock screen & Always-On Display > Double tap to turn screen on).

## Troubleshooting
- **App not installed:** remove older copies first. Try `pro/debug/app-pro-debug.apk` or the Play edition to find which one installs.
- **Laggy:** install the release APK, not debug. Turn on Reduce motion or turn off the aurora background in Customize.
- **A permission keeps turning off (ColorOS):** lock the app in Recents and allow background activity and auto-launch.
- **Icons look wrong after changing icon pack or shape:** wait a moment for icons to rebuild.
- **Build fails in GitHub:** copy the first lines starting with `e:` from the failed step.

## Project layout
- `app/src/main/java/com/example/godtierlauncher/`
  - `MainActivity.kt`: home screen, pages, grid, drag and drop, folders, settings sheet, dialogs, preferences
  - `Gestures.kt`: gesture recognizer, actions, recorded gestures
  - `Look.kt`: colors, glass effect, aurora background
  - `IconStore.kt`: icon cache. `Region.kt`: region defaults and search engines
  - `NotifListener.kt`: notification badges, ghost apps, focus mode
  - Pro only in practice: `LauncherAccessibilityService.kt`, `LockLayer.kt`, `OverlayService.kt`
- `app/src/main/res/`: strings (English in `values`, Hindi in `values-hi`), theme, locale list
- `app/src/pro/AndroidManifest.xml`: the extra permissions and services of the Pro edition
- `.github/workflows/build-apk.yml`: the cloud build

## Notes
- All data stays on your phone. The app has no analytics and no accounts. It only opens the web when you tap "Search the web" or use a link.
- If you share the APK outside the Play Store, Google is rolling out developer verification for sideloaded apps in 2026 and 2027; check the Android Developer Console.
- Google Play reviews Accessibility, overlay and notification-access permissions closely. Use the Play edition if you publish there.
