# WireGuard Flutter

[![pub package](https://img.shields.io/pub/v/wireguard_flutter.svg)](https://pub.dev/packages/wireguard_flutter)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A Flutter plugin for setting up and controlling VPN connections via [WireGuard](https://www.wireguard.com/) tunnels. This plugin provides a simple, cross-platform API to integrate WireGuard VPN functionality into your Flutter applications.

## Features

- 🚀 Easy-to-use API for WireGuard tunnel management
- 🔄 Real-time connection status monitoring
- 📱 Cross-platform support (Android, iOS, macOS, Windows, Linux)
- 🔒 Secure VPN tunnel establishment
- ⚡ Lightweight and efficient

## Platform Support

|             | Android | iOS   | macOS | Windows | Linux |
| ----------- | ------- | ----- | ----- | ------- | ----- |
| **Version** | SDK 21+ | 15.0+ | 12+   | 7+      | Any   |

## Installation

Add `wireguard_flutter` to your `pubspec.yaml`:

```bash
flutter pub add wireguard_flutter
```

Or manually add to your dependencies:

```yaml
dependencies:
  wireguard_flutter: ^0.1.0
```

### Platform-Specific Setup

#### Linux

Install the required dependencies:

```bash
sudo apt install wireguard wireguard-tools openresolv
```

For other Linux distributions, see the [official WireGuard installation guide](https://www.wireguard.com/install/).

> **Note:** If `openresolv` is not installed, configurations with DNS settings may fail to connect. See [Troubleshooting](#troubleshooting) for details.

#### Windows

The app must run with administrator privileges to create and manipulate tunnels.

- **Development:** Run `flutter run` from an elevated command prompt
- **Production:** The system will automatically request administrator privileges

No code changes or external dependencies are required.

## Quick Start

### 1. Initialize the Plugin

```dart
import 'package:wireguard_flutter/wireguard_flutter.dart';

final wireguard = WireGuardFlutter.instance;

// Initialize the interface with a valid name
await wireguard.initialize(interfaceName: 'wg0');
```

### 2. Prepare Your Configuration

Create a WireGuard configuration string:

```dart
const String conf = '''[Interface]
PrivateKey = 0IZmHsxiNQ54TsUs0EQ71JNsa5f70zVf1LmDvON1CXc=
Address = 10.8.0.4/32
DNS = 1.1.1.1

[Peer]
PublicKey = 6uZg6T0J1bHuEmdqPx8OmxQ2ebBJ8TnVpnCdV8jHliQ=
PresharedKey = As6JiXcYcqwjSHxSOrmQT13uGVlBG90uXZWmtaezZVs=
AllowedIPs = 0.0.0.0/0, ::/0
PersistentKeepalive = 0
Endpoint = 38.180.13.85:51820''';
```

> For detailed configuration options, see the [WireGuard documentation](https://man7.org/linux/man-pages/man8/wg-quick.8.html).

### 3. Connect to VPN

```dart
await wireguard.startVpn(
  serverAddress: '38.180.13.85:51820',  // Your WireGuard server address
  wgQuickConfig: conf,                   // Configuration from step 2
  providerBundleIdentifier: 'com.example.app',  // Your app identifier
);
```

### 4. Disconnect from VPN

```dart
await wireguard.stopVpn();
```

### 5. Monitor Connection Status

**Listen to status changes:**

```dart
wireguard.vpnStageSnapshot.listen((stage) {
  print('VPN status changed: $stage');
});
```

**Get current status:**

```dart
final stage = await wireguard.stage();
print('Current VPN status: $stage');
```

## Connection Stages

| Stage | Description |
| ----- | ----------- |
| `connecting` | The interface is connecting |
| `connected` | The interface is connected |
| `disconnecting` | The interface is disconnecting |
| `disconnected` | The interface is disconnected |
| `waitingConnection` | Waiting for user interaction |
| `authenticating` | Authenticating with the server |
| `reconnect` | Reconnecting the interface |
| `noConnection` | No connection has been made |
| `preparing` | Preparing to connect |
| `denied` | Connection denied by the system (usually permission issues) |
| `exiting` | Exiting the interface |

## Example

Check out the [example](example/) directory for a complete working implementation.

## Troubleshooting

### Linux: `resolvconf: command not found`

**Problem:** This error occurs when WireGuard tries to configure DNS settings but `openresolv` is not installed.

**Solutions:**
- Install `openresolv`: `sudo apt install openresolv`
- Or remove the `DNS` field from your WireGuard configuration

### Linux: Password Prompt on Initialize

When calling `wireguard.initialize()` on Linux, you'll be prompted for your user password. This is necessary because WireGuard requires root privileges to create and manage tunnels.

> **Warning:** Do not run your app with `sudo` (e.g., `sudo flutter run` or `sudo ./executable`). This will prevent the connection from being established properly.

### Windows: Administrator Privileges

If the app fails to start on Windows, ensure it's running with administrator privileges. The system should automatically prompt for elevation, but you can manually run as administrator if needed.

## Contributing

We welcome contributions! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes and ensure code quality
4. Commit your changes (`git commit -m 'Add amazing feature'`)
5. Push to your branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request

Please ensure your code follows the project's coding standards and includes appropriate tests.

## Resources

- [WireGuard Official Website](https://www.wireguard.com/)
- [WireGuard Configuration Documentation](https://man7.org/linux/man-pages/man8/wg-quick.8.html)
- [Flutter Tutorial](https://flutterflux.com/)

## Credits

- Forked from [mysteriumnetwork/wireguard_dart](https://github.com/mysteriumnetwork/wireguard_dart/)
- Special thanks to [Bruno D'Luka](https://github.com/bdlukaa) for his contributions

## License

See the [LICENSE](LICENSE) file for details.

---

*"WireGuard" is a registered trademark of Jason A. Donenfeld.*
