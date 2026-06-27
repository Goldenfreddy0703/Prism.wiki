# ⚙️ Configuration

This page documents Prism's settings, organized to match the tabs you'll see in the addon's settings menu. To open them, highlight Prism in Kodi and choose **Settings**, or use the **Tools** menu inside the addon.

> Defaults are shown in parentheses where relevant. Some advanced/internal values are hidden by default and are not listed here.

---

## 🧭 General

### All Menus
- **Anime Title Language**: Display language for anime titles in menus. *English* uses the localized title (e.g. *Attack on Titan*); *Romaji* uses the original (e.g. *Shingeki no Kyojin*). (English)
- **Enable Search History**: Remember previous searches. (Off)
- **Hide Specials**: Hide season 0 / special episodes. (On)
- **Hide Unaired Items**: Hide episodes/items that haven't aired yet. (On)
- **Hide Watched Items**: Hide items you've already watched. (Off)
- **Base List Type for Movie Genres**: Which list backs the movie genre menus — *Trending* or *Most Popular*. (Most Popular)
- **Base List Type for TV Genres**: Which list backs the TV genre menus — *Trending* or *Most Popular*. (Most Popular)
- **Hide Next Item in Widgets**: Hide the "next" placeholder item in widgets. (Off)

### Episode Menus
- **Flatten Season Episodes**: Show all episodes in a single flat list instead of grouped by season. (Off)
- **Show Remaining Unwatched Season Episodes in Mixed Lists**: Include remaining unwatched episodes in mixed lists. (Off)
- **General Episode Title Display Style**: Format of episode titles in normal lists (e.g. *Episode Title*, *01x01. Episode Title*, *Show Title: Episode Title*). (Episode Title)
- **Mixed Episode Lists Title Display Style**: Title format used in mixed lists. (Show Title: 01x01. Episode Title)

### Simkl Menus
- **Next Up Sort Style**: Sort *Next Up* by *Release Date* or *Recently Watched*. (Release Date)
- **Collection Sort Style**: Sort your collection by *Date Collected* or *Alphabetically*. (Date Collected)
- **Watchlist Sort Style**: Sort the watchlist by *Recently Added* or *First Added*. (Recently Added)
- **Paginate Simkl Lists**: Split long Simkl lists into pages. (On)
- **Paginate Simkl Collection**: Paginate the Simkl collection. (On)
- **Lists Title Display Style**: Show list titles with or without the creator name. (List Title - Creator)

### Miscellaneous
- **Delay Release Dates By a Day**: Offset release dates by a day (useful for time-zone differences). (Off)
- **Page Item Limit**: Number of items shown per page (10–100). (20)
- **Limit Next Up Episodes**: Cap how many episodes appear in *Next Up*. (On)
- **Disable Notification Sound**: Mute addon notification sounds. (Off)
- **Download Location**: Folder where downloads are saved.

---

## 🎨 Themes

### Colors
- **Icon Pack**: Icon set used across menus — *Colored* or *White*. Applies after returning to the home screen. (Colored)
- **Current Color**: Displays the currently selected text highlight color.
- **Select Text Highlight Color…**: Open the color picker to set the highlight color.

### Themes
- **Enable Automatic Theme Updates**: Auto-update installed themes. (On)
- **Active Theme**: The currently active theme. (Prism Default)
- **Install Theme**: Install a theme from a zip or URL.
- **Uninstall Theme**: Remove an installed theme.
- **Switch Theme**: Change the active theme.
- **Check For Updates**: Manually check installed themes for updates.

---

## 🖼️ Metadata & Artwork

### Metadata
- **Show Original Titles**: Use original-language titles instead of localized ones. (Off)
- **Limit to One Studio/Network**: Only display a single studio/network per item. (On)
- **Use Language Based Release Dates for Movies**: Prefer region/language-specific release dates for movies. (On)

### Artwork
- **Disable Prism Fanart Fallback**: Don't substitute Prism's default fanart on items missing fanart. (Off)
- **Preferred Artwork Size**: *Largest Available*, *Medium*, or *Small*. (Medium)
- **Fanart.TV API Key**: Optional personal Fanart.TV API key.

### Movie Artwork
- **Prefer Movie Artwork From**: *Fanart.TV* or *TMDb*. (TMDb)
- **Show Advanced Movie Artwork Settings**: Reveal per-artwork-type options below. (Off)
- Per-type toggles/sizes: **Poster**, **Fanart**, **Banner**, **Landscape**, **Keyart**, **Clear Logo**, **Clear Art**, **Disc Art**, **Character Art**.

### TV Show Artwork
- **Prefer TV Show Artwork From**: *Fanart.TV*, *TMDb*, or *TVDB*. (TMDb)
- **Show Advanced TV Artwork Settings**: Reveal per-artwork-type options below. (Off)
- Per-type toggles/sizes: **Poster**, **Fanart**, **Banner**, **Landscape**, **Keyart**, **Clear Logo**, **Clear Art**, **Character Art**, plus **Season Poster/Banner/Landscape/Fanart** and **Episode Fanart**.

---

## 👤 Accounts

### General
- **Enable Account Expiry Notifications**: Notify you when a debrid subscription is close to expiring. (On)

### Simkl
Prism uses **Simkl** as its watchlist, sync, and scrobbling service.
- **Simkl Username**: The connected Simkl account.
- **Authorize Simkl…**: Log in / re-authorize your Simkl account.
- **Enable Simkl Scrobbling**: Automatically mark items as watched on Simkl as you play them. (On)
- **Start Scrobble After Seconds**: Ignore the first N seconds of playback before scrobbling. (180)
- **Minimum Scrobble Percentage Before Marked Watched**: Playback % required to mark watched. (80)
- **Revoke Simkl Authentication…**: Disconnect your Simkl account.

### Premiumize
- **Enable Premiumize** (Off), **Customer ID**, **Premium Status**, **Authorise Premiumize**.
- **Enable Torrents** (On) / **Enable Hosters** (Off): Source types to use from Premiumize.
- **Prefer Transcoded Files** (Off), **Store Resolved Items in Cloud** (Off), **Automatic Cloud Removal** (On), **Max Storage Space Used Before Deletion (GB)** (750).

### Real-Debrid
- **Enable Real-Debrid** (Off), **Username**, **Premium Status**, **Authorize Real-Debrid…**.
- **Enable Torrents** (On) / **Enable Hosters** (Off).
- **Auto-Delete Torrents** (On).

### AllDebrid
- **Enable AllDebrid** (Off), **Username**, **Premium Status**, **Authorize AllDebrid…**.
- **Enable Torrents** (On) / **Enable Hosters** (Off).
- **Auto-Delete Torrents** (On).

### TorBox
- **Enable TorBox** (Off), **Username**, **Premium Status**, **Authorize TorBox**.
- **Enable Torrents** (On) / **Enable Hosters** (On).
- **Auto-Delete Torrents** (Off).

---

## 🌐 Providers

### General
- **Enable Automatic Provider Updates**: Keep installed provider packages up to date automatically. (On)

### Manage Provider Packages
- **Check For Updates**: Manually check provider packages for updates.
- **Manage Provider Packages**: Install, uninstall, and enable/disable provider packages and individual providers.

> See the [Custom Providers](Custom-Providers) page for how to build and package your own providers.

---

## 🔎 Scraping

### General
- **Scraper Display Style**: *Fancy*, *Background Task*, or *Icon Only*. (Fancy)
- **Hide Resolver Window**: Don't show the resolving window during playback. (Off)
- **Cache Torrent Info Locally**: Store torrent metadata locally to speed up repeat scrapes. (On)
- **Timeout**: Maximum seconds to spend scraping. (60)

### Cloud Scraping
- **Scrape Premiumize / Real-Debrid / AllDebrid / TorBox Cloud**: Include each debrid cloud in scraping results. (All On)

### Auto Caching Assistant
- **Auto Add Un-Cached Sources to Debrid**: Send uncached torrents to your debrid service to be cached. (On)
- **Assist Mode**: *Automatic* or *Manual Selection*. (Automatic)
- **Preferred Cloud Location**: Which debrid service to cache to — *Premiumize*, *Real-Debrid*, *AllDebrid*, or *TorBox*. (Premiumize)

### Preemptive Termination
Stops scraping early once "good enough" sources are found.
- **Enable Preemptive Termination** (On).
- **Minimum Movie Resolution** (4K) / **Minimum TV Shows Resolution** (1080p): Quality threshold required to terminate.
- **Minimum Sources** (5): How many qualifying sources before terminating.
- **Terminate On**: *Torrents Only*, *Hosters Only*, or *Torrents/Hosters*. (Torrents Only)
- **Wait For Cloud Files** (Off), **Terminate if Cloud / Adaptive / Direct Sources Are Found** (On).

---

## 🔃 Sort & Filter

### Source Filters
- **Choose Items to Filter…**: Pick keywords/terms used to filter out unwanted sources.
- **Max Resolution** (4K) / **Min Resolution** (SD): Resolution bounds for displayed sources.
- **Enable File Size Limit**: *Off*, *Use Internet Speed*, or *Use Max Size*. (Off)
- **Movie / Episode File Size Limit (GB)** (10): Maximum source size.
- **Movie / Episode Minimum File Size (GB)** (0): Minimum source size.
- **Download Speed (Mbit/s)** (10) / **Min Speed (Mbit/s)** (0): Used when filtering by internet speed.

### Source Sorting
- **Choose Sorting…**: Configure how sources are ordered (quality, size, provider, etc.).
- **Prioritize the Last Resolved Show Release Name**: Prefer sources matching the previously played release for consistency across episodes. (On)

---

## ▶️ Playback

### General
- **Movie Play Style**: *Auto Play* or *Source Select*. (Auto Play)
- **Episode Play Style**: *Auto Play* or *Source Select*. (Auto Play)

### Resume
- **Auto Resume Shows from Next Unwatched Episode**: Jump straight to the next unwatched episode. (Off)
- **Watched Progress Resume Style**: *Ask*, *Automatic*, or *Do Not Resume*. (Ask)

### Resolving
- **Auto Try Next Link on Resolve Failure (Source Select)**: Automatically try the next source if one fails. (On)
- **On Failure to Resolve Torrent File**: *Skip Source* or *Ask for Manual File Selection*. (Ask for manual file selection)

### Smart Play
- **Enable Smart Play** (On): Background pre-scraping and seamless playback.
- **Pre-emptive Scraping** (On): Start scraping the next episode before it's needed.
- **Smart Play Display Style**: *Fancy* or *Background Task*. (Fancy)
- **Enable Playing Next Dialog** (On): Show the "Playing Next" prompt near the end of an episode.
- **Minimum Percentage Left Before Showing Dialog** (95) / **Minimum Seconds Left Before Showing Dialog** (30).
- **Use Last Chapter Info When Available** (On).
- **Default Action if Nothing Selected**: *Play* or *Pause*. (Play)
- **Enable Still Watching Dialog** (Off): Periodically confirm you're still watching.
- **Episodes Between Dialog Prompts** (3).

### Skip Segments (IntroDB / AniSkip)
- **Enable Skip Segments** (Off): Master toggle for intro/recap/credit skipping.
- **Use AniSkip for Anime** (On): For anime, use AniSkip (by MAL id), falling back to IntroDB.
- **Use IntroDB for Everything** (On): Use IntroDB for movies/shows, and as anime fallback.
- **Skip / Auto-skip Intros**, **Recaps**, **Credits**, **Previews**: Per-segment toggles (auto-skip variants default Off).
- **Use Playing Next Dialog for Credits When a Next Episode Is Queued** (On).
- **Skip Offset (Seconds)** (0): Nudge skip timing earlier/later.
- **Button Display Time (Seconds)** (8): How long the skip button stays visible.

---

## ⚡ Shortcuts

### Clear Cache
- **Clear Cache**, **Clear Local Torrent Cache**, **Clear Search History**, **Wipe Addon Data**.

### Simkl Sync Tools
- **Clear Last Sync Time**: Force a full re-sync on the next sync.
- **Force a Sync with Simkl**: Trigger an immediate sync.
- **Rebuild Database**: Rebuild Prism's local database (fixes many issues).

### Window Tests
- Test windows for **Playing Next**, **Still Watching**, **Skip Segment**, **Skip Outro**, **Get Sources**, **Resolver**, **Source Select**, **Manual Cache**, and **Download Manager**. (Requires the Window Tests tools item — see Advanced.)

---

## 🛠️ Advanced

### Menus
- **Enable Kodi Menu Caching** (On).
- **Force Widget Refresh After Playback Ends** (Off).
- **Enable Tools Menu Item for Window Tests** (Off).
- **Force View Types on Menus** (Off) / **Use Custom View IDs (Advanced)** (Off).
- **General / Movie / Show / Episode / Season View** and matching **View IDs**: Choose the Kodi view (Poster, Icon Wall, Info Wall, Banner, Fanart, etc.) per content type.

### Optional API Keys
- **TMDb API Key** / **TVDB API Key**: Optional personal API keys.

### Time Zone
- **Local Time Zone** / **Set Local Time Zone**: Used for accurate airdates and calendars.

### Performance
- **Threading Scale**: *Low*, *Normal*, *High*, or *Extreme* — how aggressively Prism parallelizes work. (Normal)
- **Re-Use Language Invoker Status** / **Toggle Re-Use Language Invoker**: Kodi performance tweak; restart Kodi after changing.
