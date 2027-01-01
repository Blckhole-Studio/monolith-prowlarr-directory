# Torrent site lists for Monolith Server

A site list add-on for Monolith Server. It is separate from the server and the player apps.

To use it, open Library → Sources → Indexers on your server and paste the first address under Site lists. Then press Pick a site.
On a server from 23 December 2026 or earlier, paste the second address too.

## Every site

```
https://raw.githubusercontent.com/blckhole-studio/monolith-prowlarr-directory/main/prowlarr-directory.json
```

This tells the server to fetch the directory from Prowlarr's own project (https://github.com/Prowlarr/Indexers), again every
day, so it is always the current one. None of those files are kept here. A newer server also gets the sites below with it, and
leaves out three that only imitate closed sites: kickasstorrents.to, kickasstorrents.ws and ExtraTorrent.st.

## Only the sites Prowlarr has no file for

```
https://raw.githubusercontent.com/blckhole-studio/monolith-prowlarr-directory/main/more-sites.json
```

The files are in [sites](sites) and [newer](newer) and were written for this list. Those in newer need a server from after
23 December 2026; an older one doesn't show them.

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

These need the newer server:

| Site | For | Who can use it | You need |
| --- | --- | --- | --- |
| AnimeZ | Anime | Members | Username, password and PID |
| AvistaZ | Asian films and shows | Members | Username, password and PID |
| BroadcasTheNet | Shows | Members | API key |
| CinemaZ | European and rare films and shows | Members | Username, password and PID |
| ExoticaZ | Adult | Members | Username, password and PID |
| GazelleGames | Games | Members | API key and passkey |
| HDBits | Films and shows | Members | Username and passkey |
| M-Team | Films and shows, Chinese | Members | API key |
| PrivateHD | Films and shows | Members | Username, password and PID |

None of the sites that need an account has been tried with a real one yet. If one doesn't work, open an issue with the
message the server shows.

## Announcements

```
https://raw.githubusercontent.com/blckhole-studio/monolith-prowlarr-directory/main/announcements.json
```

Many sites say in a chat channel what they just got. With this list the server can listen there and fetch what you're waiting
for at once. It needs a server newer than 0.2.6.

Open Grab → Indexers → Announcements on your server and paste the address under Address of a list. Then pick a site you're a
member of and fill in what it asks for.

The list tells the server to fetch the files from autobrr's own project (https://github.com/autobrr/autobrr), again every day.
None of those files are kept here. Adult sites are left out. The server reads 113 sites from it (31 December 2026). None of
them has been tried with a real account yet.

Not affiliated with Prowlarr, autobrr or any of these sites.
