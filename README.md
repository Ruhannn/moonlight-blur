![Moonlight Blur for Zed — TypeScript in Maple Mono over a moonlit lake](screenshots/moonlight-blur.webp)

Moonlight is my favorite VS Code theme. I wanted those same colors in [Zed](https://zed.dev), but I also wanted to see my wallpaper.

For the look above, pick **Moonlight Blur Italic Light** and set your buffer font to [Maple Mono](https://github.com/subframe7536/maple-font). That curly `f` in `function` is all Maple.

## Install from GitHub

```sh
git clone https://github.com/Ruhannn/moonlight-blur.git
```

1. Open Zed’s command palette and run **zed: install dev extension**.
2. Select the cloned `moonlight-blur` folder, not its `themes` subfolder.
3. Open the theme selector and search for **Moonlight Blur**.

## How much wallpaper?

| Regular | Italic | Background opacity |
| --- | --- | ---: |
| Moonlight Blur Light | Moonlight Blur Italic Light | 60% |
| Moonlight Blur | Moonlight Blur Italic | 84% |
| Moonlight Blur Heavy | Moonlight Blur Italic Heavy | 88% |

Light is still a dark theme. It lets more of your wallpaper through. If you’re trying to read a variable name through a tree, go with Heavy.

If you get transparency but no blur, check whether your OS or compositor supports window blur.

## Credits

[atomiks](https://github.com/atomiks/moonlight-vscode-theme) made the original Moonlight. I started with [Rick-VA’s Zed port](https://github.com/Rick-VA/Moonlight) and borrowed the idea for three opacity levels from [jenslys’ Catppuccin Blur](https://github.com/jenslys/zed-catppuccin-blur).

[MIT license](LICENSE)
