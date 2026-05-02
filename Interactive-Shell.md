# Interactive Shell

When nimrm connects to a target, it opens a persistent WinRM runspace and presents an interactive `PS>` prompt. Commands are executed through PowerShell by default.

## PowerShell Commands

Type any PowerShell command at the prompt:

```
PS> hostname
PS> Get-Process
PS> Get-Service | Where-Object {$_.Status -eq 'Running'}
```

nimrm encodes commands using UTF-16LE Base64 for reliable Unicode handling and sends them through the active runspace without reconnecting per command.

## CMD Commands

Prefix a command with `!` to run it through `cmd.exe` instead of PowerShell:

```
PS> !ipconfig /all
PS> !netstat -an
PS> !dir C:\Users
```

## One-Shot Mode

Execute a single command and exit without entering the interactive shell:

```bash
nimrm -T 192.168.1.10 -A 'CORP\user' -P 'Password123' -c 'whoami'
```

## Directory Tracking

nimrm tracks the remote working directory across commands. When you use `cd` or `Set-Location`, subsequent commands execute in that directory automatically.

## Shell Commands

| Command | Description |
|---------|-------------|
| `/help` | Show available commands |
| `exit` | Close the shell and disconnect |
| `quit` | Close the shell and disconnect |

## Transport Resilience

nimrm handles transport failures transparently. If a WinRM connection drops or a shell becomes invalid, it resets the transport and retries the operation. Kerberos sessions use GSSAPI message wrapping with IOV buffers for integrity on every request.
