# 🎬 YouTube Explorer

Turn any YouTube channel or CSV list of videos into a **beautiful, self-contained HTML dashboard** — with embedded playback, live stats, search, sort, and filters. No server required. Share a single HTML file with anyone.

![License: MIT](https://img.shields.io/badge/License-MIT-red.svg)
![Python 3.7+](https://img.shields.io/badge/Python-3.7%2B-blue.svg)
![YouTube API v3](https://img.shields.io/badge/YouTube-Data%20API%20v3-FF0000?logo=youtube)

---

## What it does

The tools in this repo fetch YouTube video data using the YouTube Data API v3 and bake it into a single shareable `.html` file. Once generated, **the HTML file requires no API key, no server, and no internet connection to browse** (videos still need internet to play).

The output page includes:
- Video cards with thumbnails, title, views, likes, comments, duration, and publish date
- Embedded player (inline or fallback to YouTube tab depending on hosting)
- Search bar, sort options, and duration filter
- Dropdown filters for any extra columns in your CSV (e.g. category, presenter, tag)
- Grid and list view toggle
- Works perfectly on **GitHub Pages**

---

## Tools included

| File | Description |
|---|---|
| `fetch_channel.py` | Fetches an entire YouTube channel by URL, ID, or @handle and generates an HTML explorer |
| `csv_to_html.py` | Converts a CSV of YouTube URLs (+ any metadata columns) into an HTML explorer |
| `youtube_explorer_colab.ipynb` | Google Colab notebook version of `csv_to_html.py` — no local Python needed |

---

## Requirements

```bash
pip install requests
```

Python 3.7 or higher. No other dependencies.

You will also need a **free YouTube Data API v3 key** — see [Getting an API key](#getting-an-api-key) below.

---

## Quick start

### From a YouTube channel

```bash
python fetch_channel.py --channel @mkbhd --key YOUR_API_KEY
```

This creates `mkbhd_explorer.html` in the current directory.

```bash
# Other input formats
python fetch_channel.py --channel https://www.youtube.com/channel/UCBcRF18a7Qf58cCRy5xuWwQ --key YOUR_KEY
python fetch_channel.py --channel UCBcRF18a7Qf58cCRy5xuWwQ --key YOUR_KEY

# Limit to 100 most recent videos (saves API quota)
python fetch_channel.py --channel @veritasium --key YOUR_KEY --limit 100

# Custom output filename
python fetch_channel.py --channel @mkbhd --key YOUR_KEY --output mkbhd.html
```

### From a CSV file

```bash
python csv_to_html.py --csv videos.csv --key YOUR_API_KEY
```

```bash
# Without an API key — thumbnails still load, stats unavailable
python csv_to_html.py --csv videos.csv

# Custom page title
python csv_to_html.py --csv videos.csv --key YOUR_KEY --title "Conference Talks 2024"

# If your column names are non-standard
python csv_to_html.py --csv videos.csv --key YOUR_KEY --url-col link --title-col name

# Custom output filename
python csv_to_html.py --csv videos.csv --key YOUR_KEY --output talks.html
```

### Using Google Colab (no local Python needed)

1. Open [colab.research.google.com](https://colab.research.google.com)
2. Go to **File → Upload notebook** and select `youtube_explorer_colab.ipynb`
3. Run the cells in order — the notebook will prompt you for settings, let you upload your CSV, and automatically download the finished HTML

---

## CSV format

The script auto-detects your column layout. Any of these work:

```
url
https://youtu.be/abc123
https://www.youtube.com/watch?v=xyz789
```

```
url,title
https://youtu.be/abc123,My First Video
```

```
link,Title,Category,Presenter,Year
https://youtu.be/abc123,Keynote Talk,Science,Jane Smith,2024
https://youtu.be/def456,Panel Discussion,Tech,John Doe,2024
```

**Column detection rules:**
- Any column whose name contains `url`, `link`, `video`, `youtube`, or `href` is used as the URL column
- Any column whose name contains `title` or `name` is used as the title column
- All other columns appear as **tag badges** on each card, and columns with 2–30 distinct values get a **dropdown filter** automatically

You can override detection with `--url-col` and `--title-col` if needed.

---

## Getting an API key

The YouTube Data API v3 is free. You get **10,000 units per day** at no cost — enough for dozens of channel fetches.

1. Go to the [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project (or select an existing one)
3. Navigate to **APIs & Services → Library**
4. Search for **YouTube Data API v3** and click **Enable**
5. Go to **APIs & Services → Credentials → Create Credentials → API Key**
6. Copy the key and use it with `--key YOUR_KEY`

> No billing setup is required for the free quota tier.

---

## Hosting on GitHub Pages

The generated HTML is a single file with all data embedded. It works best served from a real HTTPS domain — GitHub Pages is the easiest free option.

1. Create a **public** GitHub repository
2. Upload your generated HTML file, renamed to `index.html`
3. Go to **Settings → Pages → Deploy from branch → main / root**
4. Your page will be live at `https://yourusername.github.io/your-repo-name/`

For multiple channel files in one repo, keep their original filenames (e.g. `mkbhd_explorer.html`) and use a simple `index.html` as a link page. Each file gets its own URL:

```
https://yourusername.github.io/youtube-explorer/mkbhd_explorer.html
https://yourusername.github.io/youtube-explorer/veritasium_explorer.html
```

### Where the embedded player works

| Context | Stats & cards | Embedded player |
|---|---|---|
| GitHub Pages (`yourname.github.io`) | ✅ | ✅ |
| Any web server / localhost | ✅ | ✅ |
| Opened as a local file (`file://`) | ✅ | ⚠️ Fallback link shown |
| github.com file viewer | ✅ | ⚠️ Fallback link shown |

The fallback is a styled screen with a direct "Watch on YouTube" button — it never looks broken.

---

## Command reference

### `fetch_channel.py`

| Argument | Short | Description |
|---|---|---|
| `--channel` | `-c` | Channel URL, ID, or @handle **(required)** |
| `--key` | `-k` | YouTube Data API v3 key **(required)** |
| `--output` | `-o` | Output HTML filename (default: `<channel>_explorer.html`) |
| `--limit` | `-l` | Max number of videos to fetch (default: all) |

### `csv_to_html.py`

| Argument | Short | Description |
|---|---|---|
| `--csv` | `-c` | Path to your CSV file **(required)** |
| `--key` | `-k` | YouTube Data API v3 key (optional — stats unavailable without it) |
| `--title` | `-t` | Page title (default: derived from CSV filename) |
| `--output` | `-o` | Output HTML filename |
| `--url-col` | | Name of the URL column if auto-detection fails |
| `--title-col` | | Name of the title column if auto-detection fails |
| `--limit` | `-l` | Max number of videos to process |

---

## API quota usage

The YouTube Data API v3 uses a unit-based quota system (10,000 free units/day).

| Operation | Units used |
|---|---|
| Fetch channel details | ~3 units |
| Fetch playlist page (50 video IDs) | ~3 units |
| Fetch video details (50 videos) | ~5 units |
| **Typical 500-video channel** | **~60 units** |
| **Typical 100-row CSV** | **~15 units** |

You can comfortably process several channels or large CSVs per day within the free tier.

---

## FAQ

**Do viewers need an API key?**
No. The API key is only needed when *generating* the HTML file. Once generated, the file is entirely self-contained.

**Can I share the HTML file by email or on a shared drive?**
Yes — it's a single file. The only limitation is that the embedded video player requires a proper HTTPS host (like GitHub Pages). On a local file or shared drive, a "Watch on YouTube" fallback button is shown instead.

**Can I re-run the script to refresh stats?**
Yes — just run the script again with the same arguments. Upload the new file to GitHub to redeploy.

**What if a video is private or deleted?**
The API simply won't return details for it. The script will fall back to whatever title is in your CSV (if using `csv_to_html.py`) and use the standard YouTube thumbnail CDN URL.

**Why is my channel's video count lower than expected?**
YouTube's API caps playlist fetches at ~5,000 videos per request cycle. Very large channels may need the `--limit` flag for practical processing.

---

## License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

You are free to use, modify, and distribute this software for any purpose, including commercially, as long as the original copyright notice is included.

---

## Acknowledgements

- [YouTube Data API v3](https://developers.google.com/youtube/v3) — Google
- [DM Serif Display, DM Mono, Instrument Sans](https://fonts.google.com/) — Google Fonts
