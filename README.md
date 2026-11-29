<p align="center">
  <img src="screenshots/player.jpg" width="260" alt="Sarangi's player: cover art, a seek bar made of waves that move with the music, and playback controls">
</p>

<h1 align="center">Sarangi</h1>

<p align="center">
  A music app for Android, made for a few friends.<br>
  Search almost any song, play it straight away, keep it for offline, and build playlists together.
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download the latest version</b></a>
</p>

---

This repo only holds the finished app (APK files) and this page. Sarangi is a personal project for private use,
and it isn't affiliated with YouTube or Google.

## What it does

### Find and play music
- **Search songs, albums and artists**, with suggestions as you type.
- **Starts in about 3 seconds**, then quietly saves the song and the next ones, so skipping is instant and a weak
  signal doesn't stop the music.
- **The seek bar is a wave that moves with the music**: it swells on the beat and calms down in quiet parts.
  Tap or drag it to jump.
- **Colours follow the cover art** of the song that's playing.
- **Up next:** drag songs to reorder, swipe one away to remove it, or save the whole queue as a playlist.
- **Sleep timer:** stop after 5 to 90 minutes or at the end of the song, fading out gently.
- **Start a mix** from any song for an endless run of similar music.

<p>
  <img src="screenshots/search.jpg" width="200" alt="Search results for an artist">
  <img src="screenshots/menu.jpg" width="200" alt="A song's menu: play next, save to playlist, share, start mix, download">
  <img src="screenshots/queue.jpg" width="200" alt="Up next list with drag handles and Save as playlist">
</p>

### A Home page that knows your taste
- On first launch you pick the genres and artists you like (you can change them later).
- **Quick picks** and **Listen again** from what you've played.
- **Mixed for you**, **More like (an artist you picked)** and **(Genre) for you**, refreshed every day.
- **Forgotten favourites:** songs you used to play a lot but haven't heard in a while.
- **Trending now** and popular playlists from the charts.

<p>
  <img src="screenshots/home.jpg" width="200" alt="Home with greeting, mood chips, Quick picks and Artists you play">
  <img src="screenshots/home2.jpg" width="200" alt="Home with Mixed for you, More like an artist and Pop for you">
  <img src="screenshots/taste.jpg" width="200" alt="Picking artists you love on first launch">
</p>

### Your library, offline too
- **Like songs** and make **playlists** with your own cover photo. Pin favourites to Home.
- **Download** single songs, whole playlists or all your liked songs. Turn a playlist's download on and songs you add
  later download by themselves. Optionally only on Wi-Fi.
- **Offline**, everything you've downloaded or played recently still plays; the rest is greyed out.
- **History** of everything you've played, by day.

### Playlists with friends
- Share a playlist with an invite link or code. Everyone in it can add, remove and reorder songs, and changes show
  up on everyone's phone within seconds, with who added each song.
- The owner can remove people or make a new invite link.

<p>
  <img src="screenshots/library.jpg" width="200" alt="Library with Liked songs, Downloads, History and playlists">
</p>

### Everywhere you listen
- **Android Auto:** browse Recent, Liked, Playlists and Downloads in the car, search, or say
  *"Hey Google, play (song) on Sarangi"*. Needs a one-time switch, see [Android Auto](#android-auto).
- **Bluetooth and headphones:** press play on your car or headset and it picks up your recent music. Unplugging
  headphones pauses.
- **Home screen widget** with the cover, a moving wave you can tap to jump, and shuffle, previous, play/pause,
  next and repeat.
- **Lock screen and notification** controls.

### Looks and the rest
- Light, dark or follow the phone. Colours from your wallpaper (Android 12+), from six presets, or from the cover
  art. A pure black option for dark mode.
- **Optional Google sign-in** backs up your playlists and liked songs, so a new phone gets them back.
  Everything works without signing in.
- **Keeps itself working:** the part that fetches music updates itself daily, and the app tells you when a new
  version of Sarangi is out.

## Install

1. On your phone, open the [latest release](../../releases/latest).
2. Under **Assets**, download **`sarangi-vX.Y.Z-arm64-v8a.apk`**. That's the right one for almost every phone
   from the last 8 years. If it says the app isn't compatible, use **`universal`** instead (bigger, works on all).
3. Open the downloaded file. The first time, Android asks you to allow installs from your browser or Files app:
   tap **Settings**, switch on **Allow from this source**, go back, then tap **Install**.
4. If **Play Protect** says it hasn't seen this app before, tap **More details → Install without scanning**
   (or **Scan app** if you prefer; either is fine).

Needs Android 8.0 or newer.

## Android Auto

Android Auto only shows apps from the Play Store, so Sarangi won't appear in the car until you turn on one
switch. You only do this once per phone.

1. Open the **Android Auto** settings on your phone. On most phones it's in **Settings → Connected devices →
   Connection preferences → Android Auto** (or search Settings for "Android Auto").
2. Scroll to the bottom and tap **Version** about 10 times, until it asks to allow developer settings. Tap **OK**.
3. Tap **⋮** (top right) → **Developer settings**.
4. Scroll down and switch on **Unknown sources**. Leave the other developer settings alone.
5. Unplug the phone from the car and plug it back in (or reconnect wirelessly). Sarangi now shows in the
   car's app list.

If Sarangi disappears from the car later, an Android Auto update may have switched **Unknown sources** off again.
Repeat steps 3 and 4.

## Updates

Sarangi checks for new versions by itself. When one is out, a card on Home says **Update available**: tap
**Update**, then confirm. Your music, playlists and downloads stay. You can also check any time in
**Account → App → Check for updates**.

## Tips

- **Music keeps stopping on long drives?** Account → Background playback, and allow Sarangi to run in the
  background.
- **A song won't play?** Account → YouTube extractor → **Update now**, then try again. If something still seems
  off, Account → **Run diagnostics** checks search, streaming, downloads and Android Auto in about a minute.
- **New phone?** Sign in with Google on the old phone first, then sign in on the new one. Downloads aren't copied;
  playlists set to download fetch their songs again.

## Privacy

- No account needed. Without sign-in, nothing about you leaves the phone except what it needs to work: your searches, the songs you play, and update checks.
- Music is only ever stored on your phone. There's no Sarangi music server.
- Signing in (optional) backs up only playlist names, song lists and likes. Shared playlists store the songs in
  them and the display name you choose.
