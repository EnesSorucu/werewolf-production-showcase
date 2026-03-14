<div align="center">

# 🐺 Werewolf — Social Deduction Party Game

### *A feature-rich, production-grade Flutter party game with 25+ unique roles, Firebase backend, RevenueCat monetization, and real-time game engine.*

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.10-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20|%20Firestore%20|%20Remote%20Config-FFCA28?logo=firebase&logoColor=black)
![RevenueCat](https://img.shields.io/badge/RevenueCat-IAP-F5455C?logo=revenuecat&logoColor=white)
![Google Ads](https://img.shields.io/badge/Google%20Ads-Rewarded-4285F4?logo=google&logoColor=white)
![Riverpod](https://img.shields.io/badge/Riverpod-3.2-00D1B2)
![Platform](https://img.shields.io/badge/Platform-Android%20|%20iOS-green)
![License](https://img.shields.io/badge/License-Proprietary-red)

---

**🇹🇷 Türkçe & 🇬🇧 English** — Full localization support

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Role System](#-role-system--25-unique-roles)
- [Game Flow Engine](#-game-flow-engine)
- [State Management](#-state-management)
- [Firebase Integration](#-firebase-integration)
- [Monetization](#-monetization-strategy)
- [Security & Anti-Cheat](#-security--anti-cheat)
- [Localization](#-localization)
- [Testing](#-testing)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Screenshots](#-screenshots)
- [Roadmap](#-roadmap)

---

## 🎯 Overview

**Werewolf** is a digital companion app for the classic *Mafia/Werewolf* social deduction party game. Instead of a basic card-dealing app, this project implements a **complete game engine** with:

- **Priority-based action resolution** (Strategy Pattern)
- **Complex role interactions** (hypnosis, curses, prophecies, father-child bonds)
- **Cloud-native coin economy** with atomic Firestore transactions
- **Dual monetization** via RevenueCat IAP + Google Rewarded Ads
- **Enterprise-grade security** with Firebase App Check, AES-256 encrypted local storage, and anti-cheat mechanisms

Built as a production-ready mobile app with clean architecture, comprehensive testing, and full Turkish + English localization.

---

## ✨ Features

### 🎮 Game Engine
| Feature | Description |
|---------|-------------|
| **25+ Unique Roles** | Each with custom abilities, team alignment, and UI |
| **Priority-Based Action Resolver** | Strategy pattern engine that executes night actions in correct order (protect → kill → investigate) |
| **Dynamic Win Conditions** | 6 different victory paths: Village, Werewolf, Solo Killer, Jester, Gambler, Survivor |
| **Smart Turn Manager** | Auto-skips dead players, tracks round lifecycle, bidirectional sync with game controller |
| **Phase State Machine** | Night → Discussion → Voting → Result → Game Over with animated transitions |
| **Complex Role Interactions** | Father-child bonds, hypnosis conversion, curse mechanics, gambler debt system |

### 💰 Monetization & Economy
| Feature | Description |
|---------|-------------|
| **RevenueCat IAP** | Premium "Unlock All Roles" purchase with server-side receipt validation |
| **Rewarded Ads** | Google Mobile Ads SDK with 30s cooldown, atomic coin rewards |
| **Coin System** | Firestore-backed balance with local encrypted cache |
| **Weekly Free Role** | Firebase Remote Config rotates one premium role weekly for free |

### 🔒 Security
| Feature | Description |
|---------|-------------|
| **Firebase App Check** | PlayIntegrity attestation on production builds |
| **AES-256 Encrypted Storage** | Premium/coin data encrypted at-rest via Hive + FlutterSecureStorage |
| **Anti-Cheat IAP Verification** | 15-day offline grace + boot-time RevenueCat sync |
| **Firestore Security Rules** | User-scoped access, no-delete policy, coin floor enforcement |

### 🌍 User Experience
| Feature | Description |
|---------|-------------|
| **Full Localization** | Turkish & English with role-specific descriptions |
| **Elegant Dark UI** | Custom theme system with team-colored cards and gradient overlays |
| **Player Library** | Persistent player profiles with custom avatars |
| **Configurable Rules** | Timer durations, vote display, dead role reveal, and more |

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                          UI LAYER                               │
│  Screens (15+)  ·  Widgets (15+)  ·  Theme  ·  Localization    │
├─────────────────────────────────────────────────────────────────┤
│                     STATE MANAGEMENT                            │
│     Riverpod 3.x  ·  ChangeNotifier Providers  ·  Streams      │
├─────────────────────────────────────────────────────────────────┤
│                     BUSINESS LOGIC                              │
│  GameFlowController · TurnManager · RoleActionResolver          │
│  WinConditionService · VotingProvider · GameSettingsProvider     │
├─────────────────────────────────────────────────────────────────┤
│                       SERVICES                                  │
│  AuthService · CoinService · FirestoreCoinService               │
│  RevenueCatService · AdService · WeeklyRoleService              │
│  ConnectivityService · PlayerRepository                         │
├─────────────────────────────────────────────────────────────────┤
│                    DATA & STORAGE                               │
│  Firebase Auth · Cloud Firestore · Remote Config · App Check    │
│  Hive (AES-256) · FlutterSecureStorage · Google Mobile Ads     │
├─────────────────────────────────────────────────────────────────┤
│                     EXTERNAL SDKs                               │
│  Firebase SDK · RevenueCat Purchases · Google Mobile Ads SDK    │
└─────────────────────────────────────────────────────────────────┘
```

### Design Patterns Used

| Pattern | Where | Purpose |
|---------|-------|---------|
| **Strategy** | `role_actions/strategies/` | 8 action strategies (kill, protect, inspect, revive, etc.) |
| **Registry** | `RoleActionRegistry` | Dynamic role→action mapping |
| **Resolver** | `RoleActionResolver` | Priority-based execution pipeline |
| **Singleton** | `PlayerRepository`, `AdService`, `CoinService` | Shared runtime state |
| **State Machine** | `GameFlowController` | Phase transitions with validation |
| **Observer** | `ValueNotifier + Streams` | Reactive UI updates |
| **Factory** | `StrategyFactory` | Strategy instantiation from role type |
| **Repository** | `PlayerRepository` | Runtime data abstraction |

---

## 🛠 Tech Stack

### Core Framework
| Technology | Version | Purpose |
|-----------|---------|---------|
| **Flutter** | 3.x | Cross-platform UI framework |
| **Dart** | ^3.10.3 | Programming language (null-safe) |

### State Management
| Package | Version | Purpose |
|---------|---------|---------|
| `flutter_riverpod` | ^3.2.1 | Reactive state management with providers |
| `provider` | ^6.1.1 | ChangeNotifier-based state for game services |

### Firebase Ecosystem
| Package | Version | Purpose |
|---------|---------|---------|
| `firebase_core` | ^3.0.0 | Firebase initialization |
| `firebase_auth` | ^5.0.0 | Anonymous authentication |
| `cloud_firestore` | ^5.0.0 | Cloud database for coins & user data |
| `firebase_remote_config` | ^5.0.0 | Weekly free role rotation |
| `firebase_app_check` | ^0.3.2+2 | Request attestation & anti-abuse |

### Monetization
| Package | Version | Purpose |
|---------|---------|---------|
| `purchases_flutter` | ^9.12.0 | RevenueCat IAP integration |
| `google_mobile_ads` | ^5.3.0 | Rewarded video ads |

### Storage & Security
| Package | Version | Purpose |
|---------|---------|---------|
| `hive` / `hive_flutter` | ^2.2.3 | Local key-value storage (encrypted) |
| `flutter_secure_storage` | ^9.2.4 | Platform keychain/keystore for encryption keys |

### Utilities
| Package | Purpose |
|---------|---------|
| `uuid` | Unique ID generation |
| `flutter_svg` | SVG asset rendering |
| `connectivity_plus` | Network state monitoring |
| `image_picker` | Player avatar selection |
| `url_launcher` | External links |
| `package_info_plus` | App version info |

---

## 🎭 Role System — 25+ Unique Roles

### Team Alignment

```
🟢 VILLAGE TEAM          🔴 WEREWOLF TEAM         🔵 NEUTRAL / SOLO
─────────────────        ──────────────────        ──────────────────
Villager (Basic)         Werewolf (Basic)          Jester (Basic)
Doctor (Basic)           Hypnotist Wolf            Serial Killer
Seer (Basic)             Rabid Werewolf            Raven
Detective                White Werewolf            Lone Wolf
Visitor                  Madman                    Gambler
Sick Man                                           Celebrity
Father                                             Survivor
Vigilante
İstihbarat Şefi
Necromancer
Suskun
Chef
Templar
Medyum
Sheriff
Shield
```

### Role Mechanics Highlight

| Role | Mechanic | Complexity |
|------|----------|------------|
| **🐺 Werewolf** | Team kill — all werewolves vote on one target | ⭐ |
| **💉 Doctor** | Protect one player per night (no consecutive same target) | ⭐⭐ |
| **🔮 Seer** | Learn exact role of target each night | ⭐⭐ |
| **🃏 Jester** | Wins by getting voted out — trick the village! | ⭐⭐ |
| **🎰 Gambler** | Predict who gets hanged — 2 correct = win, debt = death | ⭐⭐⭐ |
| **😵 Hypnotist Wolf** | Convert one villager permanently on Night 1 | ⭐⭐⭐ |
| **👨‍👧‍👦 Father** | Has 2 secret village children — dies of grief if both die | ⭐⭐⭐ |
| **🤒 Sick Man** | 3-day countdown to death — doctor adds 2 more days | ⭐⭐⭐ |
| **🦅 Raven** | Dual power: curse + kill in same night, solo winner | ⭐⭐⭐ |
| **🔪 Serial Killer** | Kills independently — must be last one standing | ⭐⭐⭐ |
| **💀 Necromancer** | Revive one dead player per game | ⭐⭐⭐ |
| **🕵️ Detective** | Learn who visited target (1-night delayed result) | ⭐⭐⭐ |
| **👻 Visitor** | Visit a player — die if target is dangerous | ⭐⭐ |
| **🛡️ Survivor** | Wins with any winning team if alive at end | ⭐⭐ |

### Priority-Based Action Resolution

Night actions execute in a carefully ordered pipeline:

```
Priority 10  ──→  🛡️ Protection Phase (Doctor, Survivor, Shield, Templar)
Priority 20  ──→  🎭 Conversion Phase (Hypnotist Wolf)
Priority 30  ──→  🦅 Curse Phase (Raven)
Priority 50  ──→  🔪 Kill Phase (Werewolves, Serial Killer, Vigilante, Rabid Wolf)
Priority 70  ──→  👻 Visit Phase (Visitor — checks if target is dangerous)
Priority 80  ──→  💀 Revive Phase (Necromancer)
Priority 100 ──→  🔍 Investigation Phase (Seer, Detective, İstihbarat)
Priority 110 ──→  🎰 Gambler Phase (Prediction resolution)
```

This ensures protections resolve before kills, kills before investigations, and complex interactions (kill-before-protect, protection overrides) work correctly.

---

## 🎮 Game Flow Engine

### Phase State Machine

```
  ┌──────────────┐
  │  NIGHT START  │ ── "The village falls asleep..."
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │ NIGHT ACTIONS │ ── Each role acts in priority order
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │  NIGHT END    │ ── Announce deaths & events
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │  DISCUSSION   │ ── Configurable timer (60-300s)
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │   VOTING      │ ── Majority vote to eliminate
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │ VOTE RESULT   │ ── Reveal eliminated player
  └──────┬───────┘
         ▼
  ┌─────────────────┐     ┌──────────────┐
  │ Check Win Cond. │────→│  GAME OVER   │
  └────────┬────────┘     └──────────────┘
           │ No winner
           ▼
     Back to NIGHT START
```

### Win Conditions

| Condition | Trigger |
|-----------|---------|
| 🟢 **Village Victory** | All werewolves eliminated, no active solo threats |
| 🔴 **Werewolf Victory** | Wolves outnumber or equal villagers |
| 🔪 **Serial Killer Victory** | Last player standing (solo) |
| 🃏 **Jester Victory** | Gets voted out during daytime |
| 🎰 **Gambler Escape** | 2 correct hanging predictions |
| 🛡️ **Survivor Bonus** | Alive when any team wins → wins with them |

---

## 🧠 State Management

### Hybrid Architecture: Riverpod + ChangeNotifier + ValueNotifier

```dart
// 1. ValueNotifier — Lightweight reactive state (PlayerRepository)
class PlayerRepository {
  final ValueNotifier<List<PlayerData>> players;
  // Singleton for runtime game state
}

// 2. ChangeNotifier — Service-layer state (Providers)
class GameFlowProvider extends ChangeNotifier {
  GamePhase _currentPhase;
  // State machine with phase transitions
}

// 3. Riverpod — Reactive dependency injection
final gameFlowProvider = ChangeNotifierProvider((ref) => GameFlowProvider());

// 4. Streams — Real-time external data (RevenueCat)
Stream<CustomerInfo> get customerInfoStream;
Stream<Offerings?> get offeringsStream;
```

### Why Hybrid?

| Layer | Pattern | Reason |
|-------|---------|--------|
| **Runtime game state** | `ValueNotifier` | Minimal overhead, direct mutation |
| **Game services** | `ChangeNotifier + Provider` | Familiar pattern for state machines |
| **Dependency injection** | `Riverpod` | Testable, scalable provider graph |
| **External data** | `Streams` | Real-time updates from RevenueCat/Firebase |

---

## 🔥 Firebase Integration

### Services Used

```
Firebase Core          ── SDK initialization & project configuration
Firebase Auth          ── Anonymous sign-in (zero-friction onboarding)
Cloud Firestore        ── User data, coin balances, unlocked roles
Firebase Remote Config ── Weekly free role rotation (server-driven)
Firebase App Check     ── Request attestation (PlayIntegrity / DeviceCheck)
```

### Firestore Data Model

```
📁 users/{userId}
├── coins: int              // Coin balance (floor: 0)
├── unlockedRoles: [string] // Individually purchased roles
├── totalAdsWatched: int    // Reward tracking
├── createdAt: Timestamp    // Account creation
├── lastAdWatch: Timestamp  // Cooldown enforcement
└── lastPurchaseCheck: Timestamp
```

### Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      // Users can only read/write their own document
      allow read, update: if request.auth != null 
                          && request.auth.uid == userId;
      
      // Create with initial values only
      allow create: if request.auth != null 
                    && request.resource.data.coins == 0
                    && request.resource.data.unlockedRoles == [];
      
      // No deletes allowed
      allow delete: if false;
      
      // Coin balance can never go negative
      allow update: if request.resource.data.coins >= 0;
    }
  }
}
```

### Remote Config — Weekly Free Role

```
┌─────────────────────────────────┐
│  Firebase Remote Config          │
│  ─────────────────────────────  │
│  weekly_role_id: "detective"    │
│  weekly_role_end_date: ISO 8601 │
└───────────────┬─────────────────┘
                │ Real-time listener
                ▼
┌─────────────────────────────────┐
│  WeeklyRoleService              │
│  • Fetches & caches config      │
│  • Expiration timer             │
│  • Auto-refresh on rotation     │
│  • Graceful date parsing        │
└─────────────────────────────────┘
```

Non-premium users get one premium role for free each week, rotated server-side without app updates.

---

## 💰 Monetization Strategy

### Dual Revenue Model

```
┌─────────────────────────────────────────────────┐
│              REVENUE STREAMS                     │
├──────────────────────┬──────────────────────────┤
│   RevenueCat IAP     │   Google Rewarded Ads    │
│   (Primary)          │   (Secondary)            │
├──────────────────────┼──────────────────────────┤
│ • Single premium     │ • 10 coins per ad view   │
│   purchase           │ • 30s cooldown           │
│ • Unlocks ALL 20+    │ • Firestore tracking     │
│   premium roles      │ • Pre-loaded for instant │
│ • Server-validated   │   display                │
│ • Offline grace (15d)│ • Debug/production IDs   │
└──────────────────────┴──────────────────────────┘
```

### RevenueCat Integration

```dart
// Entitlement check
final entitlement = customerInfo
    .entitlements.all['premium_access_werewolf'];
bool isPremium = entitlement?.isActive ?? false;

// Purchase flow (modern API)
await Purchases.purchasePackage(package);

// Real-time listener
Purchases.addCustomerInfoUpdateListener((info) {
  // Sync premium state immediately
});
```

**Key Features:**
- Server-side receipt validation (no client-side trust)
- `CustomerInfo` stream for real-time entitlement updates
- Offerings API for dynamic pricing
- Automatic restore on reinstall

### Coin Economy Flow

```
Watch Rewarded Ad
      │
      ▼
FirestoreCoinService.addCoinsFromAd(10)
      │
      ▼
Firestore Transaction (atomic increment)
      │
      ▼
Local cache update (encrypted Hive)
      │
      ▼
UI reflects new balance
```

---

## 🔒 Security & Anti-Cheat

### Multi-Layer Protection

```
Layer 1: Firebase App Check
         └─ PlayIntegrity (Android) / DeviceCheck (iOS)
         └─ Blocks requests from tampered apps

Layer 2: Server-Side IAP Validation
         └─ RevenueCat validates receipts server-side
         └─ No client-side purchase verification

Layer 3: Encrypted Local Storage
         └─ Hive box encrypted with AES-256
         └─ Encryption key stored in platform Keystore/Keychain
         └─ Premium state cached with timestamp

Layer 4: Firestore Security Rules
         └─ User-scoped read/write only
         └─ Coin balance floor (>= 0)
         └─ Create restricted to initial values
         └─ No delete operations

Layer 5: Anti-Cheat Sync
         └─ Boot-time IAP verification
         └─ 15-day offline grace period
         └─ Automatic re-lock on failed verification
         └─ Post-purchase immediate validation
```

### Encrypted Storage Architecture

```dart
// 1. Generate encryption key
final secureStorage = FlutterSecureStorage();
final key = await secureStorage.read(key: 'hive_encryption_key')
    ?? generateAndStore256BitKey();

// 2. Open encrypted Hive box
final encryptedBox = await Hive.openBox('coin_data',
    encryptionCipher: HiveAesCipher(key));

// 3. Store premium state with verification timestamp
encryptedBox.put('hasAllRoles', true);
encryptedBox.put('lastVerified', DateTime.now().toIso8601String());

// 4. Offline grace check
bool isPremiumExpired = daysSinceVerification > 15;
```

---

## 🌍 Localization

### Supported Languages

| Language | Coverage | File |
|----------|----------|------|
| 🇹🇷 Turkish | 100% | `lib/l10n/app_tr.arb` |
| 🇬🇧 English | 100% | `lib/l10n/app_en.arb` |

### Localized Content

- ✅ All 25+ role names & descriptions
- ✅ Game phase announcements
- ✅ Win/loss messages
- ✅ Settings labels & options
- ✅ How-to-play guide (5 sections)
- ✅ Error messages & dialogs
- ✅ Premium purchase UI
- ✅ Coin system labels

### Implementation

```dart
// ARB-based localization with flutter_gen
import 'package:flutter_gen/gen_l10n/app_localizations.dart';

// Usage
Text(AppLocalizations.of(context)!.werewolfRoleName)
Text(AppLocalizations.of(context)!.doctorDescription)
```

---

## 🧪 Testing

### Test Suite — 12 Integration Tests

```
test/
├── 🔬 Role Mechanics
│   ├── doctor_consecutive_protect_test.dart  — Can't protect same target twice
│   ├── doctor_self_protect_test.dart         — Self-protection validation
│   ├── doctor_killed_before_protect_test.dart— Dead doctor can't protect
│   ├── detective_action_test.dart            — Delayed investigation results
│   ├── visitor_action_test.dart              — Death on visiting dangerous target
│   ├── hypnotist_wolf_test.dart              — Permanent role conversion
│   ├── gambler_mechanics_test.dart           — Prediction & debt system
│   ├── sick_man_lifecycle_test.dart          — Health countdown logic
│   ├── father_assignment_test.dart           — Child bond & grief death
│   └── istihbarat_action_test.dart           — Intelligence gathering
│
├── 🎮 Game Engine
│   └── role_action_resolver_test.dart        — Priority execution & state mutation
│
└── 🖼️ UI
    └── widget_test.dart                      — Widget rendering smoke tests
```

### Running Tests

```bash
# Run all tests
flutter test

# Run specific test
flutter test test/role_action_resolver_test.dart

# Run with coverage
flutter test --coverage
```

---

## 📁 Project Structure

```
lib/
├── main.dart                        # Entry point & initialization pipeline
├── firebase_options.dart            # Firebase config (auto-generated)
│
├── 📦 models/                       # Core data models
│   ├── role.dart                    # Role model + RoleTeam enum
│   ├── player.dart                  # Player & PlayerData classes
│   ├── game_state.dart              # GameState model
│   ├── game_phase.dart              # Phase enum
│   └── turn_state.dart              # Turn tracking
│
├── 📊 data/
│   └── roles_data.dart              # Static role definitions (25+ roles)
│
├── ⚙️ services/                     # Business logic layer
│   ├── auth_service.dart            # Firebase anonymous auth
│   ├── coin_service.dart            # Encrypted IAP cache (Hive)
│   ├── firestore_coin_service.dart  # Cloud coin balance (Firestore)
│   ├── revenuecat_service.dart      # RevenueCat IAP integration
│   ├── ad_service.dart              # Google Rewarded Ads
│   ├── weekly_role_service.dart     # Remote Config weekly rotation
│   ├── connectivity_service.dart    # Network monitoring
│   ├── game_flow_controller.dart    # Phase state machine
│   ├── turn_manager.dart            # Turn ordering & lifecycle
│   ├── win_condition_service.dart   # Victory evaluation
│   ├── player_repository.dart       # Runtime player state
│   └── role_actions/                # ⭐ Action execution engine
│       ├── role_action.dart         # Action interface
│       ├── resolver.dart            # Priority-based resolver
│       ├── registry.dart            # Role→Action mapping
│       ├── implementations/         # 21 role action classes
│       └── strategies/              # 8 strategy patterns
│
├── 🧠 providers/                    # State management
│   ├── game/
│   │   ├── game_flow_provider.dart  # Game coordination
│   │   ├── game_settings_provider.dart
│   │   └── voting_provider.dart     # Vote tracking
│   ├── player/
│   │   ├── player_list_provider.dart
│   │   └── player_library_provider.dart
│   └── role/
│       └── role_selection_provider.dart
│
├── 📱 screens/                      # UI screens (15+)
│   ├── first_menu.dart              # Main menu
│   ├── add_player.dart              # Player setup
│   ├── choose_roles.dart            # Role selection
│   ├── how_to_play_screen.dart      # Game rules
│   ├── settings.dart                # App settings
│   └── game_flow/                   # In-game screens
│       ├── game_coordinator_screen.dart
│       ├── night_start/phase/end_screen.dart
│       ├── discussion_screen.dart
│       ├── voting_screen.dart
│       ├── vote_result_screen.dart
│       └── game_over_screen.dart
│
├── 🧩 widgets/                      # Reusable components (15+)
│   ├── role_card_widget.dart
│   ├── premium_dialog_widget.dart
│   ├── unlock_all_roles_card.dart
│   ├── game_table_widget.dart
│   ├── player_avatar_widget.dart
│   └── ...
│
├── 🎨 theme_/
│   └── colors.dart                  # Elegant modern palette
│
├── 🔧 utils/
│   ├── role_localization.dart       # Role name/desc localization
│   └── image_helper.dart            # Asset provider factory
│
└── 🌍 l10n/                         # Localization
    ├── app_en.arb                   # English
    └── app_tr.arb                   # Turkish
```

---

## 🚀 Getting Started

### Prerequisites

- Flutter SDK 3.x+
- Dart SDK ^3.10.3
- Firebase project (Auth, Firestore, Remote Config, App Check)
- RevenueCat account & API key
- Google AdMob account & ad unit IDs

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/werewolf-app.git
cd werewolf-app

# 2. Install dependencies
flutter pub get

# 3. Generate localization files
flutter gen-l10n

# 4. Configure Firebase
# Place your google-services.json in android/app/
# Update firebase_options.dart via FlutterFire CLI

# 5. Set up RevenueCat
# Add your API key in the RevenueCat dashboard
# Update the API key reference in the app

# 6. Run the app
flutter run
```

### Environment Setup

| Service | Configuration |
|---------|---------------|
| **Firebase** | `google-services.json` in `android/app/` |
| **RevenueCat** | API key in `RevenueCatService.init()` |
| **Google Ads** | Ad unit IDs in `AdService._rewardedAdUnitId` |
| **App Check** | Debug token for development, PlayIntegrity for production |

---

## 📸 Screenshots

> *Screenshots coming soon — The app features an elegant dark-blue theme with team-colored role cards, animated phase transitions, and a premium modern UI.*

---

## 🗺 Roadmap

- [ ] Cloud Functions for server-authoritative coin operations
- [ ] Additional premium roles & seasonal events
- [ ] Social sharing & Discord integration
- [ ] Online multiplayer support
- [ ] Advanced analytics dashboard
- [ ] More language support (German, Spanish, Arabic)
- [ ] Tablet-optimized layouts
- [ ] Accessibility improvements (VoiceOver/TalkBack)

---

## 📊 Project Stats

| Metric | Value |
|--------|-------|
| **Dart Lines of Code** | ~4,500+ |
| **Unique Roles** | 25+ |
| **Game Screens** | 15+ |
| **Reusable Widgets** | 15+ |
| **Service Classes** | 12 |
| **Role Action Implementations** | 21 |
| **Strategy Patterns** | 8 |
| **Integration Tests** | 12 |
| **Supported Languages** | 2 (TR, EN) |
| **Firebase Services** | 5 |
| **SVG/PNG Assets** | 37+ |

---

## 🧰 Build Configuration

### Android

```kotlin
namespace = "com.EnesSorucu.werewolf"
compileSdk = flutter.compileSdkVersion
minSdk = flutter.minSdkVersion
targetSdk = flutter.targetSdkVersion

// Release: ProGuard + R8 minification
isMinifyEnabled = true
isShrinkResources = true

// Java/Kotlin 17 compatibility
jvmTarget = "17"
```

### App Initialization Sequence

```
1.  Firebase.initializeApp()
2.  FirebaseAppCheck.activate()
3.  SystemChrome → portrait lock
4.  Hive.initFlutter() → open boxes
5.  CoinService().init() → encrypted storage
6.  WeeklyRoleService().init() → Remote Config
7.  AuthService().ensureAuthenticated() → anonymous sign-in
8.  FirestoreCoinService().init() → cloud sync
9.  AdService().init() → pre-load first ad
10. runApp() → UI ready
11. RevenueCatService.init() → async IAP setup
12. CoinService.verifyAndSyncPurchases() → verification
```

---

<div align="center">

### Built with ❤️ using Flutter

**Enes Sorucu** · 2025–2026

</div>

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
