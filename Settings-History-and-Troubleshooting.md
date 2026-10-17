# Settings, history, and troubleshooting

MediaCrate saves its settings locally and applies the same download policies to Single-URL and Multi-URL workflows. The sections below focus on controls that materially change the result or the way a request is processed.

## Download behavior

| Setting | Effect |
| --- | --- |
| **Location** | Selects the root folder for completed media |
| **Advanced filename template** | Chooses a safe preset or custom yt-dlp naming template |
| **File conflict behavior** | Skips, numbers, or overwrites an existing output path |
| **Batch concurrency** | Allows 1 to 16 simultaneous batch downloads |
| **Preview workers** | Controls concurrent metadata and thumbnail work, independently of active downloads |
| **Automatically start analyzed batch rows** | Starts rows as analysis makes them ready, including restored rows that need fresh analysis; off by default |
| **Load metadata previews** | Requests title, format, quality, thumbnail, duration, and size information before download |
| **Fallback to direct download if preview fails** | Allows a syntactically valid URL to continue without preview metadata |
| **Prefer accurate file sizes** | Performs additional source inspection when a better estimate is available; the final size can still differ after conversion |
| **Save metadata as .info.json** | Embeds available metadata such as title or artist in supported media files using FFmpeg; does not create a separate JSON file; off by default |
| **Remember selected format and quality** | Restores the most recently selected output choices |
| **Retry failed downloads** | Selects Off, Standard, or Aggressive retry behavior for eligible temporary failures |
| **Speed limit per download** | Applies an individual transfer cap from 10 KB/s through 100 MB/s, or no limit |

UI size can be adjusted from 75% to 200%. The footer also provides theme, always-on-top, tutorial, download-folder, and website controls.

## History

When **Keep download history** is enabled, MediaCrate retains recent outcomes locally. A history entry records the URL, title, state, output path, timestamp, and any final detail. The history controls can open the output file, open its containing folder, or return its URL to the current workflow for another attempt.

Clearing history removes its saved entries. MediaCrate asks for confirmation and may also remove tracked unfinished `.part` files associated with incomplete history items. Completed media is not deleted by clearing history.

## Common failures

| Message or symptom | Meaning and response |
| --- | --- |
| **Unsupported URL** or extractor error | The current yt-dlp build could not interpret the address. Confirm the URL, check the [current extractor list](https://github.com/Justagwas/MediaCrate/blob/main/MediaCrate/supportedsites.md), and update MediaCrate when a newer build is available. |
| Metadata preview fails, but the URL appears valid | Keep direct fallback enabled, or disable metadata previews and retry. Some sources permit the media request while restricting preliminary metadata. |
| Selected format is unavailable | Choose **Video**, **Audio**, **Best quality**, or another format shown by the URL preview. Availability is source-specific. |
| FFmpeg or FFprobe is required | Install FFmpeg from **Settings > Dependencies**, then retry the row. |
| Node.js or JavaScript runtime is required | Install Node.js from **Settings > Dependencies**, then analyze or download the URL again. |
| HTTP 429 or rate-limit failure | Wait before retrying and reduce batch concurrency. Aggressive retries can make a rate limit last longer. |
| Timeout, connection reset, or temporary network failure | Retry after the connection stabilizes. Lower concurrency or set a per-download speed limit if the network is saturated. |
| Sign-in, private, members-only, or cookie error | The source requires an authenticated session that the current public-URL workflow does not provide. Use an accessible public URL. |
| Region restriction | The source has declined the request for the current location. MediaCrate does not bypass regional access controls. |
| Permission denied, disk full, or read-only output | Choose a writable download folder and confirm that the destination has sufficient free space. |
| A `.part` file remains | The transfer was paused, cancelled, interrupted, or did not finish processing. Retry the request before treating the partial file as disposable. |

## Supported sites

MediaCrate inherits extractor support from its bundled yt-dlp version. The list changes as websites and extractors change, so a static count is not a reliable compatibility guarantee. The decisive check is to analyze the exact URL in the current MediaCrate build.

Some entries in the extractor list represent playlists, embeds, feeds, or authenticated services. MediaCrate intentionally requests one media item per URL and does not bypass DRM, account access, or geographic restrictions.

## Local data and network activity

Configuration, queue state, history, dependency binaries, and thumbnail cache data are stored under:

```text
%LOCALAPPDATA%\MediaCrate
```

The standalone app uses the same local data location as the installed app; it does not keep a separate portable profile beside its executable.

MediaCrate connects to the supplied source URLs for analysis and downloading. It can also contact official sources for update checks and user-requested dependency installation. The application does not require a MediaCrate account.

