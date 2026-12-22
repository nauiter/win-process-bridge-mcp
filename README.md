# Windows Process Bridge MCP

Lets AI assistants inspect Windows processes and services and manage files, with confirmation for destructive actions.

**PT-BR:** Servidor MCP local que permite à IA consultar processos e serviços do Windows e organizar arquivos, com confirmação para ações destrutivas.

## Overview

- **Problem:** AI desktop assistants usually run in an isolated environment or depend on mouse and screen control, even to check whether a program is open.
- **Solution:** a local MCP (Model Context Protocol) server that exposes those tasks as 30 direct tools, with no cursor, no screen reading and no virtual machine.
- **Role of AI:** a client such as Claude Desktop picks the tool, and the server applies the safety rules before running it.

## Features

- **Processes and system:** list, check, start and terminate processes, plus CPU, RAM, disk and NVIDIA GPU usage.
- **Read-only PowerShell:** an allowlist accepts only query commands such as `Get-`, `Select-` and `Sort-`.
- **Services and startup:** lists Windows services and the programs that launch with the system.
- **Files:** download, move, copy, inspect and organize. Deleting sends the file to the Recycle Bin.
- **Clipboard:** reads and writes text, and saves copied images.
- **Local upload server:** receives large files from a web page without passing them through the chat.

<details>
<summary>All 30 tools</summary>

| Group | Tools |
|---|---|
| Processes | `list_processes`, `check_process`, `get_process_stats`, `list_processes_grouped`, `start_process`, `kill_process`, `open_task_manager` |
| System | `system_snapshot`, `gpu_status`, `disk_usage`, `list_services`, `startup_apps` |
| PowerShell | `run_powershell`, `run_powershell_readonly` |
| Files | `save_url_to_file`, `save_base64_to_file`, `move_file`, `copy_file`, `ensure_dir`, `list_dir`, `list_recent_downloads`, `delete_file`, `file_info`, `open_in_explorer` |
| Clipboard | `save_clipboard_image`, `get_clipboard_text`, `set_clipboard_text` |
| Upload | `start_upload_server`, `stop_upload_server`, `upload_server_status` |

</details>

## Tech Stack

- Python 3.11 or higher
- [`mcp`](https://pypi.org/project/mcp/), the official Model Context Protocol SDK
- [`psutil`](https://pypi.org/project/psutil/) for system metrics
- [`pywin32`](https://pypi.org/project/pywin32/) for clipboard access

## Getting Started

Requires Windows 10 or 11 and Python 3.11 or higher.

```powershell
git clone https://github.com/nauiter/win-process-bridge-mcp.git
cd win-process-bridge-mcp
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Register the server in Claude Desktop under Settings, Developer, Edit Config:

```json
{
  "mcpServers": {
    "windows-process-bridge": {
      "command": "C:\\path\\to\\win-process-bridge-mcp\\.venv\\Scripts\\python.exe",
      "args": ["C:\\path\\to\\win-process-bridge-mcp\\server.py"]
    }
  }
}
```

Quit Claude Desktop from the system tray and open it again to load the server.

## Security

| Area | Rule |
|---|---|
| Destructive actions | `kill_process` and `delete_file` run only with `confirm=True`, in addition to the permission prompt of the client |
| PowerShell | Allowlist of query commands, with a blocklist as a second layer |
| Upload server | Listens only on `127.0.0.1`, restricts origins and requires a random token |
| Transport | Runs over stdio as a child process of the AI client |

The PowerShell allowlist protects against accidental use. It is not a security boundary against a malicious client, so do not expose this server to untrusted callers.

## Limitations

- `save_url_to_file` works only with addresses that need no login.
- `save_base64_to_file` passes the content through the chat, so it suits small files.
- `gpu_status` supports NVIDIA cards only.

## Project Structure

```
server.py          All tools in a single MCP server
requirements.txt   Python dependencies
```

## License

[MIT](LICENSE)

© Nauiter Master · [nauitermaster.com](https://nauitermaster.com)

*Sic Mundus Creatus Est*
