# TV Firewall changelog

Every version, newest first. Downloads are on the [Releases page](https://github.com/FirstMistborn/tv-firewall-releases/releases).

## 1.12.0 (test) · 20 December 2026

**DNS-over-HTTPS servers, your own block lists, and a switch to block Fire TV system updates.**

**New**
- **DNS-over-HTTPS links.** The Custom DNS server box takes a DoH link as well as IP addresses, for example `https://freedns.controld.com/x-hagezi-proplus`. You can leave off `https://`, and mix one address and one link. Works for all installed apps, for system apps or for one app. Lookups to the link are sent over HTTPS on your home network, outside TV Firewall's VPN. Thanks to drmvsrinivas for asking.
- **What happens when the DoH server doesn't answer.** By default, that lookup goes straight to your network's DNS, unencrypted, so apps keep working, and the warning shows from the first time. If your network gives no DNS server, Cloudflare (1.1.1.1) and Google (8.8.8.8) answer it, even with Backup DNS on None. So with the default, lookups are not always encrypted.
- **DoH only.** Settings → If a DoH server fails → DoH only makes those lookups fail instead: nothing is sent unencrypted or to Cloudflare and Google, including while the Wi-Fi reconnects. An IP address saved next to a link isn't asked. Apps stop loading until the DoH server answers again. The DoH server's own name is still looked up through your network's DNS.
- **Copy rules leaves DoH links out** unless you choose to include them, after a warning: a link can hold a personal ID from your DNS provider, and copied rules cross your home network unencrypted. The other TV shows "DoH link needed" and asks you to type the link; until then those lookups use the network's DNS, or fail under DoH only.

- **Custom block lists.** Settings → Custom block lists adds HaGeZi Multi LIGHT, or a direct HTTPS link to a list you keep yourself. Up to two lists, one domain per line (hosts-file lines work too). They apply wherever "block all ads" is on, for every app or the apps you pick. Never-blocked websites still win. A failed update keeps the last working list.
- **Block system updates (Fire TV).** Settings → Block system updates blocks Amazon's system update apps with one switch. This usually stops system updates but isn't guaranteed, and while it's on the TV misses security fixes. App updates are separate: turn off Automatic Updates in the Appstore for those. The switch only shows on Fire TV.
- **Support TV Firewall.** Settings → Support TV Firewall shows the address of an optional tip page, ko-fi.com/addisonlabs. The app only shows the address; it doesn't open it or contact Ko-fi. The app is free and stays free, and tips don't unlock anything.

**Changed**
- **Standby on Google TV.** While a TV with Low Power Standby sleeps, Android cuts off TV Firewall's own internet, so lookups used to time out. Now the firewall steps aside while the TV sleeps: blocked apps stay cut off, and other apps' lookups go straight to your network's DNS, without ad and tracker blocking, your chosen DNS server or DoH only, until the TV wakes. Normal filtering is back within seconds of waking.
- **Clearer wording about blocking.** A blocked app now shows "DNS blocked" while ad blocking or a chosen DNS server is on, because only its lookups are blocked then; it can still reach addresses it already knows. Its menu says how to cut it off completely.
- **Backup DNS → None** now says that Cloudflare and Google are still used when the network gives no DNS server at all.
- The Custom DNS server box uses the keyboard's web-address layout, starts with your current server, and keeps what you typed if it isn't valid.
- DNS screens and messages show only a DoH link's server name, not the whole link, which can hold a personal ID. The box where you type it still shows all of it.
- "Kids mode only" now reads "Blocked in Kids mode".
- **A DNS server that stops answering only affects the apps using it.** Before, one app's dead server sent every app to the network's DNS for a minute.
- **Answers are checked against the lookup.** An answer from any DNS server, plain or DoH, is only passed on if it's for the same name, type and kind of request.
- An app that floods the TV with lookups can no longer make TV Firewall hold them all in memory; past a limit, extra lookups are dropped and the app asks again.

**Tested**
- **DoH links** on a TCL Google TV (Android 14): typed into the Custom DNS server box without `https://`, it saved with `https://` added, and a mistyped link was refused. Set for one app and for a whole group of apps, ad domains were blocked by the DoH server and other sites loaded. With a link that isn't a DoH server, sites still loaded through the network's DNS and the app showed its warning. With a dead link for installed apps and a working one for another app, only the installed apps fell back; the other app kept using its DoH server. An answer too big to pass on gives that one lookup an error instead of sending it over plain DNS. Also tested on a Fire TV Stick 4K Max (Fire OS 8): the link saved without `https://`, a tracker the DoH server blocks was blocked, a link that isn't a DoH server and a dead address both fell back with the warning, and a link could be set for one app. With the default setting, after 20 seconds without Wi-Fi, the TCL's first lookup used DoH again; the Fire TV Stick sent one lookup to the network's DNS first.
- **DoH only** on both: with a link that isn't a DoH server, lookups failed, including when a working IP address was saved next to the link. While the Wi-Fi was off and coming back, no test lookup was answered by plain DNS, and DoH was back within about 7 seconds. In emulator tests, a capture of the network traffic showed none of those lookups leaving unencrypted.
- **Updating** from 1.11.1 (TCL) and 1.11.0 (Fire TV Stick) kept the rules.
- **Going back to an older version:** with a DoH link saved, 1.11.1 and earlier crash on start, so the firewall stays off. Before installing an older version, set every DNS server that uses a link back to an address or Automatic: Settings → DNS for installed apps, Settings → DNS for system apps, and any app's own DNS server under More for this app. If it already crashes, clear TV Firewall's data in the TV's app settings; that also deletes your rules. Copying rules with a DoH link, or with links left out, to a TV on an older version is refused instead.
- **Standby** on a TCL Google TV (Android 14): the firewall stepped aside within 15 seconds of the TV sleeping and was filtering again within 12 seconds of waking. On a Fire TV Stick 4K Max (Android 11), which has no Low Power Standby, nothing changed through sleep. Not tested: a full night asleep, and casting to a sleeping TV.
- **Block system updates** on a Fire TV Stick 4K Max: on blocked Amazon's three updater apps and off allowed them again. Whether a real Fire OS update is held back hasn't been seen yet. The switch doesn't show on the TCL.
- **Custom block lists** on both: HaGeZi Multi LIGHT loaded (177,064 domains) and blocked alongside the built-in lists.
- **Updating** from 1.11.1 on both TVs kept the rules and left protection running.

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
