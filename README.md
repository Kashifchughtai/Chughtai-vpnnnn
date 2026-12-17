# CHUGHTAI VPN — Android source project

A Kotlin Android starter client using the official WireGuard Android tunnel library.
It imports a WireGuard `.conf` profile into app-private storage and connects through Android's VPN permission flow.

## What works in this source
- Android VPN permission prompt.
- Import and parse a WireGuard `.conf` file.
- Start/stop a WireGuard tunnel through `com.wireguard.android:tunnel`.
- App-private config storage; Android backup is disabled.
- Jazz/mobile-network use is possible if the selected server's UDP endpoint is reachable from Jazz.

## What is NOT included
- No free server account, private key, peer key, endpoint or password is embedded.
- No public VPN provider is endorsed or guaranteed.
- "UDP Custom" is shown as unavailable until a real, documented server-side protocol is selected and implemented. UDP by itself is only a transport; it is not a complete secure VPN protocol. Do not advertise this placeholder as a working tunnel.
- No claim of free Jazz internet, zero-rated access, bypassing data charges, or guaranteed Jazz compatibility.

## Get a profile
A public listing currently advertises Karachi WireGuard profiles, but free accounts may expire or become unavailable:
https://www.vpnjantit.com/free-wireguard-pakistan

Create/download a profile yourself from the provider, review its privacy policy and terms, then import the `.conf` file in CHUGHTAI VPN. Do not share the file: it contains a private key. If a provider only supplies a QR code, use its official supported export method to obtain a config file.

## Build
1. Open this folder in Android Studio (on a PC/Mac/Linux machine).
2. Install Android SDK 35 and JDK 17.
3. Let Gradle sync; internet is needed to download dependencies.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. The debug APK is normally created at `app/build/outputs/apk/debug/app-debug.apk`.

For a signed release: Build > Generate Signed Bundle / APK, create and safely back up your signing keystore.

## Android-only workflow
On an Android phone, use an Android IDE that supports Gradle projects (for example, an Android Studio-compatible cloud/remote build workflow). A normal file manager cannot compile this project. The easiest route is to upload this ZIP to a trusted cloud build service or use a PC with Android Studio.

## Jazz testing checklist
- Test with Jazz mobile data active and Wi-Fi disabled.
- Import a valid, unexpired profile.
- Allow Android's VPN connection prompt.
- Confirm the app reports connected, then check the provider's handshake/traffic counters and a reputable IP-check page.
- Test DNS leak protection and disconnect if traffic does not pass.
- If it fails only on Jazz, ask the server operator whether its UDP endpoint/port is reachable on Jazz; changing app branding cannot fix carrier routing or filtering.

## Security notes
- Only use servers you are authorized to use.
- Free public VPN operators can observe metadata and may log traffic. Avoid banking or sensitive activity unless you trust the operator.
- Never paste private keys into public chats or screenshots.
- The app stores the imported profile in its private app directory. Uninstalling the app removes this local copy.
- WireGuard library is Apache-2.0; retain its license notices when distributing a derivative app.

## References
- WireGuard Android embedding/build documentation: https://github.com/WireGuard/wireguard-android
- WireGuard Android tunnel library: https://central.sonatype.com/artifact/com.wireguard.android/tunnel
- Android VPN service documentation: https://developer.android.com/develop/connectivity/vpn
