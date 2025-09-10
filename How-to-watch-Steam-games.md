While adding Steam launch URLs as commands can launch Steam games properly, it can fail to terminate the stream automatically when the game quits if you have Steam running already before starting the game.

To solve this problem, I crafted a [CLI vsrsion of MoonDeck](https://github.com/ClassicOldSong/moondeck-cli) for this and [@FrogTheFrog ends up re-implemented it directly within MoonDeck](https://github.com/FrogTheFrog/moondeck/issues/106).

Here're the steps to set this up:

### 1. Prepare MoonDeck CLI

1. Download and install [MoonDeck-Buddy](https://github.com/FrogTheFrog/moondeck-buddy) on the same host where you run Apollo
2. Download [moondeck-cli-win.exe](https://github.com/FrogTheFrog/moondeck/releases) and put it in a dedicated folder
3. Open CMD or Powershell at the folder where you place `moondeck-cli-win.exe`
4. Pair CLI to the buddy:
    1. Scan for host: `.\moondeck-cli-win.exe host scan`
        You'll see something like this:
        ```
        Scanning for the hosts...
        Available hosts:
          ID        : 5E1BE829-1309-4CBE-93C7-B518DCCBB655
          Host Name : DESKTOP-1ADF
          Address   : 192.168.1.103
          Port      : 47989
        ```
    2. Pair: `.\moondeck-cli-win.exe host pair --pin 1234 DESKTOP-1ADF`, and enter `1234` in the popup window from MoonDeckBuddy. Replace `DESKTOP-1ADF` with the actual host name listed in the previous step.
    3. Set host as default: `.\moondeck-cli-win.exe host default set DESKTOP-1ADF`. Again, replace `DESKTOP-1ADF` with the actual host name listed in the scan step.
5. Now you have successfully setup the CLI tool.

### 2. Add Steam games to Apollo

Note: You can totally discard the steps to setup the `MoonDeckStream` app mentioned in MoonDeck's own toturial if you're not using MoonDeck. We're just using MoonDeckBuddy to watch Steam games status here.

1. Follow normal steps to get the launch URL of the steam game you want to add, for example: `steam://rungameid/1091500`
2. Add a new app in Apollo
3. In `Commands` box, instead of pasting the URL, add `MoonDeckStream.exe` from MoonDeckBuddy's install directory to it instead
4. In `Detached Commands`, add `path\to\moondeck-cli-win.exe app launch 1091500`. Replace `1091500` with the actual game ID you just get. Add `--bpm` to the end of the command if you also want to launch Steam Big Picture with the game.
5. Save the new app and enjoy.

Here's a screenshot of what the configuration should look like:

![](https://github.com/user-attachments/assets/d3859ad7-a1ff-4f75-a25d-be5085a52ee7)
