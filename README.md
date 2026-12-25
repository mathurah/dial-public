# Dial

A click-wheel music player for iPhone Duo that controls Spotify.

You need Spotify Premium and the Spotify app on your phone. The music comes out of the Spotify app; Dial is the player you see and touch.

## Set it up (once)

1. **Put the app online.** Create a GitHub repository, upload every file in this folder, then turn on Settings > Pages > Deploy from a branch > main. You get an address like `https://yourname.github.io/dial/`. Any other HTTPS web host works too.
2. **Open that address** in Safari on your phone. Turn the wheel to Settings > Connect Spotify and tap Copy address.
3. **Create a Spotify app** at https://developer.spotify.com/dashboard. Paste the address you copied as the Redirect URI, exactly as it is, and tick Web API. Copy the Client ID it gives you. You don't need the client secret, so don't put it anywhere in this app.
4. **Add Dial to your Home Screen** from Safari's Share menu, and open it from there. The Home Screen app keeps its own sign-in, separate from Safari.
5. Go to Settings > Connect Spotify, paste the Client ID and sign in.

If it says to wake up Spotify, open the Spotify app, play any song for a second and come back.

## Controls

| Do this | To |
| --- | --- |
| Turn the wheel | Move through a list, or change volume or position in Now playing |
| Press the middle | Select. In Now playing, switch the wheel between volume and position |
| Top, left, right, bottom of the wheel | Back, previous, next, play or pause |

You can also tap anything on the screen. On a computer: arrow keys, Enter, Space, Esc.

## Limits set by Spotify and Apple

- Spotify doesn't let other apps change the volume on an iPhone, so there the wheel moves through the song. Use the side buttons for volume.
- Songs inside some playlists you don't own may not be listed.
- You need to sign in again every 6 months.
- Web apps can't make the iPhone vibrate, so the wheel clicks with sound.
- Personal Spotify apps are for your own non-commercial use, with a small number of people allowed. This version can't go on the App Store.
