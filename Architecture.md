# Architecture

nimrm is structured as two Nim source files with zero external Nim dependencies. Everything is implemented from scratch, including NTLM authentication, SOAP envelope construction, and PSRP message handling.

## Module Structure

### `winrm.nim` - WinRM Library

The core library that handles all WinRM protocol operations:

| Component | Description |
|-----------|-------------|
| **Exceptions** | Typed error hierarchy: `WinRMError`, `WinRMAuthorizationError`, `InvalidShellError`, `WinRMWSManFault`, `WinRMSoapFault`, `WinRMWMIError`, `WinRMHTTPTransportError` |
| **NTLM** | Full NTLMv2 implementation: negotiate, challenge parsing, authenticate message construction, session key derivation, NTLM message encryption/decryption using RC4 and HMAC-MD5 |
| **Kerberos** | GSSAPI FFI bindings to `libgssapi_krb5` for Kerberos authentication, SPN import, and IOV-based message wrapping/unwrapping |
| **Cryptography** | Native implementations of MD4, MD5, HMAC-MD5, and RC4 with no external crypto dependencies |
| **SOAP** | WS-Management SOAP envelope builders for shell creation, command execution, pipeline management, data transfer, and cleanup |
| **PSRP** | PowerShell Remoting Protocol message construction, fragmentation, defragmentation, and output decoding |
| **HTTP Transport** | Raw socket-based HTTP client for NTLM-sealed connections, and `httpclient`-based transport for standard and Kerberos flows |
| **Shell Management** | WinRM shell lifecycle: creation, command execution, output collection, keepalive, and cleanup |
| **SPNEGO** | ASN.1/DER encoding for SPNEGO token wrapping used in NTLM HTTP negotiation |
| **PE Detection** | RVA-based .NET metadata directory inspection to validate managed assemblies before in-memory execution |

### `nimrm.nim` - CLI Client

The interactive shell client that uses the `winrm` library:

| Component | Description |
|-----------|-------------|
| **Argument parsing** | CLI option handling for target, credentials, port, auth mode, and encryption settings |
| **Interactive loop** | `PS>` prompt with command history, directory tracking, and shell command dispatch |
| **File transfers** | Upload/download logic with chunked encoding, progress bars, and adaptive retry |
| **Directory transfers** | Recursive tree walking and per-file transfer orchestration |
| **In-memory execution** | Script import and .NET assembly loading pipelines |
| **Progress rendering** | Animated progress bars with speed calculation, ETA, and spinner |

## Authentication Flow

### NTLM

1. Build NTLM Type 1 (Negotiate) message
2. Send as `Authorization: Negotiate <base64>` header
3. Parse Type 2 (Challenge) from `WWW-Authenticate` response
4. Compute NTLMv2 response using MD4/HMAC-MD5 with timestamp and server challenge
5. Build Type 3 (Authenticate) message with session key
6. Derive encryption keys for message sealing if encryption is enabled
7. All subsequent SOAP messages are wrapped in NTLM encryption envelopes

### Kerberos

1. Import SPN via `gss_import_name`
2. Obtain service ticket via `gss_init_sec_context` using the credential cache
3. Send token as `Authorization: Kerberos <base64>` header
4. Use `gss_wrap_iov` / `gss_unwrap_iov` for per-message encryption

## WinRM Protocol

nimrm implements the WS-Management protocol over HTTP/HTTPS:

1. **Shell creation** - Opens a WinRM shell (CMD) or PSRP runspace (PowerShell)
2. **Command execution** - Sends commands as SOAP envelopes and polls for output
3. **Output decoding** - Handles both WinRS text streams and PSRP fragmented message reassembly
4. **Shell cleanup** - Properly closes shells and releases resources on exit

The client maintains persistent shells and reuses them across commands rather than reconnecting per command, which significantly reduces latency.

## Dual Shell Strategy

nimrm maintains two types of WinRM shells:

- **PSRP shell** - PowerShell Remoting Protocol runspace for PowerShell commands, script imports, and assembly execution
- **CMD shell** - WinRS command shell for `cmd.exe` commands and fast binary stream transfers

The client automatically selects the appropriate shell type based on the operation and falls back gracefully if one type is unavailable.
