---
description: 19 color themes for the trading terminal and the keyboard scalper, and how to make your own
---

# Color Themes

The [Trading Terminal](terminal.md) and the [Keyboard Scalper](scalper.md) share 19 color themes, light and dark. Choose a theme in one of them, and both use it from then on.

A theme changes only the looks. The blocks that say `LIVE`, `SANDBOX` and `ALARM` have the same colors in every theme except `plain`, so that you always know them.

## Choose a Theme

1. Press `T` (Shift+T).
2. Go through the list with Up and Down. The whole screen shows each theme at once.
3. Press Enter to keep the theme, or Esc to go back to the one before.

<figure><img src="../.gitbook/assets/openalgo-cli-25-tui-themes.png" alt="The window with the list of color themes, a short description of each, and samples of gain, loss and chart lines"><figcaption></figcaption></figure>

- **In the trading terminal** you can type a few letters to search, by name or by looks. `light ground` lists the themes with a light background of their own. In the program, "ground" means background.
- **In the keyboard scalper** the list has no search. It opens only while scalping is off and no alarm or question is shown. While it is open, the keys that close and cancel do nothing: press Esc first.

## All 19 Themes

| Theme | How it looks | Background |
|---|---|---|
| `standard` | The usual colors: gain green, loss red | That of your terminal |
| `contrast` | Stronger text and rows | That of your terminal |
| `blue-orange` | Gain blue, loss orange | That of your terminal |
| `ocean` | Cool, with cyan | That of your terminal |
| `forest` | Greens and earth | That of your terminal |
| `dusk` | Violet | That of your terminal |
| `ember` | Warm, with orange | That of your terminal |
| `slate` | Nearly gray | That of your terminal |
| `midnight` | Dark blue | Its own, dark |
| `graphite` | Dark gray | Its own, dark |
| `coal` | Black, with strong colors | Its own, dark |
| `moss` | Dark green | Its own, dark |
| `plum` | Dark purple | Its own, dark |
| `walnut` | Dark brown | Its own, dark |
| `lagoon` | Dark teal | Its own, dark |
| `paper` | Light and warm | Its own, light |
| `porcelain` | Light and white | Its own, light |
| `mist` | Light, gray-green | Its own, light |
| `plain` | No colors at all | That of your terminal |

A theme without a background of its own fits light and dark terminals. A theme with its own background changes the terminal window while the program runs. When you quit, your own colors come back.

`paper`, with a light background:

<figure><img src="../.gitbook/assets/openalgo-cli-26-theme-paper.png" alt="The Market workspace in the theme paper: dark text on a light, warm background"><figcaption></figcaption></figure>

`midnight`, with a dark blue background:

<figure><img src="../.gitbook/assets/openalgo-cli-27-theme-midnight.png" alt="The Market workspace in the theme midnight: light text on a dark blue background"><figcaption></figcaption></figure>

`ember`, on the background of the terminal:

<figure><img src="../.gitbook/assets/openalgo-cli-28-theme-ember.png" alt="The Market workspace in the theme ember: warm colors with orange on the background of the terminal"><figcaption></figcaption></figure>

### Which One to Take

| You want | Try |
|---|---|
| To tell gain from loss without red and green | `blue-orange` |
| To work in a bright room | `paper`, `porcelain` or `mist` |
| To work in the evening | `midnight`, `graphite` or `coal` |
| Text that is easier to read | `contrast` or `coal` |
| No colors | `plain` |

Color is never the only sign. A change or a P&L has a `+` or a `-`, the selected row has a `>`, and the mode is written as a word.

## When Colors Are Missing

The window with the list says so when your terminal cannot show a theme in full:

| It says | What it means |
|---|---|
| `This terminal keeps its own background.` | Your terminal does not let a program change its background. The theme works on the background you have, with colors that suit it |
| `With 16 colors, most themes look the same.` | Your terminal shows only its own 16 colors. Choose another terminal or set it to 256 colors or more. On Windows, use Windows Terminal |
| `Colors are off, so every theme looks the same.` | The variable `NO_COLOR` is set |

`NO_COLOR` is a common setting that turns off colors in many programs. To start once without colors on macOS or Linux:

```bash
NO_COLOR=1 openalgo tui
```

To see colors again, remove the variable: `unset NO_COLOR` on macOS and Linux, `Remove-Item Env:NO_COLOR` in PowerShell.

## Your Own Themes

You can add themes of your own. They are at the end of the same list, in both programs. You only need a text editor.

1. In the trading terminal, change something that it remembers, such as adding a symbol to the watchlist. This makes sure that the settings file exists. Then quit the terminal and the scalper.
2. Open the file `terminal/prefs.json` in the config folder. The folder is `.config/openalgo` in your user folder, on Windows too.
3. Find the line `"themes": null,` and replace the word `null` with your list, as in the examples below. Keep the comma after it, and everything else in the file as it is.
4. Save the file, start `openalgo tui`, press `T` and type the name of your theme.

{% hint style="info" %}
The file also holds your watchlists and settings. Make a copy of it before you change it.
{% endhint %}

### A Small Theme

Name a theme to begin with, and write only what you want to change:

```json
"themes": [
  {
    "name": "my desk",
    "base": "midnight",
    "ground": "#101418",
    "gain": "#66DD88"
  }
],
```

This is `midnight` with a nearly black, gray background and a brighter green.

### A Full Theme

Here every color is set. The second theme shows how to give a color for light and dark backgrounds.

```json
"themes": [
  {
    "name": "my night",
    "base": "midnight",
    "ground": "#080F24",
    "text": "#D9DEEA",
    "dim": "#A4AAB8",
    "key": "#9DACFF",
    "gain": "#52CA8D",
    "loss": "#FF9293",
    "warn": "#DCAE54",
    "border": "#575D6A",
    "pick": "#323D5B",
    "mark": "#2C3345",
    "lines": ["#9DACFF", "#EF9F66", "#E996D7", "#54C2BB"]
  },
  {
    "name": "my terminal",
    "key": { "light": "#1F5596", "dark": "#8CB4FD" }
  }
],
```

### What You Can Set

Only `name` is needed. What you leave out comes from the base. Write colors as `#RRGGBB`, as in every color picker.

| Entry | What it colors |
|---|---|
| `name` | The name in the list: 1 to 20 letters or signs, and not the name of another theme |
| `base` | The theme to begin with: one of the program except `plain`, or one of yours further up in the list. Without it, `standard` |
| `ground` | The background of the whole screen. Without it, that of the base or of your terminal |
| `text` | Normal text. Only possible when the theme has a background of its own |
| `dim` | Captions, and figures that are old or matter less |
| `key` | Names of keys, and the border of the pane with the keyboard |
| `gain`, `loss` | Profits and rising prices, losses and falling prices |
| `warn` | Warnings |
| `border` | Borders of the other panes |
| `pick` | The background of the selected row |
| `mark` | The background of the selected row in the other panes |
| `lines` | Up to 4 colors for the indicators of a chart, in the order you add them |

Every color except `ground` and `text` can also be a pair for light and dark backgrounds, as in `my terminal` above. This helps when the theme uses the background of your terminal.

### When Something Is Wrong

**A color is wrong.** The program takes the color of the base instead of one that:

- is not written as `#RRGGBB`
- nobody could read on its background
- makes a gain and a loss look the same
- hides the `LIVE`, `SANDBOX` or `ALARM` block

The theme is then in the list as `your own, with mistakes`. Choose it, and the window says what is wrong.

**The name is wrong.** A theme without a name, with a name that is too long, or with the name of another theme is not in the list. The window says which one is left out.

The trading terminal also tells you about mistakes at the start. Your text in the file stays as it is, so you can correct it.

**The file cannot be read,** for example because a comma or a bracket is missing. The terminal then starts with an empty watchlist and hidden figures, and says so. Your settings are not lost: they are in the same folder, in a file with a name that begins with `prefs.damaged`. Quit, correct that file, and rename it to `prefs.json`. It replaces the new, empty one.
