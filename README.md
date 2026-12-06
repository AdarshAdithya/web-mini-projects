# Web mini projects

Small browser projects written while learning HTML, CSS and JavaScript. Each one is a plain HTML file:
no build step and no server. Open it in a browser.

## Projects

### QR code generator (`qr-code-generator/`)

Type any text or link and get a QR code on the page. Uses the [qrcode.js](https://github.com/davidshimjs/qrcodejs)
library from a CDN.

| File | What it is |
|---|---|
| `QR-Code generator.html` | The main version: input box, button, 150 x 150 QR code |
| `Practice.html` | A second version with a 200 x 200 code; it shows the text under the code and remembers the last entry in `localStorage` |
| `Today.html`, `Today.js` | A JavaScript classes exercise (a small `class` with a method), unrelated to the QR code |

### Language translator (`language-translator/`)

Pages that embed the Google Translate website widget, so a visitor can translate the page into another
language.

| File | What it is |
|---|---|
| `Translator.html` | A simple website layout (header, navigation, about section, footer) with the translate widget |
| `Practice.html` | A small form (name, number, email) with the translate widget |

Known issue: in `Translator.html` the widget's script address is written `https:translate.google.com/...`
(missing `//`), so the widget does not load there. `Practice.html` has the correct address.

## Run

Clone the repository and double-click any `.html` file, or open it from your browser's File menu.
An internet connection is needed for the CDN and Google Translate scripts.
