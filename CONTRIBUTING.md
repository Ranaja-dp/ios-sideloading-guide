# Contributing

Thank you for helping improve the iOS Sideloading Guide.

## Scope

This repository documents legitimate iOS app installation and Apple's developer-signing workflows. Contributions should improve accuracy, clarity, safety or accessibility.

We do not accept instructions, links or downloads for pirated apps, stolen certificates, DRM circumvention, credential theft, malware or bypassing Apple's security controls.

## Before opening a pull request

1. Check whether an issue or pull request already covers the change.
2. Prefer primary sources from Apple or the relevant tool developer.
3. Separate verified facts from assumptions and personal experience.
4. Include the date for time-sensitive details.
5. Avoid referral links, advertisements and unofficial download mirrors.

## Writing style

- Use short steps and explain prerequisites.
- Identify the exact tool and operating system.
- Distinguish initial installation from refresh or renewal.
- Explain risks before asking readers to install profiles, certificates or VPN components.
- Never ask readers to post passwords, pairing files, recovery keys or private provisioning data.
- Use relative links for pages within this repository.

## Validate locally

```bash
python -m pip install -r requirements.txt
mkdocs build --strict
```

## Pull requests

Use a descriptive title and explain the reason for the change. For factual corrections, include the official source URL. Small, focused pull requests are easier to review.

By contributing, you agree that your contributions are provided under the repository's MIT license.
