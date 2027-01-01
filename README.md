# wintx

A small library that opens a real window on your screen and tells your program what the user does (clicks, key presses, scrolling, resizing, closing).

It does **not** draw buttons, text, or shapes — that's for a separate UI library. This one just gives you the window itself.

Right now it works on **macOS**. Windows and Linux can be added later without changing how you use it.

---

## Quick Example

```tox
import std:time
import @toxlibs::wintx

pub fun main()
  /* 1. Build and create the window */
  let win Window = wintx:new()
    :title("My App")
    :width(800.0)
    :height(600.0)
    :centered()
    :blur(BLUR_SIDEBAR)
    :titlebar(TITLEBAR_SEAMLESS)
    :dark_mode(true)
    :create()

  /* 2. Show it on screen */
  win:show()

  /* 3. Stay open until the user closes the window (60 Hz cap to save power) */
  let ev Event = Event(EVENT_NONE, KEY_UNKNOWN, 0, MOUSE_NONE, 0.0, 0.0, 0.0, 0.0)

  while win:is_open() do
    let frame_t0 int64 = time:now_ms()

    while win:next_event(mut ev) do
      /* handle ev */
    end

    let elapsed int64 = time:now_ms() - frame_t0
    if elapsed < 16 then
      time:sleep_ms(16 - elapsed)
    end
  end

  /* 4. Clean up (also runs automatically on scope exit) */
  win:destroy()
end
```

That's it. Every other feature below just plugs into step 2 (before/after `show`) or step 3 (inside the `while` loop).

---

## Changing How the Window Looks

Put any of these right after `wintx:create(&cfg)`:

```tox
/* Move it to the middle of the screen */
wintx:center(&win)

/* Or put it at an exact spot (x, y) */
wintx:set_pos(mut win, 200.0, 150.0)

/* Change its size later */
wintx:set_size(mut win, 1024.0, 720.0)

/* Stop the user from making it too small or too big */
wintx:set_min_size(&win, 400.0, 300.0)
wintx:set_max_size(&win, 1600.0, 1000.0)

/* Change the title at the top */
wintx:set_title(mut win, "New Title")

/* Pick a background color (red, green, blue from 0.0 to 1.0) */
wintx:set_background(&win, 0.11, 0.12, 0.15)

/* Make the whole window slightly see-through (0.0 = invisible, 1.0 = solid) */
wintx:set_opacity(&win, 0.85)

/* Make the background completely transparent (see your desktop behind it) */
wintx:set_transparent(&win, true)

/* Add a frosted-glass blur behind the window (macOS) */
wintx:set_blur(&win, true)

/* Or pick a specific macOS glass style */
wintx:set_blur_style(&win, BLUR_SIDEBAR)
/* Styles: BLUR_NONE, BLUR_HUD, BLUR_SIDEBAR, BLUR_POPOVER, BLUR_UNDER_WINDOW, BLUR_FULLSCREEN_UI, BLUR_MENU */

/* Blend the top title bar into the window */
wintx:set_titlebar_transparent(&win, true)

/* Or pick a full title bar style (macOS) */
wintx:set_titlebar_style(&win, TITLEBAR_SEAMLESS)
/*
 * TITLEBAR_DEFAULT      - normal macOS title bar
 * TITLEBAR_HIDDEN_TITLE - traffic lights only, no title text
 * TITLEBAR_FULL_CONTENT - background/blur extends behind traffic lights
 * TITLEBAR_SEAMLESS     - VS Code style (transparent + full content + hidden title)
 * TITLEBAR_BORDERLESS   - no title bar or traffic lights at all
 */

/* Force dark or light window chrome and blur tint */
wintx:set_dark_mode(&win, true)

/* Keep the window floating on top of all other apps */
wintx:set_always_on_top(&win, true)

/* Turn the drop shadow around the window off (or back on) */
wintx:set_shadow(&win, false)

/* Let the user drag the window by clicking anywhere inside it */
wintx:set_movable_by_background(&win, true)
```

---

## Controlling the Window

You can also control the window at any time (for example, when a key is pressed):

```tox
wintx:show(&win)               /* Bring it onto the screen */
wintx:hide(&win)               /* Hide it (doesn't close or destroy it) */
wintx:minimize(&win)           /* Send it to the Dock (keeps running!) */
wintx:toggle_fullscreen(&win)  /* Enter or exit fullscreen */
wintx:close(mut win)           /* Close the window so the loop ends */
wintx:destroy(move win)         /* Throw away the window and free memory */
```

To hide or show the mouse cursor (handy for games):

```tox
wintx:set_cursor_visible(false)  /* Hide cursor */
wintx:set_cursor_visible(true)   /* Show cursor again */
```

To check the current size of the wintx:

```tox
let w float = 0.0
let h float = 0.0
wintx:get_size(&win, mut w, mut h)
```

---

## Dock Icon & Top Menu Bar (macOS)

Set the picture shown in the macOS Dock (a `.png` or `.icns` file):

```tox
wintx:set_icon(&win, "assets/icon.png")
```

Set up the menu bar at the very top of your Mac screen:

```tox
/* Creates the bold app menu with Minimize, Fullscreen, Hide, and Quit */
wintx:set_app_menu(&win, "My App")

/* Add your own extra menu next to it */
let win_menu Menu = wintx:add_menu(&win, "Window")
wintx:add_menu_action(&win_menu, "Minimize", "m", "miniaturize:")
wintx:add_menu_action(&win_menu, "Fullscreen", "f", "toggleFullScreen:")
wintx:add_menu_separator(&win_menu)   /* thin divider line */
wintx:add_menu_action(&win_menu, "Close", "w", "performClose:")
```

Each menu item takes:
- **Title** — the text users see (`"Minimize"`).
- **Shortcut** — the key paired with `Cmd` (`"m"` means `Cmd+M`, `""` means no shortcut).
- **Action** — a built-in macOS action name (`"miniaturize:"`, `"toggleFullScreen:"`, `"performClose:"`, `"terminate:"`, `"hide:"`, `"unhideAllApplications:"`).

> **Note:** macOS decides the text label when you hover over the Dock icon from the app's name (`Info.plist` inside a `.app` bundle, or the executable file name if run directly).

---

## Listening to the User (Events)

Inside your `while wintx:is_open(&win)` loop, call `wintx:poll_event(mut win)`.
It gives you back an `Event` describing what just happened.

Check `ev.kind` to see what type of event it is:

### Keyboard

```tox
if ev.kind == EVENT_KEY_DOWN then
  let name string = wintx:key_name(ev.key)
  io:println("Pressed: |name|")

  if ev.key == KEY_ESCAPE then
    wintx:close(mut win)
  end
else if ev.kind == EVENT_KEY_UP then
  io:println("Released a key")
end
```

Supported keys (you don't need to memorize numbers!):
- **Letters:** `KEY_A` through `KEY_Z`
- **Numbers:** `KEY_0` through `KEY_9`
- **Function keys:** `KEY_F1` through `KEY_F12`
- **Arrows:** `KEY_LEFT`, `KEY_RIGHT`, `KEY_UP`, `KEY_DOWN`
- **Common keys:** `KEY_SPACE`, `KEY_ENTER`, `KEY_ESCAPE`, `KEY_TAB`, `KEY_BACKSPACE`, `KEY_DELETE`
- **Navigation:** `KEY_HOME`, `KEY_END`, `KEY_PAGE_UP`, `KEY_PAGE_DOWN`
- **Modifiers:** `KEY_LEFT_SHIFT`, `KEY_RIGHT_SHIFT`, `KEY_LEFT_CTRL`, `KEY_RIGHT_CTRL`, `KEY_LEFT_ALT`, `KEY_RIGHT_ALT`, `KEY_LEFT_SUPER` (Cmd), `KEY_RIGHT_SUPER`, `KEY_CAPS_LOCK`
- **Symbols:** `KEY_MINUS`, `KEY_EQUAL`, `KEY_LEFT_BRACKET`, `KEY_RIGHT_BRACKET`, `KEY_BACKSLASH`, `KEY_SEMICOLON`, `KEY_APOSTROPHE`, `KEY_COMMA`, `KEY_PERIOD`, `KEY_SLASH`, `KEY_GRAVE`

If a key isn't in that list, you can still check its raw number with `ev.key_code`.

### Mouse Clicks

```tox
if ev.kind == EVENT_MOUSE_DOWN then
  if ev.button == MOUSE_LEFT then
    io:println("Left click at |ev.mouse_x|, |ev.mouse_y|")
  else if ev.button == MOUSE_RIGHT then
    io:println("Right click")
  else if ev.button == MOUSE_MIDDLE then
    io:println("Middle click")
  end
end
```

`EVENT_MOUSE_UP` fires when you let go of the button.

### Mouse Movement & Scrolling

```tox
if ev.kind == EVENT_MOUSE_MOVE then
  io:println("Mouse moved to |ev.mouse_x|, |ev.mouse_y|")
else if ev.kind == EVENT_MOUSE_SCROLL then
  io:println("Scrolled dx=|ev.scroll_x| dy=|ev.scroll_y|")
end
```

### Resizing & Closing

```tox
if ev.kind == EVENT_RESIZE then
  io:println("New size: |win.width| x |win.height|")
else if ev.kind == EVENT_CLOSE then
  io:println("User closed the window")
end
```

If you don't care about individual events and just want the window to stay responsive:

```tox
while wintx:is_open(&win) do
  wintx:poll_events(mut win)
end
```

---

## Where the Files Live

```text
wintx/
├── assets/
│   └── icon.png         # Default icon shown in the Dock
├── LICENSE
├── README.md
├── tox.toml             # Library name and version
└── src/
    ├── mod.tox          # Public wintx API
    └── macos/
        └── appkit.tox   # macOS-only AppKit backend
```
