# TV Firewall

Choose which apps on your TV can use the internet, and block the TV's own ads and tracking.

A firewall for **Fire TV, Google TV and Android TV**. It runs on the TV itself: no root, no PC, no account. **This is a test version.** Thanks for trying it!

![TV Firewall on a Google TV: one app blocked, one blocked only in Kids mode](screenshots/main-google-tv.png)

## Download

**[Download TVFirewall.apk](https://github.com/FirstMistborn/tv-firewall-releases/releases/latest/download/TVFirewall.apk)** (always the newest version)

On a Fire TV or Google TV, use the **Downloader** app and enter the code **1260550** (thanks to RayzaEFC for setting it up), or this address:

```
https://github.com/FirstMistborn/tv-firewall-releases/releases/latest/download/TVFirewall.apk
```

What's new in each version: **[Changelog](CHANGELOG.md)**

Virus scan of version 1.11.0: **[0 of 66 scanners flag it on VirusTotal](https://www.virustotal.com/gui/file/afeb21d44b86827bb99ea6ce7ec917c495ec4b8c596d13ddbe8aef9a3f78f3fa)**

## Support
TV Firewall is free and stays free. If it's been useful to you, you can leave a tip at **[ko-fi.com/addisonlabs](https://ko-fi.com/addisonlabs)**. Tips are optional and don't unlock anything.

## What it does
- **Block any app**, always or only at certain times. How completely depends on your ad settings: see *How blocking works* below.
- **Installed and System lists**, with a line on what the better-known system apps do and a "Keep allowed" tag on the ones the TV relies on. Amazon's pre-installed apps start under System, and any app can be moved between the two lists.
- **Blocks the TV's own ads and tracking** from the start (home-screen ads, telemetry), using public Smart TV and Fire TV block lists.
- **Block ads in all apps**, or only in the apps you pick. If an app stops working, "Block nothing in this app" fixes it in one press.
- **Kids mode and bedtime:** chosen apps are blocked while Kids mode is on, or during set hours.
- **DNS server choice** for installed apps, for system apps and per app: Cloudflare, Cloudflare for Families, AdGuard, AdGuard Family, Quad9, Google or your own, as an IP address or a DNS-over-HTTPS link. **Backup DNS** in Settings decides whether Cloudflare and Google step in when your router's DNS doesn't answer.
- **Custom block lists:** add HaGeZi Multi LIGHT or a link to a list you keep yourself.
- **Block system updates** on Fire TV with one switch. It usually stops them but isn't guaranteed, and the TV misses security fixes while it's on.
- **Activity log:** what was blocked in the last 24 hours, from which app and why.
- **Copy your rules to another TV** on the same home network, and choose whether newly installed apps are blocked until you allow them.
- **PIN lock**, statistics, a list of websites that are never blocked, and "test a website".

![The menu for one app, on a Fire TV](screenshots/app-menu-fire-tv.png)

## Works on
| Device | Status |
| --- | --- |
| Fire TV Stick 4K Max (Fire OS 8) | Tested |
| TCL Google TV (Android 14) | Tested |
| Fire TV Stick on Fire OS 7.7.1.7 | Working, reported by a tester on Reddit |
| Other Fire TV / Google TV / Android TV on Android 8 or newer | Should work: **please tell me!** |
| Fire Sticks on Fire OS 5 or 6, Samsung TVs, LG TVs, Roku, Apple TV | Won't work |

## Install
1. Allow apps from unknown sources:
   - **Fire TV:** Settings → My Fire TV → Developer options → Install unknown apps → turn on **Downloader**. If you don't see Developer options: Settings → My Fire TV → About, press OK on the device name 7 times.
   - **Google TV / Android TV:** Settings → Apps → Security & restrictions → Unknown sources → turn on the app you'll download with.
2. Open **Downloader**, enter the code or the address above and install.
3. Open **TV Firewall**. On Fire TV it's under **Apps** (hold Home → Apps).
4. The TV asks to allow a **VPN connection**. Choose OK. This is how Android lets an app filter traffic; see below.

## Good to know
- **It is not a VPN service.** TV Firewall uses Android's VPN feature as a filter on the TV itself. Your traffic is not sent to me or to any server, and your IP address does not change.
- **One VPN at a time.** Android allows only one VPN app to run, so TV Firewall can't be on at the same time as another VPN app.
- **How blocking works.** With ad blocking on (it is from the start), a blocked app can't look up websites, so it can't load anything new. It can still use addresses it already knows, so an app that was open when you blocked it may keep working for a while. For a complete cut-off, switch off both settings under **Ads & tracking** and leave the DNS server on automatic: TV Firewall then drops everything a blocked app sends.
- **Some apps do their own lookups.** Apps that use their own encrypted DNS skip the ad blocking and the DNS choice. Blocking them needs the complete cut-off above.
- **TCL TVs:** TCL stops apps starting themselves, so after an update or a restart the firewall stays off until you open TV Firewall. From 1.10.1 the app says so on TCL TVs, and **Settings → Start after a restart** fixes it for good: turn on ADB debugging first, then choose Allow when the TV asks. Or run this once over ADB: `adb shell appops set com.tvfirewall AUTO_START allow`
- **The PIN protects TV Firewall, not the TV's settings.** Anyone who can open the TV's own Settings can force-stop or remove the app, which turns the firewall off.
- **Turn Private DNS off.** If the TV has a Private DNS provider set in its network settings, it clashes with TV Firewall and websites may stop loading.
- **Ad blocking can break free, ad-funded apps.** That is why "all ads in all apps" is off until you turn it on.

## Privacy
- No accounts, no ads, no tracking. TV Firewall does not collect, store or send your data anywhere.
- Your rules and statistics stay on your TV.
- The only connections the app makes itself are: downloading the public block lists you turn on (from raw.githubusercontent.com) and any custom list from the link you give, asking GitHub once a day whether a newer TV Firewall is out (you can make this weekly or switch it off in Settings), sending your rules to another TV on your home network when you ask it to, and passing website-name lookups to your normal DNS server, or to the one you choose in Settings, which can be a DNS-over-HTTPS server. If your router's DNS doesn't answer, lookups go to Cloudflare (1.1.1.1) and then Google (8.8.8.8) instead; **Settings → Backup DNS → None** switches that off.

## Updating
Once a day, when you open it, TV Firewall checks this page for a newer version and tells you if there is one. **Settings → Update TV Firewall** installs it after Android asks you to confirm. Your rules are kept. **Settings → Check for updates** changes it to once a week or never.

## Feedback
Please [open an issue](https://github.com/FirstMistborn/tv-firewall-releases/issues) or reply on Reddit with:
- Your TV / streaming stick model
- What worked, what didn't, and anything confusing
- Screenshots help a lot (crop out anything personal)

## Copyright
Copyright (c) 2026 FirstMistborn. All rights reserved. TV Firewall may not be copied, modified, or redistributed without prior written permission from the author. See [NOTICE.md](NOTICE.md).
