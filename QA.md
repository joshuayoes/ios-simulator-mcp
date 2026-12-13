# Quality Assurance

A manual release scenario: one scripted agent transcript that exercises every
tool against a real booted simulator. Paste it into an MCP client configured
with this server (see [TESTING.md](TESTING.md) for the harness setup and
`--strict-mcp-config` isolation) and judge the transcript by eye.

This is deliberately **version-agnostic**: it targets the Settings app (the
most stable built-in across iOS releases) and describes intent rather than
exact labels or coordinates. If a step's label doesn't exist on your iOS
version, substitute the nearest equivalent — the point is that each tool gets
one real exercise, not that the script replays byte-for-byte.

**Preconditions:** one simulator booted, **portrait orientation** (coordinate
handling under rotation is inconsistent until issue #49 is fixed), idb
installed.

## Release scenario: Settings app

1. Call `open_simulator` to bring the Simulator app to the foreground.
2. Call `get_booted_sim_id` and note the UDID.
3. Call `record_video` to start a recording of the session.
4. Call `launch_app` with `{ "bundle_id": "com.apple.Preferences", "terminate_running": true }` so the run starts from the Settings root screen.
5. Call `ui_describe_all` and confirm a parseable accessibility tree for the Settings root.
6. Call `ui_find_element` with `{ "search": ["General"], "type": "Button" }` and note the returned frame.
7. Call `ui_describe_point` at the center of that frame and confirm it returns the same element.
8. Call `ui_tap` at the center of that frame, then `ui_describe_all` to confirm the General screen opened.
9. Call `ui_swipe` from the upper part of the screen downward past the middle (e.g. center-top to center-bottom) to scroll back up, or on the root screen to reveal the search field.
10. Tap the Settings search field (find it with `ui_find_element` first), then call `ui_type` with `"About"` and confirm results appear via `ui_describe_all`.
11. Call `ui_view` and confirm the returned image matches the current screen.
12. Call `screenshot` with a filename like `qa-run.png` and confirm the reported absolute path exists.
13. Call `stop_recording` and confirm the video file exists at the reported path and plays.
14. If you have any `.app` bundle available (e.g. from a local Xcode build), call `install_app` with its path and then `launch_app` with its bundle id; otherwise note the step as skipped.

A pass is: every call returns without `isError`, the taps land where the
find/describe steps said they would, and the screenshot/video artifacts exist
and show the run. Anything else is a finding — file it.

## Non-US keyboard scenario (ui_type)

Needs idb 1.8.0+ (both `fb-idb` and `idb_companion`; see [TROUBLESHOOTING.md](TROUBLESHOOTING.md#getting-idb-180-typing-on-any-keyboard-layout)) for steps 2-6, and a test page with text and password fields (any page you serve to the simulator, e.g. at `http://localhost:8000`). Compare text as Unicode NFC.

1. Set the simulator to French AZERTY (the three settings the keyboard goes by), then relaunch Safari so it picks up the layout:
   ```sh
   xcrun simctl spawn <udid> defaults write -g AppleKeyboards -array "fr_FR@sw=AZERTY-French;hw=French"
   xcrun simctl spawn <udid> defaults write -g AppleKeyboardsExpanded -int 1
   xcrun simctl spawn <udid> defaults write com.apple.keyboard.preferences KeyboardLastUsed -string "fr_FR@sw=AZERTY-French;hw=French"
   xcrun simctl terminate <udid> com.apple.mobilesafari
   ```
2. Open the test page with `open_url`, tap its text field, and call `ui_type` with `text: "mobiletest@example.com azerty AZERTY 0123456789 €ê ñ^ ok"` and no method. Confirm the response says `typed on the simulator's hardware keyboard layout` and the field holds exactly that text.
3. Call `ui_type` with `text: "Voilà le café"` and `replace: true`: the response says `pasted: typing can drop a final accented or non-ASCII character`, and the field holds exactly that text.
4. Call `ui_type` with `text: "Launch 🚀 now"` and `replace: true`: the response says `pasted` with a warning that the layout cannot type the character at offset 7, and the field holds exactly that text. Then `method: "type"` with `"no 🚀"` and `replace: true` fails with "Cannot type the character at offset 3", leaving the field empty.
5. Repeat step 2 on German QWERTZ (`de_DE@sw=QWERTZ-German;hw=German`) with `"Grüße aus Köln: Straße 42, ÄÖÜ äöü ß @ € yz ZY"`, and on US (`en_US@sw=QWERTY;hw=Automatic`) with 500 characters of ASCII and with `"S3cr3t!Pass#2026"` in the password field (check its length). With Japanese Kana (`ja_JP-Kana@sw=Kana;hw=Automatic`), `"こんにちは世界"` is pasted.
6. Repeat step 2 in a native field (e.g. Spotlight's, from the home screen's Search button), and confirm the text there with a screenshot.
7. Version skew, each followed by `idb kill`: with a 1.8.0 client and an older companion (`IDB_COMPANION_PATH` in the server's env), and with an older client (`IOS_SIMULATOR_MCP_IDB_PATH`), `"crème brûlée €"` is `pasted` and ASCII is `typed as US keyboard keys`; with the older client, `method: "type"` and non-ASCII fails before typing. With `IOS_SIMULATOR_MCP_LAYOUT_TYPING=off`, ASCII is `typed as US keyboard keys`.
8. Paste fallback without idb 1.8.0: open Safari, tap the address bar, and call `ui_type` with `text: "http://localhost:8081"` and `method: "paste"`; confirm the address bar contains exactly that text: the "Allow Paste" prompt is accepted automatically, or, on simulators that cannot show it (seen on iOS 27.2), the text is pasted through the field's edit menu.
9. Restore the keyboards: `xcrun simctl spawn <udid> defaults write -g AppleKeyboards -array "en_US@sw=QWERTY;hw=Automatic" "emoji@sw=Emoji"` and `xcrun simctl spawn <udid> defaults write com.apple.keyboard.preferences KeyboardLastUsed -string "en_US@sw=QWERTY;hw=Automatic"`.

## App lifecycle scenario (terminate_app, open_url, list_apps)

1. Call `get_booted_sim_id` and note the UDID.
2. Call `list_apps` and confirm the response includes at least Safari (`com.apple.mobilesafari`) along with other system apps, sorted alphabetically by display name.
3. Call `open_url` with `https://example.com` and confirm Safari launches and loads the page.
4. Call `terminate_app` with `com.apple.mobilesafari` and confirm Safari is no longer running (relaunching Safari via `launch_app` should cold-start it).
5. Call `open_url` with a custom-scheme deep link for an app on the simulator (e.g. `maps://?q=Apple+Park`) and confirm the correct app opens.
6. Call `terminate_app` with the same bundle id again (app no longer running) and confirm a graceful error mentioning simctl's "found nothing to terminate".
