# Security checklist

Sideloading transfers an app outside the App Store's normal discovery flow. Treat every IPA and signing service as untrusted until you have independently verified it.

## Before downloading an IPA

- Prefer the app developer's official website, verified source repository or release page.
- Confirm the publisher, project name, release version and download origin.
- Compare checksums or signed release metadata when the developer provides them.
- Review source code when available. An open-source repository does not guarantee that a particular binary was built from that source.
- Be cautious of shortened links, file-sharing mirrors, anonymous uploaders and social-media download posts.
- Do not install an IPA just because a website calls it "verified", "premium" or "cracked".

## Before signing

- Download AltServer, SideStore, Sideloadly and other helper tools from their official websites or repositories only.
- Do not buy, borrow or install unknown enterprise certificates.
- Never provide your Apple Account password or two-factor authentication code to an unrelated website, bot, seller or chat.
- Enter credentials only into the legitimate application or Apple's own authentication interface.
- Use a separate Apple Account for development testing if that better fits your threat model.
- Review the app's bundle identifier, requested capabilities and any signing-tool warnings.

## Review permissions and behaviour

After installation:

- Check Settings → Privacy & Security and review permissions granted to the app.
- Be cautious if a simple utility requests contacts, photos, microphone, camera or location without a clear reason.
- Watch for unexpected VPN, configuration profile, certificate or device-management prompts.
- Do not install unknown root certificates or mobile device management profiles just to launch an app.
- Remove apps that behave unexpectedly and rotate credentials if you believe they were exposed.

## Pairing files and backups

SideStore's pairing file is sensitive device-related material. Keep it in a private location, do not upload it to public issue trackers or repositories, and do not share it with strangers. Avoid placing it in cloud-synced folders unless you understand the account and access controls.

Back up important app data before replacing or removing an app. Reinstallation may delete local data.

## Warning signs

Stop and investigate when a guide or service asks you to:

- Disable device security protections without a clear, documented reason.
- Install a configuration profile or certificate from an unknown source.
- Send an Apple password, recovery key or 2FA code to a third party.
- Pay for an unknown "permanent certificate" or "no-revoke" promise.
- Download a repackaged installer from an ad-heavy download portal.
- Install an app that imitates a bank, password manager or other trusted service.

## If you suspect compromise

1. Delete the suspicious app.
2. Review installed profiles and device management entries; remove only items you can identify and no longer trust.
3. Change the affected account password from a trusted device and review active sessions.
4. Review Apple Account device list and security settings.
5. Contact the relevant service provider if financial, identity or sensitive data may have been exposed.

## Related references

- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web)
- [Apple Account security](https://support.apple.com/en-us/102614)
- [Apple Developer Mode](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)
