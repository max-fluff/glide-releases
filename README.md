<p align="center">
  <img src="docs/images/banner.svg" width="760" alt="glide: one mouse, keyboard and clipboard for Mac and Windows">
</p>

# glide

glide lets a Mac and a Windows PC share one mouse, keyboard and clipboard. When the cursor reaches the edge of one screen, it moves on to the other machine, and the keyboard types there.

## Download

Download the [latest release](https://github.com/max-fluff/glide-releases/releases/latest) and install it on each machine. The machines must be on the same local network or VPN.

| System | File |
|---|---|
| Windows 10 or 11 | `glide-setup-x64.exe` |
| macOS 13 or later, Apple silicon | `glide-macos-arm64.dmg` |
| macOS 13 or later, Intel | `glide-macos-x64.dmg` |

## Features

- The cursor moves between screens where they touch, the way you placed them in glide. You can connect more than two machines, each with several monitors.
- Typed text uses the input language of the keyboard you type on, so you only switch languages on that machine.
- Ctrl and Cmd can be swapped so Ctrl+C copies on both systems. You can also add your own shortcut rules, for example Cmd+Space on the Mac sends Alt+Space to the PC.
- The clipboard is shared: text, images and files. Big files are transferred when you paste them. Passwords copied from password managers stay on their machine.
- You can drag files, text and images to the edge of the screen and drop them on the other machine.
- You can send files from the right-click menu (Send to in Explorer, Services in Finder). They end up in Downloads on the other machine.
- You can see another machine's screen in a window, zoom in, and control it from there. The other machine asks its user first, unless you turned this on in General there. A machine without a monitor doesn't ask.
- You can share folders. On the other machines they show up in Explorer and Finder, and files can be opened and copied from there, but not changed.
- The mouse and keyboard of another machine also work on the Windows lock screen and in UAC prompts.
- Hotkeys switch to a machine by its number, lock the cursor on the current machine, or turn on game mode. On Windows, glide notices games by itself.
- glide can wake a sleeping machine when you move the cursor to it, if its network card supports Wake-on-LAN. It can also lock all machines when one of them locks. The others don't fall asleep while you use one of them.
- glide checks for new versions and installs them when you click Update now.

## Install

### Windows

Run `glide-setup-x64.exe`. The installer puts glide in Program Files, allows it in the firewall and starts it. It also installs a service for the lock screen and UAC prompts. Untick it if you don't need it. glide is signed with its own certificate, so the first time you install it, SmartScreen and UAC say the publisher is unknown.

If Windows lists your network as public, change it to private. Otherwise the other machines can't connect.

### macOS

Open the disk image and drag glide to Applications.

The app isn't notarized by Apple, so macOS blocks it the first time. Go to System Settings > Privacy & Security and click Open Anyway next to the message about glide. You have to do this for every version you download with a browser. Updates installed from inside glide don't need it.

Then allow glide in Privacy & Security under Accessibility and Input Monitoring, and start it again. You don't have to do this again after updates. Screen Recording is only needed to show the Mac's screen on other machines.

To paste or drop files from another machine on the Mac, or to open its shared folders, turn on glide in System Settings > General > Login Items & Extensions > File Providers. This needs macOS 15 or later.

## Getting started

1. Start glide on both machines. On the Mac it is in the menu bar, on Windows in the tray. Click Open glide to open its window.

   <img src="docs/images/menu.png" width="231" alt="glide menu in the Mac menu bar">

2. On the Machines page, the other machine shows up under Pair a machine. Click Pair. Both machines show a 6-digit code. If the codes are the same, click Confirm on both.

   After that the machine is in the list as connected:

   <img src="docs/images/machines.png" width="720" alt="Machines page with a connected Windows PC">

3. On the Screens page, drag each screen to where it is on your desk. The cursor crosses where screens touch. If it should cross only part of an edge, add a portal there: in the picture, the orange and purple bars are portals.

   <img src="docs/images/screens.png" width="720" alt="Screens page: a Windows PC with two monitors and a MacBook below them, joined by two portals">

If the other machine isn't in the list, for example over a VPN, type its IP address or name under Not in the list? on the Machines page and click Pair. Keep the Machines page open on the other machine too.

## Keyboard

The Keyboard page sets what the other machines receive when you press keys on this one: whether Ctrl and Cmd are swapped, your shortcut rules, and how the input language is switched. Some Mac text shortcuts are converted for Windows by default, for example Option+Left, which moves one word back.

<img src="docs/images/keyboard.png" width="720" alt="Keyboard page with modifier and shortcut rules">

## Hotkeys

A hotkey works on the machine whose keyboard you press it on, wherever the cursor is at the moment.

<img src="docs/images/hotkeys.png" width="720" alt="Hotkeys page">

If a key gets stuck or the cursor doesn't come back, press Ctrl+Alt+Shift+Esc (Ctrl+Option+Shift+Esc on the Mac). The keyboard and mouse go back to the machine you pressed it on.

## Shared folders

On the machine that has the folder, open General and click Add folder under Folders. On the other machines, click Folders next to that machine on the Machines page. The folders are also in the side pane of Explorer, under glide, and in the Finder sidebar, under Folders. Each machine has its own folder there, named as in glide. All paired machines can open what you share.

## Security

glide doesn't use accounts or outside servers. The machines connect to each other directly. Each machine has its own certificate, and glide only accepts input and clipboard data from machines you paired with the code. Connections are encrypted with TLS 1.3, over QUIC or over TCP when UDP is blocked.

## Limitations

- Without the glide service, other machines can't control the Windows lock screen, UAC prompts or the Ctrl+Alt+Del screen.
- A Windows PC without a monitor has no screen to show. Connect an HDMI dummy plug or install a virtual display driver.
- In the window with another machine's screen, the Windows key, Alt+Tab and Cmd+Tab still work on your own machine.
- On the Mac, glide can't tell when a game is running. Use the game mode hotkey.
- On the Mac, the cursor stays on the Mac while Secure Input is on: a password field has focus, or Secure Keyboard Entry is turned on in Terminal. The glide window says so.

## Troubleshooting

- If the machines don't see each other, check that they are on the same network and that the Windows network is set to private.
- If the cursor doesn't cross, look under the layout on the Screens page. It says what holds the cursor: a cursor lock, game mode or a full screen app.
- The Log page in the window shows what glide did. The file `glide.log` is in `%APPDATA%\glide` on Windows and in `~/Library/Application Support/glide` on the Mac.

## Reporting a problem

Open an [issue](https://github.com/max-fluff/glide-releases/issues/new/choose) and attach the part of `glide.log` from around the time it happened. The log can contain machine names and IP addresses, so remove anything you don't want to make public.

## Checking a download

Each release lists the SHA-256 of its files. To compare, run `Get-FileHash glide-setup-x64.exe` in PowerShell on Windows, or `shasum -a 256 glide-macos-arm64.dmg` in Terminal on the Mac.

## License

glide is free to use and closed source. Redistributing, modifying and reverse engineering it are not allowed. See [LICENSE](LICENSE).
