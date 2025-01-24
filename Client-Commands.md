Commands that are executed when a client connects or disconnects.

Basically the same as app's do and undo command, but run when the specific client connect/disconnects. You can use this to execute specific tasks like suspending the current running game on disconnect and resume on connect back (for example, using [Nyrna](https://github.com/Merrit/nyrna)).

If you don't want the commands to execute on specific app, go to the app's settings and disable `Allow client prepare commands`.

---

Here's an example to put your computer to standby when the client disconnects:

First, save the following script to `standby.ps1`
```pwsh
Add-Type -AssemblyName System.Windows.Forms;
[System.Windows.Forms.Application]::SetSuspendState([System.Windows.Forms.PowerState]::Suspend, $false, $false);
```

Then add the following line to disconnect command of your client:
``` pwsh
powershell -ExecutionPolicy Bypass -File "D:\scripts\standby.ps1"
```

The new command will take effect when your client reconnects.