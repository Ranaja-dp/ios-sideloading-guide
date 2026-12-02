# Choose a method

The right method depends on whether you have a computer, whether you already have an IPA, and whether Apple's alternative app distribution is available in your region.

## At a glance

| Method | Computer for first setup | Typical use | Key consideration |
|---|---:|---|---|
| [AltStore Classic](methods/altstore-classic.md) | Yes | Install and refresh apps through AltStore | AltServer is used for installation and refresh support |
| [SideStore](methods/sidestore.md) | Yes | Refresh apps from the device after setup | Requires its pairing-file and LocalDevVPN workflow |
| [Sideloadly](methods/sideloadly.md) | Yes | Sign and install an IPA from a computer | The computer is involved whenever you install or refresh |
| [Apple alternative distribution](methods/alternative-distribution.md) | Not necessarily | Eligible marketplaces and developer websites | Strict country, account and device eligibility rules |

## Decision guide

### You have a Windows PC or Mac and want an app-based workflow

Start with **AltStore Classic**. AltServer runs on the computer and installs AltStore on the connected device. After setup, AltStore can manage compatible app installs and refreshes. Read the [AltStore walkthrough](methods/altstore-classic.md).

### You want to refresh without returning to the same computer every time

Consider **SideStore**. It uses a pairing file and LocalDevVPN to recreate the conditions needed for refresh. Its setup is more technical, and the pairing file is sensitive. Read the [SideStore walkthrough](methods/sidestore.md) carefully.

### You have an IPA and want a straightforward computer-driven install

Use **Sideloadly**. Connect the iPhone or iPad to a computer, provide the IPA and follow the signing prompts. Read the [Sideloadly walkthrough](methods/sideloadly.md).

### You meet Apple's regional eligibility requirements

Review **Apple's official alternative distribution** pathways. These are not the same as free developer signing and are not available in every country. Read [Alternative distribution](methods/alternative-distribution.md).

## Things to decide before you start

- Do you trust the IPA publisher and source?
- Is the app compatible with your iOS version and device architecture?
- Are you using a free Apple Account or a paid Apple Developer Program membership?
- Can you refresh an app before its provisioning profile expires?
- Do you understand that removing an app can remove its local data?

## Recommendation

For a first-time user with a Windows PC or Mac, start with AltStore Classic or Sideloadly. Choose SideStore only when you are comfortable following its additional pairing and VPN steps. Always use official downloads and review the [security checklist](security.md).
