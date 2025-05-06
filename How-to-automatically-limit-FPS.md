There're multiple ways to do it:

1. With RTSS-CLI: https://github.com/ClassicOldSong/Apollo/discussions/468
    - But this method cannot handle fractional refresh rate very well. For example: 59.94fps will then be limited to 59fps.

2. With Specral-K: https://special-k.info (starting 0.3.5-alpha.1)
    - When Special-K detects the game is launched through Apollo, it'll automatically read the `SUNSHINE_CLIENT_FPS` environment variable, and apply it to your game.
    - Or if your game isn't directly launched by Apollo, it'll read the current display's refresh rate. With virtual display it'll still match your client's refresh rate correctly.
