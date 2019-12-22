## The web API
All platforms have a local way to get metadata from Spotify, but it may not be as reliable as the official web API, or may lack features in comparison to it, like better audio syncing or pausing the video. However, it also brings other downsides:

* You have to sign in and set it up manually
* Only Spotify Premium users are able to use some functions
* API calls are limited

The simplest way to use the web API is by passing `--use-web-api` as an argument and following the instructions in the GUI to get access.

You can also enable it directly from the config file. Example of the section inside the config file:

```ini
[WebAPI]
use_web_api = true
client_id = 5fe01282e44241328a84e7c5cc169165
client_secret = 2665f6d143be47c1bc9ff284e9dfb350
```

Finally, you can use arguments: `spotivids -w --client-id <CLIENT_ID> --client-secret <CLIENT_SECRET>`. They will be saved in the default config file later. `auth_token` and `expiration` will be written into the config file too, but do not touch these.

### Obtaining your client ID and client secret:
1. Go to the [Spotify Developers Dashboard](https://developer.spotify.com/dashboard/applications)
2. Create a new client ID. You can fill the descriptions as you like. Select `No` when asked if it's a commercial integration and accept the Terms and Conditions in the next step.
3. Go to `Edit Settings` and type `http://localhost:8888/callback/` (the default redirect uri) in the Redirect URIs field.
4. You can now copy your Client ID and Client Secret and add them when you call `spotivids` by passing them as arguments or saving it directly into your config file, as shown above.

You will be prompted to paste the resulting URL that was opened in your browser into the program. It will be a broken website but all you need is the URL. After doing it, the authorization process will be complete. The auth info will be saved into the config file for future usage.

