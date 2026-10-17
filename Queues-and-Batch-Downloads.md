# Queues and batch downloads

Multi-URL mode applies the same download engine to a managed set of URLs. Every row retains its own URL, analysis state, format, quality, progress, speed, estimated time remaining, and final result.

## Build a queue

Select **Multi-URL** under **Input mode**, then add URLs in any of these ways:

- Enter one URL in the queue field.
- Use **Paste** for the first URL currently available on the clipboard.
- Use **Bulk paste** for text containing one URL per line.
- Use **Import** for a `.txt` or `.csv` list. Imported files may be up to 2 MB and are read as text, with one nonempty line treated as one URL.

**Export** writes the current raw URL list to a UTF-8 text file. It does not export downloaded media or per-row status.

## Analysis and duplicate handling

Valid rows enter analysis when metadata previews are enabled. A ready row can then expose source-specific formats, qualities, title information, and an estimated size. Invalid addresses remain visible so they can be identified and removed.

MediaCrate normalizes URLs before comparing them. Repeated rows may remain visible, but **Download all** does not enqueue the same normalized URL, format, and quality signature more than once in the same operation. The same URL can still represent a distinct request when its output choice differs.

## Starting downloads

Use the action on an individual row to start only that item, or select **Download all** to enqueue every ready, nonduplicate request. **Automatically start analyzed batch rows** can send each row to the active download queue as soon as its analysis completes.

Batch concurrency controls how many downloads may run together, from 1 to 16. Higher values can improve throughput when the source and network permit it, but they also increase bandwidth, processor use, disk activity, and the chance of website rate limits. Reducing concurrency is the first adjustment to make when several rows fail with temporary network or rate-limit errors.

## Row and queue controls

Each row can be paused, resumed, retried, stopped, or removed according to its current state. The search field filters by URL or title, while the status filter can show all, ready, active, paused, completed, or failed rows.

The aggregate status line summarizes downloaded, active, queued, valid, invalid, duplicate, and pending entries. A row's error message and the console provide the more specific cause when an item fails.

## Persistence between sessions

MediaCrate saves the queue locally and asks whether to restore it on the next launch. Choosing **No** discards the saved queue, not completed media. Restoring the rows does not restore a running transfer.

Some restored links may be analyzed again. If **Automatically start analyzed batch rows** is enabled, they can start downloading when they become ready. The option is off by default. Turn it off before closing MediaCrate if you want to review restored rows first.

