Commands that are executed when a client connects or disconnects.

Basically the same as app's do and undo command, but run when the specific client connect/disconnects. You can use this to execute specific tasks like suspending the current running game on disconnect and resume on connect back (for example, using [Nyrna](https://github.com/Merrit/nyrna)).

If you don't want the commands to execute on specific app, go to the App's settings and disable `Allow client prepare commands`. 