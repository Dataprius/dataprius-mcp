# Dataprius MCP

> Connect Claude (and other MCP-compatible AI assistants) to your [Dataprius](https://dataprius.com/en/home.html) cloud files: browse folders, read documents, upload files and keep everything organized, straight from the conversation.

**Server URL:** `https://mcp.dataprius.com/mcp` (remote MCP server, Streamable HTTP)
**Authentication:** OAuth 2.1, using your Dataprius API keys (Client Id and Secret Key)

Spanish version: [README.es.md](README.es.md)

## What you can do

- **Browse:** see the full content of a folder (subfolders and files), by ID or by path.
- **Read:** download text files (txt, csv, json, md, code...) and images so the assistant can read or summarize them.
- **Upload:** create new files in any folder, creating the path if it does not exist.
- **Organize:** create, rename and delete folders and files.

## Requirements

A Dataprius account and its API keys (Client Id and Secret Key). Any user of the account (administrator or colleague) can request them from the Dataprius application. See [how to get your API keys](https://dataprius.com/en/api-developers-zone-version-2-0.html).

## Connect it to Claude

1. In Claude, open **Plugins** (Connectors) and choose **Add custom connector**.
2. Enter the server URL: `https://mcp.dataprius.com/mcp`
3. A Dataprius page opens: enter your **Client Id** and **Secret Key** and press **Authorize**.
4. You return to the conversation with the connector active.

For other MCP clients, add a remote server with the same URL; the client will start the OAuth flow.

## Tools

| Tool | What it does |
|---|---|
| `browse_folder` | Shows a folder's subfolders and files (root or by path). Best starting point. |
| `list_folders` | Lists the subfolders of a folder. |
| `list_files` | Lists the files of a folder. |
| `find_folder_by_path` | Finds a folder from its path, e.g. `Administration/Invoices`. |
| `get_folder_info` | Details of a folder. |
| `get_file_info` | Details of a file. |
| `download_file` | Reads a file: text content or image. |
| `upload_file` | Uploads a file to a folder. Overwrites a file with the same name; Dataprius keeps a backup of the previous version. |
| `create_folder` | Creates a folder inside another folder. |
| `create_folder_path` | Creates a full path, e.g. `Clients/ACME/2027`. |
| `rename_folder` | Renames a folder. |
| `rename_file` | Renames a file. |
| `delete_folder` | Deletes a folder (goes to the Dataprius recycle bin). Destructive. |
| `delete_file` | Deletes a file (goes to the recycle bin). Destructive. |

Folders and files are identified by short IDs (e.g. `X3lXnB`); the root folder ID is `0`. Paths are relative to the root and match the `Path` field returned by the list tools.

## Safety

- Delete tools are marked as destructive: the assistant asks for confirmation before deleting anything.
- Deleted files and folders go to the Dataprius recycle bin; they are not erased permanently.
- Uploading a file with an existing name keeps a backup copy of the previous version.

## Example prompts

- "What is in my Clients folder?"
- "Read Budget 2026.csv from the Projects folder and give me the total per department."
- "Create the folder Clients/ACME/2027 and save in it a file meeting-minutes.md with the summary of this conversation."
- "Rename report.txt in the Sales folder to final-report.txt."

## Privacy

- The Client Id and Secret Key are stored encrypted (AES-256-GCM) and only used to call the Dataprius API on the user's behalf.
- Access tokens are stored only as a hash.
- The server does not store file contents: it only relays them between Dataprius and the assistant.
- Connections expire after 30 days without use, and the data of a user with no connections is deleted after 90 days.
- Privacy policy: https://dataprius.com/en/dataprius-legal-advice.html

## Troubleshooting

| Problem | What to do |
|---|---|
| The authorization page rejects the keys | Check the Client Id and Secret Key; request new ones if needed. |
| The connector stops working after a while | The connection may have expired (30 days without use). Remove it and add it again. |
| "Too many requests" (429) | The Dataprius API limits requests per IP; wait a few minutes and retry. |
| A folder or file is not found | Use `browse_folder` from the root (`0`) and navigate using the returned IDs. |

## Related

- [Dataprius REST API v2 documentation](https://github.com/Dataprius/dataprius-api-docs) · [OpenAPI spec](https://api.v2.dataprius.com/openapi.json)
- [Interactive API docs (Postman)](https://api.dataprius.org)
- [Dataprius website](https://dataprius.com/en/home.html)

## Support

https://dataprius.com/en/contact.html · https://dataprius.com
