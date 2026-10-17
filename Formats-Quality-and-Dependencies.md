# Formats, quality, and dependencies

The output controls describe the result MediaCrate should produce. The source website still determines which streams are available, and yt-dlp determines how those streams can be retrieved.

FFmpeg and Node.js are separate components that you can install through **Settings > Dependencies** when needed.

## Output choices

| Choice | Result | Processing requirement |
| --- | --- | --- |
| **Video** | Best matching video and audio streams, using the source container where practical | FFmpeg is required because separate streams may need to be joined |
| **Audio** | Best source audio stream without forcing a named conversion | No conversion is requested; enabling metadata writing still requires FFmpeg |
| **MP4** | Video converted or recoded to MP4 | FFmpeg is required |
| **MP3** | Best source audio converted to MP3 | FFmpeg is required |
| **M4A, AAC, OPUS, OGG, WAV, FLAC, and other audio choices** | Best source audio converted to the selected audio format | FFmpeg is required |
| **WEBM, MKV, MOV, AVI, or FLV** | Best matching video and audio converted to the selected container | FFmpeg is required |

Additional formats can appear after URL analysis when the source exposes a supported container. A format shown for one URL is not a guarantee that the same choice exists for another.

## Video quality

The quality menu expresses a maximum video height. For example, **1080p** selects the best available result at or below 1080 pixels high. It does not enlarge lower-resolution media and it does not guarantee an exact resolution that the source does not provide.

**Best quality** removes the height limit. It can produce a larger file and may require MediaCrate to download separate video and audio streams before joining them.

For audio-only outputs, MediaCrate always selects the best available audio stream and ignores the video quality field.

## FFmpeg

FFmpeg and FFprobe perform media operations that yt-dlp cannot complete by copying one source stream alone. They are used to:

- join separate video and audio streams;
- extract or convert audio;
- convert video containers;
- write available metadata into supported outputs.

MediaCrate checks for a usable FFmpeg and FFprobe pair. If they are unavailable, open **Settings > Dependencies** and select **Install FFmpeg**. The managed runtime is downloaded from MediaCrate's dependency source, verified against the bundled SHA-256 manifest, and stored in MediaCrate's local application data.

## Node.js

Some current yt-dlp extractors rely on a JavaScript runtime to interpret source pages. MediaCrate can use a supported Node.js runtime for these extractors. Node.js does not perform the media conversion and is not a replacement for FFmpeg.

If the console reports a JavaScript runtime or Node.js problem, open **Settings > Dependencies** and select **Install Node.js**. MediaCrate verifies the managed archive before activating the runtime.

## File names and containers

Changing a file extension in a naming template does not convert the media. Use the format selector for conversion and leave `%(ext)s` in a custom template so yt-dlp and FFmpeg can assign the correct final extension.

The default template records the selected quality and source identifier alongside the title. Other presets can use the title, uploader, or identifier, and a custom yt-dlp output template can create relative subfolders. Absolute paths and parent-directory traversal are rejected; the selected download location remains the output root.

