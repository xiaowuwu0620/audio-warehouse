---
name: audio-warehouse
description: This skill should be used when the user provides a classical music piece title and requests public domain audio download links from Wikimedia Commons. It is triggered by queries such as "find public domain audio for [composer] [piece]", "download [classical work] from Commons", or any request to locate PD recordings of classical music on Wikimedia Commons. The skill handles search, metadata extraction, direct download link generation, and file naming recommendations. Chinese name: 音源仓库.
agent_created: true
---

# Classical Music Source Hunter

## Overview

Enable retrieval of public domain classical music audio files from Wikimedia Commons, with direct MP3/OGG download links, performance details, and local file naming suggestions.

## Workflow Decision Tree

```
User provides classical music title
    |
    v
Search Wikimedia Commons Special:MediaSearch for audio files
    |
    v
Evaluate results: Fricsay version available?
    |-- YES --> Prioritize Fricsay recordings
    |-- NO  --> Select best available PD recording
    |
    v
Read file detail page for metadata
    |
    v
Extract: performer, conductor, ensemble, duration, license, year
    |
    v
Generate direct download links (MP3 preferred, OGG fallback)
    |
    v
Output formatted report with links, details, and naming suggestions
```

## Step 1: Search Wikimedia Commons

1. Formulate search queries combining composer name + piece title + "audio"
2. Use `WebFetch` on `https://commons.wikimedia.org/w/index.php?search=QUERY&title=Special:MediaSearch&type=audio`
3. Try multiple query variants if initial search yields no results:
   - "Mozart Serenade K.525 audio"
   - "Mozart Eine kleine Nachtmusik audio"
   - "Mozart Minuet audio"
   - Include "Fricsay" if user previously indicated preference

## Step 2: Evaluate and Select Recordings

1. List all matching audio files with format, duration, and file page links
2. Check for Fricsay recordings first if user has prior preference
3. Prioritize files with:
   - Public domain license (PD-US, PD-old, PD-EU-audio)
   - Complete metadata (performer, conductor, ensemble)
   - MP3 transcode available
   - Reasonable audio quality (bitrate >= 100 kbps)
4. Note that Fricsay DG recordings on Commons are typically PD-EU-audio (EU phonographic rights expired)

## Step 3: Extract Metadata from File Page

For each selected file, use `WebFetch` on the Commons file page to extract:

| Field | Source on page |
|-------|---------------|
| Duration | Header near audio player |
| Composer | Summary/Description section |
| Performer/Conductor | Summary/Description or Metadata |
| Ensemble/Orchestra | Summary/Description |
| Recording Year | Metadata "Date and time of digitizing" or Description |
| Source Label | Summary Source field (e.g., Deutsche Grammophon) |
| License | Licensing section (PD-US, PD-EU-audio, etc.) |
| OGG bitrate | File info line |
| MP3 transcode | Transcode status table |

## Step 4: Generate Direct Download Links

### OGG Original Link
```
https://upload.wikimedia.org/wikipedia/commons/HASH_PATH/FILENAME.ogg
```

### MP3 Transcode Link
```
https://upload.wikimedia.org/wikipedia/commons/transcoded/HASH_PATH/FILENAME.ogg/FILENAME.ogg.mp3
```

To determine `HASH_PATH`:
1. Take the original filename with underscores (spaces replaced by `_`)
2. Compute MD5 hash of the filename string
3. Use first character / first two characters as path: `{md5[0]}/{md5[0:2]}`

Load `references/mediawiki-file-paths.md` for the exact hashing algorithm when needed.

**Important:** The MP3 transcode URL follows this exact pattern:
- Base: `https://upload.wikimedia.org/wikipedia/commons/transcoded/`
- Hash path: `{first_char}/{first_two_chars}/`
- Original filename (with underscores): `FILENAME.ogg`
- Suffix: `/FILENAME.ogg.mp3`

Always provide both links:
- **MP3 first** (preferred for compatibility)
- **OGG as fallback** (original quality, guaranteed availability)

## Step 5: Output Format

Present results in this structure:

### Header
- Work title (composer + piece)
- Recording details table (conductor, ensemble, year, label, license)

### Download Links
For each movement/track:
- Direct MP3 link (copy-paste to browser address bar)
- Direct OGG link
- Duration
- File size (if available)

### Local File Naming Suggestions
Provide 2-3 naming schemes:
1. **Compact ID**: `Composer_Piece_Movement_Conductor.ext`
2. **Descriptive**: `Composer_-_Work_-_Movement_(Conductor_Year).ext`
3. **Collection-aligned**: Match format user uses for other recordings in their collection

### Browser Download Instructions
Remind user:
- Paste MP3 link directly into browser address bar and press Enter
- If browser plays instead of downloading, right-click the audio player and select "Save Audio As"
- `upload.wikimedia.org` is generally accessible even where `commons.wikimedia.org` is blocked

### IP Block Note
Include reminder: Wikimedia site blocking in mainland China affects editing, not audio file downloads from `upload.wikimedia.org`.

## Special Cases

### Fricsay Preference
If user previously requested Fricsay recordings:
- Search specifically for "Fricsay [composer] [piece]"
- Note that Fricsay's K.525 (Eine kleine Nachtmusik) exists on commercial platforms but NOT on Commons as PD
- Available Fricsay PD recordings on Commons include: Le Nozze di Figaro, Die Zauberflote, Great Mass in C minor

### Partial Recordings
If only some movements are available:
- List available movements with links
- Note which movements are missing
- Suggest alternative complete recordings if user needs full work

### No Results
If no audio files found:
- Try broader search terms
- Check if the piece may be under a different name or K. number
- Suggest Musopen.org as alternative PD source
- Report clearly: "No public domain audio found on Wikimedia Commons for this piece"
