# Health-Labs

A private lab results viewer hosted as a static page: https://denyspiven.github.io/Health-Labs/

The page shows test results over time with charts, reference ranges and short explanations of what each test means. The data itself is encrypted, so nothing readable is stored in this repository.

## How it works

- `index.html` is the whole app: plain HTML, CSS and JavaScript, no build step and no dependencies.
- `data.enc.json` holds the data, encrypted with AES-256-GCM. The key is derived from a password with PBKDF2-SHA256 (600,000 iterations).
- The page asks for the password and decrypts the data in the browser with the Web Crypto API. Nothing is sent to a server.
- "Remember on this device" keeps the derived key in the browser's local storage, so the password is not needed on the next visit. The password itself is never stored.

## Features

- Results grouped by area, with search and an "out of range" filter
- A chart per test with the reference range that applied at the time of each result
- Ukrainian and English interface, light and dark themes
- Mobile-first layout

## Files

| File | Purpose |
|---|---|
| `index.html` | The viewer |
| `data.enc.json` | Encrypted data |
| `logo.svg`, `icon.png` | Icons |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Updating

The data is prepared and encrypted outside this repository, and the result is pushed here. There is nothing to build: GitHub Pages serves the files directly.

## Privacy

Anyone can download the encrypted file, so its safety depends on the password. Use a long one (at least 16 characters, for example five or six random words).
