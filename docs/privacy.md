[<img src="../assets/mark.png" width="32" alt="Golden Drop home">](https://drop.goldenterminal.dev/) · [Overview](../README.md) · [Setup](connect.md) · [Examples](examples.md) · [Receiving](receiving.md) · [Link privacy](privacy.md)

# Who can access a Golden Drop file?

**Anyone who has the active link can download the file.** There is no recipient sign-in step. Treat the link as private, including when it appears in screenshots, message previews, shared documents and browser history.

## What moves where

| Stage | What happens |
| --- | --- |
| AI chat | Your AI app interprets your request and supplies the selected files. Golden Drop does not need the whole conversation to deliver them. |
| Delivery | Golden Drop stores a temporary copy. It processes metadata including file name, size, SHA-256 checksum, creation time and expiry. Multiple files are bundled into one ZIP. |
| Recipient | The browser opens the download page and retrieves the file. A recipient can keep a local copy or forward the active link. |
| Expiry | The service checks expiry before serving a file. Background cleanup removes expired objects. Copies already downloaded or forwarded as attachments are outside that process. |

The download link does not grant management rights. If you shared a link with the wrong person, remove it from the message where possible and use a revocation option if your integration provides one. Removing a message alone cannot disable a link.

## Before sharing

- Review the exact versions and remove private comments, embedded files or hidden sheets that should stay private.
- Leave passwords, API keys, payment card details, protected health information and government IDs out of transfers.
- Use the expiration shown for the actual delivery. A forwarded link retains the same deadline.
- If you require identity checks, long-term storage or end-to-end encryption, choose a service that provides those controls.

Golden Drop uses HTTPS in transit and stores a server-side copy for delivery. The service does not claim end-to-end encryption or malware scanning. A checksum is useful for checking file integrity. It cannot establish that a file is safe to open.

[Security details](https://drop.goldenterminal.dev/security/) · [Privacy notice](https://drop.goldenterminal.dev/privacy/) · [Terms](https://drop.goldenterminal.dev/terms/) · [Report a concern](../SECURITY.md)
