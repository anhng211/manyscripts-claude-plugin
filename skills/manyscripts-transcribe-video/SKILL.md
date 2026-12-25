---
name: manyscripts-transcribe-video
description: Get complete transcripts, creator captions, and metadata from public TikTok, YouTube, Instagram, X, Facebook, Xiaohongshu (RedNote), Bluesky or LinkedIn video URLs, or Threads post URLs, with ManyScripts. Also list a TikTok or YouTube creator's recent videos, find YouTube videos on a topic, or start a batch of links. Use when a user wants verbatim speech, or analysis or translation grounded in a social video. Do not use for ordinary webpages, Stories, private videos, or uploaded files.
---

# ManyScripts Transcribe Video

## Choose the tool

- One video or post URL: call `extractTranscript` with the exact public URL the user supplied.
- A few URLs to read, compare or analyse in this conversation: call `extractTranscript` once for each URL and label every result with its source URL.
- A longer list of URLs the user wants as one batch, for example as a spreadsheet: call `startBulkTranscriptJob` once with all the URLs. It returns a link to a page on manyscripts.com, not the transcripts, so give the user that link.
- A TikTok or YouTube creator, channel or @handle: call `listCreatorVideos`. It returns the creator's recent videos, not transcripts. Call `extractTranscript` with the links of the videos the user wants to read.
- YouTube videos on a topic: call `searchYouTubeVideos`. It also returns links, not transcripts.

## Deliver the requested result

- When the user asks for a transcript, return the complete transcript verbatim. Do not substitute a summary or silently shorten a long transcript. When the tool returns the first part and a link to the full transcript, give the user that link.
- Keep the creator-written caption separate from the spoken transcript and label both clearly when returning both.
- When the user asks for analysis, a summary, translation, quotes, hooks, or action items, ground the answer in the returned transcript. Include the full transcript only when the user also requested it.
- For an Instagram carousel, TikTok photo post, Xiaohongshu photo note, or LinkedIn document or picture post, the tool returns the caption and the text on each slide; label them as slide text, not speech.

## Handle unsupported or failed inputs

- Do not call a tool for an ordinary webpage, Story, private video, uploaded audio or video file, or shortened `t.co` link. `listCreatorVideos` does not read Instagram, Facebook or X profiles.
- Surface the tool's useful error message and ask for a supported public URL when the input can be corrected.
- Never invent missing transcript text or claim that a video was processed when the tool did not return a transcript.
