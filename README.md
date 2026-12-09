# Android Mobile Application Development    Lab Manual

Android development labs using Kotlin
- file storage (Chapter 6)
- location and maps (Chapter 7)

**Quick links:** [Student lab manual](docs/LAB_MANUAL.md) · [Instructor guide](docs/INSTRUCTOR_GUIDE.md) · [Attribution](ATTRIBUTION.md) · [License](LICENSE.md) · [Report an issue](CONTRIBUTING.md#report-an-issue) · [Contributing](CONTRIBUTING.md)

## Start here

Read the [complete lab manual](docs/LAB_MANUAL.md). Each lab includes learning objectives, setup or layout details, implementation steps, checkpoints, and questions for your lab report.

Teaching the material? Use the [compact instructor guide](docs/INSTRUCTOR_GUIDE.md) for demonstration and live-coding prompts, teaching points, and quick checkpoints.

### Learning path

| Order | Lab | Topic |
| --- | --- | --- |
| 1 | [Lab 4](docs/LAB_MANUAL.md#lab-4--sharedpreferences) | SharedPreferences |
| 2 | [Lab 1](docs/LAB_MANUAL.md#lab-1--data-lifecycles-and-choosing-the-right-storage) | Data lifecycles and choosing storage |
| 3 | [Lab 2](docs/LAB_MANUAL.md#lab-2--file-storage-internal-and-app-specific-external) | Internal and app-specific files |
| 4 | [Lab 3](docs/LAB_MANUAL.md#lab-3--shared-storage-mediastore-photo-picker-saf-and-all-files-access) | Shared storage, Photo Picker, and SAF |
| 5–8 | [Labs 5–8](docs/LAB_MANUAL.md#part-i--chapter-6-data-and-file-storage) | DataStore, SQLite, Cursor, and Room |
| 9–16 | [Labs 9–16](docs/LAB_MANUAL.md#part-ii--chapter-7-location-and-map) | Location, maps, and geofencing |

Lab 4 comes first in Part One because it introduces SharedPreferences, which provides useful context for the later storage labs. Continue with Labs 1–3 and then Labs 5–8. Part Two follows the numbered order.

## Requirements

- Android Studio (current stable release)
- Kotlin and Android SDK
- An emulator with a Google Play system image (API 34 or higher is recommended)
- Google Play services and an internet connection for the location and map activities
- A physical Android phone is recommended for labs that explore real location fixes and battery behavior

See [setup and conventions](docs/LAB_MANUAL.md#0-how-to-use-this-manual) before starting. The manual describes two Android Studio projects: `StorageLabs` and `LocationLabs`.

## Repository contents

- [`docs/LAB_MANUAL.md`](docs/LAB_MANUAL.md)    searchable, GitHub-rendered manual
- [`docs/INSTRUCTOR_GUIDE.md`](docs/INSTRUCTOR_GUIDE.md) — compact class prompts for demonstrations and live coding
- `examples/`, `exercise/`, and `Lab/`    existing learning materials and Android projects

The supplied source document contains Labs 1–16, though its introduction refers to 18 labs and appendices. Missing material is not fabricated; see [Attribution](ATTRIBUTION.md) for details.

## Questions, corrections, and suggestions

Issues and corrections are welcome. If you find a typo, unclear step, incorrect result, or code problem, open an issue from the repository's **Issues** tab. Include the lab number, the step or code involved, what you expected, what happened, and your Android Studio/API level where relevant. Please remove passwords, API keys, personal data, and other secrets from screenshots or logs.

We review reports and will correct confirmed problems as we can. See [CONTRIBUTING.md](CONTRIBUTING.md) for the suggested report format and how to propose a fix.

## License

The license and its scope are described in [LICENSE.md](LICENSE.md). Material credited to another author is identified separately in [ATTRIBUTION.md](ATTRIBUTION.md).
