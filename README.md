# djsnake

A self-hosted Discord music bot with a live clip page that shows the video in sync.

[Docs](https://selfhostr.io/djsnake/docs/) · [Demo](https://selfhostr.io/djsnake/demo/) · Source: [GitHub](https://github.com/selfhostr/djsnake) · [CodeFloe (mirror)](https://codefloe.com/selfhostr/djsnake)

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Quickstart

Create an application and a bot in the [Discord Developer Portal](https://discord.com/developers/applications), enable the Message Content Intent and invite it with the `bot` and `applications.commands` scopes. Then:

```bash
git clone https://github.com/selfhostr/djsnake.git && cd djsnake
cp .env.example .env        # set DISCORD_TOKEN
mkdir -p data               # owned by you (UID 1000), not root
docker compose pull && docker compose up -d
```

Images: `ghcr.io/selfhostr/djsnake` and `codefloe.com/selfhostr/djsnake`. The clip page listens on `127.0.0.1:47823`: put a reverse proxy in front and set `PUBLIC_BASE_URL` to share it. Back up `./data`. More in the [docs](https://selfhostr.io/djsnake/docs/).

## Features

- Plays YouTube, Spotify, SoundCloud, Bandcamp, Deezer and Apple Music links, live streams, radios or text searches.
- Per-server queue, loop, shuffle, crossfade, autoplay, 24/7 mode, vote-to-skip and a DJ role.
- Automix: SponsorBlock cuts, loudness normalised, silence trimmed, fades.
- Every command works as `!name` and as a slash command.
- Clip page with synced video, lyrics from LRCLIB, listening stats and themes.
- Saved playlists, audio filters, Last.fm scrobbling; English, French, Spanish and German.
- Health check, optional Prometheus metrics, automatic backups.

## Limits

- Spotify, Deezer and Apple Music links are matched to YouTube videos, so the match can be the wrong version of a song.
- Tracks are fully downloaded before they play, at most 720p.
- Age-restricted and members-only videos need YouTube cookies from a throwaway account.
- Anyone who has the control link can control the queue. Treat it as a secret.
- Independent project, not affiliated with YouTube, Spotify or Discord. For personal use: respect YouTube's Terms of Service.

## License

MIT, see [LICENSE](LICENSE). Provided "as is", without warranty of any kind.
