# VPN Configurator — first Android cloud build

This starter project creates an installable debug APK using GitHub Actions.
It currently wraps the published web prototype in an Android WebView.

Important: this is **not yet a working VPN client**. The ON/OFF interface in
the web prototype is demonstrational and does not create a VPN tunnel.
A real Android VPN service and a supported tunnel engine must be integrated
and tested separately before calling it a functional VPN app.

## Build
1. Upload the contents of this folder into the root of `narkud/VPN-Configurator-Android`.
2. Open the repository's **Actions** tab.
3. Select **Build Android APK** and click **Run workflow** (or wait for the push build).
4. Open the completed run and download the `VPN-Configurator-debug-apk` artifact.
