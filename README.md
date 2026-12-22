# ChatGPT Cleaner

A free, open source browser extension for managing your ChatGPT conversation history.

ChatGPT Cleaner helps you find old conversations and delete them in bulk without having to remove each chat individually. It is built with vanilla JavaScript and does not require any third-party libraries.

## Installation

### Firefox

[Install ChatGPT Cleaner from Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/chatgpt-cleaner/)

### Chrome and Microsoft Edge

Chrome and Edge support is planned. A compatible manual build still needs testing before it can be released.

I am currently funding this project myself. Donations would help cover the Chrome Web Store developer registration fee and support future development. The extension itself will remain free.

## Features

- Scan your ChatGPT conversation history.
- Search conversations by title.
- Filter active and archived chats.
- Sort conversations by date or title.
- Select and delete multiple conversations.
- Review your selection before confirming deletion.
- Pause, resume or stop the deletion queue.
- Retry failed deletions.

## How to use

1. Open [ChatGPT](https://chatgpt.com/) and sign in.
2. Open ChatGPT Cleaner from your browser toolbar.
3. Scan your conversations if they have not already been loaded.
4. Search, filter and select the conversations you want to remove.
5. Click **Delete**, review your selection and confirm.

**Important:** Deleted conversations cannot be recovered through this extension. Stopping a deletion job does not restore conversations that have already been deleted.

## Privacy

The extension runs in your browser and communicates with ChatGPT to retrieve and manage your conversations. It does not use a separate backend or analytics service.

## What's new in v1.0.1

- Reduced unnecessary repeated scanning.
- Prevented overlapping scans.
- Restricted automatic scanning during deletion.
- Improved selection handling during the deletion process.

## Development

To test the extension locally in Firefox:

1. Clone or download this repository.
2. Open `about:debugging#/runtime/this-firefox` in Firefox.
3. Click **Load Temporary Add-on**.
4. Select `firefox/manifest.json`.

No bundler or package installation is required for the Firefox build.

## Contributing

Bug reports, suggestions and pull requests are welcome.

If something does not work, open an issue with your browser version, extension version and steps to reproduce the problem. Please do not include private conversation content or account credentials.

## Support

If you find ChatGPT Cleaner useful, consider starring the repository or leaving a review on Firefox Add-ons.

Financial contributions would help bring the extension to more browsers. A donation link will be added once it is available.

## License

Released under the [MIT License](LICENSE).

Created and maintained by Prabhakar Singh.

This is an independent project and is not affiliated with OpenAI.
---

<div align="center">

  <p>Developed and maintained by</p>

  <h3>
    <a href="https://github.com/prabhakarxd">
      Prabhakar Singh
    </a>
  </h3>

  <p>Building useful tools for everyone.</p>

</div>
