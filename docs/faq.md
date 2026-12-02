# Frequently asked questions

## Do I need to jailbreak my iPhone?

No. AltStore Classic, SideStore and Sideloadly use Apple's developer signing and provisioning model. The workflows in this guide do not require jailbreaking.

## Is sideloading free?

The computer tools may be free to download, and a free Apple Account can be used for Personal Team development signing. Apple imposes limits, including a short provisioning period. A paid Apple Developer Program membership has different capabilities and a fee. Check Apple's current [membership information](https://developer.apple.com/programs/).

## Why does my app expire after seven days?

Development provisioning profiles created with a free Personal Team typically expire after seven days. Refresh or re-sign the app using the same supported tool before the profile expires.

## Can I install any IPA?

No. The IPA must be compatible with your device and have a signature and provisioning profile that iOS accepts. Some apps need capabilities or services unavailable through a free Personal Team. Compatibility and safety are separate questions.

## Can sideloading get paid apps for free?

This guide does not provide pirated apps, stolen certificates, DRM circumvention or instructions to bypass app purchases. Use software you created or are authorised to install.

## Can I sideload without a computer?

The initial setup for the computer-assisted methods covered here generally requires a computer. SideStore is designed to refresh on-device after its initial setup, but it still has setup dependencies. Apple's alternative distribution is available only in eligible regions and through Apple's prescribed process.

## Is SideStore better than AltStore?

They solve slightly different problems. AltStore Classic uses AltServer for installation and refresh support. SideStore adds a pairing-file and LocalDevVPN workflow for on-device refresh. Choose the method that best fits your setup and comfort with the extra configuration.

## Does a VPN unlock alternative app marketplaces?

No. Apple's alternative distribution has region and account eligibility requirements. A VPN or region change does not guarantee eligibility. Check [Apple's current availability page](https://support.apple.com/en-in/117767).

## Will refreshing delete my app data?

A normal refresh is intended to renew signing, but data safety depends on the tool and app. Uninstalling or replacing an app can delete local data. Back up important information before any reinstall.

## Is an IPA safe if a signing website accepts it?

No. Signing proves that the app has a signature accepted by the device; it does not prove that the app is benign or trustworthy. Review the publisher and the IPA source.

## Where can I get help?

Start with [Troubleshooting](troubleshooting.md) and the official tool documentation linked from each method page. For this guide, use GitHub Issues and do not post passwords, pairing files or private logs.
