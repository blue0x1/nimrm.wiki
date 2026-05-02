# In-Memory Operations

nimrm supports loading and executing code in the remote process memory without writing to disk on the target.

## PowerShell Script Import

Import a local `.ps1` script into the remote PowerShell runspace:

```
PS> invoke-script ./AdminTools.ps1
```

The script content is read locally, transferred over the WinRM channel, and imported into the active remote runspace. All functions and variables defined in the script become available for subsequent commands in the same session.

You can pass arguments to the script:

```
PS> invoke-script ./Invoke-Tool.ps1 -Target 10.0.0.1 -Verbose
```

## .NET Assembly Execution

Execute a managed .NET assembly from memory:

```
PS> execute-assembly ./tool.exe arg1 arg2
```

nimrm reads the local binary, checks that it is a valid managed .NET PE (by inspecting the CLR metadata directory in the PE header), Base64-encodes it, and loads it into the remote PowerShell runspace using `[Reflection.Assembly]::Load()`. The assembly's entry point is then invoked with the provided arguments.

Only managed .NET assemblies are supported. Native (unmanaged) executables will be rejected with an error before transfer.

## How It Works

1. The local file is read and validated
2. Content is Base64-encoded and transferred in chunks over the WinRM channel
3. For scripts: the content is dot-sourced into the remote runspace
4. For assemblies: the bytes are loaded via `[Reflection.Assembly]::Load()` and the entry point is invoked
5. No files are written to disk on the remote target
