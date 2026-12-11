# SDK Size — Android (arm64-v8a)

_Generated on 2026-12-11 · SDK version: 100.21.0_

## Measurement Conditions

- **Test app** - a minimal native Android app (Views, AppCompat and Material Components; no Jetpack Compose). The **Sample Native App** baseline is this app without the SDK.
- **Build** - release build, R8 code shrinking and resource shrinking on.
- **Device** - sizes are for the APKs Google Play delivers to one device: arm64-v8a, xxhdpi (480 dpi), English, Android API 36. They are generated from the app bundle with [bundletool](https://developer.android.com/tools/bundletool), as Google Play does.
- **Download Size** - bundletool's estimate of the compressed download from Google Play.
- **Install Size** - the size of the APKs stored on the device once the app is installed. On this device (Android 10 or later) the code and native libraries in them are stored uncompressed. It does not include files Android creates after installation (e.g. compiled code) or app data.
- **Δ** - the difference between two builds of the test app: the Package (or Combination) build minus the Base build.
- **LiteRT** - Document and Face Motion run on-device models with [LiteRT](https://ai.google.dev/edge/litert). By default the SDK bundles the LiteRT runtime (`litert.bundled`). The **excl. LiteRT** figures are for apps that load it from Google Play services instead (`litert.play-service`, with `litert.bundled` excluded). The LiteRT runtime that Google Play services downloads is not part of your app and is not included.

> **These figures are a guide, not a guarantee**
>
> They are measured on the test app above. The increase in your app can differ: libraries your app already
> uses are not added twice, R8 removes different code in different apps, and devices with another Android
> version, screen density or language receive different APKs. On Android 9 and earlier, Google Play delivers
> the code compressed (on Android 5, the native libraries too), so the stored APKs are smaller, but Android
> then keeps an uncompressed copy of that code. Files the SDK downloads at runtime are not included.

## Individual Module Impacts

| Package | Base | Download Size Δ | Install Size Δ |
|---------|------|-----------------|----------------|
| Core | Sample Native App | 748.7 KB | 1.73 MB |
| Biometric Token | Core | 757.2 KB | 1.56 MB |
| Consent | Core | 786.6 KB | 1.62 MB |
| Document | Core | 3.60 MB | 8.39 MB |
| Face Motion | Core | 3.19 MB | 7.22 MB |
| Face Photo | Core | 1.09 MB | 2.34 MB |
| NFC | Core | 1.55 MB | 3.31 MB |
| Retry | Core | 748.3 KB | 1.53 MB |
| Trial | Core | 754.1 KB | 1.54 MB |
| Welcome | Core | 755.3 KB | 1.55 MB |
| LiteRT runtime, bundled (`litert.bundled`) | Core + Document, excl. LiteRT | 1.38 MB | 3.42 MB |
| Document, excl. LiteRT | Core | 2.23 MB | 4.97 MB |
| Face Motion, excl. LiteRT | Core | 1.81 MB | 3.80 MB |

> **Note on LiteRT**
>
> The Document and Face Motion rows include the bundled LiteRT runtime. "LiteRT runtime, bundled" is what
> bundling it adds compared with loading it from Google Play services. The "excl. LiteRT" rows apply to apps
> that load LiteRT from Google Play services. LiteRT is counted once, however many modules use it.

> **Note on shared components**
>
> Every module other than Core uses the same internal UI components and Jetpack Compose, which Core does
> not. Most of the cost of the smallest modules (e.g. Welcome, Retry) is these shared components. The
> capture modules (Document, Face Photo, Face Motion, NFC) also share internal security components, and
> Document, Face Photo and Face Motion share the camera components.
>
> Each row above includes the shared components, but the Android build merges and de-duplicates them, so
> they are only counted **once**, however many modules are integrated.
>
> For this reason, the totals in the table below are **not** a plain sum of the rows above.

## Commonly Used Combinations

Totals are the **full impact on your app** (relative to the Sample Native App), with shared components
counted once. Each row is measured from its own build with exactly that set of modules.

Document and Face Motion bundle LiteRT by default. Apps that load LiteRT from Google Play services instead
can use the **excl. LiteRT** columns. Core on its own does not use LiteRT.

| Combination | Download Size Δ | Install Size Δ | Download Δ, excl. LiteRT | Install Δ, excl. LiteRT |
|-------------|-----------------|----------------|--------------------------|-------------------------|
| Core | 748.7 KB | 1.73 MB | 748.7 KB | 1.73 MB |
| Core + Document | 4.34 MB | 10.12 MB | 2.96 MB | 6.70 MB |
| Core + Document + Face Photo | 4.38 MB | 10.21 MB | 3.00 MB | 6.79 MB |
| Core + Document + Face Motion | 4.68 MB | 10.71 MB | 3.30 MB | 7.29 MB |
| Core + Document + NFC | 4.96 MB | 11.45 MB | 3.58 MB | 8.04 MB |
| Core + Document + NFC + Face Photo | 5.00 MB | 11.55 MB | 3.62 MB | 8.13 MB |
| Core + Document + NFC + Face Motion | 5.29 MB | 12.04 MB | 3.92 MB | 8.62 MB |
