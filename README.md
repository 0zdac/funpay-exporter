<div align="center">

<img src="cat.png" alt="funpay-exporter" width="128">

# funpay-exporter

**Export any FunPay chat into a clean, self-contained dark-themed HTML file.**

[![Version](https://img.shields.io/badge/version-1.0-7a5cff?style=for-the-badge)](https://github.com/0zdac/funpay-exporter/releases)
[![Manifest V3](https://img.shields.io/badge/Chrome-Manifest%20V3-4ade80?style=for-the-badge&logo=googlechrome&logoColor=white)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?style=for-the-badge&logo=javascript&logoColor=black)](#)
[![Dependencies](https://img.shields.io/badge/dependencies-none-3b82f6?style=for-the-badge)](#)

</div>

> [!NOTE]
> Everything runs locally in your browser. No servers, no tracking, no data leaves your machine. The export is just a file download.

## What it is

funpay-exporter is a tiny Manifest V3 Chrome extension (plus a no-install bookmarklet) that saves a full FunPay chat history as a single HTML file. It scrolls the chat all the way up to load every message, cleans up the markup, and wraps it in a polished dark layout you can open offline, archive, or share as proof of a deal.

## Capabilities

- **Full history**: auto-scrolls to the top of the chat until every message is loaded.
- **One-click export**: adds an `Export chat` item right into the chat's `⋮` menu.
- **Clean dark design**: centered card layout, custom scrollbar, hover highlights, tabular timestamps.
- **Date separators**: FunPay's date labels are rebuilt as neat pill dividers.
- **Tidy messages**: collapses stacked line breaks and restyles system alerts with a proper info icon.
- **Offline-ready**: page styles are embedded, so the file opens anywhere without FunPay.
- **Smart file naming**: saved as `funpay_<username>.html`.

## Quick start

### Option 1: Chrome extension

1. Download the latest `fpexport` zip from [Releases](https://github.com/0zdac/funpay-exporter/releases) and unpack it.
2. Open `chrome://extensions` in Chrome, Brave, or Edge.
3. Turn on **Developer mode** in the top right corner.
4. Click **Load unpacked** and select the unpacked folder.
5. Open any chat on [FunPay](https://funpay.com), click the `⋮` next to notifications, and hit **Export chat**.

### Option 2: Bookmarklet

Don't want to install anything? Create a new bookmark and paste this as the URL:

```js
javascript:(async function(){let chat=document.querySelector('.chat-message-list');if(!chat){alert('chat container not found');return;}let prevHeight=-1;while(chat.scrollHeight!==prevHeight){prevHeight=chat.scrollHeight;chat.scrollTop=0;await new Promise(r=>setTimeout(r,350));}let clone=chat.cloneNode(true);clone.querySelectorAll('.alert .fa, .alert i, .alert .glyphicon, [class*="icon-info"], [class*="fa-info"]').forEach(icon=>{let parent=icon.parentElement;icon.outerHTML=`<svg style="width: 18px; height: 18px; margin: 2px 12px 0 0 !important; fill: #3b82f6; flex-shrink: 0; position: static !important;" viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm1 15h-2v-6h2v6zm0-8h-2V7h2v2z"/></svg>`;if(parent){parent.style.setProperty('display','flex','important');parent.style.setProperty('align-items','flex-start','important');parent.style.setProperty('padding-left','16px','important');}});clone.querySelectorAll('div, span').forEach(el=>{if(el.children.length===0&&/^\d{1,2}\s+[а-яА-Яa-zA-Z]+(\s+\d{4})?$/.test(el.textContent.trim())){let text=el.textContent.trim().toLowerCase();let msgItem=el.closest('.chat-msg-item');let dateBlock=el.parentElement;let sep=document.createElement('div');sep.className='clean-date-row';sep.innerHTML=`<span class="clean-date-pill">${text}</span>`;if(msgItem){msgItem.before(sep);if(dateBlock&&dateBlock!==msgItem)dateBlock.remove();else el.remove();}else if(dateBlock&&!dateBlock.classList.contains('chat-message-list')){dateBlock.replaceWith(sep);}}});clone.querySelectorAll('.chat-msg-text').forEach(el=>{el.innerHTML=el.innerHTML.replace(/(<br\s*\/?>\s*){2,}/gi,'<br>');});let styles=Array.from(document.querySelectorAll('link[rel="stylesheet"], style')).map(el=>el.outerHTML).join('\n');let title=(document.querySelector('.chat-header .media-user-name')?.innerText.trim()||'funpay chat').toLowerCase();let html=`<!DOCTYPE html><html lang="en" class="dark-theme"><head><meta charset="utf-8"><title>chat: ${title}</title>${styles}<style>*{box-sizing:border-box;}::-webkit-scrollbar{width:8px;}::-webkit-scrollbar-track{background:#0f1013;}::-webkit-scrollbar-thumb{background:#262932;border-radius:4px;}::-webkit-scrollbar-thumb:hover{background:#343844;}html,body{height:auto!important;min-height:100vh!important;background:#0f1013!important;color:#e1e3e6!important;margin:0!important;padding:0!important;-webkit-font-smoothing:antialiased;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Inter,sans-serif!important;}.page-outer{padding:48px 20px 64px 20px!important;display:flex;justify-content:center;}.chat-wrap{width:100%;max-width:780px;background:#181a1f!important;padding:24px 32px 26px 32px!important;border-radius:16px;box-shadow:0 20px 50px rgba(0,0,0,0.55),0 0 0 1px rgba(255,255,255,0.03);border:1px solid #242730;}.chat-header-bar{display:flex;align-items:center;padding:0 12px 10px 12px;margin:0!important;border:none!important;}.chat-header-bar::before,.chat-header-bar::after,.chat-message-list::before,.chat-message-list::after{display:none!important;content:none!important;}.chat-title-group{display:flex;align-items:center;gap:10px;}.status-dot{width:8px;height:8px;border-radius:50%;background:#ffffff;box-shadow:0 0 10px rgba(59,130,246,0.6);}.chat-title{margin:0!important;font-size:17px!important;font-weight:600!important;color:#f3f4f6!important;letter-spacing:-0.2px;}.chat-message-list{max-height:none!important;overflow:visible!important;background:transparent!important;padding:0!important;margin:0!important;border:none!important;box-shadow:none!important;}.clean-date-row{display:flex!important;align-items:center!important;gap:14px!important;margin:18px 12px 12px 12px!important;background:transparent!important;border:none!important;}.clean-date-row:first-child{margin-top:4px!important;}.clean-date-row::before,.clean-date-row::after{content:""!important;flex:1!important;height:1px!important;background:#262932!important;display:block!important;position:static!important;border:none!important;}.clean-date-pill{background:#1f2229!important;color:#8b909a!important;padding:4px 14px!important;border-radius:999px!important;border:1px solid #2b2f3a!important;font-size:11px!important;font-weight:500!important;letter-spacing:0.3px!important;white-space:nowrap!important;}.chat-msg-item{border:none!important;padding:10px 12px!important;margin:2px 0!important;border-radius:10px;transition:background 0.15s ease;}.chat-msg-item:first-child{padding-top:4px!important;}.chat-msg-item:hover{background:rgba(255,255,255,0.025)!important;}.chat-msg-body{background:transparent!important;padding:0!important;margin:0!important;width:100%!important;}.chat-msg-head,.media-heading{margin:0 0 5px 0!important;padding:0!important;display:flex!important;align-items:center!important;justify-content:space-between!important;width:100%!important;}.chat-msg-text{color:#d8dce3!important;line-height:1.5!important;font-size:14px!important;margin:0!important;padding:0!important;word-break:break-word;}.chat-msg-text+.chat-msg-text,.chat-msg-body>div+div{margin-top:6px!important;padding-top:0!important;}.chat-msg-text p,.chat-msg-text div{margin:0 0 4px 0!important;padding:0!important;}.chat-msg-text p:last-child,.chat-msg-text div:last-child{margin-bottom:0!important;}.chat-msg-date{color:#686d78!important;font-size:11.5px!important;font-variant-numeric:tabular-nums;margin-left:auto!important;}.chat-msg-author-link,.media-user-name{color:#ffffff!important;font-weight:600!important;font-size:14px!important;}.chat-msg-author-link:hover{color:#60a5fa!important;text-decoration:none!important;}.alert,.alert-info,.alert-success,.alert-warning,.alert-danger,.chat-msg-alert{background-color:#1f2229!important;border:1px solid #2b2f3a!important;border-radius:10px!important;color:#cbd0d8!important;display:flex!important;align-items:flex-start!important;padding:13px 16px!important;margin:4px 0 0 0!important;width:100%!important;line-height:1.5!important;}.alert a,.chat-msg-alert a{color:#60a5fa!important;font-weight:500;text-decoration:none;}.alert a:hover,.chat-msg-alert a:hover{text-decoration:underline;}</style></head><body class="dark-theme"><div class="page-outer"><div class="chat-wrap"><div class="chat-header-bar"><div class="chat-title-group"><span class="status-dot"></span><h3 class="chat-title">chat: ${title}</h3></div></div>${clone.outerHTML}</div></div></body></html>`;let blob=new Blob([html],{type:'text/html;charset=utf-8'});let link=document.createElement('a');link.href=URL.createObjectURL(blob);link.download=`funpay_${title.replace(/[^a-z0-9_-]/g,'_')}.html`;link.click();})();
```

Open a FunPay chat and click the bookmark. Same export, no extension.

## How it works

1. Finds `.chat-message-list` and keeps scrolling up (350 ms steps) until the height stops changing.
2. Clones the chat DOM and rewrites dates, alerts, and line breaks.
3. Inlines the page stylesheets plus a custom dark theme.
4. Packs everything into a `Blob` and triggers a download.

## Project structure

```
funpay-exporter/
├── manifest.json   # MV3 manifest, content script on funpay.com
├── content.js      # export logic + menu button injection
└── cat.png         # icon
```

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `chat container not found` | Open an actual chat page, not the chat list. |
| No `Export chat` in menu | Reload the page; FunPay may have changed its markup. Open an issue. |
| Export is cut off | Slow connection, so let the chat finish loading and run it again. |

## Credits

- [0zdac](https://github.com/0zdac): author.

Found a bug or FunPay broke the layout? [Open an issue](https://github.com/0zdac/funpay-exporter/issues).
