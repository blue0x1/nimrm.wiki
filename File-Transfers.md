# File Transfers

nimrm supports file upload, download, and recursive directory transfers over the WinRM channel. All transfers use chunked encoding with progress tracking.

## Upload

Upload a local file to the remote target:

```
PS> upload ./tool.exe C:\Temp\tool.exe
```

If the remote path is omitted, the file is placed in the remote working directory with the same name:

```
PS> upload ./tool.exe
```

If the remote path is a directory (ends with `\`), the file is placed inside it:

```
PS> upload ./tool.exe C:\Temp\
```

nimrm selects the fastest available upload method automatically:
1. **WinRS stream** for direct byte streaming when the target allows it
2. **PSRP chunks** as a fallback, using Base64-encoded PowerShell StringBuilder accumulation

Large uploads use adaptive chunk sizing and automatic retry when the WinRM envelope size is exceeded.

## Download

Download a remote file to the local machine:

```
PS> download C:\Temp\out.txt ./out.txt
```

If the local path is omitted, the file is saved to the current local directory:

```
PS> download C:\Temp\out.txt
```

Downloads are streamed in Base64 chunks with progress bars showing speed and ETA.

## Directory Upload

Recursively upload an entire local directory:

```
PS> upload-dir ./payloads C:\Temp\payloads
```

nimrm walks the local directory tree, creates the matching remote directory structure, and uploads each file individually with progress tracking.

## Directory Download

Recursively download a remote directory:

```
PS> download-dir C:\Temp\logs ./logs
```

nimrm enumerates all files in the remote directory tree, creates the local directory structure, and downloads each file.

## Transfer Performance

| Aspect | Implementation |
|--------|---------------|
| Upload | Chunked Base64 writes with adaptive retry on large envelopes |
| Download | Streamed Base64 chunks with progress tracking |
| Directory transfer | Recursive enumeration using the same chunked transfer path |
| Connection reuse | All transfers reuse the active WinRM shell/runspace |

All transfers display a live progress bar with percentage, transfer speed, and estimated time remaining.
