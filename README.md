[README.md](https://github.com/user-attachments/files/29778708/README.md)
# QR Studio

A QR code generator with custom design — built as a single HTML file that works completely offline. No server, no dependencies, no tracking. Just open it in your browser.

<!-- Add a screenshot here: drag & drop an image while editing this file on GitHub -->

## ✨ Features

**Content**
- Any text or URL, full Unicode support (Cyrillic included)
- Adjustable error correction level (L / M / Q / H)
- Configurable quiet zone (margin)

**Design**
- Module styles: square, rounded, diamond
- Finder eye styles: square, rounded
- Solid color, linear gradient (with angle control) or radial gradient fill
- Custom background color or transparent background

**Logo**
- Drag & drop logo embedding
- Adjustable logo size (10–30%)
- Optional backdrop behind the logo
- Modules under the logo are automatically excavated
- Error correction auto-switches to H when a logo is added, keeping the code scannable

**Export**
- PNG up to 4096 × 4096
- Vector SVG
- Copy to clipboard

## 🚀 Usage

1. Download `qr-generator.html`
2. Open it in any modern browser
3. That's it — works offline, nothing is sent anywhere

Or try the live demo: **[link to your GitHub Pages]**

## 🔒 Privacy

Everything runs locally in your browser. No analytics, no network requests, no data leaves your machine.

## 🛠 Tech

- Vanilla JavaScript, HTML, CSS — zero frameworks
- Canvas 2D rendering with a custom module/eye/gradient renderer
- Hand-built SVG exporter
- QR encoding: [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT) by Kazuhiko Arase, embedded for offline use

## 📄 License & Credits

© 2026 xanon. All rights reserved.

QR encoding library: qrcode-generator, © Kazuhiko Arase, [MIT License](https://opensource.org/licenses/mit-license.php).
"QR Code" is a registered trademark of DENSO WAVE INCORPORATED.
