[Facebook Post Downloader](https://apify.com/codenest/facebook-post-downloader?fpr=data)

# Facebook Post Downloader - Ultimate Social Media Content Saver

**Effortlessly download any Facebook content with our enterprise-grade powerful Facebook Post Downloader! This Apify actor enables you to batch download Facebook posts including videos, photos, and reels while preserving high quality, comprehensive metadata and direct CDN access.**

---

## 📋 Overview

Need to archive Facebook content or repurpose posts? This Facebook Post Downloader delivers:

- **Universal Download**: Videos, photos, reels, and text posts
- **Dual Format Access**: Separate video/audio tracks or merged files
- **Apify Storage**: Encrypted download URLs
- **Full Metadata**: Titles, authors, upload dates, engagement metrics
- **Proxy-ready**: Bypass geo/IP restrictions

Perfect for marketers 📈, content agencies 🎬, social media managers 📊, and app developers 📱!

## ⚡ Core Capabilities/Key Features

### 📥 Media Options

- **Universal Support**: Download videos, photos, reels, and mixed-content posts
- **Dual Formats**: Video-only MP4 + separate M4A audio tracks
- **Merged Output**: Combined audio+video files for seamless playback
- **Photo Download**: High-resolution image extraction
- **Bulk Mode**: Process 100+ URLs per run with this Facebook Post Downloader

### 📊 Metadata Mastery

- **Creator Profiles**: Author names/handles with profile URLs
- **Upload Dates**: YYYY-MM-DD timestamps with Unix time
- **Engagement Data**: View counts, like counts, comment counts
- **Post Type Detection**: Automatic identification (video/photo/reel/text)
- **Duration**: Precise video length in seconds

### 🛡️ Advanced Tech

- **Proxy Groups**: Residential IP rotation for reliable access
- **Resolution Fallback**: Auto-select best available quality
- **Multiple Variants**: Access all available quality tiers
- **CDN Direct Links**: Fast, reliable downloads

---

## ⚙️ Input Configuration

Just enter the Facebook post URLs in the Input Section then click the "start" button and wait for the results. The Facebook Post Downloader accepts various URL formats including share links, watch URLs, and post permalinks.

```
{
  "urls": [
    {
      "url": "https://www.facebook.com/share/v/1C1samDpkm/"
    },
    {
      "url": "https://www.facebook.com/share/p/172e7qj22s/"
    },
    {
      "url": "https://www.facebook.com/share/v/1Gkf8TA6hh/"
    }
  ]
}
```

### 📝 Input Specifications

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `urls` | Array | Yes | Array of Facebook post URLs to process |
| `url` | String | Yes | Valid Facebook post URL (share/ format, watch URLs, post permalinks) |

---

## 📤 Output Structure

You will see output like this from the Facebook Post Downloader,

```
[
  {
    "input_url": "https://www.facebook.com/share/v/1C1samDpkm/",
    "post_type": "video",
    "title": "৮০% পর্যন্ত ছাড়!",
    "description": "Kids Toys -এ মেগা ডিসকাউন্ট ৮০% পর্যন্ত ছাড়!",
    "uploader": "Othoba.com",
    "uploader_id": "100064769374077",
    "uploader_url": "https://www.facebook.com/100064769374077",
    "upload_date": "20260131",
    "timestamp": 1769849683,
    "duration": 16,
    "view_count": 227569,
    "thumbnail_url": "https://scontent.../thumbnail.jpg",
    "reel_download_url": "https://video.../video.mp4",
    "audio_download_url": "https://video.../audio.m4a",
    "video_with_audio_variants": [
      {
        "url": "https://video.../sd.mp4",
        "format_id": "sd",
        "ext": "mp4"
      },
      {
        "url": "https://video.../hd.mp4",
        "format_id": "hd",
        "ext": "mp4"
      }
    ]
  }
]
```

### 📚 Output Field Documentation

**📋 Metadata Section**

| Field | Description |
| --- | --- |
| `input_url` | Original Facebook URL provided |
| `post_type` | Content type (video/photo/reel/text) |
| `title` | Post title or caption |
| `description` | Full post description/content |
| `uploader` | Content creator's Facebook name |
| `uploader_id` | Creator's numeric Facebook ID |
| `uploader_url` | Direct link to creator's profile |
| `upload_date` | Publication date in YYYYMMDD format |
| `timestamp` | Unix timestamp of upload |
| `duration` | Video length in seconds (decimal precision) |
| `view_count` | Total video views |
| `like_count` | Number of likes (for photos) |
| `comment_count` | Number of comments (for photos) |

**🎬 Media Assets**

| Field | Description |
| --- | --- |
| `thumbnail_url` | High-quality preview image |
| `reel_download_url` | Primary video download URL |
| `audio_download_url` | Separate audio stream URL |
| `photo_download_url` | High-resolution photo download |
| `video_with_audio_variants` | Merged video+audio options |
| `video_variants` | Video-only quality options |
| `audio_variants` | Audio-only stream options |
| `thumbnails` | Multiple thumbnail variations |

**📊 Quality Options**

| Field | Description |
| --- | --- |
| `format_id` | Unique identifier for each quality |
| `ext` | File extension (mp4, m4a, jpg) |
| `resolution` | Video dimensions (e.g., "720x720") |
| `height` | Vertical resolution in pixels |
| `width` | Horizontal resolution in pixels |
| `vcodec` | Video codec specification |
| `acodec` | Audio codec specification |
| `tbr` | Bitrate in kbps |
| `format_note` | Format description (DASH video/audio) |

---

## 📊 Quality Tiers Available

The Facebook Post Downloader automatically detects and provides multiple quality options:

1. **🎯 High Definition** - Up to 1080p with advanced codec support
2. **📱 Standard Definition** - 720p optimized for most devices
3. **📟 Mobile Optimized** - Lower resolutions for bandwidth conservation
4. **🎵 Audio Only** - Separate M4A tracks for music/sound extraction
5. **🖼️ High-Res Photos** - Original quality image downloads

Each quality tier includes technical specifications for professional editing workflows.

---

## 🔧 Technical Features

### 🎚️ Advanced Format Support

- DASH video streaming format extraction
- Multiple codec support (AVC/H.264)
- Separate audio/video stream access
- Container format detection
- Facebook-specific URL handling

### 📊 Metadata Extraction

- Precise duration timing (millisecond accuracy)
- Upload timestamp preservation
- Creator attribution with profile links
- Engagement metrics (views, likes, comments)
- Post type classification
- Multiple quality variant detection

### 🛡️ Reliability Features

- Direct CDN access for maximum reliability
- Multiple quality fallback options
- Comprehensive error handling
- URL validation and normalization
- Support for share links, watch URLs, and permalinks
- Batch processing capability

---

## 🎯 Use Cases

- **📱 App Developers** – Build Facebook-powered apps with our Facebook Post Downloader
- **📊 Social Managers** – Archive client content and engagement metrics
- **🎵 Music Analysts** – Track audio trends and viral content
- **✂️ Editors** – Remix raw video/audio tracks for content creation
- **🔬 Researchers** – Study virality patterns and content performance
- **📈 Marketers** – Analyze competitor content and ad campaigns
- **🏢 Media Agencies** – Repurpose Facebook content across platforms
- **📚 Archivists** – Preserve important cultural and news content

---

## ✅ Why Choose Our Facebook Post Downloader?

- **🌟 Reliable Performance**: Stable and efficient downloading process
- **🔄 Universal Compatibility**: Works with all Facebook post types
- **🎯 User-Friendly**: Simple interface for both beginners and advanced users
- **🔄 Regular Updates**: Maintained to ensure compatibility with Facebook changes
- **📊 Comprehensive Data**: Get all the metadata you need in one place
- **🚀 Fast Processing**: Optimized for speed and efficiency
- **🔒 Secure**: Encrypted download links via Apify storage
- **💪 Scalable**: Batch process hundreds of URLs

---

## ⚠️ Limitations

- Only works with public Facebook posts and pages.
- The Facebook Post Downloader may hit rate limits depending on Facebook's restrictions.
- Private/restricted content cannot be accessed.
- Some geographic restrictions may apply based on content availability.

---

## 🔗 Related Actors (Full Social Media Scraping Suite)

Explore our complete scraping suite for enhanced social media content extraction:

### 🎵 Facebook Scrapers:

- [Facebook Video Downloader](https://apify.com/codenest/facebook-video-downloader)
- [Facebook Reels Downloader](https://apify.com/codenest/facebook-reels-downloader)
- [Facebook Reels Audio Downloader](https://apify.com/codenest/facebook-reels-audio-downloader)
- [Facebook Thumbnail Downloader](https://apify.com/codenest/facebook-thumbnail-downloader)
- [Facebook Reels Downloader & Video Downloader](https://apify.com/codenest/facebook-reels-downloader-video-downloader)
- [Facebook Story Downloader](https://apify.com/codenest/facebook-story-downloader)

### 📸 Instagram Scrapers:

- [Instagram Reels Downloader](https://apify.com/codenest/instagram-reels-downloader)
- [Instagram Video Downloader](https://apify.com/codenest/instagram-video-downloader)
- [Instagram Scraper (Reels & Video)](https://apify.com/codenest/instagram-scraper-reels-video)
- [Instagram Reels Scraper & Downloader](https://apify.com/codenest/instagram-reels-downloader-scraper)
- [Instagram Post Downloader (Image & Video)](https://apify.com/codenest/instagram-post-downloader-image-video)
- [Instagram Story Downloader](https://apify.com/codenest/instagram-story-downloader)
- [Instagram Story Scraper](https://apify.com/codenest/instagram-story-scraper)
- [Instagram Profile Scraper](https://apify.com/codenest/instagram-profile-scraper)

### 🎥 YouTube Scrapers:

- [YouTube Video Downloader](https://apify.com/codenest/youtube-video-downloader)
- [YouTube Shorts Downloader](https://apify.com/codenest/youtube-shorts-downloader)
- [YouTube Shorts Scraper & Downloader](https://apify.com/codenest/youtube-shorts-scraper-downloader)
- [YouTube Shorts & Video Downloader](https://apify.com/codenest/youtube-shorts-video-downloader)
- [YouTube Thumbnail Scraper & Downloader](https://apify.com/codenest/youtube-thumbnail-scraper-downloader)
- [YouTube  Mp3/Audio Downloader](https://apify.com/codenest/youtube-mp3-audio-downloader)

### 📱 TikTok Scrapers:

- [TikTok Video Scraper & Downloader](https://apify.com/codenest/tiktok-video-scraper-downloader)
- [TikTok Video Downloader](https://apify.com/codenest/tiktok-video-downloader)

### 🐦 Twitter/X.com Specialized Actors:

- [Twitter (X.com) Video Post Scraper](https://apify.com/codenest/twitter-x-com-video-post-scraper)
- [Twitter (X.com) Image Downloader](https://apify.com/codenest/twitter-x-com-image-downloader)
- [Twitter(X.com) Tweets Scraper](https://apify.com/codenest/twitter-x-com-tweets-scraper)
- [Twitter (X.com) mp3/Audio Downloader](https://apify.com/codenest/twitter-x-com-mp3-audio-downloader)

### 📱 Snapchat Scrapers:

- [Snapchat Story Scraper](https://apify.com/codenest/snapchat-story-scraper)
- [Snapchat Spotlight Scraper](https://apify.com/codenest/snapchat-spotlight-scraper)

### Pinterest Scrapers:

- [Pinterest Video & Image Scraper](https://apify.com/codenest/pinterest-video-image-scraper)
- [Pinterest Video Scraper & Downloader](https://apify.com/codenest/pinterest-video-scraper-downloader)
- [Pinterest Image Scraper & Downloader](https://apify.com/codenest/pinterest-image-scraper-downloader)

### Reddit Scrapers:

- [Reddit Video & Image Post Scraper](https://apify.com/codenest/reddit-video-image-post-scraper)

---

## 📧 Need Customization?

Want *higher resolutions, **batch downloads at scale, **custom metadata fields, or **enterprise solutions*?

✉ Email **[codenest2.0@gmail.com](mailto:codenest2.0@gmail.com)** for tailored solutions!

---