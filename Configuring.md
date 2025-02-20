# Config File

On the launch, program looks for `config.ini` file in current working directory. It doesn't get created automatically. Instead, default values will used.

# Available Options

| Name                      | Type    | Values          | Default                | Description |
| :------------------------ | :-----: | :-------------- | :--------------------- | :---------- |
| `fix-account-popup`       | Boolean | `true`, `false` | :white_check_mark:True | Google Account popup has some margin to top by default to avoid overlapping with header bar. When native buttons are in use, it may look a bit odd. This patch removes the margin and shifts the popup as high as possible. |
| `fix-filter-box`          | Boolean | `true`, `false` | :white_check_mark:True | Filter bar (located just under the search box) doesn't get properly aligned with search box when native controls enabled. This patch fixes it's left margin. |
| `fix-gaps`                | Boolean | `true`, `false` | :white_check_mark:True | Window content has preconfigured margin that looks normal on a web page. But since this project shows it inside a native window, content looks mis-aligned. This patch sets all internal margins to 4px. Also, embedded webview has margin of 8px that adds to 12px total on left, bottom and right. |
| `mica`                    | Boolean | `true`, `false` | :white_check_mark:True | Project's main goal. Sets Gmail's background to transparent, so it blends with native window's background. That creates the native-like webpage experience.
| `mica-login`              | Boolean | `true`, `false` | :white_check_mark:True | Same mica effect, but controls the effect state on Google Account login page, which you will probably only see once on the first run. |
| `native-controls`         | Boolean | `true`, `false` | :white_check_mark:True | Moves "Expand & Collapse Left Panel", "Open Settings Pane" and "Google Account Popup" buttons to native titlebar. |
| `native-logo`             | Boolean | `true`, `false` | :white_check_mark:True | Moves Gmail icon and text to native toolbar and shows branding with embedded resources. |
| `smooth-reveal`           | Boolean | `true`, `false` | :white_check_mark:True | [WIP] Not implemented yet. |
| `wheel-window-state`      | Boolean | `true`, `false` | :white_check_mark:True | Use mouse wheel scroll to maximize/minimize window while cursor hovering the title bar. See [chart below.](#action-chart-for-scroll-wheel) |
| `disable-system-context`  | Boolean | `true`, `false` | :white_check_mark:True | Disable WebView's own right click context menu (with buttons like Save page, Inspect etc.). This options does not override Gmail's own context menu and it's still active. |
| `devtools`                | Boolean | `true`, `false` | :white_check_mark:True | Block launching DevTools when F12 key pressed. Disabling this options is recommended while writing custom styles. |

### Action chart for scroll wheel

```mermaid
graph LR
    A[Maximized]
    B[Normal]
    C[Minimized]

    A -- Scroll Down --> B
    B -- Scroll Up --> A

    B -- Scroll Down --> C
    C -- No action --> B
```


# Default config

For a quick setup, paste this config to the file and start modifying yourself.

```ini
# Moves account popup to top of the page
fix-account-popup=true

# Aligns filter box with search box
fix-filter-box=true

# Sets all internal (in-browser) gaps to 4
fix-gaps=true

# Enables mica
mica=true

# Enables mica on login screen
mica-login=true

# Moves header buttons to native title bar
native-controls=true

# Shows Gmail branding logo on native title bar
native-logo=true

# WIP - smoothly reveals window contents after loading finished
smooth-reveal=true

# Mouse scrol on titlebar to maximize, normalize and minimize
wheel-window-state=true

# Disable MS Edge context menu
disable-system-context=true

# Enable F12 DevTools
devtools=true
```