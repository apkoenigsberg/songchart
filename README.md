# songchart
Charting the themes that connect music.

A tool for mapping lyrical themes across an artist's catalog — identifying topics, which songs contain them, and whether each song treats that theme positively or negatively.

The initial subject is **Carly Rae Jepsen**.

---

## The Plan

### Phase 1 — Data Collection ✅
Scrape song metadata and lyrics for every song in the artist's catalog.

- Source: [Genius API](https://genius.com/developers) via the `lyricsgenius` Python library
- Approach: fetch all artist albums first, then deduplicate tracks and pull lyrics by song ID
- Output: `songs.json` — a local file (gitignored) with title, album, release year, URL, and lyrics for each song

### Phase 2 — Theme Analysis 🔜
Send each song's lyrics to the Claude API for structured analysis.

For each song, extract:
- **Themes/topics** present (e.g. friendship, longing, desire, heartbreak, self-worth, fantasy)
- **Sentiment per theme** — does the song treat this theme positively, negatively, or ambivalently?
- **Brief rationale** — a short explanation without reproducing lyrics

Output: `analysis.json` — one record per song with its theme/sentiment breakdown.

### Phase 3 — Visualization 🔜
Build an interactive HTML dashboard to explore the theme map.

- Topic map with songs grouped by theme
- Positive / negative / ambivalent sentiment indicators
- Filter by topic, sentiment, album, or song
- Click a topic to see every song that touches it and how

---

## Progress

### Phase 1 — Complete
- **197 unique songs** collected across 42 albums (from *Disco Sweat* (2010) through *CRJ7\** (2026))
- **183 songs have lyrics** — 14 are missing (4 from the unreleased/new *CRJ7\** album not yet on Genius; the rest are remix or instrumental versions with no lyrics pages)
- Scraper supports `--resume` to pick up where it left off if interrupted

---

## Setup

```bash
pip install lyricsgenius python-dotenv
```

Create a `.env` file with your Genius API token:

```
GENIUS_TOKEN=your_token_here
```

Get a free token at [genius.com/api-clients](https://genius.com/api-clients).

## Usage

```bash
python scraper.py            # full scrape
python scraper.py --limit 5  # test with first 5 songs
python scraper.py --resume   # skip already-scraped songs
```
