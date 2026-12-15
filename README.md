# mu300-train

**High-speed train mode for the ZTE F50 (MU300) and F50 Pro (MU3356) running [mu300-linux](https://github.com/dikeckaan/mu300-linux) / [u30pro_openwrt](https://github.com/kanoqwq/u30pro_openwrt) OpenWrt.**

[简体中文](README.zh-CN.md)

ZTE's F50 Pro firmware has a "high-speed train mode" (高铁模式). The F50 doesn't, and mu300-linux's OpenWrt doesn't
either. This add-on brings the same idea to OpenWrt:

- **Modem HSR setting:** turns on the Unisoc modem's own high-speed-rail optimisation, the switch Unisoc's EngineerMode
  app offers in the stock Android firmware.
- **Fast reconnect:** redials the moment the modem announces that the data connection dropped, or that it found the
  network again, with a backup check every 15 s (configurable). The stock mu300-linux watchdog checks every 30 s and
  waits for two failures before it redials.
- **Fast AT:** makes every AT command about 8× faster (1.04 s → 0.13 s) by running mu300-linux's AT daemon under a
  shell that can wait fractions of a second. That's most of what's left of an outage after a drop. On by default.
- **4G only (optional):** avoids constant 5G handovers on routes where 5G keeps dropping.
- **LuCI page** at *Cellular → Train mode*, in English and Simplified Chinese.

It is a standalone add-on: mu300-linux's programs are not patched, and an mu300-linux update keeps it working. The one
change it makes outside its own files is Fast AT's start line in two of mu300-linux's init scripts (see below).

## Measured

The test: drop the data connection while the modem stays registered (`AT+CGACT=0,1`), the usual case on a train after
a handover or a tunnel.

| | Data back after |
|---|---|
| mu300-linux watchdog only | 68 s |
| mu300-train, first version (polling every 5 s, never released) | 13–17 s (4 runs) |
| mu300-train v0.1.0 (reacts to the modem's announcements) | 11.7–13.8 s (5 runs) |
| mu300-train with Fast AT | **2.7–3.8 s** (5 runs) |

Without Fast AT, the drop is noticed and the redial started within about 2 s, and the rest is mu300-linux's own dial:
about ten AT commands at about a second each. Fast AT brings that dial down to about 2 s.

The fast reconnect was measured on a desk. The HSR setting itself (Doppler handling at 300 km/h) can only be judged
on a real train; reports are welcome.

## Requirements

- A ZTE F50 (MU300) or F50 Pro (MU3356) running mu300-linux / u30pro_openwrt **OpenWrt** (`openwrt` or `openwrt-luci`). Not for the Ubuntu or Arch images.
- Tested on:
  - ZTE F50 (MU300): mu300-linux v2026.10.15, kernel 5.4, OpenWrt 25.12.5, on China Telecom 5G SA.
  - ZTE F50 Pro (MU3356, dual-SIM): u30pro_openwrt, kernel 6.12.94, OpenWrt 25.12.6 (both SIM slots).
  - The U30 Air and U30 Pro should work as well.
- SSH access as root (by default `ssh root@192.168.77.1` over USB).

## Install

From a computer connected to the device (needs `ssh` and `tar`, which Windows 10+, macOS and Linux all have):

```sh
git clone https://github.com/daxingplay/mu300-train
cd mu300-train
./install.sh root@192.168.77.1
```

Or copy the repository onto the device and run `./install.sh` there. Running it again upgrades in place and keeps
your settings.

Train mode is **off** after installing. Turn it on with `mu300-train on` or in LuCI.

## Usage

```sh
mu300-train on          # train mode on: HSR + fast reconnect (+ 4G only, if chosen)
mu300-train off         # everything back as it was
mu300-train lte on|off  # 4G only while train mode is on (default off)
mu300-train hsr on|off  # the modem HSR setting while train mode is on (default on)
mu300-train interval 15 # the backup check: 5, 10, 15, 30 or 60 s (default 15; takes effect at once)
mu300-train fast-at on|off # Fast AT (default on; works whether train mode is on or off)
mu300-train status 30   # state + the last 30 events
```

Turning train mode on or off, or changing an option, restarts the radio: mobile data stops for 15–40 s.

After a trip, `mu300-train status 50` shows every drop, redial and how long the data was gone. The events are kept
in `/etc/mu300/train/events.log` (at most 256 KB) because the system log on this device holds only about 90 seconds.

## How it works

**HSR.** The stock firmware's Unisoc EngineerMode (`com.unisoc.engineermode … highspeedrail.HighSpeedRailImpl`) uses:

```
AT+SP5GCMDS="set nr param",35,1     # on (0 = off)
AT+SP5GCMDS="get nr synch_param",44 # read back: the 4th field is the value
```

It is an NR (5G) parameter, so it does nothing on 4G. The modem keeps the value across radio restarts and reboots.
mu300-train sends it through `mu300-at`, never by opening the modem's AT port directly. On dual-SIM devices (such as
the F50 Pro), mu300-train checks and syncs HSR on both SIM 1 (`/run/mu300-at`) and SIM 2 (`/run/mu300-at4`).

**Fast reconnect.** The modem announces changes on its unsolicited channel, logged to `/run/mu300-at/urc/stty_nr0.log`
on MU300 (or `/run/mu300-at2/urc/stty_nr0.log` for SIM 1 and `/run/mu300-at5/urc/stty_nr3.log` for SIM 2 on F50 Pro /
u30pro_openwrt). mu300-train follows the active data SIM's log and netdev (`sipa_eth0` for SIM 1, `sipa_eth8` for SIM 2
via `mu300-sim-env`), automatically switching if you change the active data SIM while train mode is running. `+CGEV: NW PDN DEACT 1` / `ME PDN DEACT 1` (the data
context dropped) triggers a redial at once if the modem is registered. A `+CEREG` that reports registration after a
gap triggers a check, because that's when a dial can work. A backup check every 15 s covers what is never announced:
a modem that stopped answering, a missed announcement, a re-attach to a new address. It verifies that the context is
active and that the active data interface carries its current address. While the data is down it checks every 2 s.

Each check sends two or three AT commands, and other users of the AT channel (the LuCI dashboard, SMS) wait behind
them. That's why the backup check isn't very frequent: with the announcements it only has to catch rare cases.

The redial is `ifup wan`, the same dial path the stock watchdog uses. It never dials while another dial is running, while mobile data is switched off by hand or while
mu300-power holds the modem down. It backs off (10, 20, 40, 60 s) when dials keep failing. The stock watchdog keeps
running underneath.

**Fast AT.** mu300-linux's shell AT daemon (`mu300-atd`) waits for stray lines before every command: 0.1 s where the shell
can wait fractions of a second, a whole second where it can't. OpenWrt's busybox `ash` can't (`read: invalid
timeout`), so every AT command costs about a second. The static busybox that mu300-linux ships in `/opt/mu300/bin`
can. Fast AT changes the daemons' start lines in `/etc/init.d/mu300-atd` (the general and mobile-data channels) and
`/etc/init.d/mu300-atd-dash` (the LuCI dashboard's channels) to `/opt/mu300/bin/busybox ash /opt/mu300/bin/mu300-atd`,
and restarts those daemons once the data is up. Nothing else in the scripts changes, and `fast-at off` or
`uninstall` puts the stock lines back. On F50 Pro / u30pro_openwrt images using the native C/ucode `mu300-modemd`
bridge, Fast AT is automatically skipped as unnecessary. An mu300-linux update replaces the scripts, so at every boot
mu300-train applies it again. Measured: 200 commands on two channels at the same time got 0 mixed-up replies. See
[#4](https://github.com/daxingplay/mu300-train/issues/4); the real fix belongs in mu300-linux.

**4G only** is set through the panel's own network lock (`/usr/libexec/unisoc-modem/lock apply mode 4g`, scoped per SIM
on dual-SIM devices via `sim-scope.sh`), so *Cellular → Network locks* shows it and it survives reboots. The previous
mode for each slot is remembered and restored when 4G only or train mode goes off, unless you changed that slot's
network lock by hand in the meantime.

## Files on the device

| Path | What |
|---|---|
| `/etc/mu300/train/` | the script, the LuCI sources, `events.log` |
| `/etc/config/mu300train` | settings (`enabled`, `hsr`, `lte_only`, `interval` of the backup check) |
| `/etc/rc.local` | one line that runs `mu300-train boot` |
| `/etc/init.d/mu300-atd`, `/etc/init.d/mu300-atd-dash` | Fast AT: the daemons' start lines (mu300-linux's files) |
| `/usr/bin/mu300-train` | link to the script |
| `/www/luci-static/resources/view/mu300/train.js`, `/usr/share/luci/menu.d/luci-app-mu300-train.json`, `/usr/share/rpcd/acl.d/luci-app-mu300-train.json`, `/usr/libexec/rpcd/mu300train`, `/usr/lib/lua/luci/i18n/mu300train.zh-cn.lmo` | the LuCI page |

An mu300-linux update keeps only `/etc/config`, `/etc/mu300`, `/etc/rc.local`, `/etc/dropbear` and `/root`. So
everything lives in those, and at every boot `mu300-train boot` puts the link, the LuCI files and Fast AT back in
place.

## Uninstall

```sh
mu300-train uninstall      # train mode off, Fast AT off, LuCI page, link, config and rc.local line removed
rm -rf /etc/mu300/train    # the files themselves
```

## Translations

The catalog is `luci/po/zh_Hans/mu300train.po`. Rebuild `luci/mu300train.zh-cn.lmo` after editing it with
mu300-linux's `tools/po2lmo.py`:

```sh
python3 path/to/mu300-linux/tools/po2lmo.py luci/po/zh_Hans/mu300train.po luci/mu300train.zh-cn.lmo
```

## Credits

- [mu300-linux](https://github.com/dikeckaan/mu300-linux) by dikeckaan, which this builds on: its AT daemon,
  dial path, network locks, LuCI panel style and `po2lmo.py`.
- The HSR command comes from Unisoc's EngineerMode in the stock F50 firmware.

## License

MIT
