# Session Management

nimrm supports multiple concurrent WinRM sessions. You can connect to different hosts and users simultaneously, pivot between them, and manage them all from a single shell.

## Creating Sessions

The first session is created automatically when nimrm connects. Additional sessions are created from inside the shell:

```powershell
PS C:\Users\Administrator> session -T 10.0.0.5 -A 'CORP\user2' -P 'Pass123'
```

With a custom name:

```powershell
PS C:\Users\Administrator> session -T dc02.corp.local -A user@corp.local -P 'Pass' -n dc02
```

Using pass-the-hash:

```powershell
PS C:\Users\Administrator> session -T 10.0.0.5 -A 'CORP\user' -N aad3b435:0123456789abcdef
```

Using Kerberos:

```powershell
PS C:\Users\Administrator> session -T dc03.corp.local -k -Z CORP.LOCAL -n dc03
```

If the connection fails, the session is not created and you remain on your current session.

## Listing Sessions

```
PS C:\Users\Administrator> sessions

  ID  Name              Target                    User              Auth
  --  ----              ------                    ----              ----
 * 1  session-1         dc01.corp.local:5985      administrator     Kerberos
   2  session-2         10.0.0.5:5985             user2             NTLM
   3  dc02              dc02.corp.local:5985      user              NTLM
```

The `*` marks the currently active session. Each session maintains its own working directory and shell state.

## Switching Sessions

Switch by name or ID number:

```powershell
[session-2] PS C:\Users\user2> use 1
[*] Switched to session: session-1 (dc01.corp.local:5985)

[session-1] PS C:\Users\Administrator> use dc02
[*] Switched to session: dc02 (dc02.corp.local:5985)
```

When multiple sessions exist, the prompt shows the active session name in brackets.

## Closing Sessions

Close a specific session:

```powershell
[dc02] PS C:\Users\user> kill session-2
[*] Killed session: session-2
```

Or by ID:

```powershell
[dc02] PS C:\Users\user> kill 2
[*] Killed session: session-2
```

If you kill the active session, nimrm automatically switches to the next available session.

## Exiting

`exit` or `quit` closes all active sessions and exits nimrm.

## Session Options

All standard nimrm connection options are available when creating a session:

| Option | Description |
|--------|-------------|
| `-T` | Target host or IP |
| `-A` | Username |
| `-P` | Password |
| `-N` | NT hash or LM:NT hash |
| `-k` | Use Kerberos authentication |
| `-Z` | Kerberos realm |
| `-K` | SPN override |
| `-p` | WinRM port |
| `--tls` | Use HTTPS |
| `-n` | Custom session name (default: session-N) |

## Connection Loss

If a session loses its connection during command execution, nimrm detects it automatically. When multiple sessions exist, the dead session is removed and nimrm switches to the next available session. When it is the only session, nimrm exits.
