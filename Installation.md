# Installation

## Debian Package

The recommended way to install nimrm on Debian-based systems:

```bash
curl -L -o nimrm_1.0.0_amd64.deb https://github.com/blue0x1/nimrm/releases/latest/download/nimrm_1.0.0_amd64.deb
sudo dpkg -i nimrm_1.0.0_amd64.deb
```

This installs `nimrm` to `/usr/bin/nimrm` so it is available system-wide.

Dependencies: `libc6`, `libkrb5-3`, `libssl3`

## Linux Binary

Download the pre-built binary directly:

```bash
curl -L -o nimrm https://github.com/blue0x1/nimrm/releases/latest/download/nimrm
chmod +x nimrm
sudo mv nimrm /usr/local/bin/
```

## Windows Binary

```powershell
Invoke-WebRequest -Uri https://github.com/blue0x1/nimrm/releases/latest/download/nimrm.exe -OutFile nimrm.exe
```

## Build from Source

Requires Nim >= 1.6.0 and OpenSSL development headers.

```bash
git clone https://github.com/blue0x1/nimrm.git
cd nimrm
make linux
sudo cp nimrm /usr/local/bin/
```

See [[Build System]] for all available build targets.

## Requirements

| Component | Requirement |
|-----------|-------------|
| Build | Nim >= 1.6.0 |
| Kerberos | `libgssapi_krb5.so.2` (Linux) or `libgssapi_krb5.dylib` (macOS) |
| TLS | OpenSSL (built with `-d:ssl`) |
| Target | WinRM service reachable on the selected port |
