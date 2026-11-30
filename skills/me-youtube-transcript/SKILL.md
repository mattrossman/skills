---
name: me-youtube-transcript
description: Fetch a YouTube transcript when the user asks about a video, requests a summary, or needs timestamped quotes.
---

## Dependencies

- `uvx` and network access. The commands below run the tools through `uvx`.

## Workflow

1. Extract the video ID from `watch?v=<id>`, `youtu.be/<id>`, or `shorts/<id>`.
2. Fetch the transcript.

   ```bash
   uvx --from youtube-transcript-api youtube_transcript_api <id> --format text
   ```

   - Use `--format srt` when you need timestamps.
   - Use `--languages <code> en` when you need a different language with English as fallback. The first match wins.
   - Save long transcripts to a scratch file and read that file.

3. If you need the title, channel, or duration, fetch metadata.

   ```bash
   uvx yt-dlp --skip-download --print '%(title)s | %(channel)s | %(duration_string)s' '<url>'
   ```

4. Answer from the transcript. Include timestamps when quoting it.

## Fetch failures

- YouTube can return HTTP 429 for `yt-dlp --write-auto-subs` even when metadata is available. Use the transcript command above for captions.
- If the transcript is missing or the fetch fails, say what happened. Use the transcript for claims about the video's contents.
