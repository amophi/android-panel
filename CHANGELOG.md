# Changelog

## 0.3.1

- Right click on the screen is Back, and the mouse's back side button opens recent apps. The
  editor's context menu no longer appears over the picture. Contributed by @CarterSnich.

## 0.3.0

- Input goes over scrcpy's control socket instead of one `adb shell input` process per event.
  Measured on a Galaxy S25+, a touch now reaches Android's input dispatcher in a median 2 ms,
  against 70 ms before. Every edge of a gesture is sent as it happens -- down on press, moves
  while dragging, up on release -- so a hold is a long press and a drag that stops before
  release no longer flings on. Touches are a finger on a touchscreen, which many games need.
- The wheel scrolls one Android notch per notch, at the pointer. It used to send a fast
  28%-of-the-screen swipe that ended in a fling, about ten times a real wheel notch.
- Apps that switch to landscape no longer break the stream. scrcpy 4 marks every size change
  with a 12-byte session header, which was read as a frame header; the first rotation threw the
  parser off and ended the stream as "corrupt", taking the app on the virtual display with it.
  Positions are now sent with the frame size and mapped by the server, so taps land right in
  either orientation, and a finger held across a rotation is cancelled rather than left down.
- Keyboard input. A click on the screen sends the keyboard to the device: text through the
  editor's own IME, so Korean and other languages compose as usual, plus Enter, Backspace, the
  arrows and Ctrl shortcuts. Text outside ASCII is pasted through the device clipboard, which
  is left holding it. Ctrl+V pastes the computer's clipboard.
- The app list can be closed again: it no longer covers the toolbar, and ✕, Escape or the app
  button closes it.
- The picture recovers by itself: a decoder error or a decoder falling behind asks the server
  for a fresh key frame instead of waiting up to ten seconds, frames are drawn once per display
  refresh, newest only, and a failure message is no longer painted over by a late frame.
- `screencap` mode keeps one `adb shell` open for input, sends gestures as live
  `input motionevent`s and the wheel as `input mouse scroll`, falls back to `tap`/`swipe` on
  Android versions without them, and captures again right after input.
- Reconnecting while the panel is still starting no longer leaves a second server running, and
  input in that moment is dropped instead of leaking out through adb.
- The server is started with `clipboard_autosync=false`, so the phone's clipboard never comes
  back to the computer, and `power_on=false`, so `wakeDevice` alone decides whether the screen
  is woken. scrcpy 3.x and older, whose stream format differs, are refused with a clear message.

## 0.2.4

Documentation only.

- What the frame rate costs, measured rather than assumed. The bandwidth figures were taken
  on an idle screen without saying so, which understates a scrolling one by about a hundred
  times; there is now a frame-rate table beside them. Capping `maxFps` buys back decoding
  work rather than bandwidth, because frames get cheaper as they get more frequent.
- `maxSize` is not what limits the frame rate, and neither is the base64 the frames pass
  through on the way to the webview. Both were measured and ruled out.

## 0.2.3

- Startup cleanup no longer disturbs a scrcpy session running alongside the panel. It used
  to kill every scrcpy server on the device and remove every `scrcpy_*` reverse tunnel;
  measured against a separate session on the same phone, the tunnel sweep took that
  session's tunnel with it. The `scid` is ours to generate, so it is now recorded before
  the server starts and cleanup only ever touches scids the panel wrote down.
- The recorded list is reset once a run is up and forgotten on a clean shutdown, so it
  cannot grow with every crash.

## 0.2.2

Documentation and release plumbing only; the extension itself is unchanged from 0.2.1.

- The readme covers the two modes, the app button and installing from a GitHub release,
  and it no longer presents publishing from CI as the normal path -- uploading the `.vsix`
  through the Marketplace needs no credential at all, because the browser session is the
  credential.
- The release workflow skips a marketplace whose token is absent instead of failing, and
  creates the Open VSX namespace on the first publish, since nothing can be published into
  one that does not exist yet.

## 0.2.1

- `phone` mode says so when the device is locked. Mirroring a locked device shows the keyguard
  and swallows everything else, so starting an app from the picker succeeded while the panel
  showed nothing but a lock screen -- it read as the extension being broken. The message is a
  warning, not an error, so the picture stays up: the keyguard is genuinely what the device is
  showing.

## 0.2.0

- The panel is now two explicit modes, chosen with `androidPanel.show`. `phone` mirrors the
  device's own screen: the whole phone, but the keyguard is mirrored too, so it has to be
  unlocked by hand once. `app` gives one app a display of its own and leaves the real screen
  free, which works while the device stays locked. Previously the two were distinguished only
  by whether `newDisplay` happened to be set.
- In `app` mode an empty `newDisplay` is derived from the device's own size and density,
  preferring an override density over the physical one. Hand-written values were the usual
  cause of a cropped right edge.
- The panel has an app button. It lists every launchable activity on the device, filters as
  you type, starts the chosen app on the display in use and remembers it. adb cannot resolve
  an app's label -- `labelRes` is a resource id and `nonLocalizedLabel` is null for every
  activity -- so names are guessed from the package id, with the id shown alongside.

## 0.1.2

- `androidPanel.package` now accepts a component (`package/activity`) and starts it as given,
  for an activity that registers no launcher entry and so cannot be resolved from a package
  name alone.
- Documented what a virtual display can and cannot show. A device's own launcher is not a way
  to get a whole phone onto one: One UI's launcher becomes the resumed activity but paints only
  the wallpaper there, and the vendor's secondary launcher carries a handful of apps. Mirroring
  the real display is the only way to drive the whole phone, and that needs it unlocked.

## 0.1.1

- Wake the device when the panel starts, and again if a screen timeout puts it back to sleep.
  A sleeping device swallows injected taps instead of delivering them to the app, so the panel
  streamed fine while nothing responded to a click -- an app on a virtual display keeps
  rendering, because the display is independent of the physical screen's power state. Being
  locked was never the problem. Set `androidPanel.wakeDevice` to `false` to keep the device
  untouched.
- The health check now also runs while mirroring the device's own screen; it previously did
  nothing at all unless a virtual display was in use.

## 0.1.0

First release.

- Sidebar panel that mirrors a connected Android device and drives it with the mouse.
- `stream` mode speaks the scrcpy server protocol directly: it pushes `scrcpy-server` to the
  device, opens an `adb reverse` tunnel, and decodes the H.264 stream in the webview with
  WebCodecs. That is what makes mirroring a **virtual display** possible, so the device's real
  screen stays free for something else.
- `screencap` mode polls `adb exec-out screencap` instead, for setups without scrcpy. Frames are
  hashed and only pushed when the screen actually changed.
- Clicks, drags and wheel scrolls go back to the device as `input tap` / `input swipe`.
- `adb` and `scrcpy-server` are discovered automatically when their settings are left empty.
- The scrcpy version is read from the `scrcpy` binary next to the server file, so upgrading scrcpy
  does not silently break the panel.
- Leaked servers and `scrcpy_*` reverse tunnels are swept at startup and killed at shutdown, and a
  health check restarts the stream if the virtual display or the configured app goes away.
- English interface, with Korean used when the editor's display language is Korean.
