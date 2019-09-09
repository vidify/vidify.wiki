The web API is the official way to get information from Spotify and can optionally be used. Why should you use it?
* It's the official and most reliable way
* Audio sync may be better on some systems

The downsides are:
* You have to sign in and set it up manually
* Only Spotify Premium users are able to use some functions
* API calls are limited to 1 per second

The web API can be enabled inside the config file or passed as arguments. Example of the section inside the config file:
```ini
[web_api]
use_web_api = False
username = 
client_id = 
client_secret = 
redirect_uri = http://localhost:8888/callback/
```

## How to obtain your client ID and your client secret:
1. Go to the [Spotify Developers Dashboard](https://developer.spotify.com/dashboard/applications)
2. Create a new client ID. You can fill the descriptions as you like. Click `No` when asked if it's a commercial integration and accept the Terms and Conditions in the next step.
3. Go to `Edit Settings` and type `http://localhost:8888/callback/` (or whatever you configured as the redirect uri) in the Redirect URIs field.
4. You can now copy your Client ID and Client Secret and add them when you call `spotify-videos` by passing them as arguments or by exporting the enviroment variables so that you don't have to type them again:
     * `spotify-videos --username your_username --client-id your_client_id --client-secret your_client_secret`
     * `export SPOTIPY_CLIENT_ID='your-spotify-client-id'; export SPOTIPY_CLIENT_SECRET='your-spotify-client-secret'`

You may be prompted to paste the resulting link that was opened in your browser into the program. After doing it, the authorization process will be complete. The auth info should be kept in a cache file named `.cache-[your_username]`

