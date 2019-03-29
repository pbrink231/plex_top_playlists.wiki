# Discord Setup

## Get Webhook

Open your discord server

Go to your server settings by clicking on the server name and clicking settings

Go to Webhooks on the left

Create a webhook, give it a name and copy the url at the bottom

Past the url in into your settings.ini file under Discord for webhook_url

Test all is working with `discord_test` as the argument
```
python ./plex_top_playlist.py discord_test
```

# Obtain neccessary keys
* [Plex](https://github.com/pbrink231/plex_top_playlists/wiki/Plex-token)
* [Trakt](https://github.com/pbrink231/plex_top_playlists/wiki/Trakt-token)
