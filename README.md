<div align="center">
  <img src="assets/banner.svg" alt="iOS Sideloading Guide" width="100%" />

  # iOS Sideloading Guide

  **A practical, safety-first field guide to installing your own apps on iPhone and iPad.**

  ![Documentation](https://img.shields.io/badge/docs-MkDocs%20Material-526CFE?style=flat-square)
  ![License](https://img.shields.io/badge/license-MIT-0EA5A4?style=flat-square)
  ![Reviewed](https://img.shields.io/badge/reviewed-02%20Dec%202026-64748B?style=flat-square)
  [![Documentation CI](https://github.com/Ranaja-dp/ios-sideloading-guide/actions/workflows/docs.yml/badge.svg)](https://github.com/Ranaja-dp/ios-sideloading-guide/actions/workflows/docs.yml)
  ![Platform](https://img.shields.io/badge/platform-iOS%20%7C%20iPadOS-111827?style=flat-square)

  [**Start the guide**](docs/index.md) · [Choose a method](docs/choose-a-method.md) · [Security checklist](docs/security.md) · [Troubleshooting](docs/troubleshooting.md)
</div>

---

## What this project covers

Sideloading means installing an iOS app from outside the App Store. This guide explains the normal, non-jailbreak methods that use Apple's developer signing and provisioning system, along with the limits and security decisions that come with them.

It is written for beginners, with separate walkthroughs for:

- **AltStore Classic** — install AltStore through AltServer on Windows or macOS, then manage apps from the phone.
- **SideStore** — install once with a computer, then use SideStore and its LocalDevVPN workflow to refresh apps on the device.
- **Sideloadly** — install a supplied `.ipa` directly from a Windows or macOS computer.
- **Official alternative app distribution** — understand Apple's region-limited marketplace and developer website distribution options.

> [!IMPORTANT]
> This project is an educational guide, not an app store, signing service, certificate seller, or source of IPA downloads. Use apps you created or are legally allowed to install. It does not teach piracy, DRM circumvention, certificate theft, or bypassing Apple's security controls.

## Pick the route that fits

| Your situation | Start here | What to expect |
|---|---|---|
| You have a Windows or Mac computer and want a guided setup | [AltStore Classic](docs/methods/altstore-classic.md) | Computer-assisted initial install; free signing normally expires after 7 days |
| You want to refresh from the iPhone after initial setup | [SideStore](docs/methods/sidestore.md) | Initial computer setup; LocalDevVPN and Wi-Fi are part of its refresh workflow |
| You already have a legitimate IPA and want to install it from a computer | [Sideloadly](docs/methods/sideloadly.md) | Direct IPA signing and installation; free-account limits still apply |
| You live in a supported region and want a marketplace or web distribution | [Alternative distribution](docs/methods/alternative-distribution.md) | Apple eligibility rules apply to both account region and physical location |

## The essentials — read before installing

1. **An IPA is not automatically safe.** Only install from the developer or a source whose publisher and release you can verify.
2. **Signing is required.** A development-signed app needs a valid certificate and provisioning profile for the device.
3. **Free signing is limited.** Apple's current Personal Team documentation lists up to 10 App IDs, 3 registered devices and 3 installed apps per device; development provisioning profiles expire after 7 days. Development tools may expose these limits differently. See [Apple's account overview](https://developer.apple.com/help/account/basics/about-your-developer-account/).
4. **Developer Mode may be required.** iOS can ask you to enable it for locally installed development-signed apps. It is under Settings → Privacy & Security when the device has entered the relevant development workflow. See [Apple's instructions](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device).
5. **Region matters for Apple's alternative distribution.** Apple's current support page lists Brazil, Japan and the EU; users must meet applicable physical-location and Apple Account region rules. This is separate from computer-assisted signing methods in this guide. See [Apple Support](https://support.apple.com/en-in/117767).

## Quick start

1. Read [Sideloading fundamentals](docs/fundamentals.md) so signing, expiry and Developer Mode make sense.
2. Choose a workflow in [Choose a method](docs/choose-a-method.md).
3. Follow only the official setup page linked from that workflow.
4. Verify the IPA source and review the [security checklist](docs/security.md).
5. Learn how to renew apps and solve common errors in [Troubleshooting](docs/troubleshooting.md).

## Repository map

```text
.
├── README.md
├── PUBLISHING.md
├── mkdocs.yml
├── docs/
│   ├── index.md
│   ├── choose-a-method.md
│   ├── fundamentals.md
│   ├── methods/
│   │   ├── altstore-classic.md
│   │   ├── sidestore.md
│   │   ├── sideloadly.md
│   │   └── alternative-distribution.md
│   ├── security.md
│   ├── troubleshooting.md
│   ├── faq.md
│   └── sources.md
├── .github/workflows/docs.yml
└── assets/banner.svg
```

## Build the documentation site locally

Requires Python 3.11 or newer.

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# macOS / Linux
source .venv/bin/activate

python -m pip install -r requirements.txt
mkdocs serve
```

Open the local address printed by MkDocs. To validate a production build:

```bash
mkdocs build --strict
```

## Sources and maintenance

The guide was reviewed on **2 December 2026** against the vendor documentation linked in [Sources](docs/sources.md). Apple and tool developers can change requirements, menu names, supported operating systems, regional availability and signing limits. Always check the linked source before following a step.

Found an outdated instruction? See [Contributing](CONTRIBUTING.md).

For maintainers publishing or validating this repository, see [Publishing and maintenance](PUBLISHING.md).

## Disclaimer

This is an independent, community-oriented educational resource. It is not affiliated with, endorsed by, or sponsored by Apple, AltStore, SideStore or Sideloadly. Product names belong to their respective owners. You are responsible for the apps you install and for complying with applicable laws, service terms and developer licences.
