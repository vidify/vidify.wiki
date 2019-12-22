This is the default API for Windows and Mac OS users currently. The API uses the [SwSpotify](https://github.com/SwagLyrics/SwSpotify) library to obtain information from the desktop Spotify apps for both Windows and Mac OS. You don't have to install any dependencies, other than SwSpotify, but it's currently installed by default.

Mac OS usage hasn't been tested because their emulators are really limited. If you're having issues on Mac OS, please open an [issue](https://github.com/marioortizmanero/spotify-music-videos/issues) with detailed information.

*Note: this API works with Linux too, but the [Spotify for Linux](https://github.com/marioortizmanero/spotify-music-videos/wiki/Spotify-for-Linux) API is better in most cases.*

### Current limitations
* Spotify's Web API doesn't allow function calls on updates like DBus, meaning that the metadata has to be manually updated every second and checked in case of changes.
* A server is needed to get a working `redirect_uri` and a much easier Spotify login. So a website should be created in the future, rather than implementing it with flask on localhost only because of this. But it require some funding to host the site.
