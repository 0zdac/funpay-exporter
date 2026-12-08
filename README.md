<div align="center">

<img src="cat.png" width="96">

# funpay-exporter

export funpay chats to a clean dark html file

![manifest v3](https://img.shields.io/badge/manifest-v3-4ade80?style=flat-square) ![no deps](https://img.shields.io/badge/deps-none-3b82f6?style=flat-square)

</div>

## what it does

- scrolls the chat to the top and grabs the whole history
- adds `Export chat` to the chat's `⋮` menu
- saves everything as one offline html file: `funpay_<username>.html`
- runs locally, nothing gets sent anywhere

## extension

1. download `fpexport.zip` from [releases](https://github.com/0zdac/funpay-exporter/releases/latest) and unzip it
2. open `chrome://extensions` and turn on developer mode
3. click **load unpacked** and pick the folder
4. open any funpay chat → `⋮` → **export chat**

## bookmarklet

don't want the extension? make a new bookmark and paste the contents of [`bookmarklet.js`](bookmarklet.js) as the url. then open a chat and click it.

## issues

funpay changed something and it broke? [open an issue](https://github.com/0zdac/funpay-exporter/issues)
