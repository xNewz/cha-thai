# Cha Thai 🧋

[Install from VS Marketplace](https://marketplace.visualstudio.com/items?itemName=pargornru.cha-thai) · [Star on GitHub](https://github.com/xNewz/cha-thai) · [Report a color issue](https://github.com/xNewz/cha-thai/issues)

Cha Thai brings the colors of Thai milk tea to VS Code. Choose **Cha Thai** for a cream editor with burnt orange keywords or **Cha Thai Dark** for warm amber on cocoa. Both use pandan green for strings and plum for types.

## Screenshots

The same TypeScript file in VS Code on macOS, with semantic highlighting enabled.

### Cha Thai · Light

![Cha Thai light theme in VS Code showing tea.ts on a cream background](assets/light.png)

### Cha Thai Dark

![Cha Thai Dark in VS Code showing the same tea.ts file on a cocoa background](assets/dark.png)

## Get started

Search Extensions for `@id:pargornru.cha-thai` or run

```sh
code --install-extension pargornru.cha-thai
```

Open **Preferences: Color Theme** from the Command Palette and select **Cha Thai** or **Cha Thai Dark**.

To follow your system appearance, add these settings to your VS Code user settings.

```json
{
  "window.autoDetectColorScheme": true,
  "workbench.preferredLightColorTheme": "Cha Thai",
  "workbench.preferredDarkColorTheme": "Cha Thai Dark"
}
```

## Preview the palette

Open [docs/index.html](https://github.com/xNewz/cha-thai/blob/main/docs/index.html) locally after cloning the repository. Switch between TypeScript, Python and CSS in either theme. The preview illustrates selected token colors. Language extensions and semantic highlighting can change how VS Code displays your code.

| Color | Light | Dark |
| --- | --- | --- |
| Editor | `#FFF8EB` | `#26221E` |
| Text | `#39271F` | `#F6E6D5` |
| Keywords | `#A13D0A` | `#FFA764` |
| Strings | `#396431` | `#AAD598` |
| Comments | `#795F50` | `#C4AA95` |

## Help tune the colors

Found a hard-to-read token? Include the theme, language, extension and a short code sample in your issue. **Developer: Inspect Editor Tokens and Scopes** can help identify the rule.

To test changes, open this repository in VS Code, press F5 and select the theme in the Extension Development Host. Edit the JSON files in `themes/` and reload the window.

[MIT license](LICENSE)
