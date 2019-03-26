# Setup - Windows

install python 3.  make sure python 3 and pip are both working

```
python --version
```

```
pip --version
```
[Download the latest .zip release file](https://github.com/pbrink231/plex_top_playlists/archive/v2.3.zip)

Extract it to a folder you want.

In a terminal navigate to that folder where you see plex_playlist_update.py

Add required librarys (try the first one)

```
pip install -r requirements.txt
or
pip install requests xmltodict parse configparser lxml plexapi urllib2
```

Copy `settings.ini.example` to `settings.ini`

Add your plex token to the settings.ini file

If you want trakt then add your client id to the settings.ini file

update your imdb-list with your wanted lists.

run with:
```
python plex_playlist_update.py run
```
To see available commands just leave argument off or put help
```
python plex_playlist_update.py help
```

You can automate this in windows with the task scheduler.  Please do not run every couple of minutes.  That is for Trakt.  I usually run it once at some time late at night.  This will be working your server also so finding a time that no one is watching will be best.