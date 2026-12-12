# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

This repo hosts the legal pages of the Evolife Android game (`Lootvoet/evolife`) on GitHub Pages: static, self-contained HTML (inline CSS, no build step, no JS).

- `index.html` is the privacy policy (https://lootvoet.github.io/evolife-privacy/), the URL Google Play and App Store Connect require. Its Markdown source is `docs/release/privacy-policy.md` in the `evolife` repo.
- `terms.html` is the terms of service (https://lootvoet.github.io/evolife-privacy/terms.html), entered in Play Console under the trader-status section and linked from the app's Settings. Its Markdown source is `docs/release/terms-of-service.md` in the `evolife` repo.
- `support.html` is the support page (https://lootvoet.github.io/evolife-privacy/support.html), the Support URL App Store Connect requires: contact address plus restore, cancel, refund and lost-progress answers. It has no Markdown source; keep it consistent with the terms.
- Keep each page and its Markdown source in sync, and bump the "Last updated" date in both whenever the wording changes. The pages link to each other in their footers.
- The pages must match what the app actually does on Android and iPhone: no server, progress stored on-device only, Google AdMob rewarded ads (with GDPR/UMP consent, and Apple's App Tracking Transparency prompt on iPhone), Google Play Billing or the App Store (StoreKit) for in-app purchases. App Store users also get Apple's standard EULA, which the terms add to. If the app adds an SDK or starts collecting data, update the privacy policy, the Play Console Data safety form and App Store Connect's App Privacy answers together. If purchases, the subscription or the ads change, check the terms of service too.
- Preview locally by opening the HTML files in a browser.
