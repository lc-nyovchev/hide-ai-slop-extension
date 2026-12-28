![Made in the EU](docs/assets/made-in-the-eu.svg)

# Hide AI Slop
A `manifest v3` Chrome/Chromium extension for automatically hiding AI generated slop summaries

<img width="640" height="400" alt="hide-slop" src="https://github.com/user-attachments/assets/cf7b46b1-6a1c-409e-89a4-3c047be7748b" />

# De-slops
- `google` search summaries
- `gmail` summaries
- `youtube` summaries
- more to come (feel free to open issue if you want something supported)

# Installation

## Chrome Webstore
You can find the extension directly in the [Chrome Webstore](https://chromewebstore.google.com/detail/hide-ai-slop/faoihddkdijgfklmejhdofigogkidfki) and install it from there.

## From source
1. Simply clone the repository
2. Go to `Chrome` -> `Extensions`
3. Select `Load Unpacked` and point to where you checked out the repository

## Testing
### Prerequisite: `nvm`
Install [nvm](https://github.com/nvm-sh/nvm)
### Install proper npm version
`nvm install`
### Run the tests
`npm run test`