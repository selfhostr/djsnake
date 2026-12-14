<p align="center">
	<img src="https://img.shields.io/badge/license-MIT-blue.svg?style=for-the-badge">
	<a href="https://github.com/selfhostr/djsnake/stargazers">
		<img src="https://img.shields.io/github/stars/selfhostr/djsnake.svg?style=for-the-badge">
	</a>
	<br><br>
	<picture>
		<source media="(prefers-color-scheme: dark)" srcset="docs/assets/logo-dark.svg">
		<img src="docs/assets/logo-light.svg" width="300" alt="djsnake">
	</picture>
</p>

djsnake is a self-hosted Discord music bot that comes as a pre-built Docker image. It plays links and
searches in your voice channels, with a live clip page that shows the video in sync.

- [Quick Setup](#quick-setup)
- [Full Setup](https://selfhostr.io/djsnake/docs/)
- [Screenshots](https://selfhostr.io/djsnake/docs/screenshots/)
- [Demo](https://selfhostr.io/djsnake/demo/)

## Project Goal

A music bot for a group of friends that nobody can take away: it runs on your own machine, with no
premium tier and no ads. Paste a link or a few words and it plays.

## Features

- Plays YouTube, Spotify, SoundCloud, Bandcamp, Deezer and Apple Music links, live streams, radios or text searches
- Per-server queue, loop, shuffle, crossfade, autoplay, 24/7 mode, vote-to-skip and a DJ role
- Automix: off-topic segments cut, loudness normalised, silence trimmed
- Every command works as `!name` and as a slash command
- Clip page with synced video, lyrics, listening stats and themes
- Saved playlists, audio filters and Last.fm scrobbling, in English, French, Spanish and German

## Quick Setup

1. [Install Docker](https://docs.docker.com/install/)
2. Create a bot in the [Discord Developer Portal](https://discord.com/developers/applications), enable the
   Message Content Intent and invite it with the `bot` and `applications.commands` scopes
3. Create a docker-compose.yml file similar to this:

```yml
services:
  djsnake:
    image: ghcr.io/selfhostr/djsnake:latest   # or codefloe.com/selfhostr/djsnake:latest
    restart: unless-stopped
    environment:
      DISCORD_TOKEN: your-bot-token
    ports:
      - '127.0.0.1:47823:47823'
    volumes:
      - ./data:/app/data
    depends_on:
      - pot-provider

  pot-provider:
    image: brainicism/bgutil-ytdlp-pot-provider:2.0.2-deno
    restart: unless-stopped
```

This is the bare minimum configuration required. See the [documentation](https://selfhostr.io/djsnake/docs/) for more.

4. Bring up your stack by running

```bash
docker compose up -d
```

Type `!play` followed by a link in a text channel while you are in a voice channel. The clip page is on
[http://127.0.0.1:47823](http://127.0.0.1:47823).

## Contributing

Pull requests are welcome against `main`. All checks must pass before a change is merged.

The code is also mirrored on [CodeFloe](https://codefloe.com/selfhostr/djsnake).

## Getting Support

1. [Found a bug?](https://github.com/selfhostr/djsnake/issues)
2. [Documentation](https://selfhostr.io/djsnake/docs/)

## License

MIT
