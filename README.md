# Referral Desk

A local-first helper for LinkedIn referral outreach. Type a company, see which of your connections work there, and get the right message ready for each person: cold, warm, or skip.

Everything runs in your browser. There is no backend, no account, and no automation. Your data never leaves your device, and you send every message yourself.

<!-- Add a screenshot: docs/screenshot.png -->

## Why

Every time a new opening shows up, the routine is the same: open LinkedIn, find connections at that company, remember whether you've messaged each one before, and pick the right message. With thousands of connections, that is slow and easy to get wrong.

Referral Desk reads your LinkedIn data export once, works out your history with every connection, and turns each opening into a short list of people with a message ready to paste.

## Features

- **Automatic classification** of every connection from your export:
  - **Replied:** they have answered you before, so use the warm message.
  - **New:** you have never messaged them, so use the cold message.
  - **Waiting:** you messaged them recently and the reply window is still open.
  - **Ignored:** you messaged them, no reply, and the wait window has passed.
  - **Skipped:** you chose not to contact them again.
- **Company lookup** with aliases (`Amazon, AWS, Amazon Web Services`) and autocomplete from your own connections.
- **Cold / Warm / Skip buttons** on every person, with the suggested one pre-highlighted.
- **Message templates** with fill-ins: `{first_name}`, `{company}`, `{role}`, `{job_link}`, `{job_id}`, `{job_id_text}`, `{their_position}`.
- **Message variation:** `{option one|option two}` picks one at random per person, so messages don't read like copies.
- **Sent log:** mark messages as sent, so you never message the same person twice for the same opening.
- **Job link parsing:** paste a LinkedIn job link and the job ID and a clean link are filled in for you.
- **Works on desktop and phone**, and supports light and dark mode.
- **Backup and restore** of your skips, log, and templates, so you can move between devices.

## Privacy

- No server, no analytics, no network requests. The app is a single HTML file.
- Your connections and messages are parsed in the browser and stored in that browser's `localStorage`.
- Nothing is sent to LinkedIn. The app never logs in, scrapes, or automates anything. You paste and send each message yourself.
- Do not commit your LinkedIn export to Git. The included `.gitignore` excludes it.

## Getting started

1. **Export your LinkedIn data.** Go to Settings, then Data privacy, then Get a copy of your data. Choose the larger archive that includes Connections and Messages. LinkedIn emails you a download link, which can take up to 24 hours.
2. **Open the app.** Open `index.html` in a browser, or use the hosted version if you enabled GitHub Pages.
3. **Load your data.** Under "Your LinkedIn data", select `Connections.csv` and `messages.csv` together.
4. **Set up your templates.** Open "Message templates" and replace the placeholders with your own cold and warm messages.

## Using it for an opening

1. Fill in **This opening**: company, role title, job link. The job ID fills in from the link when it can.
2. Open the **Ready** tab to see people you can contact.
3. Tap **Cold** or **Warm** on a person. The message is copied and their profile opens in a new tab. Paste it and send.
4. Come back and press **I sent it** to log it.
5. Press **Skip** on anyone you don't want to contact again.

## Using it on your phone

The app is a static page, so it works on a phone browser. To host it for free:

1. Push this repo to GitHub.
2. Go to Settings, then Pages, and deploy from the `main` branch.
3. Open the Pages URL on your phone and bookmark it.

Data is stored per browser. To move your data from a laptop to a phone, use **Backup and move to another device**: download a backup on one device, then restore it on the other. Always use the same browser on a given device.

## How matching works

- Connections come from `Connections.csv`. Message history comes from `messages.csv`.
- Messages are matched to people by profile URL first, then by name when the name is unique.
- Your own name is detected as the most frequent sender. You can correct it and recalculate if it is wrong.
- Company matching ignores case, punctuation, and suffixes such as Inc, Ltd, and Pvt.

## Limitations

- It does not send messages. This is deliberate, because automating LinkedIn can get an account restricted.
- LinkedIn exports can change. If the CSV columns change, parsing may need an update.
- Group chats count as a message to everyone in the conversation.
- Data lives in browser storage, so clearing site data erases it unless you have a backup.
- The "Replied" status comes from your export. After new replies arrive, re-export to refresh.

## Tech

Plain HTML, CSS, and JavaScript in a single file. No build step and no dependencies.

## Roadmap

- Optional AI rewrite of each message using the role and the person's position
- Import and export of the sent log
- Per-company notes

## Disclaimer

This project is not affiliated with or endorsed by LinkedIn. Use it in line with LinkedIn's terms of service and send messages manually.

## License

MIT# Referral-Desk
