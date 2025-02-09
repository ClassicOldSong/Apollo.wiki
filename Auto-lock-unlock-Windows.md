Edit: this method doesn't seem working now, you can try your luck but it's not recommended to use.

Add the following scripts to Global Prepare Commands:

Do:

```pwsh
powershell -NoProfile -ExecutionPolicy unrestricted -Command "if (tasklist | findstr -i logonui) { tsdiscon ((quser $env:USERNAME | select -Skip 1) -split '\s+')[2]; Start-Sleep 1; tscon ((quser $env:USERNAME | select -Skip 1) -split '\s+')[1] /dest:console; New-Item -Path '$env:TEMP\apollo_unlock.lock' -ItemType File -Force; exit 1; }"
```

Undo:

```pwsh
powershell -NoProfile -ExecutionPolicy unrestricted -Command "if (Test-Path '$env:TEMP\apollo_unlock.lock') { if ((Get-Item '$env:TEMP\apollo_unlock.lock').CreationTime -lt (Get-Date).AddSeconds(-1)) { rundll32.exe user32.dll, LockWorkStation } } else { rundll32.exe user32.dll, LockWorkStation }"
```

`Elevated` needs to be checked.

> [!WARNING]
> Make sure you have disabled `Launch Apps` permission for untrusted clients, as this script can unlock your computer without a password.

The command will try to unlock the computer when you start streaming, and lock the computer once you exit your program. When unlocked, you'll disconnect from the stream, then you can strat streaming again and you'll be connected in unlocked state.