# Contributing to Cuttle Apps

Thanks for helping. You don't need to write code to be useful.

The repos keep their old names: CuttleNotes is `squill`, CuttleTube is `angelfish`, CuttleFeed is `butterflyfish` and Cuttle Apps is `shoal`.

## Report a bug

Update to the newest build first, then check the app's open issues. If it's new, open an issue in that app's repo:
[CuttleNotes](https://github.com/ShoalApps/squill/issues), [CuttleTube](https://github.com/ShoalApps/angelfish/issues), [CuttleFeed](https://github.com/ShoalApps/butterflyfish/issues) or [Cuttle Apps](https://github.com/ShoalApps/shoal/issues).

Issues are public, so leave out passwords, sign-in codes and personal details. For security problems, follow the [security policy](https://github.com/ShoalApps/.github/blob/main/SECURITY.md) instead.

## Suggest an idea

Look at the [roadmap](https://github.com/ShoalApps/shoalapps.github.io/blob/main/ROADMAP.md), then open an issue saying what you'd like to do and why.

## Translate

CuttleTube, CuttleFeed and Cuttle Apps keep their translations in `app/src/main/assets/i18n`, one JSON file per language. Many were translated by machine, so corrections from people who speak the language are very welcome. CuttleNotes's screens are in English only for now.

1. Edit your language's file. `en.json` holds the British English originals.
2. Keep placeholders such as `{0}` exactly as they are. Leave out anything you're unsure of; it falls back to English.
3. Run `python3 tools/check-locales.py`.

Each app's `tools/README.md` has more. If you'd rather not use Git, put your corrections in an issue.

## Send code

For anything large, open an issue first so we can agree on the approach. Then fork the repo, make a branch and open a pull request against `main`.

You'll need JDK 17 and the Android SDK (platform 37). Run these from the repo's root:

| Repo | Build and test |
| --- | --- |
| Cuttle Apps, CuttleTube, CuttleFeed | `./gradlew testDebugUnitTest assembleDebug assembleDebugAndroidTest` |
| CuttleNotes | `./gradlew testDebugUnitTest :core:test :desktop:test assembleDebug assembleDebugAndroidTest` |
| shoal-common | `./gradlew :ui:test :ui:assembleRelease :expressive:assembleRelease` |

- No signing key is needed for these.
- **CuttleTube:** if you change `tv/`, also install Node 22 and run `npm ci --prefix tv --ignore-scripts`, `node tv/build.mjs` and `node --test tv/tests/*.cjs`. Commit the rebuilt bundle.
- **CuttleFeed:** also run `python3 -m unittest discover -s tools/tests` and `python3 tools/check-bluesky-compat.py`.
- **New wording** in CuttleTube, CuttleFeed or Cuttle Apps: run `python3 tools/extract-ui-catalogue.py`, then `python3 tools/check-locales.py`.

**Merging to an app's `main` publishes a release to everyone.** Merging to shoal-common's `main` publishes the library, which the apps then pick up by themselves. So keep each pull request small, tested and ready to ship.

Code is accepted under the repo's licence, the GPL-3.0 or later.
