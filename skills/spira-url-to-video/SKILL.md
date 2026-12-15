---
name: spira-url-to-video
description: |
  URL to Video on Spira: a product ad video from a product page link, with a presenter (UGC) or as a voice-over over product stills. Built as a free draft; the AI steps and the production are charged only after the user agrees.
  Use when: "make an ad from this product link", "turn my Shopify page into a video", "用商品链接做广告视频".
  NOT for: a video from a topic (use spira-topic-video), or another Spira tool (each has its own spira-* skill).
argument-hint: "[the product page link, and the kind of video]"
allowed-tools: Bash, Read, Write
---

# URL to Video

A product ad video from a product page link. The run starts as a draft that is free to edit; reading the product page, writing scripts, planning shots and producing the video are charged.

**Price.** Producing is priced by the length and the templates chosen; `estimate` quotes it. Reading the page, writing scripts and planning the storyboard each charge a small amount when run. A run that produces nothing is not charged.

## Before you start

Run `spira auth whoami`. If it fails, ask the user to run `spira auth login` (install the CLI first with `npm install -g @spira-lab/cli` when `spira` is missing). Add `--json` to every command.

Keep each step’s request in `spira/spira-url-to-video/<step>.json` (create the folder in the current directory) and pass it as `--input @spira/spira-url-to-video/<step>.json`. Simple values can use `--set field=value` instead, once per field. Every step after `start` takes the run’s `flowId`.

Every step answers with the whole `draft`: product, settings, script options, chosen script, presenters, templates, storyboards and, when produced, the videos.

## Steps

1. **Start the draft (free).** `spira tools url-to-video start --input @spira/spira-url-to-video/start.json --json` with:
   - `videoType`: `ugc` (a presenter talks about the product) or `product-video` (a voice-over over product stills).
   - `settings`: `videoLength` (12–60 seconds, in steps of 4), `aspectRatio` (`9:16`, `16:9`, `1:1`), `language` (a code such as `en`), `targetPlatform` (`Universal platform`, `YouTube`, `YouTube Shorts`, `TikTok`, `Instagram`, `LinkedIn`, `X (Twitter)`, `Facebook` or `Snapchat`), `targetAudience` (a short description), and `ctaLine` if the user wants one.

   It returns the `flowId`.
2. **Fill the product.**
   - From the link (charged; tell the user before running): `spira tools url-to-video scrape --set flowId=<flowId> --set url=<link> --json`. If the link is already one of the user’s products, it answers `duplicateOf` and charges nothing; ask the user whether to reuse it (`use-product` with that productId, free), update it (`scrape` again with `mode=update` and `productId`, charged), or save a new copy (`scrape` again with `mode=new`, charged).
   - From a product the user already saved (free): `spira tools url-to-video use-product --set flowId=<flowId> --set productId=<productId> --json`.

   Show the user the product’s title, description and images, and save corrections with `draft` (below).
3. **Script.** Writing script options is charged; tell the user before running `spira tools url-to-video scripts --set flowId=<flowId> --json` (`refreshAngles=true` writes a fresh set from new angles). Show the options in `draft.scripts`, and save the chosen one (or the user’s own) with `draft`: `patch.script` and `patch.scriptTitle`.
4. **Presenter and templates.** Save them with `draft`:
   - UGC: `patch.selectedAvatars`, up to 3 of `{ "avatarPresetId", "voice" }`, from `spira tools pick avatars --json` (use each avatar’s `defaultVoice`, or a voice from `spira tools pick voices --tool url-to-video --json`). Show the user a few and use the ones they pick. Product Video needs none.
   - `patch.templateIds`: one or more of `product-demo-video`, `full-product-demo`, `talking-head-flash-cards`, `still-shots-broll`, `editorial`, `split-screen`, `reaction-broll` for UGC, or `campaign-collage` for Product Video.
5. **Storyboard (optional, charged).** `spira tools url-to-video storyboard --set flowId=<flowId> --json` plans the shots for the saved script. Only when the user wants it; tell them it is charged first.
6. **Price the production.** `spira tools url-to-video estimate --set flowId=<flowId> --json`. Show the user the `credits` and whether their balance covers them (`sufficient`). If it refuses, it says what the draft still lacks; fill that and estimate again. Nothing is charged.
7. **Produce, only after the user explicitly agrees to that price**, once: `spira tools url-to-video submit --set flowId=<flowId> --json`. Then run `spira tools status <flowId> --wait --json`: it blocks until the run finishes and then prints the result, so run it once. If it ends with TIMEOUT, run it again with the same flowId.
8. **Results.** On COMPLETED, `spira tools url-to-video read --set flowId=<flowId> --json` lists the videos in `draft.videos`. Give the user every link and the credits charged. On FAILED, tell them the error and that they were not charged; retrying is done on URL to Video’s page in the Spira web app.
9. **More templates (optional).** On a COMPLETED run, price new templates with `spira tools url-to-video estimate --input @spira/spira-url-to-video/estimate.json --json` (`flowId` and the new `templateIds`), and only after the user agrees, run `spira tools url-to-video variation --input @spira/spira-url-to-video/variation.json --json` with the same fields once, then wait as in step 7.

`spira tools url-to-video read --set flowId=<flowId> --json` shows the draft at any time and is free.

## draft

`spira tools url-to-video draft --input @spira/spira-url-to-video/draft.json --json` saves edits to a run that is a draft or failed. The request is `{ "flowId", "patch": { … } }`; send only the fields that change. `patch` takes:

| Field | What it is |
| --- | --- |
| `product` | The whole product: `url`, `title`, `description`, `imageUrls`, `videoUrls`, `imageSelected`, `videoSelected`, and optional `shortInfo`, `features`, `price`, `promotionalDetails`, `brandInfo`, `logoUrl`. Start from `draft.product` and change only what the user asks. |
| `settings` | The settings from step 1, all of them. |
| `script` / `scriptTitle` | The chosen script and its title. |
| `selectedAvatars` | Presenters, from step 4. |
| `templateIds` | Templates, from step 4. |
| `storyboardId` | `avatar-led`, `product-forward` or `picture-in-picture`. |
| `videoType` | `ugc` or `product-video`. |
| `voiceId` | The voice-over, for Product Video, from `spira tools pick voices --tool url-to-video --json`. |

Runs started here also appear in URL to Video’s History on the Spira web app.
