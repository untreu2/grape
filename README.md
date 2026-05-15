# Grape

A Bitcoin Lightning wallet for iOS and Android, built with Flutter and powered by the [Blink](https://blink.sv) API.

## Features

- **Lightning payments** — send and receive Bitcoin over the Lightning Network
- **On-chain payments** — send and receive on-chain Bitcoin transactions
- **LNURL / Lightning Address support** — pay to `user@domain` addresses and LNURL-pay endpoints
- **QR code scanner** — scan invoices and addresses directly from the camera
- **Transaction history** — view past payments with full details
- **Fiat conversion** — real-time balance display in USD, EUR, GBP, TRY, JPY, CAD, or AUD
- **Secure storage** — API key stored with `flutter_secure_storage`

## Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) 3.6 or later
- A [Blink](https://blink.sv) account and API key

### Installation

```sh
git clone https://github.com/untreu2/grape.git
cd grape
flutter pub get
flutter run
```

### Login

On first launch, enter your Blink API key. The key is stored securely on-device and never transmitted to third-party servers.

## Architecture

| Path | Description |
|---|---|
| `lib/main.dart` | App entry point and theme configuration |
| `lib/wallet_provider.dart` | State management and Blink GraphQL API client |
| `lib/screens/` | Individual screens (home, send, receive, history, settings, login) |
| `lib/pop/` | Reusable UI components (drawer, transaction cards) |
| `lib/utils/` | Shared utilities (colors, logout) |

## License

MIT
