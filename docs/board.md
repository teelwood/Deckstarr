# Customize your board

Open **Edit layout** to change the board. Keep one editor tab open at a time and wait for it to close after saving. **Done** saves layout changes. **Cancel** discards that editing session.

## Choose a theme

**Deckstarr** is the default for boards without a saved theme. Open **Themes** in the toolbar to preview **Deckstarr**, **Dark** or **Light**. On a phone, tap the palette icon. You can also use the arrow keys to compare themes. **Apply theme** saves your choice in this browser and uses the same colors on the sign-in screen. **Cancel** or **Esc** restores the previous theme.

Widget swatches follow the theme. Use **Custom color** to keep a specific accent when switching themes. Your chosen background color, media or shader stays in place. To return to the theme background, open **Background → Color**, choose **Use theme background** if you have a custom color, then **Apply**.

## Arrange widgets

- Drag the dotted handle to move a widget. Resize it from the lower corner. The sliders open settings for the title, metric, color, display and exact grid position.
- Use **Add widget** for server metrics, shortcuts, a clock, Jellyfin or [data from other services](sources.md). Numeric fields can drive history charts and reactions. Percentages and readings with a maximum also work in gauges and bars. Use text for strings and booleans, or a list for array items.
- **Board settings** controls the name, refresh interval and widget opacity. The desktop layout has 12 columns. On a phone, widgets stack with separate positions and heights. Keyboard users can enter positions and sizes in the settings.

## Choose a background

Open **Background** and pick a color, media file or shader. You can also drop a file onto the board. Use the eye to preview it behind your widgets, adjust the dimming and sizing, then choose **Apply**. Switching modes keeps the last saved file and shader. To clear the file, choose **Remove file** and **Apply**.

Supported formats include JPEG, PNG, WebP, AVIF, MP4 and WebM. Video playback depends on browser codecs. Background video loops silently. Each file must fit in the browser’s available storage and stay within 512 MiB. Shorter clips at lower resolution take less work to decode.

## React to a service or reading

1. Open **Reactions → Add rule**. The initial rule plays three seconds of confetti when Jellyfin comes online.
2. Try **Preview effect**, or choose **Video** and drop in a clip. Effects are silent and stop at the end of the clip or the selected duration, whichever comes first.
3. Choose a transition such as a service going offline, playback starting or a reading crossing a threshold. Choose **Save rule**.

The first matching enabled rule plays. The first reading after startup, a reconnect or a return from a hidden tab sets a baseline. It won’t fire a reaction.

## Pause motion or recover a board

**Pause motion** stops videos, shaders and effects. The operating system’s reduced-motion preference also freezes motion. If a shader or file makes the board hard to use, open `/?safe=1` at your usual dashboard address. Select **Color**, apply it and exit recovery.

The browser saves your layout and files in IndexedDB for this profile, scheme, hostname and port. If a board looks empty after an upgrade, check the address and browser profile before clearing site data. Clearing it erases the saved board.

## Write a background

Open **Background → Code**. Edit the body of a WebGL 2 fragment function that returns a normalized RGB color. Press **Ctrl + Enter** to preview. The last successful preview stays visible if compilation fails.

```glsl
float glow = 1.0 - smoothstep(0.0, 0.45, distance(uv, pointer));
return vec3(0.04 + cpu * 0.25, 0.08 + glow * 0.18, 0.12 + 0.03 * sin(time));
```

| Input                   | Value                                                                    |
| ----------------------- | ------------------------------------------------------------------------ |
| `uv`, `pointer`         | Two coordinates between 0 and 1, measured from the bottom left           |
| `time`                  | Animation seconds scaled by the speed control                            |
| `cpu`, `memory`, `disk` | Latest usage fractions from 0 to 1. Missing readings use 0 in the shader |
| `resolution`            | Drawing buffer dimensions in pixels                                      |

Keep the body within 4,096 characters. Use local variables and expressions. Loops, arrays, directives, extra functions and JavaScript are unavailable. Avoid pasting untrusted graphics code. Complex expressions still cost GPU time. A shader using only the pointer or readings can sleep until those inputs change.
