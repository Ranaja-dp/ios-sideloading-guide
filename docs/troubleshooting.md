# Troubleshooting

Start by identifying which stage failed: computer detection, signing, installation, first launch or refresh. The same error message can have different causes depending on the tool and iOS version.

## Computer does not detect the iPhone or iPad

1. Unlock the device and keep it awake during setup.
2. Try a known-good data cable and a different USB port.
3. Disconnect and reconnect the device.
4. Accept the Trust This Computer prompt only on a computer you control.
5. On Windows, follow the chosen tool's official instructions for Apple device support components.
6. Restart the app and, if needed, the computer and device.

Avoid downloading unknown drivers or disabling endpoint protection globally.

## Apple Account authentication fails

- Verify the Apple Account can sign in through Apple's official account website.
- Complete any legitimate two-factor authentication request.
- Confirm the computer's date, time and network are correct.
- Check Apple's service status and retry after a short interval.
- Do not enter your password into third-party sites that promise signing certificates.

## App ID or device limit reached

Free Personal Team accounts have resource limits. Review the current [Apple developer account overview](https://developer.apple.com/help/account/basics/about-your-developer-account/). Remove unused development resources only when you understand which apps may be affected.

## Developer Mode or trust prompt appears

For development-signed apps, iOS may request Developer Mode. Follow Apple's official [Developer Mode instructions](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device). Do not trust a developer identity you cannot associate with your own signing process.

## App installs but immediately closes

Possible causes include:

- The IPA is incompatible with your device or iOS version.
- The provisioning profile or signature is invalid or expired.
- The app needs entitlements not available to your signing account.
- The app's bundle identifier or app extensions were modified during signing.
- The app relies on services or frameworks that are not present.

Try a current, unmodified build from the official developer. Review the signing tool's logs and the developer's compatibility notes.

## App says it is no longer available or stops launching

The provisioning profile may have expired. Free Personal Team profiles typically last seven days. Re-sign or refresh through your chosen tool before expiry. A failed refresh does not extend the profile.

## AltStore cannot refresh

- Confirm AltServer is running on the computer.
- Ensure phone and computer can communicate on the local network or use the USB method supported by the current release.
- Check Wi-Fi sync and firewall permissions as described by AltStore.
- Update both AltServer and AltStore from official sources.

Official support: [AltStore FAQ](https://faq.altstore.io/).

## SideStore refresh fails

- Confirm LocalDevVPN is connected when requested.
- Check that the pairing file belongs to this device and is still usable.
- Follow the current SideStore troubleshooting page before changing VPN or network configuration.
- Never use a pairing file supplied by another person.

Official support: [SideStore documentation](https://docs.sidestore.io/).

## Sideloadly installation fails

- Update Sideloadly from its official website.
- Confirm the selected IPA is readable and compatible.
- Reconnect the device and check Apple device support components.
- Review the complete error output rather than retrying blindly.

Official support: [Sideloadly FAQ](https://sideloadly.io/#faq).

## Where to ask for help

When opening an issue, include:

- iOS/iPadOS version and device model.
- Computer OS version.
- Tool name and version.
- Exact error message and the step where it occurred.
- Redacted logs that do not contain passwords, tokens, pairing files or personal information.

Never attach Apple credentials, two-factor codes, pairing files or full provisioning secrets to a public issue.
