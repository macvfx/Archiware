# Previews and Metadata in P5: Which App?

Four Mac apps can put previews and metadata on files in an **Archiware P5** archive. They suit different jobs. Downloads and guides are at **[code.matx.ca](https://code.matx.ca)**.

> All four are **beta**. Try a few unimportant files first, and keep your own verified backup.

*Checked 2026-12-26 against CopyTrust 3.1.6, P5 Archive Manager API 4.8.1 (pre-release), P5 Archive Search 2.25 and P5 Preview Monitor 0.4.1.*

## The short answer

| You are… | Use |
|---|---|
| Offloading camera cards | **CopyTrust** |
| Cleaning up storage and archiving finished projects | **P5 Archive Manager (API)** |
| Going through old archives | **P5 Archive Search** |
| Running preview scripts on P5 clients, and fixing the ones that fail | **P5 Preview Monitor** |

## The workflows

### New camera cards: CopyTrust

1. Copy the card to your drives. Every file is verified.
2. CopyTrust sends the verified copy to P5 with its checksums and card details.
3. When the archive is done, it adds a preview to each file. If some fail, **Retry Previews** tries just those again.

### Clean up storage: P5 Archive Manager (API)

1. Drop a project folder to see what is already in P5.
2. Archive what is missing, with **Generate previews and add metadata after archiving** turned on.
3. For files that were already archived, **Fill missing previews + metadata** adds what they lack. Nothing is archived again.
4. Delete the local copies once P5 proves they are archived.

### Old archives: P5 Archive Search

1. Choose a folder in the archive and run **Check Previews & Metadata**.
2. See which files have a missing, broken or black preview, or empty metadata fields.
3. **Fix All** or **Fix Selected** repairs them. If the original is no longer on your storage, the app can restore it from P5 first.
4. **Replace Previews** makes new pictures for files that already have one.

### Preview scripts on P5 clients: P5 Preview Monitor

1. P5 runs the free [vid2mos](https://github.com/macvfx/vid2mos) script on your preview clients.
2. The app shows what is running and which files failed, and why.
3. Retry a file on another machine or with another ffmpeg, then attach the result.
4. You can also attach a JPEG you made yourself.

## Compare

| | CopyTrust | P5 Archive Manager (API) | P5 Archive Search | P5 Preview Monitor |
|---|---|---|---|---|
| **Archives files** | Yes | Yes | No | No |
| **Makes previews with** | Built-in tools and ffmpeg | Built-in tools and ffmpeg | Built-in tools and ffmpeg | The vid2mos script |
| **Video preview** | One frame | One frame | One frame | A grid of 12 frames |
| **Where the frame comes from** | The middle, avoiding black | 10% in, or 30 seconds for long videos, avoiding black | 10% in, or 30 seconds for long videos, avoiding black | Spread across the video |
| **Preview size, long side** | 320, 640 or 1280 | 320, 640 or 1280 | 320, 640 or 1280 | 1280 |
| **Add missing previews to old files** | No | Yes, if the original is on disk | Yes, and can restore it first | Yes |
| **Replace a preview** | No | Only when you review a new archive | Yes | Yes |
| **Fill empty metadata fields** | When it archives | Yes | Yes | Yes |
| **Change filled metadata fields** | No | Only when you review a new archive | No | Yes, field by field |
| **Use your own JPEG** | No | No | No | Yes |

## Good to know

- **Use one app at a time on the same files.** If a P5 plan also runs preview or metadata scripts, they can overwrite what an app sent.
- **Your values are safe.** Existing previews and filled fields are kept unless you choose to replace them. CopyTrust's checksum field is never overwritten.
- **The apps work together.** A preview made by any of them shows in P5 Archive Search.

For all the P5 apps, see [P5 Archive Apps at a Glance](P5-apps-at-a-glance.md).
