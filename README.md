# AI Content Automation Workflows (n8n)

Three n8n workflows for social media content. Together they create a quote, post, or reel draft, find matching stock clips for each reel scene, and build a rendered MP4 through Shotstack.

## Workflows

### 1. Social Content Orchestrator
File: `Social_Content_Orchestrator_-_Quote__Post_and_Reel.json`

A multi-agent workflow. A supervisor agent picks the content type (quote, post, or reel), a specialist agent writes the draft, and a quality check enforces rules before the draft is returned.

Flow: Webhook → Validate Input → Supervisor Agent → Route (Quote / Post / Reel) → Specialist Agent → Quality Check → Respond

Input:
```json
{"brief": "A quote about consistency", "platform": "instagram"}
```

Output statuses: `approved_draft`, `needs_review` (see `issues`), `error`, `unsupported`.

### 2. Reel Clip Fetcher (Pixabay)
File: `Reel_Clip_Fetcher__Pixabay_.json`

Takes each scene's `clipSearch` keyword, searches Pixabay, and scores results by tag match and portrait orientation.

Flow: Webhook → Split Scenes → Search Pixabay → Pick Best Clip → Respond

### 3. Reel Renderer (Shotstack)
File: `Reel_Renderer__Shotstack_.json`

Builds a Shotstack timeline from scenes (video, title, and text-to-speech tracks), renders an MP4, and returns the video URL.

Flow: Webhook → Build Timeline → Send Render Request → Wait for Render → Check Render Status → Respond

## Setup
1. Import each JSON file into n8n as a separate workflow.
2. Add your OpenAI credential to the four model nodes in the Social Content Orchestrator.
3. Replace `YOUR_PIXABAY_KEY` in the Reel Clip Fetcher with your Pixabay API key.
4. Replace `YOUR_SHOTSTACK_KEY` in the Reel Renderer (two nodes) with your Shotstack key.
5. Activate the workflows.

## Notes
- API keys are not stored in this repository. Keep them only inside n8n.
- The Shotstack stage (sandbox) endpoint adds a watermark. Use the production endpoint for final output.
