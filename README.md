# BreadBox

Multi-firmware PS4 jailbreak website. One page, every firmware from 5.05 to 14.05, GoldHEN or nexHEN, and a payload runner.

Author: Relic-OfThePast · Version 0.1

---

## What it does

- **GoldHEN or nexHEN** — pick either one on the home screen. Every `.bin` you drop into the matching payloads folder shows up as a selectable version, and only the selected file is ever loaded.
- **One page** — everything happens on a single `index.html`. No reloads while navigating. The only reloads that happen are the ones the exploits themselves require (the 6.72 Bad Hoist chain runs its userland stage, reloads, then continues automatically).
- **Firmware detection** — the PS4 browser reports its firmware in the user agent. BreadBox reads it on load, preselects the recommended exploit chain for that firmware, and lets you override the chain if you want a different one. Open it on a PC and it switches to development mode with a manual firmware picker so you can test the interface.
- **Speed** — the moment a firmware is detected, BreadBox prefetches the exploit chain and the selected payload into the browser cache, so pressing Jailbreak starts instantly. The second run on the same console needs no downloads at all.
- **Reliability** — every firmware has a recommended chain, alternatives are one click away, failed runs can auto-retry up to three times, and the console keeps counters of successful and failed runs. Re-running after success is safe: every chain checks whether the console is already jailbroken and skips itself.
- **Payloads** — a payload tools screen runs any `.bin` / `.elf` found in `payloads/extras/` through the HEN payload loader after a successful jailbreak (FTP, backups, debuggers, and more are already included).

## Firmware support

| Firmware | Exploit chain | Notes |
|---|---|---|
| 5.05 | BPF Double Free | classic stable chain |
| 6.00 – 6.72 | CSSFontFace + Afterglow | 6.70 – 6.72 can also use Bad Hoist |
| 7.00 – 9.60 | PSFree + Lapse | modular and bundle variants, CSSFontFace also works |
| 10.00 – 12.02 | Wobkot + Afterglow | SlopKit + Lapse also available |
| 12.50 – 13.52 | Wobkot + Afterglow | SlopKit + NetCtrl and SlopKit Relapse cover 12.50 – 13.52 |
| 14.00 – 14.02 | SlopKit + Afterglow | Wobkot + Afterglow also works |
| 14.04 | SlopKit Blackpool | |
| 14.05 | EXLPO | |

GoldHEN supports 5.05 – 14.05 (some older builds are restricted to lower firmwares — BreadBox greys those out automatically). nexHEN supports 4.74 – 14.04+ and loads on every firmware listed above.

## Quick start

1. Serve this folder with any static web server on your PC or PS4:
   - Python: `python3 -m http.server 8080`
   - Or nginx, Apache, Caddy — anything that serves files over plain HTTP.
2. On the PS4, open the browser and go to `http://<your pc ip>:8080/`.
3. Pick GoldHEN or nexHEN, pick a version, press **Jailbreak**. When it finishes, use **Run payloads** for extras or just close the browser and enjoy homebrew.

Use plain HTTP on your local network. HTTPS needs certificates the PS4 browser will not accept happily, and the exploit code must match what the browser caches.

## Folder layout

```
index.html              the whole site (interface, loader, exploit bridges)
payloads/
  manifest.json         payload list used when the server has no directory listing
  goldhen/              GoldHEN version files (.bin)
  nexhen/               nexHEN version files (.bin)
  extras/               payload tools (.bin / .elf)
src/                    exploit chains, one folder per family (do not reorganize)
includes/payloads/Bins/ elfldr copies used by the chains themselves
LICENSES/               upstream licenses
```

`src/` must keep its exact layout: the chains fetch kernel patches and workers with paths relative to the site root (`src/kpatches/<fw>.bin`, `src/.../rpc_worker.js`), so the page and the folders have to sit together exactly like this.

## Adding payloads

- Drop `.bin` files into `payloads/goldhen/`, `payloads/nexhen/` or `payloads/extras/` and press **Refresh list**. The name shown in the menu comes from the file name.
- If your server has directory listing enabled, BreadBox reads the folders directly and ignores the manifest.
- If it does not (GitHub Pages, some nginx configs), edit `payloads/manifest.json` and add one line per file under the matching category. The bundled manifest already lists every shipped file.

## Troubleshooting

- **The page loads but nothing happens when pressing Jailbreak** — check that a version is selected and the firmware chip at the top matches the console. The wrong firmware can hard-crash the browser.
- **The browser crashed** — close the browser completely from the home menu (not just the tab), reopen BreadBox and run again. Exploit failures are usually heap-layout related; the second or third try normally lands.
- **Payload tools say the loader is not reachable** — the HEN payload server runs only while the HEN is active. Jailbreak first, then run payloads.
- **A payload does not appear in the list** — it must have the `.bin` or `.elf` extension, sit inside one of the three payload folders, and the manifest needs an entry when the server hides directory listings.
- **Auto-retry** — the exploit retries by reloading the page up to three times. If it still fails, reboot the console; some chains leave the kernel in a state only a reboot can clear.

## Safety and limitations

This project is for educational, preservation and research purposes on a console you own. It is not affiliated with or endorsed by Sony Interactive Entertainment. Firmware exploits only work on the exact firmware versions listed; updating the console past 14.05 may remove the possibility of jailbreaking it at all.

## Credits

The jailbreak research and implementations bundled here were written by other people, and they deserve the credit:

- **abc** — PSFree userland and Lapse kernel exploits
- **Al-Azif** — modular PSFree Lapse and AIO workaround implementations
- **Feyzee61** — PSFree Lapse bundle and 6.7x exploit implementations
- **Fire30** — Bad Hoist userland exploit
- **sleirsgoevy** — 6.7x kernel exploit
- **qwertyoruiopz** — BPF Double Free
- **Nathan Fargo and ufm42** — CSSFontFace userland exploit
- **ufm42** — CSSFontFace NetCtrl/Lapse and Wobkot Lapse/Afterglow implementations
- **Raw Game** — SlopKit Lapse, NetCtrl and Relapse ports
- **Jordy and Sonic-Iso** — original AI SlopKit project
- **m0zz** — SlopKit Afterglow implementation
- **saudid0s and Mansour** — SlopKit Blackpool implementation
- **Mansour** — source of the 14.05 jailbreak (EXLPO)
- **well0nez** — Afterglow kernel exploit (12.00 – 14.02)
- **TheFlow** — NetCtrl kernel exploit and BD-J research
- **anonymous** — PS4 firmware kernel dumps
- **SiSTRo** — GoldHEN
- **ItsJokerZz** — nexHEN
- **ArabPixel and the WebKitty contributors** — the exploit chain collection this project bundles
- **Payload developers** — every payload tool in `payloads/extras/`

Licenses: the bundled chains carry the GNU Affero GPL v3 (see `LICENSES/LICENSE-WebKitty-AGPLv3.txt`), nexHEN is GPL v3+, GoldHEN binaries are distributed by their author. Respect their licenses when redistributing.
