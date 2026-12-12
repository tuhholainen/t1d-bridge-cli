# T1D Bridge cli

GameSir T1d (Tello one) as a gamepad on linux. This connects over BLE and
exposes a virtual controller through /dev/uinput. It runs as a systemd service.

## Install

    tar xzf t1d-bridge-cli.tar.gz
    cd t1d-bridge-cli
    bash install.sh

After that you can delete the folder and the archive. Turn your controller on
and check `t1d-bridge-cli logs`.

To upgrade, extract the new version and run its `install.sh`. It keeps your
config and rebuilds the venv from scratch, so you need to be online.

Also run `install.sh` again after a big OS upgrade (anything that changes the
Python version, like Buster to Bullseye). Otherwise the service won't start.

## Commands

    t1d-bridge-cli status     # is the service running?
    t1d-bridge-cli logs       # follow the log
    t1d-bridge-cli restart    # restart the service
    t1d-bridge-cli config     # edit the config, then restart
    t1d-bridge-cli pair       # lock to one controller
    t1d-bridge-cli forget     # accept any T1d again
    t1d-bridge-cli scan       # list nearby BLE devices
    t1d-bridge-cli dump       # print controller input

Commands ask for sudo themselves. `pair`, `scan` and `dump` stop the service
while they run and start it again afterwards.

## Uninstall

    t1d-bridge-cli uninstall           # keeps /etc/t1d-bridge-cli.conf
    t1d-bridge-cli uninstall --purge   # removes the config too

The apt packages are left in place.

## Requirements

Made and tested on RetroPie (Raspberry Pi OS based). It needs systemd, BlueZ, a
Bluetooth 4.0+ (BLE) adapter and Python 3.7 or newer. Other Debian-based systems
might work, but I haven't tested them. The installer uses `apt`; on Python 3.7
it installs bleak automatically.

## Pairing

By default the bridge connects to any T1d in range. If you want to lock it to one
controller (useful if there are multiple ones nearby):

    t1d-bridge-cli pair

It scans, lets you pick if more than one is found, waits for a button press
to confirm the link works. Then it saves the address in the config.
`t1d-bridge-cli forget` clears it. No Bluetooth bonding is involved, since the T1d doesn't need it.

## Config

`t1d-bridge-cli config` edits `/etc/t1d-bridge-cli.conf` and restarts the
service when you close the editor. Everything is optional and the file has
comments. The usual things people change:

- `[buttons]`: remap a button, e.g. `a = BTN_EAST`. Names are the `BTN_*` / `KEY_*`
  codes from `linux/input-event-codes.h`.
- `[output]`: `invert_lx`, `invert_ly`, `invert_rx`, `invert_ry` flip a stick, and
  `deadzone` (0 to 1, default 0.08) ignores small stick wobble.
- `profile`: the default `xbox360` makes the virtual pad look like a wired Xbox 360
  controller, so RetroPie and most games set it up on their own. Use `custom` for
  your own name and USB ids (you then map it yourself in EmulationStation).
- `[device]`: `name_prefix` and `address` choose which controller to connect to.
  `pair` fills in `address` for you.

If the config has a mistake the service stays stopped. `t1d-bridge-cli logs` or
`status` will tell you what it didn't like.

## Issues

Found a bug? Open an issue on GitHub and include the output of
`t1d-bridge-cli logs`. This is a hobby project, so no promises on timing. I'm not
accepting pull requests or other contributions.

## License

PolyForm Noncommercial 1.0.0 (see `LICENSE`). Free for personal and other
non-commercial use. Commercial use needs permission from the author.

Required Notice: Copyright 2026 Tuhholainen

Credit: packet decoding is derived from https://github.com/pors/gamesir_t1d
(MIT). See `NOTICE` for the license text.

Not affiliated with or endorsed by GameSir or Microsoft. All product names
are trademarks of their respective owners and are used only to describe
compatibility.
