# Dataprius MCP

> Access your Dataprius folders and files: find, read, upload and organize your company's documents right from the conversation.

**Server URL:** `https://mcp.dataprius.com/mcp` (remote MCP server)
**Authentication:** OAuth 2.1, using your Dataprius API keys (Client Id and Secret Key)

Spanish version: [README.es.md](README.es.md)

Dataprius is cloud file storage for businesses. This connector lets the assistant work with the files in your Dataprius account on your behalf: explore the folder structure, find files and folders by name, read the content of text documents and images, upload new files (of any size, up to 2 GB), and keep everything organized by creating, renaming, moving or deleting folders and files. Account administrators can also manage the web users of the account and the folders each one can access.

Delete operations are marked as destructive, so the assistant asks for confirmation before removing anything. When you upload a file with the same name as an existing one, Dataprius keeps a backup copy of the previous version. Deleted files and folders go to the Dataprius recycle bin; they are not erased permanently.

## Features

- **Browse:** see the full content of a folder (subfolders and files) by ID or by path.
- **Read:** download text files (txt, csv, json, md, code...) and images so the assistant can read or summarize them.
- **Search:** find files and folders by name or tag, in the whole account or inside a folder.
- **Upload:** create new files in any folder, creating the path if it does not exist.
- **Large files:** upload and download files of up to 2 GB through a temporary link, without the file going through the conversation (see [Large files](#large-files-up-to-2-gb)).
- **Organize:** create, rename, move and delete folders and files.
- **Users and permissions:** list, create, edit, delete and invite the web users of the account, and allow or forbid folders for each one.

## Setup

1. Add Dataprius:
   - **Claude:** open the [Dataprius connector](https://claude.ai/directory/dataprius) in the connectors directory and add it. You can also add it as a custom connector with the URL `https://mcp.dataprius.com/mcp` (**Plugins** → **Add custom connector**).
   - **ChatGPT:** open the [Dataprius plugin](https://chatgpt.com/plugins/plugin_asdk_app_6b104de8b2b08191a226eb2209187eb2) in the plugin directory and add it.
2. The Dataprius page opens: enter your account's Client Id and Secret Key and click **Authorize**.
3. You return to the conversation with the connector enabled.

For other MCP clients, add a remote server with the URL `https://mcp.dataprius.com/mcp`; the client starts the OAuth flow.

### Mistral (Le Chat)

Mistral does not detect the sign-in method automatically, so add Dataprius as a custom connector and fill in the OAuth settings once. Do it from the Mistral Studio console at [console.mistral.ai/connectors](https://console.mistral.ai/connectors): in our tests, the OAuth option is disabled on `chat.mistral.ai/connections` and cannot be selected there.

1. Open [console.mistral.ai/connectors](https://console.mistral.ai/connectors) and click **New connector** → **Add custom connector**, keep **MCP** as the protocol and set the server to `https://mcp.dataprius.com/mcp`.
2. Under **Authentication**, choose **OAuth2.1** and turn on **Advanced OAuth Settings**.
3. Click **Import**, paste the JSON below and confirm. It fills in the flow (**Authorization Code - Dynamic Registration (DCR)**) and the authorization, token and registration URLs.
4. Set **Resource URL** to `https://mcp.dataprius.com/mcp` and make sure **Support PKCE (S256)** is on.
5. Click **Create and connect**, then enter your Client Id and Secret Key on the Dataprius page and click **Authorize**.

```json
{
  "issuer": "https://mcp.dataprius.com/",
  "authorization_endpoint": "https://mcp.dataprius.com/authorize",
  "response_types_supported": ["code"],
  "code_challenge_methods_supported": ["S256"],
  "token_endpoint": "https://mcp.dataprius.com/token",
  "token_endpoint_auth_methods_supported": ["client_secret_post", "none"],
  "grant_types_supported": ["authorization_code", "refresh_token"],
  "scopes_supported": ["dataprius"],
  "revocation_endpoint": "https://mcp.dataprius.com/revoke",
  "revocation_endpoint_auth_methods_supported": ["client_secret_post"],
  "registration_endpoint": "https://mcp.dataprius.com/register"
}
```

## Authentication

OAuth 2.1. You need a Dataprius account and its API keys (Client Id and Secret Key), available in Dataprius Desktop. More information: [Get API Keys](https://dataprius.com/en/api-developers-zone-version-2-0.html).

## Tools

The server exposes 26 tools. Read-only tools never change anything in your account.

| Tool | What it does | Read-only | Destructive |
|---|---|---|---|
| `browse_folder` | Full content of a folder (info, subfolders and files) | Yes | No |
| `list_folders` | Subfolders of a folder, paginated | Yes | No |
| `list_files` | Files of a folder, paginated | Yes | No |
| `get_folder_info` | Details of a folder | Yes | No |
| `find_folder_by_path` | Path → folder ID | Yes | No |
| `search` | Finds files and folders by name or tag (up to 500 results) | Yes | No |
| `get_file_info` | Details of a file | Yes | No |
| `download_file` | Content of a small file (text, image or base64). Larger files return a temporary download link | Yes | No |
| `create_download_link` | Temporary link to download a file of any size | Yes | No |
| `create_folder` | Creates a subfolder | No | No |
| `create_folder_path` | Creates a full path | No | No |
| `rename_folder` | Renames a folder | No | No |
| `rename_file` | Renames a file | No | No |
| `move_folder` | Moves a folder (with its contents) to another folder or to the root; folders with the same name are merged | No | Yes |
| `move_file` | Moves a file to another folder (not to the root) | No | No |
| `upload_file` | Uploads a small file written in the call (overwrites if it exists; the previous version is kept as a backup) | No | Yes |
| `create_upload_link` | Temporary link to upload files of up to 2 GB to a folder (overwrites files with the same name; previous version kept as a backup) | No | Yes |
| `delete_folder` | Deletes a folder and its contents | No | Yes |
| `delete_file` | Deletes a file | No | Yes |
| `list_users` | Web users of the account, paginated | Yes | No |
| `get_user` | Details of a web user | Yes | No |
| `create_user` | Creates a web user (does not send an e-mail) | No | No |
| `update_user` | Edits a web user; the password is never changed by this tool | No | Yes |
| `delete_user` | Deletes a web user | No | Yes |
| `invite_user` | Sends an e-mail invitation with a one-time code; the user then chooses their own password | No | No |
| `set_folder_permission` | Allows or forbids a web user a folder and its subfolders | No | Yes |

The user tools work on the account's web users and require an account with permission to manage them.

Folders and files are identified by short IDs (e.g. `X3lXnB`); the root folder ID is `0`. Paths are relative to the root, e.g. `Administration/Invoices`.

## Large files (up to 2 GB)

Files travel through the conversation only when they are small. For anything bigger, and for PDFs, images, videos or zip files, the assistant uses a **temporary link** and the file never goes through the chat:

- **Upload:** the assistant calls `create_upload_link` and gives you a link. Open it in any browser (computer, tablet or phone) and drop the file; several files can be sent with the same link. If the assistant can run commands, it can also upload the file itself with `curl -T file <link>`.
- **Download:** the assistant calls `create_download_link` (or `download_file`, which returns the link automatically when the file is large) and gives you a link that you open in the browser or fetch with `curl`.

Each link is valid for a few minutes (15 for uploads, 30 for downloads), is tied to your account and to a single folder or file, and cannot be used for anything else. The file is streamed straight between your device and Dataprius; the server does not keep a copy.

## Examples

1. "What's in my Clients folder?" — The assistant lists its subfolders and files.
2. "Read Budget 2026.csv in the Projects folder and give me the total per department." — It finds the folder, downloads the file and calculates the totals.
3. "Create the folder Clients/ACME/2027 and save a meeting-notes.md file in it with a summary of this conversation." — It creates the full path and uploads the file.
4. "Rename report.txt in the Sales folder to report-final.txt." — It finds the file and renames it.
5. "Move report-final.txt from Sales to the Archive folder." — It finds both folders and moves the file.
6. "I want to upload a 500 MB video to Marketing/Videos." — It gives you a link; you open it, drop the video and it lands in that folder.
7. "Find every file with 'invoice' in its name and tell me which folders they are in." — It searches the account and lists the results by folder.

## Privacy

The Client Id and Secret Key are stored encrypted (AES-256-GCM) and used only to call the Dataprius API on the user's behalf. Access tokens are stored only as hashes. The server does not store file content: it only passes it between Dataprius and the assistant, or, for large files, between your device and Dataprius through a temporary link. Those links are random, expire in minutes, are kept in memory only as a hash and are lost when the server restarts. Connections expire after 30 days without use, and data for a user with no connections is deleted after 90 days.

Privacy policy: [Dataprius legal notice and privacy policy](https://dataprius.com/en/dataprius-legal-advice.html)

## Troubleshooting

| Problem | What to do |
|---|---|
| The authorization page rejects the keys | Check the Client Id and Secret Key; request new ones if needed. |
| The connector stops working after a while | The connection may have expired (30 days without use). Remove it and add it again. |
| "Too many requests" (429) | The Dataprius API limits requests per IP; wait a few minutes and retry. |
| A folder or file is not found | Use `browse_folder` from the root (`0`) and navigate using the returned IDs. |
| An upload or download link says it is not valid or has expired | Links last a few minutes and some are single-use. Ask the assistant for a new one. |

## Also listed in

- [Claude connectors directory](https://claude.ai/directory/dataprius)
- [ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6b104de8b2b08191a226eb2209187eb2)
- [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=dataprius): `com.dataprius/mcp`
- [Glama](https://glama.ai/mcp/connectors/com.dataprius/mcp) · [MCP.so](https://mcp.so/servers/dataprius-7157df) · [LobeHub](https://lobehub.com/mcp/dataprius)

## Related

- [Dataprius REST API v2 documentation](https://github.com/Dataprius/dataprius-api-docs) · [OpenAPI spec](https://api.v2.dataprius.com/openapi.json)
- [Interactive API docs (Postman)](https://api.dataprius.org)
- [Dataprius website](https://dataprius.com/en/home.html)

## Support

[Contact](https://dataprius.com/en/contact.html) · https://dataprius.com
