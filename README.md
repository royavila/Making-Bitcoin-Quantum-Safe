# Making Bitcoin Quantum-Safe

*Bitcoin, Quantum and Code: Resilient Enough to Upgrade, Steady Enough to Keep Its Promise*
By Roy Avila, December 5, 2026

A plain-language article on the December 2026 Bitcoin and quantum-computing scare. Its argument is that Bitcoin's strength is how its code responds to problems, not that it has none. This repository holds a single-page HTML version with a read-aloud player. Built from version 1.16 of the Word file.

## Contents

| File | Purpose |
|---|---|
| `index.html` | The whole article, self-contained (no external fonts, scripts or images) |
| `source/Making Bitcoin Quantum-Safe.docx` | The Word source (v1.16) the page was built from |
| `.nojekyll` | Tells GitHub Pages to serve the file as-is |

## Publish on GitHub Pages

1. Create a repository and upload these files to the root of the `main` branch.
2. Go to **Settings > Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
3. The article appears at `https://<your-username>.github.io/<repository-name>/`.

You can also open `index.html` directly in a browser.

## Read-aloud

- Buttons: **Read aloud**, **Pause**, **Continue**, **Stop**, plus previous and next paragraph. Click any paragraph to start reading from it. **Esc** stops.
- **Speed:** the **−** and **+** buttons change the speed by 0.1x, from 0.5x to 2.0x. Tap the speed readout to reset to 1.0x. A change applies right away.
- The default voice is a UK English (`en-GB`) voice with a female-sounding name, such as Google UK English Female or Microsoft Libby, Sonia or Hazel. Browsers do not report a voice's gender, so this is a best guess from the name. If a device has no UK voice, the page says so and uses another English voice. The **Voice** menu lists every English voice on the device.
- Speech uses the browser's built-in engine (Web Speech API), so nothing leaves the device. Available voices differ by operating system and browser. Chrome, Edge and Safari have the best UK voices. On Android, Pause stops and Continue restarts the current paragraph, because the browser cannot truly pause.
- Settings (voice, speed, text size, theme) are remembered in the browser.

## Design

Colors pair Bitcoin orange (`#F7931A`) with quantum cyan (`#22D3EE`) and violet (`#8B5CF6`) on deep navy, with a light theme that uses darker accents for contrast. The body is a serif face at 1.2 rem with 1.75 line height and a 44 rem line length, and headings and controls use the system sans-serif. A+ and A- change the text size. The page also prints cleanly.

## Updating the text

Edit the Word file and rebuild, or edit `index.html` directly. The article text sits inside `<main id="article">`.

## Notes

Educational and entertainment purposes only. Not financial advice. See the AI-assisted disclosure at the end of the article. Add a license that suits you (for example CC BY 4.0 for the text) before publishing.
