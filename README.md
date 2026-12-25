# AdMob Banner Ad

[![CI](https://github.com/halilozel1903/AdMobApps/actions/workflows/ci.yml/badge.svg)](https://github.com/halilozel1903/AdMobApps/actions/workflows/ci.yml)

How to show a banner ad with the Google Mobile Ads SDK, in Java.

| Test banner |
| :---: |
| <img src="docs/screenshots/banner.png" width="220" alt="Test banner"> |

## How it works

1. The manifest holds the AdMob **app ID** in a `com.google.android.gms.ads.APPLICATION_ID` entry.
2. `MobileAds.initialize` starts the SDK on a background thread.
3. An `AdView` in the layout holds the **ad unit ID** and the banner size, and `loadAd` fills it.
4. The activity passes `pause`, `resume` and `destroy` on to the `AdView`.

## Use your own ads

The project uses Google's public sample IDs, so it always shows a test ad. Before you publish an app, create it in the [AdMob console](https://apps.admob.com) and replace both IDs. Keep the sample IDs while you develop, because clicks on your own live ads can get your account suspended. In the EEA and the UK you must also ask for consent, for example with the [User Messaging Platform](https://developers.google.com/admob/android/privacy).

For a full-screen ad, see [AdMobInterstitialAds](https://github.com/halilozel1903/AdMobInterstitialAds).

## Run it

Open the project in a current Android Studio and run the `app` configuration, or build it from the command line with JDK 21:

```bash
git clone https://github.com/halilozel1903/AdMobApps.git
cd AdMobApps
./gradlew installDebug
```

The app needs Android 7.0 (API 24) or newer.
