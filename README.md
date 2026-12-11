# Daily Digest Automation

My YouTube Watch Later list kept growing, but I never had time to watch it. Now I add videos to a playlist, and every morning I wake up to a short digest of each one. I don't have to do anything manually, except for saving the video.

## How it works

There are two n8n workflows:

1. **Daily Digest:** runs once a day. It finds new videos in my playlist, asks Gemini to summarize each one, checks the summary, and saves it to a Data Table (the **Knowledge Bank**).
2. **Notebook Sync:** sends any digests that aren't in Gemini Notebook yet. It runs even on days with no new videos, so nothing gets missed.

Videos that already have a digest are skipped, so nothing is summarized twice. If something fails for a short time, the workflow waits and tries again. If a video still fails, it's logged.

```mermaid
flowchart LR
    A["Schedule"] --> B["Get playlist videos"]
    B --> C{"New videos?"}
    C -->|No| S["Notebook Sync"]
    C -->|Yes| D["Gemini summarizes video"]
    D --> E{"Result"}
    E -->|Retry| W["Wait"] --> D
    E -->|Fail| L["Log failed video"]
    E -->|Success| F{"Digest valid?"}
    F -->|No| L
    F -->|Yes| K["Save to Knowledge Bank"] --> S
```

![Main n8n workflow](screenshots/main-workflow.png)

**Tools used:** n8n Cloud · YouTube Data API · Gemini API · n8n Data Tables · Gemini Notebook API

## See it working

**1. I add videos to a YouTube playlist.**

![YouTube playlist with videos to learn from](screenshots/youtube-playlist.png)

**2. The next morning, each video's digest is in Gemini Notebook, ready to read.**

![Gemini Notebook sources, one digest per video](screenshots/gemini-notebook-sources.png)

## What you need

- An n8n Cloud account
- A Google Cloud project with the YouTube Data API and the Gemini Notebook API turned on
- A Gemini API key
- A personal Google account. The Gemini Notebook API doesn't work with Workspace accounts yet ([Google's requirements](https://developers.google.com/notebook/docs/authentication)).
- A YouTube playlist used only for this

## Build it

1. **Create the Knowledge Bank:** a Data Table in n8n to store the digests.
2. **Add credentials:** add YouTube, Gemini and Gemini Notebook in n8n credentials. Keep keys there only, never in URLs or node fields.
3. **Build Notebook Sync first:** read digests from the Knowledge Bank, check which ones are already in Gemini Notebook, and upload only the missing ones.
4. **Build Daily Digest:** follow the flow in the diagram above. Call Notebook Sync at the end with an Execute Workflow node, set to run once, not once per video.

## Test it

1. Add one video to the playlist and run Daily Digest by hand.
2. Run it again. Nothing new should appear. That shows the duplicate check works.
3. Publish Notebook Sync first, then Daily Digest. Daily Digest calls Notebook Sync, so it must be published first.
4. Turn on the daily schedule and check the first run in n8n under **Executions**.
