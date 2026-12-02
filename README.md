# Dataprius MCP

> Access your Dataprius folders and files: search, read, upload and organize your company's documents, and manage web users and their folder access, right from the conversation.

**Server URL:** `https://mcp.dataprius.com/mcp` (remote MCP server)
**Authentication:** OAuth 2.1, using your Dataprius API keys (Client Id and Secret Key)

Spanish version: [README.es.md](README.es.md)

Dataprius is cloud file storage for businesses. This connector lets the assistant work with the files in your Dataprius account on your behalf: explore the folder structure, search by name or tag, find a folder by its path, read the content of text documents and images, upload new files and keep everything organized by creating, renaming, moving or deleting folders and files. It can also manage the web users of the account (the external users who get access to folders) and the folders each of them can access.

Delete operations, and actions that change a web user or the folders a user can access, are marked as destructive, so the assistant asks for confirmation before running them. Inviting a web user sends a real e-mail. When you upload a file with the same name as an existing one, Dataprius keeps a backup copy of the previous version. Deleted files and folders go to the Dataprius recycle bin; they are not erased permanently.

## Features

- **Browse:** see the full content of a folder (subfolders and files) by ID or by path.
- **Read:** download text files (txt, csv, json, md, code...) and images so the assistant can read or summarize them.
- **Search:** find folders and files by name or by file tags, in the whole account or inside a folder (up to 500 results).
- **Upload:** create new files in any folder, creating the path if it does not exist.
- **Organize:** create, rename, move and delete folders and files.
- **Web users and permissions:** list, create, modify and delete web users, send them an invitation e-mail, and allow or forbid a folder (and its subfolders) to each of them.

## Setup

Dataprius is a remote MCP server. Any MCP client that supports remote servers with OAuth can use it with this URL: `https://mcp.dataprius.com/mcp`. When you connect, the Dataprius authorization page opens and asks for your Client Id and Secret Key (see [Authentication](#authentication)).

### Claude

The connector is available in the [Claude connectors directory](https://claude.ai/directory/dataprius).

1. Open the [Dataprius connector](https://claude.ai/directory/dataprius) and add it. Or add it as a custom connector with the URL `https://mcp.dataprius.com/mcp` (in Claude: **Plugins** → **Add custom connector**).
2. The Dataprius page opens: enter your account's Client Id and Secret Key and click **Authorize**.
3. You return to the conversation with the connector enabled.

### Other MCP clients

Add a remote server with the URL `https://mcp.dataprius.com/mcp`; the client starts the OAuth flow and the Dataprius authorization page opens.

## Authentication

OAuth 2.1. You need a Dataprius account and its API keys (Client Id and Secret Key), available in Dataprius Desktop. More information: [Get API Keys](https://dataprius.com/en/api-developers-zone-version-2-0.html).

## Tools

The server exposes 24 tools. Read-only tools never change anything in your account.

| Tool | What it does | Read-only | Destructive |
|---|---|---|---|
| `browse_folder` | Full content of a folder (info, subfolders and files) | Yes | No |
| `list_folders` | Subfolders of a folder, paginated | Yes | No |
| `list_files` | Files of a folder, paginated | Yes | No |
| `get_folder_info` | Details of a folder | Yes | No |
| `find_folder_by_path` | Path → folder ID | Yes | No |
| `search` | Searches folders and files by name or file tags, in the account or inside a folder (max. 500 results; one search at a time) | Yes | No |
| `get_file_info` | Details of a file | Yes | No |
| `download_file` | Content of a file (text, image or base64) | Yes | No |
| `create_folder` | Creates a subfolder | No | No |
| `create_folder_path` | Creates a full path | No | No |
| `rename_folder` | Renames a folder | No | No |
| `rename_file` | Renames a file | No | No |
| `move_folder` | Moves a folder (with its contents) to another folder or to the root; folders with the same name are merged | No | Yes |
| `move_file` | Moves a file to another folder (not to the root) | No | No |
| `upload_file` | Uploads a file (overwrites if it exists; the previous version is kept as a backup) | No | Yes |
| `delete_folder` | Deletes a folder and its contents | No | Yes |
| `delete_file` | Deletes a file | No | Yes |
| `list_users` | Lists the web users of the account, paginated | Yes | No |
| `get_user` | Details of a web user | Yes | No |
| `create_user` | Creates a web user (does not send any e-mail) | No | No |
| `update_user` | Modifies a web user; the API requires a password and this tool sets it | No | Yes |
| `delete_user` | Deletes a web user | No | Yes |
| `invite_user` | Sends an invitation e-mail to a web user | No | No |
| `set_folder_permission` | Allows or forbids a folder and its subfolders to a web user | No | Yes |

Folders and files are identified by short IDs (e.g. `X3lXnB`); the root folder ID is `0`. Paths are relative to the root, e.g. `Administration/Invoices`.

## Examples

1. "What's in my Clients folder?" — The assistant lists its subfolders and files.
2. "Read Budget 2026.csv in the Projects folder and give me the total per department." — It finds the folder, downloads the file and calculates the totals.
3. "Create the folder Clients/ACME/2027 and save a meeting-notes.md file in it with a summary of this conversation." — It creates the full path and uploads the file.
4. "Rename report.txt in the Sales folder to report-final.txt." — It finds the file and renames it.
5. "Move report-final.txt from Sales to the Archive folder." — It finds both folders and moves the file.
6. "Find every file with 'invoice' in its name." — It runs a search and lists the files with their folders.
7. "Give the user maria@example.com access to the Clients/ACME folder." — It finds the user and the folder and grants the permission.

## Privacy

The Client Id and Secret Key are stored encrypted (AES-256-GCM) and used only to call the Dataprius API on the user's behalf. Access tokens are stored only as hashes. The server does not store file content or web user data: it only passes them between Dataprius and the assistant. Connections expire after 30 days without use, and data for a user with no connections is deleted after 90 days.

Privacy policy: [Dataprius legal notice and privacy policy](https://dataprius.com/en/dataprius-legal-advice.html)

## Troubleshooting

| Problem | What to do |
|---|---|
| The authorization page rejects the keys | Check the Client Id and Secret Key; request new ones if needed. |
| The connector stops working after a while | The connection may have expired (30 days without use). Remove it and add it again. |
| "Too many requests" (429) | The Dataprius API limits requests per IP; wait a few minutes and retry. |
| "Search in progress" (429 `SEARCH_BUSY`) | Searches cannot run in parallel. Wait a few seconds and repeat the search; send them one at a time. |
| A folder or file is not found | Use `browse_folder` from the root (`0`) and navigate using the returned IDs. |

## Related

- [Dataprius REST API v2 documentation](https://github.com/Dataprius/dataprius-api-docs) · [OpenAPI spec](https://api.v2.dataprius.com/openapi.json)
- [Interactive API docs (Postman)](https://api.dataprius.org)
- [Dataprius website](https://dataprius.com/en/home.html)

## Support

[Contact](https://dataprius.com/en/contact.html) · https://dataprius.com
