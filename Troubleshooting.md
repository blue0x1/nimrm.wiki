# Troubleshooting

## Connection Issues

### WinRM service not reachable

Ensure the WinRM service is running on the target and the port is accessible:

```
# On the target (PowerShell as admin)
Enable-PSRemoting -Force
winrm quickconfig
```

Default ports: 5985 (HTTP), 5986 (HTTPS).

### HTTP 401 - Authorization Error

- Verify the username and password are correct
- Check the username format: `DOMAIN\user`, `user@domain`, or `user` for local accounts
- For pass-the-hash, verify the hash format is `LM:NT` or just the NT hash
- Ensure the account has WinRM access on the target

### Connection timeout or reset

- Check firewall rules between your machine and the target
- Verify the correct port with `-p`
- For HTTPS, add `--tls` and ensure the binary was built with SSL support

## Kerberos Issues

### GSSAPI library not found

nimrm requires `libgssapi_krb5` at runtime for Kerberos authentication.

Install on Debian/Ubuntu:
```bash
sudo apt install libkrb5-3
```

Install on RHEL/Fedora:
```bash
sudo dnf install krb5-libs
```

### Invalid credential cache

Ensure `KRB5CCNAME` points to a valid credential cache:

```bash
export KRB5CCNAME=FILE:/tmp/user.ccache
klist  # verify the ticket is valid and not expired
```

### SPN mismatch

If the default SPN does not match, override it:

```bash
nimrm -k -T dc01.corp.local -Z CORP.LOCAL -K HTTP/dc01.corp.local
```

## Transfer Issues

### Upload fails with envelope size error

nimrm automatically reduces chunk sizes and retries when the WinRM envelope size is exceeded. If uploads still fail, the target may have a very restrictive `MaxEnvelopeSizekb` setting.

Check on the target:
```powershell
winrm get winrm/config
```

### WinRS stream denied

Some targets restrict WinRS command shell access. nimrm falls back to PSRP chunked uploads automatically. You will see:

```
[*] Upload mode: PSRP chunks
```

This is normal behavior and transfers will complete using the alternative method.

## Debug Mode

Set the environment variable to enable verbose debug output:

```bash
WINRMSHELL_DEBUG=1 nimrm -T 192.168.1.10 -A 'CORP\user' -P 'Password123'
```

This prints detailed HTTP response information and error diagnostics.
