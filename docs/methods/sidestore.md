# SideStore

SideStore is a community sideloading application based on the AltStore approach. After a computer-assisted initial installation, it is designed to let you refresh apps from the iOS device using its pairing-file and LocalDevVPN workflow.

Official project: [sidestore.io](https://sidestore.io/) · [GitHub repository](https://github.com/SideStore/SideStore) · [Setup documentation](https://docs.sidestore.io/)

## Important security note

SideStore setup can involve a device pairing file. Treat this file as sensitive: it can contain pairing information for your device and should not be posted publicly, sent to strangers or committed to a public repository. Use only the current instructions from the official SideStore documentation.

## Requirements

- An iPhone or iPad and a computer for initial setup.
- The SideStore installer and pairing procedure documented by the project.
- LocalDevVPN, obtained from the official SideStore release or documentation.
- An Apple Account and an understanding of Personal Team expiry limits.
- A legitimate IPA for any app you intend to install.

## Initial setup overview

1. Read the current [SideStore installation guide](https://docs.sidestore.io/docs/installation/prerequisites).
2. Prepare the computer and iPhone exactly as described by the official guide.
3. Create or obtain the required pairing file using the documented Apple device pairing workflow.
4. Install SideStore using the official installation method.
5. Transfer the pairing file to the exact location and format specified in the current SideStore documentation.
6. Install LocalDevVPN from the official project source.
7. Open LocalDevVPN and start its VPN connection when SideStore's workflow requires it.
8. Open SideStore and test a refresh before relying on it.

Do not substitute pairing files from another device. Do not disable passcodes or security controls to make a third-party tutorial work.

## Refresh apps

1. Connect to a working internet connection.
2. Start the LocalDevVPN connection as instructed by SideStore.
3. Open SideStore and use its refresh action.
4. Wait for signing to complete before closing the app.
5. Check the app's expiry date in SideStore.

A free Personal Team profile typically expires after seven days. SideStore's refresh workflow does not remove Apple's account-side limits.

## Troubleshooting

- **SideStore cannot refresh:** confirm the pairing file is valid for this device, LocalDevVPN is connected, and SideStore is permitted to use the network.
- **Pairing errors:** repeat the official pairing process; do not borrow another person's pairing file.
- **VPN connection fails:** remove conflicting VPN profiles only if you understand what they do, and consult SideStore's current troubleshooting page.
- **Provisioning expired:** perform a successful refresh using the official workflow.
- **App will not open:** check Developer Mode, the app's compatibility and its signing status.

See [Troubleshooting](../troubleshooting.md).

## Official references

- [SideStore website](https://sidestore.io/)
- [SideStore documentation](https://docs.sidestore.io/)
- [SideStore GitHub](https://github.com/SideStore/SideStore)
- [Apple Personal Team limits](https://developer.apple.com/help/account/basics/about-your-developer-account/)
