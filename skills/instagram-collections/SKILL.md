---
name: instagram-collections
description: "Extract metadata from Instagram links and store in collections database. Use when user sends instagram.com/p/ or instagram.com/reel/ URLs."
metadata:
  {
    "openclaw":
      {
        "emoji": "📸",
        "requires": { "bins": ["curl", "ffmpeg"], "pip": ["instaloader"] }
      }
  }
---

# Instagram Collections Skill

Extract structured metadata from Instagram links and store in a SQLite collections database.

## Trigger

User message contains:
- `instagram.com/p/` (posts)
- `instagram.com/reel/` (reels)

## Prerequisites

```bash
pip install instaloader
# One-time login (session persists automatically):
instaloader --login YOUR_USERNAME
# Session saved to ~/.config/instaloader/session-YOUR_USERNAME
```

## Video/Audio Download

### Recommended: instaloader (session-persistent, rate-limit aware)

```bash
# Download reel video (includes audio)
instaloader --login YOUR_USERNAME --dirname-pattern /tmp --filename-pattern reel_video -- -SHORTCODE

# The video file will be at /tmp/reel_video.mp4
```

**Why instaloader over yt-dlp:**
- Built-in session persistence (~/.config/instaloader/session-*)
- Automatic rate-limit detection and exponential backoff
- Instagram-specific: understands API changes faster
- No cookie export needed — login once, reuse forever

**Fallback: yt-dlp with cookies file**

If instaloader fails, use yt-dlp with an exported cookies file:
```bash
# Export cookies from your browser (use a browser extension like "Get cookies.txt")
# Save to ~/.config/yt-dlp/instagram-cookies.txt

yt-dlp --cookies ~/.config/yt-dlp/instagram-cookies.txt \
  -o "/tmp/reel_video.%(ext)s" "https://www.instagram.com/reel/SHORTCODE/"
```

### Extract audio only

```bash
# With instaloader (download video, then extract audio)
ffmpeg -i /tmp/reel_video.mp4 -vn -acodec libmp3lame /tmp/reel_audio.mp3 -y

# With yt-dlp
yt-dlp --cookies ~/.config/yt-dlp/instagram-cookies.txt \
  -x --audio-format mp3 -o "/tmp/reel_audio.%(ext)s" "<URL>"
```

## Extraction Pipeline

Use a layered approach — each layer adds more info. Stop when you have enough to classify and save.

### Layer 1: OG Tags (always try first)

```bash
curl -sL -H "User-Agent: Mozilla/5.0 (compatible; Googlebot/2.1)" "<URL>" \
  | grep -oP 'property="og:[^"]*"\s+content="[^"]*"'
```

Extracts: `og:title`, `og:description`, `og:image`, `og:url` (which contains the handle).

If title/description are present and sufficient → classify and save.

### Layer 2: Thumbnail Vision Analysis

If OG tags lack title/description (common), download the thumbnail and analyze with vision:

```bash
OG_IMAGE=$(curl -sL -H "User-Agent: Mozilla/5.0 (compatible; Googlebot/2.1)" "<URL>" \
  | grep -oP 'property="og:image"\s+content="[^"]*"' | head -1 \
  | sed 's/.*content="//;s/"$//' | sed 's/&amp;/\&/g')
```

Then use a vision model to read text overlays, identify food/places/products.

**Prompt:** "What is this? Describe the food, restaurant name, location, any text visible. Be very specific about all text on screen."

This catches ~80% of reels that have text overlays (titles, location tags, dish names).

### Layer 3: Video Frame Extraction (PREFERRED for multi-item reels)

When the reel contains multiple places/items (food guides, travel lists, listicles), extract frames and read text overlays with vision. **This is far more reliable than audio transcription** — most reels have text overlays for every item.

```bash
# Download video using instaloader (see above)

# Extract 1 frame per second
mkdir -p /tmp/reel_frames
ffmpeg -i /tmp/reel_video.mp4 -vf "fps=1" /tmp/reel_frames/frame_%03d.jpg -y
```

Then batch-analyze frames with a vision model:
- Send every other frame (or all if <15 frames) in one call
- Prompt: "For EACH frame, read ALL text visible — especially restaurant names, dish names, location names. List every place and food item."

**Why this beats audio:**
- Most reels have text overlays for every featured item — vision reads them perfectly
- Audio is often music-heavy with minimal speech
- Frame extraction is fast (~2s) vs audio transcription (much slower)

### Layer 4: Audio Transcription (when frames lack text overlays)

If frame analysis doesn't reveal enough (no text overlays, content is primarily spoken):

**Option A — Deepgram API (PREFERRED):**

```bash
# Extract audio from downloaded video
ffmpeg -i /tmp/reel_video.mp4 -vn -acodec libmp3lame /tmp/reel_audio.mp3 -y

# Transcribe via Deepgram Nova-3
curl -s -X POST "https://api.deepgram.com/v1/listen?detect_language=true&punctuate=true&smart_format=true&model=nova-3" \
  -H "Authorization: Token $DEEPGRAM_API_KEY" \
  -H "Content-Type: audio/mpeg" \
  --data-binary @/tmp/reel_audio.mp3
```

Fast (seconds), multilingual (Hindi, Punjabi, etc.), cloud-based. Check `results.channels[0].alternatives[0].transcript`.

**Option B — Whisper (offline fallback only):**

```bash
whisper /tmp/reel_audio.mp3 --model tiny --output_format txt --output_dir /tmp --language en
```

⚠️ CPU-only installs: slow, unreliable for non-English. Use Deepgram first.

### Layer 5: User Description (fallback)

If all automated extraction fails, ask concisely:
> "Can't extract the content from this reel — what's in it? (e.g., 'restaurant in Rome' or 'pasta recipe')"

## Classification

**Type classification from extracted content:**
- `place`: restaurant, cafe, museum, hotel, bar, venue, city names
- `recipe`: recipe, cooking, dish, food, ingredient lists
- `book`: book, author name, "by [author]", ISBN
- `product`: product, brand, review, gear, buying
- `article`: article, blog, post, travel guide, vlog, how-to
- `event`: event, concert, festival, date mentions

**For multi-place reels (food guides, travel lists):**
- Create one collection entry per place mentioned
- Link them via shared tags (e.g., `amritsar-food-guide`)
- Use the reel URL for all entries (same source)

## Enrichment

For `place` type, use Google Places or similar to get structured data:
```bash
# Example with goplaces (if available)
goplaces search "[place name] [city]" --json
```

Extract: `place_id`, `address`, `rating`, `user_rating_count`, `types`.

## Storage

Store in a SQLite `collections` table:

```sql
CREATE TABLE IF NOT EXISTS collections (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  url TEXT UNIQUE NOT NULL,
  type TEXT NOT NULL,
  title TEXT,
  description TEXT,
  metadata JSON,
  tags TEXT,
  country TEXT,
  city TEXT,
  source TEXT DEFAULT 'instagram',
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO collections (url, type, title, description, metadata, tags, country, city, source)
VALUES (?, ?, ?, ?, json(?), ?, ?, ?, 'instagram')
ON CONFLICT(url) DO UPDATE SET updated_at=CURRENT_TIMESTAMP;
```

### Metadata JSON by Type

**Place:**
```json
{"google_place_id":"ChIJ...","category":"restaurant","cuisine":"italian","address":"...","neighborhood":"...","visited":false,"rating":4.5,"instagram_handle":"@name"}
```

**Recipe:**
```json
{"cuisine":"italian","dish_type":"pasta","dish_name":"carbonara","instagram_handle":"@chef"}
```

**Book:**
```json
{"author":"...","title":"...","genre":"...","status":"to_read"}
```

**Product:**
```json
{"brand":"...","product_name":"...","category":"...","purchase_status":"wishlist"}
```

**Article/Guide:**
```json
{"content_type":"food_guide","city":"...","instagram_handle":"@name","read_status":"to_watch"}
```

## Tag Generation

Combine: type + category + cuisine + city + country + extracted hashtags.
Format: comma-separated, lowercase. Example: `restaurant,italian,berlin,pasta`

## Response Format

After saving, confirm with:
```
📸 Saved! **[Title]**
📍 [Address/Location]
⭐ [Rating] ([review count] reviews)  — if place
🏷️ [tags]
```
