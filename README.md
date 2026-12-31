<p align="center"><img src="assets/banner.png" alt="landfall" width="100%"></p>

# landfall

[![CI](https://github.com/akunbeben/landfall/actions/workflows/ci.yml/badge.svg)](https://github.com/akunbeben/landfall/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/akunbeben/landfall)](https://github.com/akunbeben/landfall/releases/latest)
[![License: MIT](https://img.shields.io/github/license/akunbeben/landfall)](LICENSE)

landfall is a tiling window manager for macOS that works like Hyprland. It reads `hyprland.conf` syntax, animates every move, and answers a command line like `hyprctl`.

https://github.com/user-attachments/assets/c7dc61be-bc41-4eca-9929-dd57157baa5e

<p align="center"><a href="https://github.com/akunbeben/landfall/releases/download/v0.5.0/demo.mp4">Download the intro in full quality</a> (24 seconds, MP4, 44 MB)</p>

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/akunbeben/landfall/main/install.sh | sh
```

You need macOS 15 or later on Apple silicon, and nothing else. The script downloads the latest release, checks it against its checksum and puts one file in `~/.local/bin`. It uses no sudo and writes only to your home folder. You can [read it first](install.sh).

It then offers to start landfall at login. After that one step is left: turn on landfall in System Settings, Privacy & Security, Accessibility. macOS 27 names that list Device Control and Data Access.

Stop other tiling managers first, such as AeroSpace, yabai or Amethyst. Two of them would fight over your windows. For AeroSpace, run `aerospace enable off`.

## First minutes

| Keys | Action |
|---|---|
| Option+Return | Open Terminal |
| Option+arrows | Move focus. Add Shift to move the window |
| Option+1 to 0 | Switch workspace. Add Shift to take the window along |
| Option+V, Option+F | Float, fullscreen |
| Option+Shift+E | Stop landfall and put every window back |

Then open `~/.config/landfall/landfall.conf`, change something and press Option+Shift+R. [All keys](#default-keys) are below.

## Start at login

```sh
landfall service install     # start now, at every login and after a crash
landfall service status      # does it run, and what does it need?
landfall service restart     # start it again after you stopped it
landfall service uninstall   # stop it and do not start it at login any more
```

- An exit that you ask for, such as `landfall kill` or Option+Shift+E, lasts until the next login or `landfall service restart`.
- The service is the launchd agent `dev.landfall.daemon`. It writes to `~/Library/Logs/landfall.log`.
- It keeps the `PATH` and the `LANDFALL_` variables of the shell that installs it. Run `landfall service install` again after you change them.
- The service needs its own Accessibility permission, also when your terminal already has one. landfall waits and starts once you allow it.

To run it without the service, type `landfall` in a terminal. The permission then belongs to the terminal, and closing the terminal stops landfall. Only one landfall can run.

## Update

Run the install command again. It replaces the file and restarts the service. Your config stays.

macOS ties the permission to the exact file, and landfall is not signed with an Apple developer certificate. So macOS can ask again after an update, or show landfall as on but not let it work. `landfall service status` tells you. Remove landfall from the Accessibility list with the minus button, run `landfall service restart` and turn it on again.

## Uninstall

```sh
curl -fsSL https://raw.githubusercontent.com/akunbeben/landfall/main/install.sh | sh -s -- --uninstall
```

This stops landfall, removes the service and the program, and keeps your config. Use `--purge` instead of `--uninstall` to remove the config, the saved layout and the log too. Then remove landfall from the Accessibility list.

## Coming from Hyprland

| You keep | macOS does not allow, or landfall does not do |
|---|---|
| `hyprland.conf` syntax: binds, window rules, variables, bezier animations | Blur, opacity, shadows or rounding of app windows |
| Dwindle, master and scrolling layouts | Windows fully off-screen. A small sliver of a hidden window stays visible |
| Numbered and special workspaces, bound to a display if you like | Native macOS Spaces. landfall has its own workspaces |
| Floating, fullscreen, maximize, pseudotiling | Resizing on every frame by default. Heavy apps stutter, so a window takes its size at once and slides |
| Mouse binds, focus follows the mouse, gradient borders | `monitor`, `env`, `source`, submaps, and binds for media keys or the scroll wheel |
| `dispatch`, `keyword`, `clients`, `--batch` and `-j`, as in `hyprctl` | An event socket like Hyprland's `socket2` |

You can start from your own `hyprland.conf`. Settings that landfall does not know are ignored. `SUPER` is the Command key, so binds on it take shortcuts away from your apps. Option (`ALT`) is the default for that reason.

landfall does not need System Integrity Protection turned off. Windows also go back to their workspace, tile and size after a restart.

## Configuration

The file is `~/.config/landfall/landfall.conf`. The first run writes the default config there.

The syntax is that of `hyprland.conf`.

```ini
$mainMod = ALT

general {
    gaps_in = 5
    gaps_out = 10
    border_size = 2
    col.active_border = rgba(33ccffee) rgba(00ff99ee) 45deg
    col.inactive_border = rgba(595959aa)
    layout = dwindle        # or master, or scrolling
}

input {
    follow_mouse = 1        # focus follows the mouse
}

animations {
    enabled = true
    live_resize = false     # landfall only
    bezier = myBezier, 0.05, 0.9, 0.1, 1.05
    animation = windows, 1, 7, myBezier
    animation = workspaces, 1, 6, default
}

bind = $mainMod, return, exec, open -na Terminal
binde = $mainMod CTRL, right, resizeactive, 40 0
bindm = $mainMod, mouse:272, movewindow
windowrule = float, class:^(com\.apple\.calculator)$
exec-once = open -a TextEdit
```

- `class` matches the bundle id or the app name. Window rules can match `class` and `title` only.
- The rule action `unmanaged` is a landfall addition. It leaves a window alone.
- `workspace = r[1-3], monitor:primary` and `workspace = r[4-10], monitor:secondary` split the workspaces between two displays. Primary is the main display in System Settings. While only one display is connected, it holds them all. Other workspace rules are ignored.
- `live_resize = false` is the default. A window takes its new size at once and only its position is animated. `true` resizes on every frame, as Hyprland looks.
- The `dwindle`, `master` and `decoration` sections are read too. `rounding = auto` follows each window’s corners when macOS reports them. Set a radius in points to override it, or use `0` for square borders.
- Settings that landfall does not support are ignored without an error. This includes `monitor`, `env`, `source` and `resize_on_border`.
- A key can have several binds. They all run, in the order of the file. `unbind = MODS, key` takes back the ones above it.
- `bindm` needs at least one modifier.
- Binds for media keys, the scroll wheel and switches are skipped. So are binds inside a `submap`.
- Rules in front of a command, as in `exec, [workspace 2 silent] kitty`, are ignored. The command runs.
- Lines that cannot be parsed are reported with their line number and skipped.

Apply changes with `landfall reload`.

landfall remembers which workspace, tile and size every window has, and puts them back after a restart. For a minute after the start, an app that was relaunched gets its old place too. The file is `~/.local/state/landfall/session.json`. It holds app names but no window titles. To start fresh, stop landfall and delete it.

`LANDFALL_CONFIG` sets another config path. `LANDFALL_SOCKET` sets another socket path for both the daemon and the commands. Keep it short, because macOS limits it to about 100 bytes.

## Default keys

The main modifier is Option. Command is left for app shortcuts. A bound key no longer reaches apps, so Option+arrows stop working as text shortcuts.

| Keys | Action |
|---|---|
| Option+Return | Open Terminal |
| Option+Q | Close window |
| Option+V | Toggle floating |
| Option+F | Fullscreen |
| Option+Shift+F | Maximize |
| Option+T | Toggle split direction |
| Option+P | Toggle pseudotiling |
| Option+Tab, Option+Shift+Tab | Next or previous window |
| Option+arrows or H J K L | Move focus |
| Option+Shift+arrows or H J K L | Move window |
| Option+Ctrl+arrows or H J K L | Resize window |
| Option+1 to 0 | Switch to workspace 1 to 10 |
| Option+Shift+1 to 0 | Move window to workspace 1 to 10 |
| Option+left drag | Move window |
| Option+right drag | Resize window |
| Option+S | Show or hide the `magic` scratchpad |
| Option+Shift+S | Move window to the `magic` scratchpad |
| Option+period | Scrolling layout: scroll one column |
| Option+comma | Scrolling layout: swap the column with the one on its left |
| Option+R | Scrolling layout: next preset column width |
| Option+Shift+R | Reload the config |
| Option+Shift+E | Exit landfall |

System Settings and Calculator float by default.

## Windows and the mouse

- Dragging a tiled window by its title bar onto another tile swaps the two on release.
- Dragging the edge of a tiled window resizes the split on release.
- A tiled window that resizes itself, for example with the zoom button, is put back on its tile. If the app insists on its size, landfall leaves it.
- A floating window stays above the tiles when the focus moves by key or by mouse movement. A click on a tile brings that tile to the front.
- A special workspace is a scratchpad that opens on top of the current workspace.
- On an empty workspace no window has the keyboard.

## Scrolling layout

`layout = scrolling` puts windows in columns on an endless horizontal strip, like Hyprland's scrolling layout. The screen shows a part of the strip, and the strip scrolls so the focused column is in view. Switch at run time with `landfall dispatch setlayout scrolling`.

- A new window gets its own column after the focused one. A single column fills the screen.
- The `scrolling { }` section takes Hyprland's options: `column_width`, `fullscreen_on_one_column`, `focus_fit_method`, `follow_focus`, `follow_min_visible`, `explicit_column_widths`, `wrap_focus`, `wrap_swapcol` and `direction`.
- `layoutmsg` takes Hyprland's messages: `move`, `colresize`, `fit`, `fit_into_view`, `center`, `focus`, `promote`, `expel`, `consume`, `consume_or_expel`, `swapcol` and `inhibit_scroll`.
- The window rule `scrolling_width 0.5` sets the starting column width of a window.
- A column that is partly in view is cut off by the screen edge. A column that is fully out of view is parked in a bottom corner on its side, because macOS does not allow a window fully off-screen.
- `direction = up` and `down` act as `right`. A fullscreen window leaves fullscreen when focus moves away. Pseudotiling is ignored in this layout.

## Command line

`landfall <command>` sends a request to the running landfall.

| Command | Result |
|---|---|
| `dispatch <name> [args]` | Run a dispatcher |
| `clients`, `workspaces`, `monitors` | List them |
| `activewindow`, `activeworkspace` | Show the current one |
| `binds` | List key and mouse binds |
| `getoption <name>` | Show a config value |
| `keyword <name> <value>` | Change a value until the next reload |
| `reload` | Read the config again |
| `kill` | Stop landfall |
| `stats`, `stats reset` | Show or clear timing statistics |
| `version` | Show the version that runs |
| `--batch "a ; b"` | Run several requests |

`landfall --version` shows the version of the program itself. `landfall service` is described under [Start at login](#start-at-login).

Add `-j` for JSON output from queries and `stats`.

```sh
landfall dispatch workspace 3
landfall dispatch movetoworkspace special:notes
landfall dispatch focuswindow class:TextEdit
landfall keyword general:gaps_in 8
landfall --batch "dispatch workspace 2 ; dispatch togglefloating"
```

`focuswindow` takes `class:REGEX`, `title:REGEX` or `address:0xHEX`.

## Try it safely

`LANDFALL_DRY=1` watches and decides but never touches a window, a key or the mouse. Run `landfall clients` in another terminal to see what it would manage.

`LANDFALL_ONLY` limits landfall to some apps. It takes a comma-separated list of app names, bundle ids or `pid:N`. Other windows are left alone.

```sh
LANDFALL_ONLY=Terminal,com.apple.TextEdit landfall
```

## How it works on macOS

- landfall is not a compositor. It moves other apps' windows through the Accessibility API.
- Hidden workspaces are parked in a bottom corner of the screen. A small sliver stays visible because macOS does not allow a window fully off-screen.
- A window that leaves the view slides along its row to the screen edge, then jumps to its corner. A window that enters slides in along its row.
- Borders are separate overlay windows drawn around each app window.
- App windows get no blur, opacity, shadows or rounding from landfall.
- Native macOS Spaces are not used.
- By default an animation moves a window but does not resize it step by step. Resizing a browser or another heavy app on every frame stutters on macOS. `live_resize = true` turns it on anyway.

## Speed

Measured on a MacBook Air M4 at 60 Hz with `scripts/e2e.sh` and `scripts/realapps.py`. Positions are read from the window server, not from landfall.

| What | Median | Worst |
|---|---|---|
| Key press to the first real window change, animations on | 4.0 ms | 6.4 ms |
| Key press to the first real window change, animations off | 4.7 ms | 16.0 ms |
| Key press to the first real change of a scroll step | 8 to 13 ms | 24 ms |
| An unbound key reaching the app, for comparison | 0.7 ms | |

- Swaps, workspace switches and scrolls run at 58 to 60 window positions per second, with no dropped frame and no step back.
- With real apps (Brave, Ghostty, Terminal, TextEdit) a layout change runs at 54 to 62 positions per second.
- The keys are synthetic and timed at the system input tap. Keyboard hardware delay is not included.
- An idle landfall uses 0.0 % CPU and about 29 MB of memory.
- `landfall stats` shows the same kind of numbers for your own session.

## Known issues

- A Chromium browser sometimes takes only about 30 position updates per second during a workspace switch. The delay is inside the browser, which waits for the window server after each move. Other apps in the same switch keep 60.
- An app with a minimum size larger than its tile overlaps its neighbour. Brave refuses less than 500 by 375 points, which shows with four windows on a small screen.
- Beside an app that needs 80 ms for every resize, single swaps on a 75 Hz display drop to 66 to 69 positions per second.
- Tested with one 60 Hz display, and with two: a 75 Hz main display above the built-in 60 Hz one. Displays side by side, more than two displays and 120 Hz are not tested. Smoothness was measured on the main display only.

## Security

landfall needs Accessibility permission to move windows and sees key presses to find your binds. It stores none and never uses the network. [SECURITY.md](SECURITY.md) says what else to know and how to report a problem.

Releases are built by [a public workflow](.github/workflows/release.yml), not on someone's computer. If you have the GitHub CLI, you can check a download:

```sh
gh attestation verify landfall-macos-arm64.tar.gz -R akunbeben/landfall
```

## Contributing

Bug reports and changes are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) says how to build landfall from source, test it and send a change. It is written in [Blood](https://github.com/anomalyco/blood) with a thin C shim.

## License

[MIT](LICENSE)
