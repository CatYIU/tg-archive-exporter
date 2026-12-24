# TG Archive Exporter (1-Year Text Edition)

A lightweight, open-source **Google Colab** script that exports your Telegram account's past **1 year of text history**—users, bots, groups, supergroups, channels, and extracted URLs—into a clean, minimalist dark-mode HTML dashboard.

> **Created by:** Prabhav ([@PrabhavX0](https://www.youtube.com/@PrabhavX0))

---

## 🔒 Zero Data Stealing / 100% Transparent
Because this script asks for your Telegram login, it is completely normal to be cautious. Here is why this script is safe:
- **No Hidden Code or Obfuscation:** Everything is plain, readable Python. You can inspect every single line before running it.
- **No External Servers / No Webhooks:** Your messages, phone number, contacts, `API_ID`, `API_HASH`, and OTP are never sent to the author or any third-party server.
- **Runs Strictly in Your Own Session:** The script executes inside your private Google Colab runtime using the official **Telethon** library.
- **Automatic Session Cleanup:** As soon as `tg.html` downloads to your device, the script deletes the temporary `s.session` file from Colab automatically.
- **Offline Output:** Your exported `tg.html` stays on your own computer and is never uploaded anywhere.

---

## ✨ Features
- **1-Year Date Cutoff:** Pulls messages up to 365 days old (text-only for speed; media is labeled `[Media]`).
- **Smart Chat Filters:** Filter instantaneously by `All`, `User`, `Bot`, `Group`, `Supergroup`, or `Channel`.
- **Sorted by Activity:** Your most active chats appear at the top automatically.
- **Full-Text Search & Highlighting:** Search across chat names, IDs, usernames, and inside message text with live yellow keyword highlights.
- **One-Click Copy & Direct Links:** Copy any User ID or `@username` with one click, and jump straight to chats via `t.me/` links.
- **Extracted URLs Tab:** Automatically gathers unique `http/https` links found across your exported chats.
- **Hide Empty Chats:** Optional toggle to hide chats with `0` messages in the past year.

---

## 🚀 How to Run (Google Colab)
1. Open [Google Colab](https://colab.research.google.com/) and create a new notebook.
2. **Cell 1** — Install Telethon:
   ```python
   !pip install -q telethon
   ```
3. **Cell 2** — Copy and paste the full code from `export.py` and click **Run**.
4. Enter your own **`API_ID`** and **`API_HASH`** (get them free from [my.telegram.org](https://my.telegram.org) → *API development tools*).
5. Enter your phone number (with country code, e.g. `+91...`) and the OTP Telegram sends to your app.
6. Wait for the script to finish—**`tg.html`** will download automatically. Double-click it to open in any browser.

---

## ⚠️ Safety Tips
- **Never** share your `API_ID`, `API_HASH`, Telegram login OTP, or `.session` file with anyone.
- **Large Accounts:** The script caps at `2000` messages per chat by default to keep Colab fast and avoid Telegram rate limits (`FloodWait`).
- **Verify Before Running:** Always check the code yourself if you found a copy of this script outside this official repo.

---

## 🙏 Support & Thanks
Thanks for using **TG Archive Exporter**!  
If this script helped you, please **subscribe to my YouTube channel** and check out my videos:  
👉 [Prabhav (@PrabhavX0)](https://www.youtube.com/@PrabhavX0)

---

## 📜 Credit & License
Made by **Prabhav (`@PrabhavX0`)**.  
Attribution is required if you redistribute, modify, or showcase this script. See `LICENSE` for details.
