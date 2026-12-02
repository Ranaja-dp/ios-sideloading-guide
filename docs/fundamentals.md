# Sideloading fundamentals

Understanding Apple's signing model makes installation errors much easier to diagnose.

## What is an IPA?

An IPA is an iOS application archive. It normally contains an app bundle and metadata. The file extension alone does not prove who made it, whether it is safe, or whether it will run on your device.

An IPA must be compatible with your device and be signed in a way that iOS accepts. Do not treat a random download as trustworthy simply because a signing tool accepts it.

## Code signing

iOS verifies an app's code signature before allowing it to run. Development signing involves a signing certificate and a provisioning profile. The signing process binds the app to a developer identity and, for development provisioning, eligible devices and app identifiers.

Changing the app bundle after signing can invalidate the signature. Re-signing tools may alter identifiers, entitlements or app metadata; installing an IPA is not always a simple file copy.

## Apple Account and Personal Team

A free Apple Account can be used with a Personal Team for development testing. Apple's published limits include:

- Up to 10 App IDs created within a seven-day period.
- Up to 3 registered test devices per platform.
- Up to 3 apps installed per device using Personal Team provisioning.
- Development provisioning profiles that expire after 7 days.

These are Apple account-side limits and can change. Review the [current Apple account overview](https://developer.apple.com/help/account/basics/about-your-developer-account/) before relying on a specific number. A paid Apple Developer Program membership has different capabilities and fees; check Apple's current [membership page](https://developer.apple.com/programs/).

## Provisioning profile expiry

A development-signed app stops launching when its provisioning profile expires. With a free Personal Team, the usual refresh cycle is seven days. Refreshing re-signs or reinstalls the app with a renewed profile.

Plan for expiry. Keep the original IPA and app data backed up where appropriate. Some apps retain data when refreshed, but uninstalling and reinstalling can remove local data. Do not assume a refresh is risk-free.

## App IDs and bundle identifiers

An app has a bundle identifier, for example `com.example.myapp`. Apple uses identifiers when provisioning and signing apps. Signing tools may register or modify an identifier to fit the selected account.

Avoid modifying identifiers unless you understand the implications. Some apps use their bundle identifier for keychain access, app groups, push notifications, extensions or licensing. Changing it can break functionality.

## Entitlements

Entitlements are capabilities requested by an app, such as associated app groups or keychain access groups. They are constrained by the signing identity and provisioning profile. A free developer account cannot grant every entitlement. A signing tool cannot legitimately manufacture Apple's approval for restricted capabilities.

## Developer Mode

For locally installed development-signed apps, iOS may require Developer Mode. Apple documents the process in [Enabling Developer Mode on a device](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device).

Enable it only as part of a workflow you understand. It reduces some protections for development use. You do not need to jailbreak your device for the workflows covered here.

## Jailbreaking is different

Sideloading through Apple's developer-signing model does not require a jailbreak. Jailbreaking modifies the operating system's security model and is outside the scope of this guide.

## Further reading

See [Choose a method](choose-a-method.md), then follow the selected tool's official setup instructions.
