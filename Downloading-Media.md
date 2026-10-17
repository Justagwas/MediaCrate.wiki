# Downloading media

Single-URL mode is the direct workflow for one media address. MediaCrate analyzes the URL, presents the choices that apply to it, and keeps the transfer and any subsequent processing in one progress view.

## Standard workflow

1. Keep **Single-URL** selected under **Input mode**.
2. Paste a public media URL into the input field.
3. Review the title, source, duration, thumbnail, and estimated size when a preview is available.
4. Choose an output format and, for video, a quality limit.
5. Select **Download**.
6. Follow the percentage, transfer speed, estimated time remaining, and console messages.

Downloaded files are saved to the folder shown under **Settings > Downloads > Location**. The default is:

```text
%USERPROFILE%\Downloads\MediaCrate
```

## Preview and direct fallback

With **Load metadata previews** enabled, MediaCrate analyzes the URL before downloading. This populates source-specific format and quality choices and provides a more useful size estimate.

A website can refuse or delay metadata even when the media itself remains accessible. If **Fallback to direct download if preview fails** is enabled, MediaCrate can proceed using the selected general format instead of treating the missing preview as a final failure. The console identifies when this fallback is used.

Disabling metadata previews skips the preliminary analysis. This reduces preview work, but the title, thumbnail, source details, and source-specific choices are unavailable before the transfer begins.

## Format and quality selection

**Video** chooses the best available video and audio streams within the selected resolution limit. **Best quality** applies no height limit. A named resolution such as **1080p** is an upper bound, so the actual result may be lower when the source does not provide that resolution.

Audio outputs use the best available audio stream. Video resolution does not apply to audio-only choices. See [Formats, quality, and dependencies](Formats-Quality-and-Dependencies) for the difference between preserving source audio and converting it to a named format.

## Pause, resume, and stop

**Pause** suspends the active download and **Resume** continues it. **Stop** cancels the active operation. A temporary `.part` file can remain while a transfer is paused or after an interrupted download; it is not the completed media file.

The progress display separates transfer progress from final processing. A download may therefore continue briefly after the network transfer while FFmpeg joins streams, converts the container, or writes metadata.

## Existing files

The selected conflict policy determines what happens when the intended output name already exists:

- **Skip existing file** preserves the existing file and reports the new operation as skipped.
- **Rename with number** tries a numbered output name.
- **Overwrite existing file** replaces the existing path.

For predictable results, use the default naming template, which includes the media title, selected quality, and source identifier.

