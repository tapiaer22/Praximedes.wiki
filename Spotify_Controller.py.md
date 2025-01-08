This module connects with the Spotify API by using the `spotipy` library to handle the music 🎧

> NOTE: To use the spotify API, you will need a Spotify subscription like premium

To get started, you will need to make your own Spotify app. [Full Spotify documentation here.](https://developer.spotify.com/documentation/web-api/tutorials/getting-started)

File of code for this project here: [Spotify_Controller.py](https://github.com/tapiaer22/Praximedes/blob/main/src/Spotify_Controller.py)

## Getting API key

1. Go to [https://developer.spotify.com/](https://developer.spotify.com/). At the top right corner, select 'Log-In'
   
![Page of spotify for developers](https://github.com/tapiaer22/Praximedes/blob/main/images/Image_Spoti1.png)
![Option for log-in](https://github.com/tapiaer22/Praximedes/blob/main/images/Image_Spoti2.png)

2. Log-in using your username and password
3. Go to the dashboard or click the [link here](https://developer.spotify.com/dashboard)
4. Select 'Create App'

![Button of 'Create app'](https://github.com/tapiaer22/Praximedes/blob/main/images/Image_Spoti3.png)

5. Fill in for app name, app description, redirect URIs (if you do not have one, just use http://localhost:3000), check for 'Web API', accept terms and conditions, and then save

!![Information to fill for app](https://github.com/tapiaer22/Praximedes/blob/main/images/Image_Spoti4.png)

6. Go to your app settings and copy your `client_id` and `client_secret` (DO NOT SHARE THESE WITH ANYONE)

![Page for client id and client secret](https://github.com/tapiaer22/Praximedes/blob/main/images/Image_Spoti5.png)

7. Paste your `client_id` and `client_secret` into the file `config/spotify_client_info.json` of your Praximedes cloned repository

![File to put client id and client secret](https://github.com/tapiaer22/Praximedes/blob/main/images/Image_Spoti6.png)

<br><br>






## Documentation of [Spotify_Controller.py](https://github.com/tapiaer22/Praximedes/blob/main/src/Spotify_Controller.py)

### Initialization
```python
from Spotify_Controller import Spotify_Controller

# Initialize class by inputting client values manually
spoti = Spotify_Controller("client_id","client_secret")
```
<br>

### Methods
#### `get_playlists()`
  <br>Gets the playlists of the user as a list of strings
  ```python
  spoti = Spotify_Controller("client_id","client_secret")   # For authentication to access API
  playlists = spoti.get_playlists()   # Get list of playlists
  print(playlists)
  # Output
  # ['playlist1', 'playlist2', 'playlist3']
  ```
   <br>

#### `get_connected_devices()`
  <br>Returns a list of dictionaries with information on connected devices.
  <br>Structure of data:
  - `id`: String
  - `is_active`: Boolean
  - `is_private_session`: Boolean
  - `is_restricted`: Boolean
  - `name`: String
  - `supports_volume`: Boolean
  - `type`: String
  - `volume_percent`: Integer
  ```python
  devices = spoti.get_connected_devices()   # Get list of dictionaries with info on connected devices
  print(devices)
  # Output
  # [{'id': '12345', 'is_active': True, 'is_private_session': False, 'is_restricted': False, 'name': 'user1', 'supports_volume': True, 'type': 'Computer', 'volume_percent': 100},
  # {'id': '67890', 'is_active': False, 'is_private_session': True, 'is_restricted': True, 'name': 'user2', 'supports_volume': False, 'type': 'Computer', 'volume_percent': 50}]
  ```
  <br>

#### `get_saved_devices()`
  <br>Returns a dictionary with devices saved in `config/devices.json` with `"Spotify_devices"`
  ```python
  saved_devices = spoti.get_saved_devices()   # Get saved devices
  print(saved_devices)   # print saved devices
  # Output
  # {'device1': 'A1B1C1', 'device2': '3849AA', 'device3': 'CIA3V0'}
  print(saved_devices['device1'])   # print id of 'device1'
  # Output
  # 'A1B1C1'
  ```
  <br>

#### `get_current_user_profile()`
  <br>Returns a dictionary of user profile info.
  <br>Structure of data:
  - `display_name`: String
  - `external_urls`: Dictionary
  - `href`: String
  - `id`: String
  - `images`: List
  - `type`: String
  - `uri`: String
  - `followers`: Dictionary
  ```python
  user_info = spoti.get_current_user_profile()   # Get user info
  print(user_info)
  ```
  <br>

#### `Play_on_thisPC()`
  <br>Starts spotify on current PC
  ```python
  spoti.Play_on_thisPC()   # Start spotify on this PC
  ```
  <br>

#### `get_active_device()`
  <br>Returns String of device id if it is active, Returns None if no active device exists
  ```python
  # Assuming no device is active
  print(spoti.get_active_device())   # Returns None
  
  spoti.Play_on_thisPC()   # Start spotify on this PC
  print(spoti.get_active_device())   # Returns id of current PC
  # Output
  # 'A1B1C1'
  ```
  <br>
  
#### `Play_ChillSong(artist,track,playlist_uri)`
  <br>Customized function made by developer. Plays a Chill Song by default. If parameters are given, plays a song based on artist, track, and/or uri of playlist.

  Parameters:
  - `artist`: name of artist (preferred)
  - `track`: name of song (preferred)
  - `playlist_uri`: uri of playlist with song and artist (optional)
  ```python
  spoti.Play_ChillSong()   # Plays 'Tu y Yo' by 'Santa Fe', as a default option
  ```
  <br>
  
#### `play_song(artist, track, album, device_name, device_id, at_second)`
  <br>Plays a song based on artist, track, or album (or based on all those 3 parameters). You can also specify the name or id of the device in which you want to play the song. Additionally, you can specify the second at which you want to play the song.

  Parameters:
  - `artist`: name of artist (preferred)
  - `track`: name of song (preferred)
  - `album`: name of album (preferred)
  - `device_name`: name of device to play this song (device name must be in `config/devices.json`) (optional)
  - `device_id`: id of device to play this son (optional)
  - `at_second`: second in which the second should start playing (optional)
  ```python
  # Play not like us by Kendrick Lamar at second 30 on device with id 'A1B1C1'
  spoti.play_song(artist="kendrick lamar", track="not like us", at_second=30, device_id='A1B1C1')

  # Play a song by Red Hot Chili Pepper on saved device with name
  spoti.play_song(artist='Red Hot Chili Peppers',device_name='Device1')

  # Play a song from album Un Verano Sin Ti
  spoti.play_song(album='Un Verano Sin Ti')
  ```
  <br>
  
#### `pause()`
  <br>Pauses the playback if a song is playing
  ```python
  spoti.pause()   # Pause song
  ```
  <br>
  
#### `resume()`
  <br>Resumes the playback if a song was paused
  ```python
  spoti.resume()   # Resume playback
  ```
  <br>
  
#### `next_track()`
  <br>Plays the next song on the queue
  ```python
  spoti.next_track()   # Playse next track on queue
  ```
  <br>

#### `play_playlist()`
  <br>ON DEVELOPMENT

  <br><br>

<br><br><br><br>