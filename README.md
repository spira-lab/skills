# Spira Lab skills

Agent skills for making and editing short videos with [Spira](https://spira.ai/go/skills-repo).

[![skills.sh](https://skills.sh/b/spira-lab/skills)](https://skills.sh/spira-lab/skills)

## Install

```bash
npx skills add spira-lab/skills
```

Install one skill for Claude Code only:

```bash
npx skills add spira-lab/skills --skill spira-maxima -a claude-code
```

Or add the whole set as a Claude Code plugin:

```
/plugin marketplace add spira-lab/skills
/plugin install spira-skills@spira-lab
```

## Skills

| Skill | What it does |
| --- | --- |
| `spira-maxima` | Turns a script, brief or idea into a finished 9:16 short video. Generation runs through the `spira` CLI; stage, audit and render run locally in Chrome. |
| `spira-vibe-edit` | Opens the Spira local editor on a spira-maxima video, applies each browser comment to the video's editable and re-renders locally. Needs `spira-maxima`. |
| `spira-video-editor` | Opens a video (a local file or a finished Spira agent job) in the Spira local editor, takes the user's browser comments and makes those edits on this machine. |
| `spira-asset-generator` | Makes one image or video with a model the user picks from the Asset Generator. |
| `spira-text-to-speech` | A voice-over read from a script in the voice the user picks. |
| `spira-translate-video` | A video re-voiced in another language, keeping the original footage. |
| `spira-ai-shorts` | A narrated short video illustrated scene by scene from a script, in the visual style the user picks. |
| `spira-slideshow` | A deck of social slides — a hook slide plus content slides — written and rendered as static images from one brief. Images only, not a video: for a finished video use `spira-ai-shorts` or `spira-topic-video`. |
| `spira-topic-video` | A narrated short video: a script read aloud with captions over a looping background clip, in a chosen template. |
| `spira-pov-video` | A 30-second first-person video generated from one topic, with an on-screen opening line. |
| `spira-ai-avatar` | A talking-presenter video: a ready-made presenter or the user's own photo speaks the user's script or lip-syncs to their recording. |
| `spira-ai-podcast` | A podcast video on the set of the show the user picks: one host reads a script, or two hosts act out a dialogue. |
| `spira-restyle-video` | The same video redrawn in a chosen visual look, keeping its motion and timing. |
| `spira-video-variations` | Several visually distinct edits of one video, each a separate file, for posting the same clip more than once. |
| `spira-video-cloner` | Recreates a short reference video with the user's own presenter and product, or swaps the product, person or background in it. |
| `spira-url-to-video` | A product ad video from a product page link, with a presenter or as a voice-over over product stills. |
| `spira-long-to-shorts` | Cuts one long video (a link or an upload) into several vertical shorts by recipe, with no plan to approve. |
| `spira-text-to-video` | Turns a written prompt into a video clip. |
| `spira-lip-sync` | Makes a photo of a person speak a script or lip-sync to a recording. |
| `spira-bg-removal` | Cuts the subject out of an image (transparent PNG) or removes the background from a video and replaces it with a colour or transparency. |
| `spira-edit-image` | Edits one or more images as a written prompt describes. |
| `spira-image-tools` | Enhances, crops to a social size, compresses or converts an image. |
| `spira-upscale` | Enlarges an image 2× or 4× with AI, adding detail at the higher resolution. |
| `spira-social` | Drafts, publishes and manages posts on the user's connected social accounts (X, TikTok, LinkedIn and more), asking before anything goes public. |
| `spira-media-downloader` | Downloads a TikTok, YouTube, Instagram, X or Facebook video, or its cover image. |

Every skill except `spira-maxima`, `spira-vibe-edit` and `spira-video-editor` drives Spira's hosted
tools through the `spira` CLI: the agent quotes the run, waits for the user to
accept the cost, then creates it and waits for the result. Those three work in
`./spira/<skill>/` inside the folder you run them from (`spira/spira-maxima/`,
`spira/spira-vibe-edit/`, `spira/spira-video-editor/`); their videos, editor data and scratch files all stay
there; nothing is written to the system temp folder or your home directory.

## Requirements

- `npm install -g @spira-lab/cli`, then `spira auth login`
- `spira-maxima` and `spira-vibe-edit` also read their stage procedures from the
  Spira API one stage at a time with `spira skill read <skill> <stage>`, so their
  first use needs network access.
- `spira-maxima` and `spira-vibe-edit` additionally need `ffmpeg` (with libvpx),
  `node`, `python3` with `openai-whisper`, and a local Chrome/Chromium;
  `yt-dlp` only when starting from a reference video URL.

## License

[MIT](LICENSE)
