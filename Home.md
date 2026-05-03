# nimrm

**Native WinRM shell client written in Nim.**

nimrm provides a compact, fast, and dependency-free WinRM shell for interactive command execution, file transfers, in-memory operations, and domain reconnaissance on Windows targets. It compiles to a single static binary with no external Nim package dependencies.

## Wiki Contents

- [[Installation]] - Download, build, and install nimrm
- [[Authentication]] - NTLM password, NTLM hash, and Kerberos authentication
- [[Interactive Shell]] - Using the interactive PowerShell and CMD shell
- [[File Transfers]] - Upload, download, and recursive directory transfers
- [[In-Memory Operations]] - PowerShell script import and .NET assembly execution
- [[Reconnaissance]] - AD context and OPSEC auditing commands
- [[Session Management]] - Multiple concurrent sessions and pivoting
- [[Architecture]] - Internal design and module structure
- [[Build System]] - Makefile targets and cross-compilation
- [[Troubleshooting]] - Common issues and debugging

## Quick Start

Install the Debian package:

```bash
sudo dpkg -i nimrm_1.0.0_amd64.deb
```

Then use it directly:

```bash
# NTLM password authentication
nimrm -T 192.168.1.10 -A 'CORP\administrator' -P 'Password123'

# Kerberos authentication
KRB5CCNAME=FILE:/tmp/user.ccache nimrm -k -T dc01.corp.local -Z CORP.LOCAL

# One-shot command
nimrm -T 192.168.1.10 -A 'CORP\user' -P 'Password123' -c 'whoami'
```

## Legal Notice

nimrm is intended for lawful administration, security testing, and research on systems you own or have explicit permission to access. The author is not responsible for misuse or damage caused by this tool.
