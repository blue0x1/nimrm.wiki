# Authentication

nimrm supports three authentication methods: NTLM with password, NTLM with hash (pass-the-hash), and Kerberos via GSSAPI.

## NTLM Password

Standard domain or local account authentication using NTLMv2:

```bash
nimrm -T 192.168.1.10 -A 'CORP\administrator' -P 'Password123'
```

Username formats accepted:
- `DOMAIN\user`
- `user@domain`
- `user` (local account)

## NTLM Pass-the-Hash

Authenticate using an NT hash without knowing the plaintext password:

```bash
nimrm -T 192.168.1.10 -A 'CORP\user' -N aad3b435b51404eeaad3b435b51404ee:0123456789abcdef0123456789abcdef
```

The hash format is `LM:NT`. You can also provide just the NT hash.

## Kerberos

Authenticate using a Kerberos credential cache obtained via `kinit` or other tools:

```bash
KRB5CCNAME=FILE:/tmp/user.ccache nimrm -k -T dc01.corp.local -Z CORP.LOCAL
```

Kerberos requires `libgssapi_krb5` to be available on the system. nimrm uses C FFI bindings to the GSSAPI library directly.

Options:
- `-k` / `--kerb` enables Kerberos authentication
- `-Z` / `--krb-zone` overrides the Kerberos realm
- `-K` / `--kerb-spn` overrides the SPN (default: `HTTP/hostname`)

## Message Encryption

By default, nimrm uses NTLM message encryption automatically when connecting over HTTP. This wraps every SOAP message inside an encrypted NTLM envelope.

```bash
# Force encryption on
nimrm -T 192.168.1.10 -A 'CORP\user' -P 'Password123' --seal

# Explicit control
nimrm -T 192.168.1.10 -A 'CORP\user' -P 'Password123' --message-encryption always
nimrm -T 192.168.1.10 -A 'CORP\user' -P 'Password123' --message-encryption never
nimrm -T 192.168.1.10 -A 'CORP\user' -P 'Password123' --message-encryption auto
```

For Kerberos, message wrapping uses GSSAPI IOV buffers for encryption and integrity verification.

## TLS / HTTPS

Connect over HTTPS instead of HTTP:

```bash
nimrm -T 192.168.1.10 -A 'CORP\user' -P 'Password123' --tls
```

TLS requires the binary to be built with `-d:ssl`.

## Custom Port

Override the default WinRM port (5985 for HTTP, 5986 for HTTPS):

```bash
nimrm -T 192.168.1.10 -A 'CORP\user' -P 'Password123' -p 5985
```
