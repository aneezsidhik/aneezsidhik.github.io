# Raspberry Pi Kiosk Setup

How to set up a Raspberry Pi to boot straight into a full-screen Chromium kiosk showing
`https://aneezsidhik.github.io/`, and to come back to that page reliably after a reboot
or a power cut.

Tested on: Raspberry Pi 4 Model B, Raspberry Pi OS (Raspbian 12 "bookworm"), X11 / LXDE-pi desktop session, user `pi`.

---

## Why a launcher script is needed

Calling `chromium-browser --kiosk --app=<url>` directly from autostart has two problems:

1. **Chromium starts before the network is ready.** On boot, the desktop and Chromium come
   up ~20s after power-on, but Wi-Fi may not have an address until ~25–35s. The page fails
   to load and Chromium does not retry, so you see an error / new-tab page instead of the site.
2. **A power cut makes Chromium think it crashed.** On the next start it marks the profile
   as `exit_type: Crashed`, tries to restore old tabs from
   `~/.config/chromium/Default/Sessions` and may show a "Restore pages?" bubble.
   Deleting `~/.cache/chromium` does not fix this — the state lives in `~/.config/chromium`.

`kiosk.sh` below waits for the site to be reachable, clears the crash state and old tabs,
then launches Chromium.

---

## 1. Prerequisites

1. Install Raspberry Pi OS **with desktop**.
2. Run `sudo raspi-config` and set:
   - **System Options → Boot / Auto Login → Desktop Autologin** (logs in as `pi` automatically).
   - **Advanced Options → Wayland → X11**. This guide uses the X11 / LXDE-pi
     autostart file. On Bookworm, Pi 4/5 default to Wayland, which ignores it.
   - **Interface Options → SSH → Enable** (optional, for remote management).
3. Connect to Wi-Fi / Ethernet.
4. Make sure `curl` is installed (it is by default): `which curl`

Optional: set up key-based SSH from your computer so you can manage the Pi remotely:

```bash
ssh-keygen -t ed25519            # on your computer, if you don't have a key yet
ssh-copy-id pi@raspberrypi-3     # replace with your Pi's hostname or IP
```

---

## 2. Rotate the screen to portrait

The rotation is **not** in `/boot/config.txt`. With the KMS/FKMS graphics driver
(`dtoverlay=vc4-fkms-v3d` or `vc4-kms-v3d` in `/boot/config.txt`), the old
`display_rotate=` setting is ignored. Rotation is done by `xrandr` when the X display
starts.

**Location:** `/usr/share/dispsetup.sh`, which LightDM runs as root before the desktop
session starts. It's hooked up in `/etc/lightdm/lightdm.conf`:

```
[Seat:*]
display-setup-script=/usr/share/dispsetup.sh
```

**Contents of `/usr/share/dispsetup.sh`** (1920x1080 HDMI screen, rotated to portrait):

```sh
#!/bin/sh
if ! grep -q 'Raspberry Pi' /proc/device-tree/model || (grep -q okay /proc/device-tree/soc/v3d@7ec00000/status 2> /dev/null || grep -q okay /proc/device-tree/soc/firmwarekms@7e600000/status 2> /dev/null) ; then
if xrandr --output HDMI-1 --primary --mode 1920x1080 --rate 60.00 --pos 0x0 --rotate right --dryrun ; then
xrandr --output HDMI-1 --primary --mode 1920x1080 --rate 60.00 --pos 0x0 --rotate right
fi
fi
if [ -e /usr/share/tssetup.sh ] ; then
. /usr/share/tssetup.sh
fi
exit 0
```

The key part is `--rotate right`. Options:

| Value | Result |
|---|---|
| `normal` | Landscape (default) |
| `right` | Portrait, rotated 90° clockwise |
| `left` | Portrait, rotated 90° anti-clockwise |
| `inverted` | Landscape, upside down |

Use `left` or `right` depending on which way the monitor is mounted.

### Easiest way to set it

On the Pi's desktop, open **Menu → Preferences → Screen Configuration**, right-click the
HDMI-1 screen → **Orientation → right** (or left), then **Apply** and save. This tool
writes `/usr/share/dispsetup.sh` for you.

### Or set it by hand (e.g. over SSH)

```bash
sudo nano /usr/share/dispsetup.sh         # paste the contents above
sudo chmod +x /usr/share/dispsetup.sh
grep -q '^display-setup-script=/usr/share/dispsetup.sh' /etc/lightdm/lightdm.conf \
  || sudo sed -i 's|^#\?display-setup-script=.*|display-setup-script=/usr/share/dispsetup.sh|' /etc/lightdm/lightdm.conf
```

Check the output name and supported modes first. They may differ, e.g. `HDMI-2`, or a
different resolution:

```bash
DISPLAY=:0 XAUTHORITY=~/.Xauthority xrandr --query
```

To try a rotation straight away without rebooting:

```bash
DISPLAY=:0 XAUTHORITY=~/.Xauthority xrandr --output HDMI-1 --rotate right
```

After a reboot, `xrandr --query` should show `current 1080 x 1920` and `HDMI-1 connected primary 1080x1920+0+0 right`.

### Older Pis / OS versions: rotate in `/boot/config.txt`

On older setups that use the **legacy (non-KMS) firmware graphics driver**, rotation is
set in the boot config instead of with `xrandr`. Use this when:

- `/boot/config.txt` has **no** `dtoverlay=vc4-kms-v3d` or `dtoverlay=vc4-fkms-v3d` line
  (or it is commented out), and
- the OS is Raspbian Stretch / Buster or older (typical on Pi 3 and earlier).

**Location:** `/boot/config.txt` (on Bookworm and later, `/boot/firmware/config.txt`).

Add one of these lines, then reboot:

```
# HDMI screen
display_hdmi_rotate=1

# Official DSI touchscreen
display_lcd_rotate=1

# Older name, rotates both HDMI and LCD. Still found in many guides.
display_rotate=1
```

| Value | Result |
|---|---|
| `0` | Normal (landscape) |
| `1` | 90° (portrait) |
| `2` | 180° (upside down) |
| `3` | 270° (portrait, other way) |
| `0x10000` | Mirror horizontally |
| `0x20000` | Mirror vertically |

Notes:

- With `dtoverlay=vc4-kms-v3d` or `vc4-fkms-v3d` enabled (as on the current Pi 4), these
  settings are ignored or only partly applied. Use the `xrandr` method above instead.
  Don't use both methods at once, or the rotations can add up.
- For the official touchscreen, `lcd_rotate=2` flips the panel 180° in hardware and also
  rotates touch input. `display_lcd_rotate` does not adjust touch input.
- To check which driver is active: `grep -E '^dtoverlay=vc4' /boot/config.txt`. No output
  means the legacy driver, so use `config.txt` rotation.

---

## 3. Create the launcher: `/home/pi/kiosk.sh`

```bash
#!/bin/bash
URL=https://aneezsidhik.github.io/

# Wait up to 60s until the site is reachable
for i in $(seq 1 60); do
  curl -s --head --max-time 2 "$URL" >/dev/null && break
  sleep 1
done

# Mark last session clean and drop old tabs so Chromium won't restore them
PREFS=~/.config/chromium/Default/Preferences
[ -f "$PREFS" ] && sed -i 's/"exited_cleanly":false/"exited_cleanly":true/; s/"exit_type":"[^"]*"/"exit_type":"Normal"/' "$PREFS"
rm -rf ~/.config/chromium/Default/Sessions ~/.cache/chromium

exec chromium-browser --kiosk --app="$URL" \
  --noerrdialogs --disable-session-crashed-bubble --disable-infobars \
  --no-first-run --check-for-update-interval=31536000
```

Make it executable:

```bash
chmod +x /home/pi/kiosk.sh
```

What the Chromium flags do:

| Flag | Purpose |
|---|---|
| `--kiosk` | Full screen, no browser UI, can't be exited with normal shortcuts |
| `--app=<url>` | Open the URL as a standalone app window |
| `--noerrdialogs` | Suppress error dialogs |
| `--disable-session-crashed-bubble` | No "Chromium didn't shut down correctly" bubble |
| `--disable-infobars` | No info bars across the top |
| `--no-first-run` | Skip first-run welcome screens |
| `--check-for-update-interval=31536000` | Check for updates once a year, so the "Chromium is out of date" nag effectively never appears |

> Do **not** use `--simulate-critical-update`. It makes Chromium act as if an urgent
> update is pending and can show an update prompt.

---

## 4. Edit the autostart file

**Location:** `/home/pi/.config/lxsession/LXDE-pi/autostart`

Use the per-user file rather than the system one at `/etc/xdg/lxsession/LXDE-pi/autostart`:

- System updates can overwrite the `/etc/xdg/...` file.
- If the per-user file exists, LXDE uses it **instead of** the system file (they are not
  merged). That's why the per-user file must also include the standard desktop lines.

Create it:

```bash
mkdir -p ~/.config/lxsession/LXDE-pi
nano ~/.config/lxsession/LXDE-pi/autostart
```

Contents:

```
@lxpanel --profile LXDE-pi
@pcmanfm --desktop --profile LXDE-pi
@point-rpi

@xset s noblank
@xset s off
@xset -dpms
@xscreensaver -no-splash

@/home/pi/kiosk.sh
```

| Line | Purpose |
|---|---|
| `@lxpanel ...`, `@pcmanfm ...`, `@point-rpi` | Standard Raspberry Pi desktop (panel, desktop, cursor) |
| `@xset s noblank` / `@xset s off` / `@xset -dpms` | Stop the screen from blanking or powering off |
| `@xscreensaver -no-splash` | Start the screensaver daemon without its splash screen (keep it disabled in its settings) |
| `@/home/pi/kiosk.sh` | Start the kiosk launcher |

### Change from the old setup

If you previously had these lines in `/etc/xdg/lxsession/LXDE-pi/autostart`:

```
@rm -rf /home/pi/.cache/chromium
@chromium-browser --check-for-update-interval=1 --simulate-critical-update --kiosk --start-maximized --app=https://aneezsidhik.github.io/
```

they are replaced by the single line `@/home/pi/kiosk.sh` in the per-user file. The
`/etc/xdg/...` file can be left as is. It is ignored once the per-user file exists.

---

## 5. Test

```bash
sudo reboot
```

Then also test a **power cut** (pull the plug and reconnect). The site should load full
screen both times, with no Chromium home page or "Restore pages?" prompt.

Useful checks over SSH:

```bash
# Is Chromium running with the right flags, and how long after boot did it start?
pid=$(pgrep -o -f "chromium-browser-v7 .*--app")
tr '\0' ' ' < /proc/$pid/cmdline; echo
echo "started ~$(( $(cut -d. -f1 /proc/uptime) - $(ps -o etimes= -p $pid) ))s after boot"

# When did the network come up?
journalctl -b -o short-monotonic --no-pager | grep -m1 "leased"

# Screenshot of what is on the display
DISPLAY=:0 XAUTHORITY=~/.Xauthority scrot -o /tmp/screen.png
scp pi@raspberrypi-3:/tmp/screen.png .     # run on your computer
```

---

## Using a different URL

Change the `URL=` line at the top of `/home/pi/kiosk.sh` and reboot.
