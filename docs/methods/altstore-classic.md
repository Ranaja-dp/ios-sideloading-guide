# AltStore Classic

AltStore Classic uses AltServer on a Windows PC or Mac to install AltStore on an iPhone or iPad. AltStore then uses your Apple Account to sign compatible apps for your device.

Official project: [altstore.io](https://altstore.io/) · [AltStore documentation](https://faq.altstore.io/)

## Before you start

- A Windows PC or Mac supported by the current AltServer release.
- An iPhone or iPad with a supported iOS/iPadOS release.
- A USB cable for the first setup.
- An Apple Account. A free account is subject to Personal Team limits.
- A trusted IPA from the app developer, if you plan to install an app other than AltStore.

Download AltServer only from the official AltStore website. Do not use repackaged installers from file-sharing sites.

## Initial setup

1. Open the official AltStore download page and select the installer for your computer.
2. Install and launch AltServer on the computer.
3. Connect the iPhone or iPad to the computer with a USB cable and unlock it.
4. If iOS asks whether to trust the computer, review the prompt and choose Trust only when it is your own trusted computer.
5. On Windows, follow the current AltStore instructions for the Apple device support components required by your AltServer version. Use Apple's official software sources where instructed; do not install arbitrary bundled drivers.
6. Open the AltServer menu from the system tray or menu bar.
7. Choose the option to install AltStore, select your connected device and enter your Apple Account credentials when prompted.
8. Wait for the installation to finish. Keep the computer and phone connected until the process completes.

The exact labels can change between AltServer releases. Follow the current [official setup FAQ](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows) for Windows or the corresponding macOS instructions.

## Trust and first launch

After AltStore is installed, iOS may require you to enable Developer Mode and/or trust the developer profile:

1. Check **Settings → Privacy & Security → Developer Mode** if iOS asks for it.
2. Follow Apple's on-device prompts. Restart if iOS requests a restart.
3. Where the iOS version displays a developer app entry under **Settings → General → VPN & Device Management**, review the signing identity and trust only the account you intended to use.
4. Open AltStore from the Home Screen.

Apple's [Developer Mode guide](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device) explains this security setting.

## Install an IPA

1. Obtain the IPA from the app's official developer or build it yourself.
2. Transfer it to the iPhone using Files, AirDrop or another trusted transfer method.
3. Open the IPA in AltStore using the app's documented import workflow.
4. Confirm the app identity and signing prompts.
5. Wait for signing and installation to complete.

A signing tool cannot make an incompatible or unsafe IPA trustworthy. Check the [security checklist](../security.md).

## Refresh apps

With the device and computer on the same local network, and AltServer running, use AltStore's refresh option. Depending on the current tool version and network configuration, USB may also be used. Keep Wi-Fi sync and computer permissions configured as required by the official guide.

Free Personal Team provisioning usually lasts seven days. Refresh before expiry to avoid losing access to the app.

## Common issues

- **AltServer cannot see the device:** unlock the device, reconnect the cable, check the trust prompt and verify Apple's device support components.
- **Installation stops or times out:** update AltServer, check both devices' internet access and temporarily inspect firewall prompts rather than disabling security software broadly.
- **App expires:** refresh it with AltStore while the required AltServer connection is available.
- **App ID limit reached:** remove unused development app IDs where appropriate and review Apple's current Personal Team limits.

See [Troubleshooting](../troubleshooting.md) and the [official AltStore FAQ](https://faq.altstore.io/).

## Official references

- [AltStore](https://altstore.io/)
- [AltStore FAQ](https://faq.altstore.io/)
- [Apple Developer Account limits](https://developer.apple.com/help/account/basics/about-your-developer-account/)
