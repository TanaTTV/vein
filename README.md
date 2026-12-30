# vein

Search YouTube, read transcripts and save media from the terminal. Built for people and for AI agents.

vein is one small program written in [Blood](https://github.com/anomalyco/blood). It runs
[yt-dlp](https://github.com/yt-dlp/yt-dlp) for you, spaces out requests, and stops when a site says no.

```console
$ vein search "blood programming language" -n 2
Y3inxV2nkFY  09:32  Blood: A Programming Language Made for AI Agents  (WorldofAI, 24207 views)
tF1XM_RmHCI  05:48  Blood Programming Language for Agents in 6 Minutes  (Developers Digest, 55014 views)

$ vein read Y3inxV2nkFY
# Blood: A Programming Language Made for AI Agents
WorldofAI | 2026-12-30 | 09:32 | automatic captions (en-orig)
https://www.youtube.com/watch?v=Y3inxV2nkFY

[00:00] Okay, so nobody filmed this and nobody opened Blender. ...
```

> [!WARNING]
> vein is new (0.1), and Blood is pre-alpha. Expect changes.

## Install

1. Install [yt-dlp](https://github.com/yt-dlp/yt-dlp/wiki/Installation). Add [ffmpeg](https://ffmpeg.org/download.html) if you want MP3, clips or most video.
2. Download vein from [Releases](https://github.com/TanaTTV/vein/releases), check it against `SHA256SUMS.txt`, and put it on your `PATH`.
3. Run `vein doctor`.

The programs aren't code-signed, so Windows or macOS may warn you the first time.

## Commands

| Command | What it does |
|---|---|
| `vein search "words" -n 10` | Search YouTube |
| `vein list "channel or playlist link"` | List its videos |
| `vein read LINK [LINK...]` | Get transcripts, one at a time |
| `vein queue [LINK...]` | Show the queue, or add videos |
| `vein next` | Read the next video in the queue |
| `vein done LINK [LINK...]` | Delete transcripts you have finished with |
| `vein clean` | Delete every transcript, saved search and working file |
| `vein save LINK -k audio\|mp3\|video` | Save media. Also `-q 720p`, `--clip 1:10-2:45`, `--playlist` |
| `vein status` | Show any block, the queue and what is on disk |
| `vein doctor` | Check yt-dlp and ffmpeg |

Search, list and read are for YouTube. `save` takes any link yt-dlp supports.

## How it avoids getting blocked

vein sends fewer requests, more slowly:

- Requests are at least 8 seconds apart, even across several agents on one computer.
- A search is remembered for a day, and a transcript until you delete it.
- A transcript takes two yt-dlp runs, and only one caption track is downloaded.
- If the site refuses, vein stops at once and queues the unread videos. It then makes no requests for an hour. Each refusal in a row doubles that, up to a day.

This lowers the chance of a block. It can't rule one out. vein doesn't rotate addresses, use your browser's cookies or solve bot checks.

## For AI agents

Add `--json` to any command. You get one JSON document on stdout, with a `schema` name and `ok`:

```json
{"schema":"vein.read.v1","ok":false,"results":[{"input":"Y3inxV2nkFY","ok":false,"error":{"code":"blocked","message":"...","retry_at":"2026-12-30T15:00:00Z"}}],"queued":["Y3inxV2nkFY"]}
```

| Exit code | Meaning |
|---|---|
| 0 | Done |
| 1 | Failed, such as a private video or no captions |
| 2 | Bad input |
| 75 | The site is refusing requests. Wait until `retry_at` |

Mistyped commands and options print plain text and exit 2, even with `--json`.

To teach Claude Code to use vein, copy [`skills/vein`](skills/vein) into `~/.claude/skills/`.

## What it keeps on your computer

Everything is in `.vein` in your home folder, or in `VEIN_HOME` if you set it. `read` keeps a transcript there until you run `done` or `clean`. `save` puts media in `downloads` in the current folder, and vein never deletes it. vein has no account and no tracking.

## Build it yourself

You need [Blood 0.0.28](https://github.com/anomalyco/blood) and Clang 16 or newer. Avoid Clang 23.1.0 to 23.1.7, which have an optimizer bug Blood warns about.

```sh
blood test
blood build vein.main -o vein
```

The tests use a scripted yt-dlp, so they never contact YouTube.

## How it relates to lyt

[lyt](https://github.com/TanaTTV/lyt) is the JavaScript tool vein grew out of, and it's still the better choice for downloads. vein adds search, transcripts, pacing, a queue and cleanup. It doesn't have lyt's Spotify matching, clipboard watching, profiles, download history or automatic tool setup.

Speed is about the same: nearly all the time goes to yt-dlp and the network. What Blood gives you is a single program that needs no Node.js.

## Use it fairly

Save only media you have the right to keep, and follow each site's terms.

[MIT](LICENSE)
