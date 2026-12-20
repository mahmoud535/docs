# Create New Application (Variant)

Replace `newAppName` with the variant name (e.g. `almazaBay`). Use the **same name** in every step.

Always copy from the `icommunity` variant. `almazaBay` is a finished example of a moved variant.

---

## Files you will add

| #  | File                                                                          | What it is            |
|----|-------------------------------------------------------------------------------|-----------------------|
| 1  | `flavorProperties.properties`                                                 | App id + version      |
| 2  | `app/build.gradle.kts`                                                        | Flavor                |
| 3  | `app/src/newAppName/google-services.json`                                     | Firebase              |
| 4  | `domain/src/main/java/com/moonshot/domain/manager/ApplicationID.kt`           | Backend app id        |
| 5  | `domain/src/newAppName/java/com/moonshot/domain/manager/FlavorParams.kt`      | Features on/off       |
| 6  | `core/src/newAppName/java/com/moonshot/core/theme/` (`Color.kt`, `Theme.kt`, `Type.kt`) | Colors and fonts |
| 7  | `core/src/newAppName/res/`                                                    | Logos, icon, colors, app name |
| 8  | `presentation/src/newAppName/java/com.moonshot.presentation/screens/splash/SplashView.kt` | Splash screen |

If any of these is missing, the variant will not compile.

---

# Part 1 — Move a variant from the old project

In the old project, each variant has its own folder (`app/src/newAppName/`). Take the variant's files and values from there.

### Step 1 — App id and version

Open `flavorProperties.properties`. If the variant is already there, skip this step. If not, add it
(copy the values from the old `app/build.gradle`):

```
newAppName.applicationId=com.moonshot.newAppName
newAppName.versionCode=500
newAppName.versionName=5.0.0
```

### Step 2 — Flavor

Open `app/build.gradle.kts` and add this inside `productFlavors { }`:

```kotlin
create("newAppName") {
    dimension = "version"
    applicationId = requiredFlavorProperty("newAppName.applicationId")
    versionCode = requiredFlavorProperty("newAppName.versionCode").toInt()
    versionName = requiredFlavorProperty("newAppName.versionName")
}
```

Sync gradle. Select `newAppNameDebug` from **Build Variants**.

> You do **not** need to add a server URL or signing config.

### Step 3 — Firebase

Copy the variant's `google-services.json` file from the old project to `app/src/newAppName/`.

### Step 4 — Application ID

Open `ApplicationID.kt`. If the variant is already there, skip this step.
If not, add it with the same value as the old project.

### Step 5 — FlavorParams

If `domain/src/newAppName/.../FlavorParams.kt` already exists, skip this step.
If not, copy it from `domain/src/icommunity/`, then:

- Set `APP_ID = ApplicationID.NewAppName.appID`.
- Copy the feature values from the old `FlavorParams`.

### Step 6 — Theme

Copy these 3 files from `core/src/icommunity/java/com/moonshot/core/theme/` to
`core/src/newAppName/java/com/moonshot/core/theme/`:

- `Theme.kt` — no changes.
- `Type.kt` — no changes.
- `Color.kt` — change the colors as below. Everything else stays the same.

**a) Find the brand color.** Open the variant's `Color.kt` in the old project and copy the value of
`Primary`. This is the brand color (almazaBay: `#05C3DE`).

**b) Generate the Material colors.**

1. Open [Material Theme Builder](https://material-foundation.github.io/material-theme-builder/).
2. Set the **Primary** color to the brand color.
3. Click **Export** → **Jetpack Compose** and open the exported `Color.kt`.
4. Copy every value from the top of that file (`primaryLight` down to `surfaceContainerHighestDarkHighContrast`)
   into our `Color.kt`. The names are the same, so just replace the values.

**c) Set the 4 brand colors.** Shared screens use these names directly. Take the values from the
**Tonal palettes** section in Material Theme Builder:

| Name       | Where it appears                                  | Value                              | almazaBay  |
|------------|---------------------------------------------------|------------------------------------|------------|
| `Java`     | Highlighted text, links                           | The brand color                    | `#05C3DE`  |
| `Cello`    | Main text, buttons, login header, status bar      | **Primary** palette, tone **20** (very dark) | `#00363F`  |
| `PoloBlue` | Dimmed text                                       | **Secondary** palette, tone **60–70** (soft) | `#76A5B0`  |
| `Zircon`   | Text field and light backgrounds                  | **Primary** palette, tone **95–98** (very light) | `#E7FAFF`  |

**d) Set `WarrantyTextColor`** to the value of `Color400` in the old variant's `Color.kt`.

> Do not add or remove any color name. All variants must have the same names.

### Step 7 — Resources

Everything goes in `core/src/newAppName/res/`.

| Item          | What to do                                                                                     |
|---------------|------------------------------------------------------------------------------------------------|
| Logos         | Copy the old `drawable-ldpi` … `drawable-xxxhdpi` folders (`app_logo`, `splash_logo`, `splash_background`, `lyve_by_icommunity_logo`). Keep the same folder names. |
| App icon      | Use Android Studio **Image Asset** (module `core`, source set `newAppName`) with the old icon. |
| `values/colors.xml` | Copy from `almazaBay`. Replace `md_theme_*` with Material Theme Builder → Export → **Android Views (XML)**. Set `status_bar_color` = `Cello`. Set `ic_launcher_background` = icon background color. |
| `values/themes.xml`, `values/theme_overlays.xml`, `values-night/themes.xml` | Copy from `icommunity`. No changes. |
| `values/strings.xml` | Add the app name: `<string name="app_name" translatable="false">New App Name</string>` |

> Do not put big images (like the splash background) in a plain `drawable/` folder. The app can crash.

### Step 8 — Splash

Create `presentation/src/newAppName/java/com.moonshot.presentation/screens/splash/SplashView.kt`.
Copy it from `icommunity` or `almazaBay`, and change the layout to match the old splash.
Keep the function as `fun SplashView(appVersion: String)`.

### Step 9 — Test

Run:

```
./gradlew :app:compileNewAppNameDebugKotlin
```

Then run `newAppNameDebug` on a phone and compare it with the old app: splash, icon, app name and colors.

---

# Part 2 — Create a brand-new variant

Do the same steps as Part 1. Only the source of the values changes:

| Step | Where the values come from                                                       |
|------|----------------------------------------------------------------------------------|
| 1    | New `applicationId`. Start with `versionCode 500` and `versionName 5.0.0`.        |
| 3    | Create a new Firebase project, then download its `google-services.json`.          |
| 4    | Get the app id from the backend team. Add `NewAppName("XXX")`.                    |
| 5    | Copy `FlavorParams.kt` from `icommunity`. Get the features from the product owner. |
| 6, 7 | Get the primary color, logos and icon from the design team.                       |
| 8    | Copy the closest splash (`icommunity` or `almazaBay`).                            |

---

# Checklist

- [ ] Step 1 — `flavorProperties.properties`
- [ ] Step 2 — `app/build.gradle.kts`
- [ ] Step 3 — `google-services.json`
- [ ] Step 4 — `ApplicationID.kt`
- [ ] Step 5 — `FlavorParams.kt`
- [ ] Step 6 — `Color.kt`, `Theme.kt`, `Type.kt`
- [ ] Step 7 — logos, icon, `colors.xml`, `strings.xml`, themes
- [ ] Step 8 — `SplashView.kt`
- [ ] Step 9 — compiles and runs on a phone
