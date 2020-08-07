Sometimes friends share a playlist on Spotify, and you don't want to play it on your iPhone like a chump. You want Forked-daapd to play it (like a boss)! Instead of adding the playlist to your library and updating your library, or trying to search for it via the FD web interface, or even more tediously running a custom terminal command to ping the JSON API, you can use this new Siri Shortcut I built. This also works if you just want to start a song radio playlist on the fly, or really anything with a Spotify link.

## Here is the shortcut:
https://www.icloud.com/shortcuts/2b383223177c408ab2d80d1e0cbcc34a

## Here is how you use it:
* Open the Spotify app (this usually happens automatically when a friend shares a link to a playlist).
* Click on the ellipsis (...)
* Scroll down and click on "Share"
* Click on "Copy Link"

Now that the share link is in your clipboard **you just run the shortcut**! You can do this by tapping on the shortcut, or saying "Hey Siri FD Start Playlist". You can of course rename the shortcut and whatever the title is will be the command you speak to run it.

The shortcut will pull the playlist ID out of the copied URL, add it to a URL and command for the JSON API which clears your current queue and starts playing the playlist. 

Have fun, tell your friends, and feel free to tweak it to your liking or make it smarter (then share what awesome thing you did here).