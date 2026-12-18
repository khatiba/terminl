# Terminl

This is _not_ yet another terminal, it's a swizzled version of the stock macOS Terminal with a few QOL improvements that would make it good enough to be the default goto (IMO). I like my setup to be as simple and default as possible to lower friction when sitting down to work.

Dear Apple, since Tahoe, Terminal is near perfect, there are just a couple annoyances that would make it just right. The terminal interface is quickly becoming the new web browser of our time and the macOS stock Terminal has the potential to dominate. The code is tiny, can we at least have the window sizing and resizing fixes when opening a split, search or tabs? That would be enough, the rest is just aesthetics.


## Stock

<p>
  <img src="https://akhatib.s3.us-west-2.amazonaws.com/assets/stock-window-sizing.gif" alt="Patched Terminal" width="49%">
  <img src="https://akhatib.s3.us-west-2.amazonaws.com/assets/stock-terminal.png" alt="Stock Terminal" width="49%">
</p>


## Patched

<img src="https://akhatib.s3.us-west-2.amazonaws.com/assets/patched-terminal.png" alt="Patched Terminal">

<img src="https://akhatib.s3.us-west-2.amazonaws.com/assets/command-palette.png" alt="Command Palette">

### 1. Chromeless titlebar

The stock titlebar color is ugly and it's trivial now to make titlebar transparent so the window background shows through seamlessly.

### 2. Tab bar in the titlebar

Vertical space is already scarce so just put the tabs in the titlebar. It's still the real `NSTabBar`, so dragging, reordering, the new-tab button and the context menus keep working. While tabs are showing, the window title and proxy icon are hidden. With only one tab, the regular title comes back.

### 3. Consistent window size

- Normally Terminal resizes the window when the tab bar appears or disappears and it's jarring, especially when the window is maximized.
- Zoom (green button / double-click the titlebar) fills the whole visible screen, not a size rounded down to whole character cells which leaves a gap on the right and bottom.

### 4. Command palette

Press `Cmd+Shift+P` to fuzzy search the enabled menu items and run one without leaving the keyboard. Each result shows its menu path and shortcut, so it's also a handy way to learn the shortcuts.

### 5. Mac-style line editing

- `Cmd+←` / `Cmd+→` jump to the start / end of the line
- `Opt+←` / `Opt+→` move by word
- `Cmd+Backspace` clears the line

These send emacs-style keys (`^A`, `^E`, `ESC b/f`, `^E^U`) to the shell, so they don't work in zsh's vi mode.

### 6. OSC 52 clipboard

Programs can copy to your Mac clipboard with the OSC 52 escape sequence, including vim and tmux over ssh. Stock Terminal ignores it. Programs can only write to the clipboard, not read it, and copies over 1 MB are dropped. In tmux, turn it on with `set -g set-clipboard on`.

### 7. OSC 9 / 777 notifications

Programs can post a macOS notification with an escape sequence, including over ssh:

```sh
long-build; printf '\e]9;build done\a'            # title is the tab title
printf '\e]777;notify;Deploy;prod finished\a'      # explicit title and body
```

A notification only appears when that tab isn't the one in front. Clicking it brings the tab forward. Terminal asks for notification permission on first launch. In tmux, wrap the sequence in tmux passthrough (`set -g allow-passthrough on`).

### 8. OSC 9;4 progress

Programs that report progress with the ConEmu sequence (also used by Windows Terminal and Ghostty) get a progress ring in their tab and a bar on the Dock icon:

```sh
printf '\e]9;4;1;40\a'   # 40%
printf '\e]9;4;3\a'      # busy, no percentage
printf '\e]9;4;2;70\a'   # error at 70% (red); 4 is paused (yellow)
printf '\e]9;4;0\a'      # clear
```

The Dock shows the most urgent tab: error, then paused, then the lowest percentage. The ring only shows while the tab bar is visible. Progress clears itself after 15 s without an update, in case the program dies. In tmux, use passthrough as above.

This small dylib patches Terminal.app but must make a copy, swizzle and re-sign, but other than that, it's stock Terminal.

> [!WARNING]
> This will look bad with transparent background, best to use solid color background.

## Install

```sh
curl -fsSL https://github.com/khatiba/terminl/releases/latest/download/install.sh | sh
```

> [!NOTE]
> Terminl.app keeps the stock bundle identifier (`com.apple.Terminal`), so it shares preferences with Terminal.app. Your profiles, themes, fonts and settings carry over, and any changes you make in one show up in the other.


##### Uninstall

```sh
curl -fsSL https://github.com/khatiba/terminl/releases/latest/download/install.sh | sh -s -- --uninstall
```

## Requirements to Build

- macOS on Apple Silicon
- clang (`xcode-select --install`)

All the code is in `terminl.m`

Note: a macOS update can break this since it uses private AppKit view classes and Terminal internals (`TTView`, `TTWindow`, `TTWindowController`, `NSTabBar`, etc.)


## Usage

```sh
make build      # build terminl.dylib
make debug      # build terminl-debug.dylib (logs to stderr with TERMINL_DUMP=1)
make install    # build, then create ~/Applications/Terminl.app with the dylib injected
make uninstall  # remove ~/Applications/Terminl.app
make clean      # delete build output
```

`install` copies `/System/Applications/Utilities/Terminal.app`, puts `terminl.dylib` in `Contents/Frameworks`, adds `DYLD_INSERT_LIBRARIES` to the app's `LSEnvironment`, and ad-hoc re-signs the bundle.

Once macOS updates Terminal, run `make install` again so the copy picks up the new version.
