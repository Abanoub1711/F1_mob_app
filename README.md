# APEX F1 — Setup Instructions

## How to install

1. **Delete** your project's existing `lib/` folder and `pubspec.yaml`
2. **Copy** everything from this bundle into your project:
   - `lib/` → replaces your existing `lib/`
   - `assets/` → put it at the root (same level as `lib/`)
   - `pubspec.yaml` → replaces your existing one

Your project should look like:
```
your_project/
├── lib/
│   ├── main.dart
│   ├── login_page.dart
│   ├── signup_page.dart
│   ├── home_page.dart
│   ├── races_page.dart
│   ├── race_detail_page.dart
│   ├── drivers_page.dart
│   ├── driver_detail_page.dart
│   └── core/
│       ├── apex_colors.dart
│       ├── apex_spacing.dart
│       ├── apex_assets.dart   ← NEW (image registry)
│       └── app_theme.dart
├── assets/
│   ├── drivers/       ← 20 driver portraits
│   ├── teams/         ← 10 team logos
│   ├── circuits/      ← 21 circuit maps
│   ├── cars/          ← 7 team car photos
│   └── animations/    ← (your Lottie files if any)
├── pubspec.yaml
└── ...
```

3. Run:
```bash
flutter pub get
flutter run
```

## What's NEW in this build

- **Real driver photos** in the Drivers grid (replaces helmet icons)
- **Hero driver photo** on the Driver Detail page (right side, gradient-faded into hero)
- **Real team logos** on Driver Detail's team card
- **Real circuit maps** on Race Detail's hero (faded behind text)
- **Real driver photos** in Home featured drivers row
- **Central asset registry** (`core/apex_assets.dart`) — single source of truth

## How the asset registry works

Pages call `ApexAssets.driver('VER')`, `ApexAssets.team('Ferrari')`, etc.
If the image exists, it loads. If not, the page falls back to a default icon.
This means **the app works even if some images are missing** — it never crashes.

## Drivers with photos
VER, PER, LEC, HAM, NOR, SAI, RUS, ALO, STR, GAS, OCO, TSU, ALB, ZHO, BOT, MAG, LAT, MSC, RIC, VET

## Teams with logos
Ferrari, Red Bull, Mercedes, McLaren, Alpine, Williams, Haas, Aston Martin, RB, Cadillac

## Circuits with maps
Imola, Silverstone, Monza, Miami, Bahrain, Saudi, Australia, Austria, Azerbaijan, Belgium, Brazil, Canada, France, Hungary, Japan, Mexico, Netherlands, Singapore, Spain, Austin, Abu Dhabi
