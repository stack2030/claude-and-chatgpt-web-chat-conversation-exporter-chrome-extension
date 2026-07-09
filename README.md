# Claude and ChatGPT Web Chat Conversation Exporter Chrome Extension

**Export Claude.ai and ChatGPT web chat conversations locally to Markdown using bundled Claude exporter v0.1.6 and ChatGPT exporter v0.1.0, without a Stack2030 backend, analytics, tracking, or third-party upload.**

This is the combined extension for users who intentionally want both Claude and ChatGPT export support in one browser extension.

## Current version

Extension: **v0.1.1**  
Bundled Claude exporter: **Claude Web Chat Conversation Exporter v0.1.6**  
Bundled ChatGPT exporter: **ChatGPT Web Chat Conversation Exporter v0.1.0**

## What this repo contains

There are two relevant extension locations:

1. xtension/  
   The clean installable unpacked Chrome extension folder. Use this for manual local installation.

2. root-level source files such as manifest.json, popup.js, icons/, and xporters/  
   Repository source/build files. These are kept for development and packaging transparency.

For manual installation, use:

    extension/

For direct ZIP installation, use the GitHub release asset:

    claude-and-chatgpt-web-chat-conversation-exporter-chrome-extension-v0.1.1-unpacked.zip

Download link:

https://github.com/stack2030/claude-and-chatgpt-web-chat-conversation-exporter-chrome-extension/releases/download/v0.1.1/claude-and-chatgpt-web-chat-conversation-exporter-chrome-extension-v0.1.1-unpacked.zip

Release page:

https://github.com/stack2030/claude-and-chatgpt-web-chat-conversation-exporter-chrome-extension/releases/tag/v0.1.1

## What this extension does

1. You open a Claude.ai or ChatGPT conversation.
2. You click the browser extension icon.
3. You click **Export Claude chat** or **Export ChatGPT chat**.
4. The matching bundled exporter runs in the active tab.
5. A local Markdown file downloads.

## Privacy model

- bundled exporter code only
- no remote JavaScript
- no Stack2030 backend
- no analytics
- no tracking
- no third-party upload
- local Markdown download
- runs only after explicit user action
- uses same-origin provider data available to the active Claude.ai or ChatGPT session when needed

The extension may make same-origin requests to Claude.ai / Anthropic or ChatGPT / OpenAI endpoints available to the active session as part of exporting the currently open conversation.

It does not send conversation content to Stack2030 or any unrelated third-party service.

## Install option 1: Clone/download repo, then Load unpacked

1. Download or clone this repository.
2. Open Chrome or a Chromium browser.
3. Open:

    chrome://extensions/

4. Turn on **Developer mode**.
5. Click **Load unpacked**.
6. Select this folder inside the repository:

    extension/

7. Pin the extension from the browser extensions menu if you want it visible in the toolbar.
8. Open a Claude.ai or ChatGPT conversation.
9. Click the extension icon.
10. Click the matching export button.

## Install option 2: Download release ZIP, extract, then Load unpacked

Chrome cannot load a ZIP directly as an unpacked extension.

Download this GitHub release asset:

[claude-and-chatgpt-web-chat-conversation-exporter-chrome-extension-v0.1.1-unpacked.zip](https://github.com/stack2030/claude-and-chatgpt-web-chat-conversation-exporter-chrome-extension/releases/download/v0.1.1/claude-and-chatgpt-web-chat-conversation-exporter-chrome-extension-v0.1.1-unpacked.zip)

Or open the release page:

https://github.com/stack2030/claude-and-chatgpt-web-chat-conversation-exporter-chrome-extension/releases/tag/v0.1.1

Then extract the ZIP, open chrome://extensions/, turn on Developer mode, click **Load unpacked**, and select the extracted folder containing manifest.json.

## Install option 3: Chrome Web Store

Chrome Web Store publishing is planned.

After approval, install normally from the Chrome Web Store listing.

## Folder layout

    extension/
    ├─ manifest.json
    ├─ popup.html
    ├─ popup.css
    ├─ popup.js
    ├─ exporters/
    │  ├─ claude-web-chat-conversation-exporter-v0.1.6.js
    │  └─ chatgpt-web-chat-conversation-exporter-v0.1.0.js
    └─ icons/
       ├─ icon16.png
       ├─ icon32.png
       ├─ icon48.png
       └─ icon128.png

## Bundled exporters

Claude Web Chat Conversation Exporter v0.1.6  
https://github.com/stack2030/claude-web-chat-conversation-exporter/releases/tag/v0.1.6

ChatGPT Web Chat Conversation Exporter v0.1.0  
https://github.com/stack2030/chatgpt-web-chat-conversation-exporter/releases/tag/v0.1.0

## Project links

Project page:  
https://stack2030.github.io/claude-and-chatgpt-web-chat-conversation-exporter-chrome-extension/

Documentation:  
https://stack2030.github.io/claude-and-chatgpt-web-chat-conversation-exporter-chrome-extension/README.md

GitHub repo:  
https://github.com/stack2030/claude-and-chatgpt-web-chat-conversation-exporter-chrome-extension

All releases:  
https://github.com/stack2030/claude-and-chatgpt-web-chat-conversation-exporter-chrome-extension/releases

Extension release:  
https://github.com/stack2030/claude-and-chatgpt-web-chat-conversation-exporter-chrome-extension/releases/tag/v0.1.1

Direct release ZIP:  
https://github.com/stack2030/claude-and-chatgpt-web-chat-conversation-exporter-chrome-extension/releases/download/v0.1.1/claude-and-chatgpt-web-chat-conversation-exporter-chrome-extension-v0.1.1-unpacked.zip

Claude exporter release:  
https://github.com/stack2030/claude-web-chat-conversation-exporter/releases/tag/v0.1.6

ChatGPT exporter release:  
https://github.com/stack2030/chatgpt-web-chat-conversation-exporter/releases/tag/v0.1.0

## Security

See:

    SECURITY.md

Do not paste private conversation content into GitHub issues unless you intentionally choose to share it.

## Disclaimer

This is an independent open-source project by Stack2030.

It is not affiliated with, endorsed by, sponsored by, or officially associated with Anthropic, Claude, OpenAI, or ChatGPT.

## License

MIT License.