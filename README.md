# Malachite

A deep green dark theme for Google Chrome.

![Malachite theme preview](images/preview.png)

- Near-black green tab bar with a lighter green active tab, so you can tell which tab you're on even at low screen brightness
- Soft sage text and icons, easy on the eyes at night
- Matching dark green New Tab page

## Install

### Quick install

These commands download the theme, copy the folder path to your clipboard and open Chrome's extensions page. Then finish with steps 2 and 3 of the manual install below, pasting the path when Chrome asks for the folder.

**Windows (PowerShell)**

```powershell
$d="$env:LOCALAPPDATA\Malachite"; iwr https://github.com/austin0/malachite/archive/refs/heads/main.zip -OutFile "$env:TEMP\malachite.zip"; Expand-Archive "$env:TEMP\malachite.zip" $d -Force; Set-Clipboard "$d\malachite-main"; Start-Process chrome chrome://extensions
```

**macOS**

```sh
d="$HOME/.malachite"; mkdir -p "$d" && curl -sL https://github.com/austin0/malachite/archive/refs/heads/main.tar.gz | tar xz -C "$d" && printf %s "$d/malachite-main" | pbcopy && open -a "Google Chrome" chrome://extensions
```

**Linux**

```sh
d="$HOME/.malachite"; mkdir -p "$d" && curl -sL https://github.com/austin0/malachite/archive/refs/heads/main.tar.gz | tar xz -C "$d" && echo "Theme folder: $d/malachite-main" && google-chrome chrome://extensions
```

Chrome doesn't let a script install a theme by itself, so the last two clicks are always yours.

### Manual install

1. Download this repo (**Code → Download ZIP**) and unzip it.
2. Open `chrome://extensions` and turn on **Developer mode** (top right).
3. Click **Load unpacked** and select the unzipped folder, the one that contains `manifest.json`.

To go back to the default look, open **Settings → Appearance → Theme** and click **Reset to default**.

## License

[MIT](LICENSE)
