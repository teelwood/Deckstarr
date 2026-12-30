# Customize your board

Open **Edit layout** to change the board. Keep one editor tab open at a time and wait for it to close after saving. **Done** saves layout changes. **Cancel** discards that editing session.

<img src="assets/dashboard-overview.png" alt="Deckstarr dashboard with configurable system and service widgets" width="1200">

## Choose a theme

Open **Themes** in the toolbar. On a phone, tap the palette icon. Preview **Deckstarr**, **Dark**, **Light** or one of your saved themes. Use the arrow keys to compare them. **Apply theme** saves your choice in this browser and uses it on the sign-in screen. **Cancel** or **Esc** restores your previous choice.

<img src="assets/theme-picker.png" alt="Deckstarr, Dark and Light previews with the Create custom theme button" width="320">

### Create or edit a theme

1. Select a theme to use as your starting point and choose **Create custom theme**.
2. Give it a unique name. Set the board and card backgrounds under **Surfaces**, adjust **Text**, then use **Accents** for charts and highlights. Check the live preview as you go.
3. Choose **Save theme** to add it to your list and apply it. You can save up to 12 custom themes in this browser.

To change a saved theme, choose **Edit palette**. To remove one, choose **Delete**, then **Apply theme**. Deleting the active theme previews Deckstarr. **Cancel** keeps the saved theme.

Switching themes preserves a custom background color, image, video or shader. To see the theme background again, open **Background → Color**, select **Use theme background** if shown, then **Apply**.

## Customize borders

Open **Borders** to preview a frame on the toolbar, side panel and widgets. Choose **Classic**, **Smooth**, **Dotted**, **Fading**, **Invisible**, **Liquid glass** or **Cartoon**. Dotted draws short dashes. Invisible removes the outline and shadow. Liquid glass frosts the card and follows the opacity you set in **Board settings**.

<img src="assets/border-picker.png" alt="Smooth selected with three border tones, a 16 px corner radius and 2 px thickness" width="320">

- Under **Palette**, select a tone, then choose a theme swatch or a custom color. The **A** button uses the theme’s automatic border color. Use **+** to add a tone, up to four. Select a tone and press **×** to remove it.
- Under **Shape**, adjust **Corner radius** and **Thickness**. **Use theme defaults** resets both sliders.
- Choose **Apply border** to save or **Cancel** to revert.

To highlight a single widget, open its settings under **Edit layout**. In **Border**, choose a style or color. A widget with its own color uses a single tone. Select **Match app border** and **Match app border color** to follow the board again. All widgets share the board’s corner radius and thickness. Choose **Apply**, then **Done**.

## Arrange widgets

<img src="assets/widget-editor.png" alt="Deckstarr widget editor with quick choices, metric selection and display options" width="320">

- Drag the dotted handle to move a widget. Resize it from the lower corner. The settings button opens the widget editor.
- Start with **Quick choices** such as **RAM used over time**, **CPU cores in use**, **Overall CPU** or **Core-by-core load**. Each choice sets both the reading and a suitable graph in one click.
- **Filter readings** narrows the **Metric** list. Choose a system reading, CPU core, integration or custom source. The title follows the selected reading until you rename it.
- Under **How to show it**, choose **Area** or **Columns** for history, **Gauge** or **Progress** for a value with a maximum, and **Compare** for a numeric list. **Value**, **List** and **Text** show readings directly. If a service stops returning data, the widget keeps its saved display while you edit its title or colors.
- Under **Palette**, leave **Match theme** on to use theme accents. Turn it off to choose a custom accent or set **Card**, **Text** and, where available, **Caption** colors. Only colors you override stay fixed when the board theme changes. Turning **Match theme** back on clears those overrides.
- **Border** lets you [customize the frame](#customize-borders) independently of the widget text and accent.
- Expand **More options** for exact width, height, column and row. Keyboard users can enter positions and sizes there.
- Use **Add widget** for server metrics, shortcuts, a clock, Jellyfin or [data from other services](sources.md). Numeric fields can drive history charts and reactions. Percentages and readings with a maximum also work in gauges and bars. Use text for strings and booleans, or a list for array items.
- **Board settings** controls the name, refresh interval and widget opacity. The desktop layout has 12 columns. On a phone, widgets stack with separate positions and heights.

<img src="assets/widget-preview.png" alt="Live preview of a RAM used widget in the Deckstarr widget editor" width="340">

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
