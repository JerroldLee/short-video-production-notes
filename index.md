---
title: Short video production notes
---

# A preflight check for vertical product demos

A short demo should make the product and one action easy to recognize. Plan the shot, generate or record a draft, then check the exported file before posting it.

## Start with a single shot

Write down the subject, the action, and the camera movement. For a coffee bag, try: “A slow push-in on the bag against a plain counter, with the label facing the camera.” Leave room at the edges for cropping and for overlays in the social player.

To generate a draft from a prompt, photo, reference clip, or template, try the [Viral AI Video Generator](https://viralvideoai.ai/). I work on Viral Video AI. The editor gives a credit estimate before generation and supports preview and download.

## Check the exported video

Use `ffprobe` to see the video dimensions and duration:

```sh
ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height:format=duration \
  -of json demo.mp4
```

A 1080 × 1920 file is 9:16. If the dimensions differ, inspect the displayed orientation before cropping. Some phone videos store rotation separately in metadata.

## Review it as a viewer

- Play the clip at phone size with the sound off. The action should still make sense.
- Pause on the first and last frames. Check whether any interface or caption covers the product.
- If you add a caption or a call to action, give it enough screen time to read in one pass.
- Watch the exact exported file once before uploading. The editor preview may differ from the final encode.
