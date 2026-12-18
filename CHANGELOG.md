# Changelog

What changed in each version of Meloir, newest first.

## 1.7.1

*18 December 2026*

### New

- **Lyric effects from the keyboard.** In focus mode, E goes to the next lyric effect and Shift+E back, with its name shown for a moment.
- **Copy your year as an image.** Stats → 2026 in review → Copy as image puts a picture of your year on the clipboard, with the cover of the song of the year, ready to paste.
- **New to you.** The year in review lists the artists you played for the first time. Meloir notes first plays from this version on, so for 2026 it counts from 18 December.

### Changed

- The glow behind sung words grows across each word as it is sung, instead of lighting the whole word at once. Backing vocals glow the same way.
- Lyrics no longer move on the beat. The sung words still shine brighter on strong beats, and Settings → Focus mode → Lyrics glow on the beat turns that off.
- Settings → Focus mode → Grow the line being sung, when off, keeps every line the same size.

### Fixed

- A line that just ended no longer looks smeared while the lyrics scroll on.
- Lyrics stop on whole pixels when they scroll, so they stay sharp.

## 1.7.0

*18 December 2026*

### New

- **Lyric effects.** Settings → Focus mode → Lyric effect sets how the line being sung lights up: Sweep, as before, or Glow, Float, Pop, Blur, Reveal or Whole line.
- **Lyrics on the beat.** With Beats or Drops on, the words already sung in focus mode answer strong beats, each lyric effect in its own way, and flare for longer on a drop.
- **Year in review.** Stats → 2026 in review: how long you listened, the song and the artist of the year, each month's listening, and your biggest day, longest streak and favourite day of the week. Every year gets one, and this year and last year are kept whole for it.

### Changed

- Stats shows this week and this month instead of the last 7 and 30 days. A week starts on the day your language starts it, in local time. Everything counted before stays.

### Fixed

- Words split into syllables no longer show with gaps inside them, as in "Eve ry sin gle night". Lyrics already saved are looked up once more.
- The numbers on Stats no longer push the page around while they count up.

## 1.6.0

*12 December 2026*

### Changed

- The cover backdrop now also shows behind the full cover view and the queue, instead of plain black.

### Fixed

- Meloir works again with Spotify 1.3.13. Since that update, it often opened plain Spotify without Meloir's screens, about every other start. Meloir now waits until Spotify is ready before loading its screens, and checks that they loaded.

## 1.5.1

*25 November 2026*

### New

- **Backing vocals.** In focus mode, backing vocals show in a smaller row under the line they go with and light up word by word on their own timing. When they run on into the next line, only they stay lit.
- **Duets.** When a song has two singers, the second one's lines are on the right, so you can see who sings what. Lines sung together stay on the left.

### Fixed

- Focus mode now fills the whole screen, without the thin window border and rounded corners Windows 11 draws around it.
- Lyrics show up faster: all lyrics services are asked at once instead of one after another, so a slow one no longer holds up the rest.
- Skipping quickly through songs no longer flashes each song's lyrics for a moment.
- More songs get word-by-word lyrics. lrc.red found nothing for titles with "feat." in them, turned down songs whose length its search lists a few seconds off, and a song stayed without word timing for good when a lyrics service was slow to answer once.

## 1.5.0

*18 November 2026*

### New

- **Back and forward.** Arrows next to the menu in the title bar, Alt+Left and Alt+Right, or the mouse's side buttons. Each page comes back where you had scrolled to.
- **Startup settings.** A new Settings section for how Meloir opens: start with Windows, optionally hidden in the tray, play right away, or open in focus mode.
- **Pinned playlists.** Right-click a playlist in the sidebar to keep it at the top.
- **Sort songs.** Playlists and Liked Songs sort by title, artist, album, length or when songs were added. Play follows the order shown.
- **Ad breaks blocked.** Settings → Ads counts every ad break Meloir stopped, for good instead of per session.

### Changed

- Lyrics no longer come from Spotify (Musixmatch). Only LyricsPlus, lrc.red and LRCLIB are asked, so a song none of them has shows no lyrics.

### Fixed

- Closing Meloir puts it in a tray icon of its own, which opens it again with a click. Spotify's icon didn't. Right-click the icon or use File → Quit to end it, and starting Meloir again while it's in the tray shows it.
- When the next line starts before the last one is sung to the end, both stay lit instead of the first one being skipped.
- Words from LRCLIB no longer light up slowly across a pause.

## 1.4.0

*11 November 2026*

### New

- **What's new.** The first time Meloir opens after an update, it shows what changed.
- **Stats over time.** Switch Stats between the last 7 days, the last 30 days and all time.

### Fixed

- Uninstalling now also removes the settings backup and the error log.

## 1.3.0

*11 November 2026*

### New

- **Cover backdrop.** A soft, blurred copy of the current cover behind the whole app, with a strength slider. Off by default, in Settings → Appearance.
- **Copy link.** The song menu copies the song's Spotify link.
- **Song menu on the player bar.** Right-click the cover in the bottom left.
- **Remove from this playlist.** In playlists you can edit.
- **More word-by-word lyrics.** LRCLIB joins LyricsPlus and lrc.red.

### Changed

- Removed songs fade out of Liked Songs and playlists straight away.
- Lyrics in focus mode light up word by word with a soft edge and a gentle glow, and move from line to line more slowly.
- Song covers in every list line up with the headings, with the track numbers just to their left.
- Stats rises in and reveals on scroll like the other pages. The artist bars fill as they come into view, are thinner and all the same thickness.
- Stats shows listening time in days past 24 hours.

### Fixed

- Settings, history and Stats are saved safely with a backup, and a settings file that can't be read is never overwritten. Problems are written to `errors.log`.
- The lyrics no longer jump while a word is sung.

## 1.2.0

*7 November 2026*

### New

- **Discord status.** Shows the song you're playing on your Discord profile, with the artist in the member list. You can turn it on in Settings, and the GitHub button is optional.
- **Recommendations on Home.** Up to eight rows of Spotify's own picks for your account.
- **Artist links.** Click an artist's name in song lists, the player bar, the queue, focus mode or album pages.
