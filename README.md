# vnc-single-display

Give a screen-sharing client **one normal desktop instead of a sprawling multi-monitor canvas** — automatically, for the duration of the session.

When a VNC or Screen Sharing client connects to a Mac with several displays, the server sends the bounding box of *all* of them. On a laptop with an external monitor that usually means a huge, oddly shaped canvas: tiny windows, wasted space, and a lot of panning on the client side. This watches for an incoming connection, mirrors the displays so the client sees a single screen, and puts the original layout back when the session ends.

Mirroring **merges** the desktops, so nothing becomes unreachable — every window you had open is still there. That is the difference from just capturing the main display.

Works on any Mac with more than one display. No root, no kernel extension, no third-party dependency.

---

## Contents

- [Why you might want this](#why-you-might-want-this)
- [The macOS bug it also fixes](#the-macos-bug-it-also-fixes)
- [Install](#install)
- [Usage](#usage)
- [How it works](#how-it-works)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [Uninstall](#uninstall)

---

## Why you might want this

Two reasons, and you only need one of them.

**1. Multi-monitor over VNC is miserable.** The client receives one framebuffer covering every display. A 16″ laptop plus a 34″ ultrawide becomes a canvas several thousand pixels across with dead space in the corners, scaled down to fit a phone or an iPad. Most clients can select a single display once connected, but that is a per-session chore and you still lose the windows on the other screen.

**2. On some layouts the connection does not work at all.** See below.

## The macOS bug it also fixes

If your external display sits **above or to the left** of your built-in display, and the two have **different backing scale factors** (a Retina built-in at 2× next to a standard external at 1× is the common case), Apple's screen-sharing server can fail outright: the client authenticates successfully and is disconnected roughly two seconds later, every time.

The cause is a coordinate-space mix-up. The capture framebuffer is built from the union of all active displays, but the agent only resolves a secondary display's pixel-space origin by chaining from a **horizontally adjacent** neighbour. A display with no such neighbour falls back to reusing its point-space origin as if it were a pixel-space origin:

```
index 0 display 1  width 1800 3600  height 1169 2338  res 2.0   x=0     y=0      know actual 1 1
index 1 display 5  width 3440 3440  height 1440 1440  res 1.0   x=-809  y=-1440  know actual 0 1
no monitor to the left, so set actual X to virtual X  device 1 x = -809
device 1 actual 0     0     2338 3600      <- pixels
device 5 actual -1440 -809  0    2631      <- points, never converted
all displays global rect = -1440 -809 2338 3600
```

That union takes its origin from one space and its size from the other. The daemon and its agent then compute different tile grids for the same shared-memory buffer — 276 tiles per row against 552, differing by exactly the built-in display's backing scale — the buffer is allocated for the main display's area alone, and every frame read fails:

```
SSAgent_ReadScreenDataIntoSharedMemory_rpc failed, unknown error code
reached eof
read error 3 No such process
```

Mirrored, all displays share one origin, there is nothing left to convert, and the numbers agree:

| | extended | mirrored |
|---|---|---|
| `displayCount` | 2 | 1 |
| origin resolved (`know actual`) | `0 1` — fallback taken | `1 1` |
| `all displays global rect` | `-1440 -809 2338 3600` | `0 0 2338 3600` |
| `tilesPerRow` (daemon / agent) | 276 / 552 | 225 / 225 |
| failed frame reads | 4+ per attempt | 0 |
| session length | ~2 s | unlimited |

Verified on macOS 26.6.2 (25G83), Apple silicon. The related class of arrangement bug in Apple's screen sharing has been [reported by Edovia since 2020](https://help.edovia.com/en/screens-5/troubleshooting/multiple-displays-arrangement/) without a fix.

The other workarounds — unplug the monitor, or rearrange it side by side — require giving up the layout you wanted. This does not.

## Install

Requires the Xcode command line tools (`xcode-select --install`) for `swiftc`.

```bash
git clone https://github.com/lucheol/vnc-single-display.git
cd vnc-single-display
./install.sh
```

That builds the helper, installs it to `~/.local/bin`, and loads a launch agent that starts at login. Nothing is written outside your home directory and nothing runs as root.

To install somewhere else:

```bash
PREFIX=/usr/local ./install.sh
```

## Usage

There is nothing to do. Connect as usual; the layout collapses for the session and comes back afterwards.

The helper is also useful on its own:

```bash
vncdisplay status        # show every display, its origin, resolution and scale
vncdisplay mirror        # collapse to a single display now
vncdisplay unmirror      # restore the previous layout
vncdisplay is-mirrored   # exit 0 if mirrored, 1 if not, 3 if the displays are asleep — for scripting
```

Example:

```
$ vncdisplay status
state: extended
id=1    MAIN      origin=(    0,     0) pt=1800x1169 px=3600x2338 scale=2.0 mirrorsDisplay=0
id=5    secondary origin=( -809, -1440) pt=3440x1440 px=3440x1440 scale=1.0 mirrorsDisplay=0
```

Watch what the agent is doing:

```bash
tail -f ~/Library/Logs/vnc-single-display.log
```

```
2026-09-11 00:16:07  watcher started (port 5900, stable 8s, grace 5s)
2026-09-11 00:16:07  MIRROR ON
2026-09-11 00:17:04  MIRROR OFF - original layout restored after a 46s session
```

## How it works

`vncdisplay` calls `CGConfigureDisplayMirrorOfDisplay` to point every secondary display at the main one, and passes the null display to undo it. That is public CoreGraphics API — the same thing the Displays pane does.

The watcher decides when:

- **Connect** is detected from the system log, on `screensharingd` accepting a socket. The window between that and the first frame read is about one second, so polling alone reacts too late.
- **Disconnect** is detected the same way, on the daemon closing a viewer, and confirmed against `netstat` for established connections on port 5900 so the decision rests on real socket state rather than log semantics. It has to be `netstat` and not `lsof`: the screen-sharing daemon runs as root, and an unprivileged `lsof` cannot list another user's sockets, so it reports no viewers even while a session is live.

When the last viewer goes away, how long it waits depends on how long that viewer was there:

- **A session that lasted at least `VNCSD_STABLE` seconds** (8 by default) was a session somebody used, so closing it was deliberate and the layout comes back at once.
- **A shorter one** was a handshake that broke, and the client is about to try again. The mirror is held for `VNCSD_GRACE` seconds so the retry lands on a layout that works instead of the broken one.

A real session ends in one case and the connect-fail-retry loop in the other, and the two are far apart in practice — failed attempts die in under two seconds, while a session you actually used runs for as long as you were using it.

Restoring is treated as the hard requirement, with four independent guards:

1. The grace period above, which only delays the restore after a session too short to have been used.
2. An **ownership flag** on disk. The watcher restores only a mirror *it* created — a layout you mirrored yourself is left alone.
3. An **exit trap**, so being killed or logged out restores the layout on the way down.
4. A **startup reconcile**. If the flag survives a crash or a reboot, the next start finds it with no viewer connected and undoes it immediately.

`uninstall.sh` restores the layout before removing anything, so uninstalling cannot strand you mirrored either.

### Known limitation

Mirroring merges the desktops, so **window positions are not preserved**. Windows that were on the external display end up on the merged desktop and stay where macOS puts them after restoring. Nothing is lost or unreachable — but if you rely on a precise window arrangement, that arrangement will not survive a session.

## Configuration

Environment variables, read by the watcher. Set them in the launch agent at `~/Library/LaunchAgents/io.github.lucheol.vnc-single-display.plist` under `EnvironmentVariables`, then reload with `launchctl kickstart -k gui/$(id -u)/io.github.lucheol.vnc-single-display`.

| Variable | Default | Meaning |
|---|---|---|
| `VNCSD_PORT` | `5900` | TCP port watched for viewers |
| `VNCSD_GRACE` | `5` | Seconds to hold the mirror after a session shorter than `VNCSD_STABLE`, so a retry is not stranded |
| `VNCSD_STABLE` | `8` | A session at least this long counts as deliberate, and restores immediately when it ends |
| `VNCSD_BIN` | `~/.local/bin/vncdisplay` | Path to the helper |
| `VNCSD_LOG` | `~/Library/Logs/vnc-single-display.log` | Activity log |
| `VNCSD_STATE_DIR` | `~/.local/state/vnc-single-display` | Ownership flag location |

Raise `VNCSD_GRACE` if your client is slow to retry after a failed attempt. Lower `VNCSD_STABLE` if your sessions are short and you want them treated as deliberate anyway.

## Troubleshooting

**The first connection attempt still fails.** Expected on affected layouts. Detection is fast but reconfiguring displays takes longer than the one-second window the server allows, so the first attempt can lose the race. By then the layout is already collapsed and the reconnect succeeds. Most clients retry on their own.

To remove the race entirely, collapse the layout *before* opening the client — for example an iOS Shortcut that runs `ssh your-mac '~/.local/bin/vncdisplay mirror'` and then launches it.

**Nothing happens on connect.** Check the agent is running and read the log:

```bash
launchctl print gui/$(id -u)/io.github.lucheol.vnc-single-display | grep state
tail -20 ~/Library/Logs/vnc-single-display.log
```

**It says it is leaving the layout alone.** The displays were already mirrored when the connection arrived, so the watcher takes no ownership and will not restore anything. That is deliberate.

**Stuck mirrored.** `vncdisplay unmirror` fixes it immediately. If it keeps happening, the log will say which guard failed.

**Nothing happens on connect, and the log repeats `MIRROR OFF FAILED - still mirrored`.** The ownership flag outlived the mirror it described: something restored the layout without the watcher noticing, and the watcher keeps retrying a restore that has nothing left to undo. Because it will not mirror a layout it believes it already owns, every later connection is skipped. The watcher now mirrors again whenever it owns a layout that reads as extended, so the next connection is collapsed as usual. To clear it by hand, remove `~/.local/state/vnc-single-display/owned-by-watcher` and restart the agent with `launchctl kickstart -k gui/$(id -u)/io.github.lucheol.vnc-single-display`.

**Stuck mirrored after the Mac slept during a session.** While the displays sleep, macOS reports a mirrored secondary as mirroring nothing, and holds any reconfiguration until wake. Older versions took that reading at face value, dropped the ownership flag, and on wake found a mirror they no longer owned — logged as `ownership flag cleared - the layout was no longer mirrored` followed by `MIRROR ON FAILED`. The watcher now makes no decision while the displays are asleep and restores after they wake. Run `vncdisplay unmirror` once to recover from an older version.

**Restoring feels slow.** Closing a session that ran for at least `VNCSD_STABLE` seconds restores the layout immediately. If yours are shorter than that, they are being treated as failed attempts and held for `VNCSD_GRACE`; lower `VNCSD_STABLE`.

**Non-standard port.** If screen sharing runs somewhere other than 5900, set `VNCSD_PORT`.

## Uninstall

```bash
./uninstall.sh
```

Restores the layout, unloads the agent, removes the binaries. Logs are kept.

## License

[GNU General Public License v3.0](LICENSE).

This is free software and it stays that way. You may use it, study it, change it
and share it, including at work and including for money. What you may not do is
make it proprietary: anything you distribute that is built on this has to ship its
own source under the GPL too, so no closed-source product can be carved out of it.
