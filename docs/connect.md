[<img src="../assets/mark.png" width="32" alt="Golden Drop home">](https://drop.goldenterminal.dev/) · [Overview](../README.md) · [Setup](connect.md) · [Examples](examples.md) · [Receiving](receiving.md) · [Link privacy](privacy.md)

# Connect Golden Drop to an AI chat

You need a connection only to create a link. If someone sent you a link, go straight to the [download guide](receiving.md).

## Start with the current chat

If Golden Drop is already available in the conversation, select it and try the small test below. You do not need to install a desktop agent. Signing in to a Golden account alone does not connect an AI app.

### Manual setup in ChatGPT

If your workspace supports custom MCP servers and file sharing, open its app or plugin settings and choose the option to add a custom MCP server. Exact menu names depend on your workspace. [OpenAI’s connection instructions](https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt-beta)

| Field | Value |
| --- | --- |
| Name | Golden Drop |
| Remote MCP server | `https://mcp.drop.goldenterminal.dev/mcp` |
| Sign-in | Choose guest access if offered, or use Golden OAuth to connect your account. |
| File delivery tool | `create_download_link` |

Review the requested access. Enable Golden Drop in the conversation where your files are available. If the workspace blocks custom connections, check with its administrator.

**Compatibility matters.** An AI client must support the file transfer mechanism used by the integration. MCP support alone does not guarantee it can pass an attachment or generated file. A client may be able to read document text without being able to send the original file.

## Make a first transfer

Use a harmless sample. Send this request in chat.

> Create a plain text file called hello.txt containing only the words “Hello from Golden Drop”. Give me a temporary download link for that file and show the expiration time.

1. Look for a link on `drop.goldenterminal.dev` and check the expiry.
2. Open the page on your phone or in a separate browser. Check the filename, then choose **Download file**.
3. Open the file and compare its contents with the requested text. If you only needed a copy for yourself, stop here.

For an existing attachment, ask for the original by name. A sentence describing a file, a local path or a pasted web address cannot stand in for the actual attachment.

## When a transfer fails

| What happened | What to do |
| --- | --- |
| Golden Drop is missing from the chat | Check which workspace you are using and whether the integration is enabled for this conversation. |
| The assistant can read the text but cannot send the file | Make the actual file available in the chat. For a personal copy, try the AI app’s own download action. |
| A requested attachment is missing | Identify the missing item. Supply it or explicitly select a smaller set. Do not label a partial ZIP as complete. |
| The file is too large or the request exceeds a limit | Check the displayed limit. The standalone tool accepts up to 20 files per request. Other limits may apply. If the full set exceeds a limit, stop and report it. Keep the requested package intact. |
| Delivery could not be confirmed | Check the latest result before trying again. A second attempt could create another active link. Never substitute a link from an earlier transfer. |
| The link no longer works | Ask the sender to check the expiry and create a fresh link if appropriate. |

[More examples](examples.md) · [Golden account help](https://mcp.goldenterminal.dev/customer-auth/account/help)
