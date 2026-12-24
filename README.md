[![Golden Drop. Your AI creates. Golden Drop delivers.](assets/cover.webp)](https://drop.goldenterminal.dev/)

# Golden Drop

Share selected files from an AI chat with **one temporary download link**. A single file keeps its original contents. Multiple files travel together in one ZIP. With **Golden Drop Pro**, you can set an expiration time, require a password and limit downloads directly from chat.

The recipient opens the link in a browser and downloads the result without a Golden account.

[Connect Golden Drop](docs/connect.md) · [Manage links in chat](#manage-links-directly-from-chat) · [Check link privacy](docs/privacy.md) · [Visit the website](https://drop.goldenterminal.dev/)

## Manage links directly from chat

Send a proposal to a client, give them a week to review it and cap the number of downloads. Start with one request in your AI chat.

> Create a password-protected link for proposal.pdf. Keep it active for seven days or five completed downloads, whichever comes first. Tell me when it expires in my time zone.

With **Golden Drop Pro**, you can manage that same link as the project changes.

| When you need to… | Ask in the same chat |
| --- | --- |
| Check the link | “When does the proposal link expire? How many downloads are left?” |
| Get a notification | “Let me know when someone downloads the proposal for the first time.” |
| Give the client more time | “Extend the proposal link by two days. Keep the password and download limit.” |
| Correct a mistake | “Replace the proposal with proposal-v2.pdf. Keep the same link and access settings.” |
| Close access early | “Disable the proposal link now and confirm it’s inactive.” |

**Five downloads means five completed transfers across all recipients.** One person can use all five. Opening the download page doesn’t count. Replacing the file or disabling the link cannot change copies that people have already saved.

### Choose the rules for each delivery

- **Expiration** · Set a lifetime from 5 minutes to 7 days. For a short review, try “Make this link expire in 45 minutes.”
- **Downloads** · Allow up to 20 completed downloads per link. For a single handoff, try “Close the link after the first download.”
- **Branding** · Use your logo and colors on an ad-free download page. Try “Use my agency’s branding for this delivery.”

> [!IMPORTANT]
> Check the confirmed settings before sharing. If password protection, expiry or a download limit is missing, don’t send the link. Anyone with an unprotected active link can download the file. Share the password through a separate channel.

## Share two files from your phone

You’ve prepared a presentation and a budget in the same conversation. You want to send both to a colleague from your phone, without sharing the conversation or the drafts.

> Use Golden Drop to put the final slides and budget in one ZIP. Leave out the drafts. Give me one temporary link and tell me when it expires.

![Example showing slides.pptx and budget.xlsx bundled into project.zip, with Download file and four ways to share the link](assets/example.webp)

*Illustration with sample files. The actual download page shows the name, size and expiration time for your delivery.*

1. **Select the files in chat.** Name the exact versions you want. Your AI app must be able to transfer the files themselves.
2. **Check the result.** Confirm the file count and expiration time. If the package matters, open the ZIP yourself and check the contents before forwarding it.
3. **Share the link.** Open the download page and choose **WhatsApp**, **Email**, **Telegram** or **Copy link**. You choose the recipient and send the message. Golden Drop does not message anyone automatically.

## Choose exactly what goes out

| What you ask for | What the recipient gets |
| --- | --- |
| “Return the original document I attached, unchanged.” | The original file, if your AI app can supply it. |
| “Share only the PDF you just created.” | One PDF. No original attachment or earlier draft. |
| “Send the original document and the final spreadsheet together.” | One ZIP containing those two files. |
| “Send the latest version” when two versions are unclear. | Clarify which file you mean before creating a link. |

The link gives access to the selected delivery. It does not open your chat. Check the documents themselves for comments, hidden sheets and personal information.

## What do I need?

**To send**, use a compatible AI app with Golden Drop connected. The standalone integration uses the Model Context Protocol (MCP). You can use it without installing Golden Terminal, pairing a device or granting shell access. [Set up your first transfer](docs/connect.md)

**To receive**, open the link before it expires, enter the password if prompted and choose **Download file**. You can save it on a phone or computer. [Help with a download](docs/receiving.md)

**Already using Golden Terminal?** If your connected app exposes `share_files`, you can use that integration for delivery. The standalone Golden Drop tool is called `create_download_link`.

## Is Golden Drop open source?

Golden Drop is a hosted, closed-source service. This repository contains user guides, examples and illustrations. It includes no server or connector implementation.

## Support and feedback

- **File delivery and account help** · [support@goldenterminal.dev](mailto:support@goldenterminal.dev)
- **Subscriptions and billing** · [billing@goldenterminal.dev](mailto:billing@goldenterminal.dev)
- **Report an abusive link** · [abuse@goldenterminal.dev](mailto:abuse@goldenterminal.dev). [Reporting instructions](SECURITY.md#suspected-abuse-of-a-link)

- [Examples for everyday tasks](docs/examples.md) and [troubleshooting](docs/connect.md#when-a-transfer-fails)
- [How Golden Drop handles files](docs/privacy.md) and [how to report a security issue](SECURITY.md)
- [Report a documentation error](https://github.com/goldenterminal/golden-drop/issues/new) with a page name and a generic example. Keep download links, files and account details out of GitHub issues.

[How it works](https://drop.goldenterminal.dev/how-it-works/) · [Security](https://drop.goldenterminal.dev/security/) · [Privacy](https://drop.goldenterminal.dev/privacy/) · [Terms](https://drop.goldenterminal.dev/terms/)
