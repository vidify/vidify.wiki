Just running `spotify-videos` in your terminal should work, but here's more info about how to configure this module:

# Arguments
```
usage: spotify-videos [-h] [-v] [--debug] [--config-file CONFIG_PATH] [-n]
                      [-f] [--use-mpv] [--width MAX_WIDTH]
                      [--height MAX_HEIGHT] [-w] [--client-id CLIENT_ID]
                      [--client-secret CLIENT_SECRET]
                      [--redirect-uri REDIRECT_URI] [--vlc-args VLC_ARGS]
                      [--mpv-flags MPV_FLAGS]
```

| Argument                         | Description         |
|----------------------------------|---------------------|
| `-n`, `--no-lyrics`              | do not print lyrics |
| `-f`, `--fullscreen`             | play videos in fullscreen mode |
| `--width <MAX_WIDTH>`            | set the maximum width for the played videos |
| `--height <MAX_HEIGHT>`          | set the maximum height for the played videos |
| `--use-mpv`                      | use [mpv](https://mpv.io/) instead of [VLC](https://www.videolan.org/vlc/index.html) to play videos. Note: requires `python-mpv`, see the [installation guide](https://github.com/marioortizmanero/spotify-music-videos) for more. |
| `-w, --use-web-api`              | use Spotify's web API. See this [page](https://github.com/marioortizmanero/spotify-music-videos/wiki/Using-the-web-API) for more info about how to set it up. |
| `--client-id <CLIENT_ID>`        | your client ID. Mandatory if the web API is being used. Check the [web API page](https://github.com/marioortizmanero/spotify-music-videos/wiki/Using-the-web-API) to learn how to obtain yours. Example: `--client-id='5fe01282e44241328a84e7c5cc169165'` |
| `--client-secret <CLIENT_SECRET>`| your client secret ID. Mandatory if the web API is being used. Check the [web API page](https://github.com/marioortizmanero/spotify-music-videos/wiki/Using-the-web-API) to learn how to obtain yours. Example: `--client-secret='2665f6d143be47c1bc9ff284e9dfb350'` |


## Advanced:

| Argument                         | Description         |
|----------------------------------|---------------------|
| `--config-file <PATH>`           | indicate the path of your config file.  |
| `--vlc-args <VLC_ARGS>`          | custom arguments used when opening VLC. Note that some like `args='--fullscreen'` won't work in here |
| `--mpv-flags <MPV_ARGS>`         | custom boolean flags used when opening mpv, with dashes and separated by spaces. Not intended for customization, only debugging and simple things. If you want to load non-boolean flags and such, use a config file. |
| `--redirect-uri <REDIRECT_URI>`| optional redirect uri to get the web API authorization token. The default is http://localhost:8888/callback/ |

# The config file
The config file is created by default at your home directory with `.spotify_videos_config` as the name, but you can use a custom one by passing `--config-file <PATH>` as an argument. It's overriden by the configuration passed as arguments.

[Here's an example of one](https://github.com/marioortizmanero/spotify-music-videos/blob/master/config.ini). It uses the [INI config file formatting](https://en.wikipedia.org/wiki/INI_file) and all the options are inside the `[Defaults]` section.

All the available options for the config file are the same as the arguments above, except for `--config-file <PATH>`. Their names are always the same but with underscores instead of dashes. For example, `--use-mpv` would be equivalent to `use_mpv = True`.