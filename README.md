# AI Content Automation Workflows (n8n)

Three n8n workflows for social media content. Together they draft a quote, post, or reel, find matching stock clips for each reel scene, and render an MP4 through Shotstack.

All three workflows have been tested with webhook requests.

## Workflows

### 1. Social Content Orchestrator
File: `Social_Content_Orchestrator_-_Quote__Post_and_Reel.json`

A multi-agent workflow. A supervisor agent decides the content type (quote, post, or reel), a specialist agent writes the draft, and a quality check enforces rules before the draft is returned.

Flow: Webhook → Validate Input → Supervisor Agent → Route (Quote / Post / Reel) → Specialist Agent → Quality Check → Respond

Input:
```json
{"brief": "A quote about consistency", "platform": "instagram"}
```

Output statuses:
- `approved_draft`: all checks passed
- `needs_review`: a rule failed, see the `issues` field
- `error` or `unsupported`: invalid input or unsupported type

### 2. Reel Clip Fetcher (Pixabay)
File: `Reel_Clip_Fetcher__Pixabay_.json`

Takes each scene's `clipSearch` keyword, searches Pixabay, and scores each result by tag match and portrait orientation. Returns the best clip URL per scene.

Flow: Webhook → Split Scenes → Search Pixabay → Pick Best Clip → Respond

Input:
```json
{
  "script": [
    {
      "clipSearch": "missed call notification",
      "voiceover": "You just saw a missed call.",
      "onScreenText": "Missed call"
    },
    {
      "clipSearch": "typing text message",
      "voiceover": "Write one clear line.",
      "onScreenText": "Keep it short"
    }
  ]
}
```

The `script` array can also come from the Social Content Orchestrator's reel output (`draft.script`).

Output: `allFound` (true if every scene has a clip) and a `clips` array with `clipUrl`, `matchScore`, and `clipTags` for each scene.

### 3. Reel Renderer (Shotstack)
File: `Reel_Renderer__Shotstack_.json`

Builds a Shotstack timeline from scenes (video, title, and text-to-speech tracks), renders an MP4, and returns the video URL.

Flow: Webhook → Build Timeline → Send Render Request → Wait for Render → Check Render Status → Respond

Input:
```json
{
  "clips": [
    {
      "clipUrl": "https://cdn.pixabay.com/video/2023/02/23/151829-801662191_large.mp4",
      "voiceover": "You just saw a missed call.",
      "onScreenText": "Missed call"
    },
    {
      "clipUrl": "https://cdn.pixabay.com/video/2016/05/12/3188-166339073_large.mp4",
      "voiceover": "Write one clear line and send it.",
      "onScreenText": "Keep it short"
    }
  ]
}
```

Use the `clips` array from the Clip Fetcher as the input.

Output: `status`, `url` (the rendered MP4 link when done), `scenes`, and `renderId`.

Note: this uses the Shotstack stage (sandbox) endpoint, so output includes a watermark. Production use requires a production key and plan.

## How they connect
Social Content Orchestrator (reel) → Reel Clip Fetcher → Reel Renderer

## Setup
1. Import each JSON file into n8n as a separate workflow.
2. Add your OpenAI credential to the four model nodes in the Social Content Orchestrator.
3. Replace `YOUR_PIXABAY_KEY` in the Reel Clip Fetcher with your Pixabay API key.
4. Replace `YOUR_SHOTSTACK_KEY` in the Reel Renderer (two nodes) with your Shotstack key.
5. Activate the workflows.

## Notes
- API keys are not stored in this repository. Keep them only inside n8n.
- Pixabay clips are generic stock footage, so match quality depends on the scene keywords.
