---
name: spira-long-to-shorts
description: |
  Long to Shorts on Spira: cut one long video (a link or an upload) into several vertical shorts by recipe — there is no plan to approve. Runs on Spira through the spira CLI and spends credits only after the user agrees to the quoted price.
  Use when: "cut this long video into shorts", "turn this podcast into clips", "把这个长视频剪成短视频", "把这场直播剪成切片".
  NOT for: a new short made from a script (use spira-ai-shorts), or another Spira tool (each has its own spira-* skill).
argument-hint: "[the long video link or file, and the kind of clips]"
allowed-tools: Bash, Read, Write
license: MIT
metadata: {"author": "spira-lab", "version": "1.0.0", "homepage": "https://spira.ai/go/skills-homepage", "openclaw": {"homepage": "https://spira.ai/go/skills-homepage", "requires": {"bins": ["spira"]}, "install": [{"id": "npm", "kind": "node", "package": "@spira-lab/cli", "bins": ["spira"], "label": "Install the Spira CLI (npm)"}]} }
---

# Long to Shorts

Cuts one long video into several vertical (9:16) shorts by a recipe. Unlike AI Clips there is no plan to approve: the recipe decides which moments are found and how each stretch is framed, and every clip the run returns is a finished render.

**Price.** A run is priced by the analysed stretch of the source (at most 30 minutes) and its recipe; `estimate` quotes it. Save the start until the user agrees to that quote. A run that produces no clip is not charged.

## Before you start

Run `spira auth whoami`. If it fails, ask the user to run `spira auth login` (install the CLI first with `npm install -g @spira-lab/cli` when `spira` is missing). Add `--json` to every command whose answer you need to read.

This skill needs CLI 0.0.52 or later: the first release with the `long-to-shorts` steps (`spira tools long-to-shorts recipes` and the rest). Check it with the CLI's `--version` flag; if it is lower, ask the user to run `npm install -g @spira-lab/cli@latest`.

Keep each step’s request in `spira/spira-long-to-shorts/<step>.json` (create the folder in the current directory) and pass it as `--input @spira/spira-long-to-shorts/<step>.json`. Simple values can use `--set field=value` instead, once per field.

## Steps

1. **Pick the recipe (free).** `spira tools long-to-shorts recipes --json` lists the published recipes: `slug`, `name`, `description`, `selectionMode`, `facecamSplit`, `defaultClipLength` and `contentTypes` (each `{ key, label }`). Match the video to a recipe from what the user said; ask which one when it is not clear, and never invent a `recipeSlug`.
2. **The source video (free).** A source must run 30 seconds to 2 hours and be at most 500 MB.
   - A link (YouTube, TikTok, Instagram, X, Facebook…): `spira tools long-to-shorts from-url --set url=<link> --json` reads its title, length (`durationSeconds`) and a `suggestedRecipeSlug` from the link itself, without downloading it. A link outside the limits is refused here, so do not quote or submit it; say why and ask for another video or a part of it.
   - A local file: `spira assets upload <file> --json` and use the returned video URL, then `spira tools probe <url> --json` for its `durationSeconds`.
   - Longer than 30 minutes: a run analyses at most 30 minutes of the source. Ask which part to clip (in seconds on the source) and send `rangeStartSeconds` and `rangeEndSeconds` with the estimate and the start. A source over 30 minutes is refused without a range.
3. **Price (free).** `spira tools long-to-shorts estimate --input @spira/spira-long-to-shorts/estimate.json --json` takes exactly `recipeSlug`, the source’s `durationSeconds`, and the same `rangeStartSeconds` / `rangeEndSeconds` when a range is used; nothing else. Show the user `estimatedCredits` — the most the run holds — and whether the balance covers it (`sufficient`). Nothing has been created or charged.
4. **Start, only after the user explicitly agrees to that price**, once: `spira tools long-to-shorts submit --input @spira/spira-long-to-shorts/submit.json --json` with `recipeSlug` and the source — `sourceUrl` for a link, or `videoUrl` for the uploaded file — exactly one of the two. Optional settings:
   - `rangeStartSeconds`, `rangeEndSeconds`: the part to analyse (step 2).
   - `clipLength`: `short` (15–30 s), `medium` (30–60 s) or `long` (60–90 s); the recipe’s `defaultClipLength` when left out.
   - `contentTypeKeys`: keys from the recipe’s `contentTypes` to keep to, at most 8. An unknown key is refused.
   - `momentsPrompt`: a free-text steer for the moments, up to 500 characters.
   - `captionPreset`: `duality`, `hormozi`, `beasty`, `karaoke`, `mystique`, `glow`, `frenzy`, `brick`, `mustard`, `mint`, `minimal` or `normal-white`; every clip in the run uses it. `captionsAuto: true` instead gives each clip a different look. Leave both out for no captions.
   - `hookStyle`: `auto` (a different hook shape per clip, the default), `banner`, `statement`, `editorial` or `off`.
   - `speechLanguage`: `auto`, `en`, `es`, `fr`, `de`, `it`, `pt`, `ja`, `ko`, `zh`, `ru`, `ar`, `hi`, `id` or `tl`.

   It answers the run’s `flowId`. A run returns one clip per minute analysed, between 3 and 20. Never start the same request twice.
5. **Follow it.** Run `spira tools status <flowId> --wait --json` once: it blocks until the run finishes and then prints the result. If it ends with TIMEOUT, run it again with the same flowId. A run of an hour-long source takes several minutes.
6. **The clips.** `spira tools long-to-shorts read --set flowId=<flowId> --json` shows the run: its `settings`, its `plannedClips` (index, title, hook, score, reason, and the stretches in `parts`), and its `clips` in the same order. Each clip has a `state` — `queued`, `cutting`, `framing`, `rendering`, `finished` or `failed` — and, once `finished`, its `url` (and `watermarked` when the run tells). Give the user every finished link and the credits charged. Nothing internal (raw cuts, drafts, render ids) is in the answer.
7. **A failed clip (free).** A clip can fail while the others finish; one that failed after its draft was made can be rendered again: `spira tools long-to-shorts retry-clip --set flowId=<flowId> --set clipIndex=<index> --json` reopens the run at the render step and renders only clips that have none. Follow it with step 5. A clip that failed before its draft existed cannot be retried on its own. Retrying a run that FAILED outright starts it over from the source.
8. **Remove watermark (free).** A clip rendered with a watermark on a plan that includes watermark removal: `spira tools long-to-shorts remove-watermark --set flowId=<flowId> --set clipIndex=<index> --json` re-renders it cleanly. On a plan without it the call is refused with `WATERMARK_SUBSCRIPTION_REQUIRED`; tell the user an upgrade is needed.

Runs started here also appear in Long to Shorts’ History on the Spira web app.
