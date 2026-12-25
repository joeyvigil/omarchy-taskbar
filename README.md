# Taskbar

Pinned app icons for the [Omarchy](https://omarchy.org/) bar.

Click an icon to launch the app — or to focus it, if it's already open. A small
indicator under each icon shows what's running and which app you're in.

Pin and unpin from the bar itself. No config file editing.

![The taskbar in the Omarchy bar](docs/bar.png)

## Install

```bash
omarchy plugin add https://github.com/joeyvigil/omarchy-taskbar.git --enable --yes
omarchy bar move io.github.joeyvigil.taskbar --section left
```

Needs Omarchy 4+, with the built-in `omarchy.menu` plugin enabled.

## Using it

| Input | What it does |
|---|---|
| **Left click** | Launch the app, or focus it if it's already running |
| **Left click** (already focused) | Cycle to that app's next window |
| **Middle click** | Always launch a new instance |
| **Right click** | Actions: new instance, move left/right, unpin |
| **Click the `+`** | Pin an app, from a searchable list of everything installed |
| **Hover** | App name, plus window count when more than one is open |

Open an app you haven't pinned and it gets an icon too, after the pinned ones,
with the same click behaviour. That icon disappears when its last window
closes. Right-click it to keep it for good. Turn this off with
`showRunningApps` if you only want the apps you chose.

<img src="docs/picker.png" alt="Pinning an app from the bar" width="420">

Pinning through the `+` also works out how to recognise that app's windows, so
the running indicator just works — including for Omarchy web apps, which
Chromium reports under names like `chrome-discord.com__channels_@me-Default`.

## Settings

Stored inline on the widget's entry in `~/.config/omarchy/shell.json`, which
hot-reloads on save. The bar UI writes to this same place.

| Key | Default | Meaning |
|---|---|---|
| `apps` | `[]` | The pinned entries, in bar order |
| `iconSize` | `17` | Icon edge length in pixels |
| `spacing` | `2` | Gap between icons in pixels |
| `runningIndicator` | `true` | Draw the running/focused indicator |
| `dimWhenClosed` | `true` | Fade icons for apps with no open window |
| `cycleWindows` | `true` | Re-clicking a focused app advances to its next window |
| `showAddButton` | `true` | Show the trailing `+` for pinning apps |
| `showRunningApps` | `true` | Also show open apps that are not pinned |

> **Your pins survive taking the widget off the bar.** Omarchy deletes a
> widget's settings when you drag it off the bar or disable it, so the taskbar
> keeps its own copy of your pins. Add it back and they return:
> `omarchy bar put io.github.joeyvigil.taskbar --section left`. The other
> settings go back to their defaults. To clear your pins, unpin them or set
> `apps` to `[]`.

## Remove

```bash
omarchy plugin remove io.github.joeyvigil.taskbar
```

Your pins are kept in `~/.local/state/omarchy-taskbar` in case you install it
again. Delete that folder to remove them too.

## Changes

**0.4.3** — Your pins now survive taking the taskbar off the bar. Omarchy
deletes a widget's settings when you drag it off the bar or disable it, and
dragging any icon far enough is all it takes, so one slip could lose every pin.
The taskbar now keeps its own copy and puts your pins back when you add it
again. Update with `omarchy plugin update io.github.joeyvigil.taskbar`, then run
`omarchy restart shell`; the copy is made once the new version is running.
Thanks to @jmr85 for reporting this.

**0.4.2** — Icons show again instead of letters. Omarchy 4.0.3 also stopped
handing bar widgets the shell's app library, which is what had been resolving
icons; without it the taskbar fell back to the system icon theme, and anyone
whose configured theme is missing or incomplete got a letter in every slot.
The taskbar now finds icons itself, so it no longer depends on the theme being
installed. If icons are missing in other apps too, the theme itself is worth
checking.

**0.4.1** — Pinning works again on Omarchy 4.0.3. That release tightened
what plugins may write to the bar config, and the taskbar's pin, unpin, and
move actions were quietly declined: the `+` picker opened and let you choose
an app, but nothing ever stuck. Pins are now saved through the widget's own
settings entry, which is allowed on every Omarchy 4 release. Update with
`omarchy plugin update io.github.joeyvigil.taskbar` and restart the shell.
Thanks to @Macho0x for tracking this down and fixing it.

**0.4.0** — Open apps you haven't pinned now appear in the bar while they're
running, after the pinned icons, and disappear when their last window closes.
They work like any other icon: click to focus and cycle through that app's
windows, middle-click for a new instance. Right-click one to pin it for good.
Set `showRunningApps` to `false` to go back to a pinned-only strip.

**0.3.1** — Clicking a pinned icon repeatedly now really does cycle through
that app's windows. Focusing a window makes Hyprland warp the pointer to the
middle of it (`cursor:no_warps` defaults to `false`), which moved the pointer
off the icon, so the second click landed on the window instead of the bar and
cycling never got past the first window. The pointer is now put back where it
was, so repeated clicks keep landing on the icon.

**0.3.0** — Pin and unpin from the bar itself.

## More

- [Advanced configuration](docs/configuration.md) — per-app overrides, custom
  launch commands, the command-line interface, and what to do when an icon
  never lights up.
- [Development notes](docs/development.md) — layout of the code, and three
  non-obvious things about the plugin host worth knowing before changing it.

## License

MIT
