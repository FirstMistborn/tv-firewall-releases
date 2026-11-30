# TV Firewall changelog

Every version, newest first. Downloads are on the [Releases page](https://github.com/FirstMistborn/tv-firewall-releases/releases).

## 1.10.0 (test) · 30 November 2026

**A clearer app list, a stronger PIN lock, and plainer words about what blocking does.**

**New**
- **Installed and System lists.** The app list is split in two, replacing "All apps" and the "Show system apps" setting. A system app you've blocked still shows under Installed. Thanks to the person who asked for this on GitHub.
- **What system apps do.** Every system app shows its package name, and the better-known ones get a line on what they do, grouped as Tracking, Feature or Needed.
- **"Keep allowed" on the apps the TV relies on** (the home screen, Google Play services). Blocking one of them asks first.
- **A message when you block an app** while ad blocking is on, saying an app that is already open may keep working for a while.
- **A warning if the TV has Private DNS set**, which clashes with TV Firewall.

**Fixed**
- **The PIN is asked again when you come back to the app.** After 5 wrong PINs each further try waits a minute.
- **A blocked app could slow lookups for every app** by sending very short ones. Those are now dropped.
- Lookup answers are only accepted from the server that was asked.

**What "Block always" really does:** with ad blocking on (the default), a blocked app can't look up websites, but it can still use addresses it already knows. For a complete cut-off, switch off both settings under Ads & tracking and leave the DNS server on automatic.

[Download 1.10.0](https://github.com/FirstMistborn/tv-firewall-releases/releases/tag/v1.10.0)

## 1.9.0 · 29 November 2026

**First public test version.**

- Block any app from the internet, always or only in Kids mode and at bedtime.
- The TV's own ads and tracking are blocked from the start; blocking ads in all apps is a switch.
- DNS server choice for the whole TV or per app.
- An activity log of what was blocked, and "Not working? See what was blocked" for each app.
- Checks for a newer version once a day and installs it when you ask. The check can be turned off.

*Corrected later:* these notes first said blocking an app was always complete. While ad blocking is on it only stops new lookups; see 1.10.0.

[Download 1.9.0](https://github.com/FirstMistborn/tv-firewall-releases/releases/tag/v1.9.0)
