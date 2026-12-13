# Lumen

A clean, fast search page with an AI answer at the top, like an AI overview.
It is one file (`index.html`). You open it from a zip, and it works on a Chromebook.

- **AI Overview** – Google Gemini gives the answer straight away, word by word, with sources.
- **Follow-up questions** – ask more about the same answer, like a chat.
- **Instant answers** – math, unit conversions, the time in a city, the date and timers. They need no AI and no internet.
- **Wikipedia results** – real results under the answer, and quick links to Google, YouTube, DuckDuckGo, Bing and Wikipedia.
- **History, copy and themes** – recent searches on your device, a copy button, and light, dark or automatic mode.
- **Fast** – no frameworks, no web fonts and no trackers. It is one file of about 75 KB.

## Use it on a Chromebook

1. On the GitHub page, click **Code**, then **Download ZIP**.
2. Open the **Files** app and open **Downloads**.
3. Double-click the zip file, then copy the `lumen-search-main` folder into **Downloads** (or **My files**).
4. Open the folder and double-click `index.html`. It opens in Chrome.
5. Bookmark the page (Ctrl + D), so you can open it again with one click.

Tip: you can also open `index.html` straight from inside the zip. Copying the folder out of the zip first is better, because the zip view can close.

## Get the free AI key

1. Go to [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and sign in with a Google account.
2. Click **Create API key** and copy the key.
3. In Lumen, click the gear button (Settings), paste the key and click **Save key**.

Lumen checks the key and tells you if it works. The key stays only in this browser. Lumen sends it only to Google.

**Never put your key in a file or in this repo.** Anyone who has the key can use your quota.

## What to know

- **Free keys have no live Google Search.** Google allows live Google Search only on keys that have billing turned on. Free keys get facts from Wikipedia and the model's own knowledge. If you turn on billing, also turn on **Live Google Search** in Settings. Lumen then shows Google sources.
- **Free keys have limits.** If you search a lot in one minute, Google can say "limit reached". Lumen then tries the next model automatically. If all models are busy, wait a minute.
- **It is a search page, not a full browser.** Most websites (Google, YouTube and others) do not allow other pages to show them inside a frame. So result links open in a new Chrome tab. If you type a web address such as `youtube.com`, Lumen opens it in a new tab.
- **School Chromebooks.** An admin can block zip downloads, local files or the Gemini website. Some school Google accounts cannot make an API key. Then use an account that is allowed to.
- **Privacy.** Searches go to Wikipedia, and to Google when you have a key. History stays on your device. You can turn it off or clear it in Settings.
- **The key and local files.** Chrome lets all files opened from your computer share the same saved data. Only open HTML files that you trust in the same browser profile.
- **AI can be wrong.** Check the sources for anything important.

## Things to try

| Type this | You get |
|---|---|
| `why is the sky blue` | AI answer with sources |
| `15% of 80` | `12` |
| `sqrt(144) + 2^3` | `20` |
| `5 km to miles` | `3.10686 miles` |
| `100 f to c` | `37.7778 degrees Celsius` |
| `how many feet in a mile` | `5,280 feet` |
| `time in Tokyo` | the time in Tokyo now |
| `timer 5 min` | a timer in the corner that beeps at the end |

## How it works

- `index.html` holds all the HTML, CSS and JavaScript.
- Gemini streaming API (`streamGenerateContent`). The page uses model `gemini-4-hydrogen` first, then `gemini-flash-latest`, then `gemini-3.5-flash-lite` when a model is busy or over its limit.
- The Wikipedia API (`origin=*`) gives the facts and the result list.
- Security: a strict Content Security Policy. Only the page's own script can run, and the page connects only to Google and Wikipedia. All AI text is escaped before it shows, so it cannot add HTML or scripts.

## License

MIT. See [LICENSE](LICENSE).
