---
name: spira-media-downloader
description: |
  Media Downloader on Spira: download a TikTok, YouTube, Instagram, X or Facebook video, or its cover image, through the spira CLI. Each new video uses one of the plan’s downloads; reading a link and saving its cover are free.
  Use when: "download this TikTok", "save this YouTube video", "get the cover of this post", "下载这个视频".
  NOT for: fetching a video to feed another Spira tool (that tool’s skill does it), or another Spira tool (each has its own spira-* skill).
argument-hint: "[the video link, and the quality if the user has one in mind]"
allowed-tools: Bash, Read
---

# Media Downloader

Downloads a social video (TikTok, YouTube, Instagram, X, Facebook) or its cover image.

**Price.** No credits. Each new video uses one of the downloads the user’s plan includes; another quality or a retry of the same video is free, and a failed download is handed back. Reading a link and saving its cover never use a download.

## Before you start

Run `spira auth whoami`. If it fails, ask the user to run `spira auth login` (install the CLI first with `npm install -g @spira-lab/cli` when `spira` is missing). Add `--json` to every command whose answer you need to read.

## Steps

1. **Read the link (free).** `spira media info <url> --json` returns the title, uploader, length and the download options, each with its format id, label and size. Show the user the title and the options.
2. **Check the allowance** when the user may be near their limit: `spira media quota --json` gives the downloads the plan includes (none means unlimited) and how many are used. If none are left, tell the user and stop.
3. **Download.** Tell the user it uses one of their downloads, then `spira media download <url> --json`, with `--format-id <id>` for the option they picked (leave it out for the best quality). It returns short-lived file links; a video-only option also returns a separate audio file. Give the user every link and tell them the links expire soon, so download them now.
4. **Cover image (free).** `spira media thumbnail <url> --json` saves the cover and returns its link; add `--output <path>` to also save a local copy.

Only download videos the user has the right to save.
