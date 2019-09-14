Just running `spotify-videos` in your terminal should work, but here's more info about how to configure this module:

```
usage: spotify-videos [-h] [-v] [--debug] [--config-file CONFIG_PATH] [-n]
                      [-f] [--vlc-args VLC_ARGS] [--use-mpv]
                      [--width MAX_WIDTH] [--height MAX_HEIGHT] [-w]
                      [--client-id CLIENT_ID] [--client-secret CLIENT_SECRET]
                      [--redirect-uri REDIRECT_URI]
```

| Argument                         | Description         |
|----------------------------------|---------------------|
| `-n`, `--no-lyrics`              | do not print lyrics |
| `-f`, `--fullscreen`             | play videos in fullscreen mode |
| `--width MAX_WIDTH`              | set the maximum width for the played videos |
| `--height MAX_HEIGHT`            | set the maximum height for the played videos |
| `--use-mpv`                      | use [mpv](https://mpv.io/) instead of [VLC](https://www.videolan.org/vlc/index.html) to play videos. Note: requires `python-mpv`, see the [installation guide](https://github.com/marioortizmanero/spotify-music-videos) for more. |
| `--config-file`                  | indicate the path of your config file. By default it's created at your home directory with `.spotify_videos_config` as the name. See below for more info about the config file. |
| `-w, --use-web-api`              | use Spotify's web API. See this [page](https://github.com/marioortizmanero/spotify-music-videos/wiki/Using-the-web-API) for more info about how to set it up. |
| `--client-id CLIENT_ID`          | your client ID. Mandatory if the web API is being used. Check the [compatibility section](#compatibility) to learn how to obtain yours. Example: `--client-id='5fe01282e44241328a84e7c5cc169165'` |
| `--client-secret CLIENT_SECRET`  | your client secret ID. Mandatory if the web API is being used. Check the [compatibility section](#compatibility) to learn how to obtain yours. Example: `--client-secret='2665f6d143be47c1bc9ff284e9dfb350'` |
| `-a VLC_ARGS`, `--args VLC_ARGS` | custom arguments used when opening VLC. Note that some like `args='--fullscreen'` won't work in here |
