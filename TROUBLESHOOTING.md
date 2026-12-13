# iOS Simulator MCP - TROUBLESHOOTING

If you encounter errors or issues using this MCP server, try the following troubleshooting steps before reporting a bug:

## 1. Prerequisites
- **macOS Only:** This server only works on macOS with Xcode and iOS simulators installed.
- **IDB Tool:** Ensure [Facebook IDB](https://fbidb.io/) is installed and available in your PATH.
- **Node.js:** Make sure Node.js is installed and up to date.

## 2. Installing IDB 

The installation section in [IDB](https://fbidb.io/docs/installation/) is a little out of date. Since [python environments are famously borked](https://xkcd.com/1987/), here are some ways to install that are hopefully compatible with your existing python install.

IDB has two parts: `idb_companion` (a native binary, installed with Homebrew) and the `fb-idb` Python client (the `idb` command).

### Using Homebrew + uv (recommended)

1. Install the companion. Homebrew 7 refuses formulae from third-party taps until you trust them, hence the `brew trust` step:
   ```sh
   brew tap meta/fb
   brew trust --formula meta/fb/idb-companion
   brew install idb-companion
   ```
   If you already have it, run `brew upgrade idb-companion`, then `idb kill` so the old companion process stops serving your simulators. Old companions (e.g. 1.1.8) break `ui_type` with `method: "paste"`. (The tap was `facebook/fb` before GitHub renamed the organization to `meta`.)
2. Install the client with [uv](https://docs.astral.sh/uv/), which keeps it in its own environment:
   ```sh
   brew install uv
   uv tool install --python 3.12 fb-idb
   ```
3. Make sure `~/.local/bin` is in your PATH (`uv tool update-shell` adds it), then verify:
   ```sh
   idb list-targets
   ```

### Getting idb 1.8.0 (typing on any keyboard layout)

`ui_type` types on the simulator's keyboard layout (AZERTY, QWERTZ, …) only when **both** `fb-idb` and `idb_companion` are 1.8.0 or later. As of December 2026, 1.8.0 is published only on the [v1.8.0 GitHub release](https://github.com/meta/idb/releases/tag/v1.8.0): PyPI and the `meta/fb` tap still offer 1.7.x. Until they catch up (then `uv tool upgrade fb-idb` and `brew upgrade idb-companion` are enough), install it from the release (Apple silicon):

1. The client:
   ```sh
   uv tool install --python 3.12 --force https://github.com/meta/idb/releases/download/v1.8.0/fb_idb-1.8.0-py3-none-any.whl
   ```
2. The companion, checked against its published checksum:
   ```sh
   mkdir -p ~/.local/share/idb-companion-1.8.0 && cd ~/.local/share/idb-companion-1.8.0
   curl -fLO https://github.com/meta/idb/releases/download/v1.8.0/idb-companion.macos-arm64.tar.gz
   curl -fLO https://github.com/meta/idb/releases/download/v1.8.0/idb-companion.macos-arm64.tar.gz.sha256
   shasum -a 256 -c idb-companion.macos-arm64.tar.gz.sha256 && tar -xzf idb-companion.macos-arm64.tar.gz
   ```
3. Point the client at it by adding `"IDB_COMPANION_PATH": "/Users/<you>/.local/share/idb-companion-1.8.0/idb_companion"` to the server's `env` in your MCP configuration (the `idb` client reads it when it starts a companion), then run `idb kill` so the old companion stops serving your simulators.

The `ui_type` response says which path ran: `typed on the simulator's hardware keyboard layout` means both parts are 1.8.0.

Homebrew's Python refuses `pip install --user fb-idb` with `error: externally-managed-environment` (PEP 668), so use uv as above or pip with a Python you manage yourself (asdf below).

### Using asdf (Python version manager)

1. Install [asdf](https://asdf-vm.com/):
   ```sh
   brew install asdf
   ```
2. Add the [Python plugin](https://github.com/asdf-community/asdf-python), install Python, set to global version (see asdf docs for [set](https://asdf-vm.com/manage/versions.html#set-version) and [global](https://asdf-vm.com/guide/getting-started-legacy.html#global) to do isolated installs):
   ```sh
   asdf plugin add python
   asdf install python latest
   asdf global python latest
   asdf set python <latest-version> -u
   asdf reshim
   ```
3. Install idb using pip:
   ```sh
   python -m pip install --user fb-idb
   ```
4. Ensure your user base binary directory is in your PATH (often `~/.local/bin`):
   ```sh
   export PATH="$HOME/.local/bin:$PATH"
   # Add the above line to your ~/.zshrc or ~/.bash_profile for persistence
   ```
5. Verify installation:
   ```sh
   idb -h
   ```

## 3. Common Issues & Fixes

### "No booted simulator found"
- Open Xcode and boot an iOS simulator manually.
- Run `xcrun simctl list devices` to verify a simulator is booted.

### "idb: command not found" or IDB errors
- Follow the install steps above (Homebrew + uv, or asdf).
- Ensure `idb` is in your PATH: try running `idb list-targets` in your terminal. If your MCP client doesn't see `~/.local/bin` (`spawn idb ENOENT`), set `IOS_SIMULATOR_MCP_IDB_PATH` to the full path of `idb`.

### Permission or File Errors
- Ensure you have permission to write to the output path (e.g., for screenshots or recordings).
- Try using a path in your home directory or `~/Downloads`.

### `ui_type` with `method: "paste"` is slow or fails on newer iOS 27 simulators
Some simulator runtimes (seen on iOS 27.2) cannot show iOS's "Allow Paste" prompt, so pasting with Cmd+V does nothing. The server then pastes with the Paste item of the field's edit menu, which takes about 8 to 13 s per call. If that fails too, or to make pasting faster:
- Keep Xcode's Device Hub open and showing that simulator: Cmd+V then pastes without a prompt. (While Device Hub shows a different simulator, the clipboard of this one can get stuck; see below.)
- Or allow pasting for the app in the simulator's privacy database (this edits simulator data directly; replace the UDID and bundle ID, and call `ui_type` with `method: "paste"` in the app once first, which creates the row; if the command prints `0`, the row does not exist yet):
  ```sh
  sqlite3 ~/Library/Developer/CoreSimulator/Devices/<udid>/data/Library/TCC/TCC.db \
    "UPDATE access SET auth_value=2 WHERE service='kTCCServicePasteboard' AND client='<bundle id>'; SELECT changes()"
  ```
- Or upgrade to idb 1.8.0 ([above](#getting-idb-180-typing-on-any-keyboard-layout)): the default `method: "auto"` then types most text instead of pasting it.

### `ui_type` with `method: "paste"` says the simulator clipboard did not take the text
The simulator pasteboard can get stuck: `xcrun simctl pbcopy` succeeds but the clipboard keeps its old content. Reboot the simulator, then run `idb kill`. This was seen while Xcode's Device Hub was open and showing a different simulator, and rebooting alone did not help then: quit Device Hub (or have it show this simulator) before rebooting.

### `ui_type` types the wrong characters on a non-US keyboard
For example `mobiletest@example.com` arrives as `,obiletest2exq,ple:co,` on French AZERTY. If the response says `typed as US keyboard keys`, your idb is older than 1.8.0 (or `IOS_SIMULATOR_MCP_LAYOUT_TYPING` is `off`), so text is typed as US key positions:
- Upgrade both parts of idb to 1.8.0 ([above](#getting-idb-180-typing-on-any-keyboard-layout)), then run `idb kill`.
- Or use `method: "paste"`, with `replace: true` to replace what was typed wrong.

If the response says `typed on the simulator's hardware keyboard layout` and the characters are still wrong, the app was launched before the keyboard changed: an app types on the layout it was launched with. Relaunch it (`terminate_app`, then `launch_app`). With Japanese, Chinese or Korean input modes, the input method rewrites typed keys; use `method: "paste"`.

### `ui_type` says `typed as US keyboard keys` although `idb` is 1.8.0
The `fb-idb` client is new but the `idb_companion` serving the simulator is older. That client then types US keys without any error, so the server checks and falls back to US keys and pasting. Check both parts:
- `uv tool list` (or `pip show fb-idb`) for the client, and the companion that `IDB_COMPANION_PATH`, or else `which idb_companion`, points to.
- Upgrade the companion, then run `idb kill`: a companion that is already running keeps serving the simulator until it stops. The server checks again a minute later, so it need not be restarted.

With a 1.8.0 companion and an older client, the result is the same and the fix is to upgrade the client.

### `ui_type` with `method: "type"` loses the last character
idb 1.8.0 often drops a final character typed with a dead key (`é` on a US layout, `ñ` or `^` on French), most of the time on iOS 26.2 and sometimes on iOS 27.2. A character typed with a dead key earlier in the text is kept. The default `method: "auto"` pastes text that ends in such a character; with `method: "type"`, retype the last character or use `"auto"`.

### Simulator UI Not Responding
- Restart the simulator and try again.
- Quit and relaunch Xcode if needed.
- Prompt AI to check dimensions of the simulator screen and adjust coordinates to it. Screenshots have 3x resolution and this may result in incorrect position of screen presses.

## 4. Still Stuck?
- Check the [README](./README.md) for setup and usage instructions.
- If the problem persists, [open an issue](https://github.com/joshuayoes/ios-simulator-mcp/issues) and include the error message and steps to reproduce.

