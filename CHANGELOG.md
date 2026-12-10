# TV Firewall changelog

Every version, newest first. Downloads are on the [Releases page](https://github.com/FirstMistborn/tv-firewall-releases/releases).

## 1.11.1 (test) · 11 December 2026

**Choose where apps are listed, and whether Cloudflare and Google are ever used.**

**New**
- **Move any app between Installed and System.** An app's menu → More for this app → Move to System (or Move to Installed). Only the list it shows in and the DNS group it follows change; its rules stay. Your choice is included when you copy rules to another TV.
- **Backup DNS.** Until now, if your router's DNS stopped answering, lookups quietly went to Cloudflare and then Google. **Settings → Backup DNS** keeps that (the default) or sets it to **None**, so lookups only ever go to your router or the DNS server you chose. With None, websites stop loading while your router's DNS is down. If the network gives the TV no DNS server at all, Cloudflare and Google are still used, so the TV isn't cut off, and the app says so.

**Changed**
- **Amazon's pre-installed apps are listed under System**, including the ones you can open, such as Prime Video, Amazon Music, Silk and the Appstore. Thanks to RayzaEFC for pointing this out. Move any of them back with Move to Installed.

**Tested**
- **Backup DNS and moving apps** on a TCL Google TV (Android 14). Not tried on a Fire TV yet, so Amazon's apps moving to System hasn't been seen there.
- **Encrypted DNS refusal**, added in 1.11.0: with the firewall on, the Silk browser on a Fire TV Stick 4K Max could not reach Google's encrypted DNS, and with it off it could. An app that carries the service's addresses in its code still gets through.

## 1.11.0 (test) · 7 December 2026

**Copy your rules to another TV, a say over newly installed apps, and a shorter app menu.**

**New**
- **Copy rules to another TV.** Settings → Copy rules to another TV sends this TV's rules to another TV on the same home network. One TV shows a 6-digit code for two minutes; the other finds it, asks for the code and replaces its own rules after you confirm. Your PIN is not copied. The rules travel over your home network without encryption. Tested from a Fire TV Stick 4K Max to a TCL Google TV; I have not tried it the other way round.
- **New apps.** When you install an app, TV Firewall tells you the next time you open it and lets you block it. **Settings → New apps** can block every new app until you allow it. Apps that can't use the internet are left out.
- **Allow for 10 minutes.** A blocked app's menu can let it online for 10 minutes and then block it again by itself.
- **Block the TV's tracking apps** in one press, under Ads & tracking, on TVs that have tracking apps TV Firewall knows.
- **Encrypted DNS services are refused.** With ad blocking on, apps can no longer reach the well-known encrypted DNS services to look names up around the block lists. An app that carries its own list of addresses still can. I have not been able to try this against a real app yet.
- **A welcome screen** the first time you open the app, saying what the VPN request is for.
- **Check for updates: Every day, Every week or Never**, replacing the on/off setting, and Settings shows when the last check was.

**Changed**
- **A shorter app menu.** An app's menu shows the three internet choices. Ads, DNS, the block log and pinning are under **More for this app**. The menu also says when a blocked app can still reach addresses it already knows.
- **Left and right change tabs**, each tab remembers which row you were on, and Back goes to the tabs before it leaves the app.
- **Easier to read.** Dim text is lighter, the header buttons have an outline, tick boxes replace On/Off words in Ads & tracking, empty lists say why they are empty, and the top and bottom margins clear the edge some TVs crop.

**Fixed**
- An app you had blocked, removed and installed again was no longer blocked.
- A blocked app could keep using a website for a while after you blocked it. Lookups are now remembered for only five seconds while any app is blocked.
- Rules copied in from another TV or over ADB are checked before they are used.
- Update errors say what went wrong.

Tested on a Fire TV Stick 4K Max (Fire OS 8) and a TCL Google TV (Android 14).

[Download 1.11.0](https://github.com/FirstMistborn/tv-firewall-releases/releases/tag/v1.11.0)
## 1.10.2 (test) · 30 November 2026

**Separate DNS servers for installed apps and system apps, and a new icon.**

**New**
- **DNS for installed apps and DNS for system apps.** Settings had one DNS server for every app. It now has two: one for the apps under Installed and one for the apps under System. For example, set installed apps to AdGuard and leave system apps on your router, and apps you install later use AdGuard by themselves. One app can still have its own DNS server, and that wins over both. After the update both settings are whatever your old one was, so nothing changes until you change it. Tested on a Fire TV Stick 4K Max (Fire OS 8) and a TCL Google TV (Android 14).
- **New icon and banner.** On Google TV the new icon shows straight away. A Fire TV Stick may keep showing the old one for a while; mine still did after the update and a restart.

**Still a test: Fire OS 7 / Android 9**
- Nothing new here since 1.10.1. If you're on Fire OS 7, please tell me whether blocking an app or giving one app its own DNS works.

[Download 1.10.2](https://github.com/FirstMistborn/tv-firewall-releases/releases/tag/v1.10.2)

## 1.10.1 (test) · 30 November 2026

**A fix for TCL TVs, and a first try at Fire OS 7.**

**New**
- **Start after a restart (TCL TVs).** TCL stops apps starting themselves, so after an update or a restart the firewall stayed off until you opened the app. TV Firewall now says so on TCL TVs, and Settings → Start after a restart fixes it for good. Turn on ADB debugging first, then choose Allow when the TV asks. Tested on a TCL Google TV (Android 14): the firewall came back by itself within 15 seconds of an update.

**Test: Fire OS 7 / Android 9**
- Android 9 has no simple way to tell which app made a lookup, so per-app rules (Block always, per-app DNS, per-app ads) probably did nothing there while ad blocking was on. TV Firewall now reads it from Android's list of open connections instead. I can't test this myself; if you're on Fire OS 7, please tell me whether blocking an app or giving one app its own DNS works.

Nothing changes on Fire OS 8, Google TV or Android 10 and newer.

[Download 1.10.1](https://github.com/FirstMistborn/tv-firewall-releases/releases/tag/v1.10.1)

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
