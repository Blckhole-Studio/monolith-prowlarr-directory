# Torrent site lists for Monolith Server

Two add-on lists for Monolith Server. They are separate from the server and the player apps.

To use them, open Library → Sources → Indexers on your server and paste each address under Site lists. Then press Pick a site.

## Prowlarr's directory

```
https://raw.githubusercontent.com/blckhole-studio/monolith-prowlarr-directory/main/prowlarr-directory.json
```

This list holds no site files itself. It tells the server to fetch the directory from Prowlarr's own project
(https://github.com/Prowlarr/Indexers), again every day, so it is always the current one.

## More torrent sites

```
https://raw.githubusercontent.com/blckhole-studio/monolith-prowlarr-directory/main/more-sites.json
```

Sites that Prowlarr has no site file for. The files are in [sites](sites) and were written for this list.

| Site | For | Who can use it | You need |
| --- | --- | --- | --- |
| Knaben | Many public sites at once | Anyone | Nothing |
| SubsPlease | Anime | Anyone | Nothing |
| Torrents.csv | Everything | Anyone | Nothing |
| RuTracker | Everything, Russian | Free account | Username and password, or a cookie |
| Toloka | Films and shows, Ukrainian | Free account | Username and password, or a cookie |
| AlphaRatio | Films, shows, games | Members | Username and password, or a cookie |
| AnimeBytes | Anime | Members | Username and passkey |
| BeyondHD | Films and shows | Members | API key and RSS key |
| FileList | Films and shows, Romanian | Members | Username and passkey |
| IPTorrents | Everything | Members | Cookie and user agent |
| MyAnonamouse | Audiobooks and e-books | Members | mam_id |
| Orpheus | Music | Members | API key |
| PassThePopcorn | Films | Members | API user and API key |
| Redacted | Music | Members | API key |
| TorrentDay | Films and shows | Members | Cookie and user agent |

None of the sites that need an account has been tried with a real one yet. If one doesn't work, open an issue with the
message the server shows.

Not affiliated with Prowlarr or any of these sites.
