# Kinostrata changelog

This file records user-visible changes in each published Kinostrata container release, beginning with
the Unraid Community Applications launch. Earlier builds were internal development versions and are
not part of the public release history. Git commit history remains the technical audit trail.

## 4.23.0 - 22 December 2026

- **Skip Intro**: while an episode's opening titles play, a button at the bottom right jumps past them, in the browser and in the TV app. Your media server finds the intros, so it shows only on episodes the server has marked: Emby with Emby Premiere, Plex with Plex Pass, Jellyfin 10.10 or later with a plugin that marks intros.
- **Chapters**: Emby's own intro and credits marks no longer appear among an episode's scenes.
- **TV app 0.2.19 (Fire TV and Shield) is published with it** and is needed for Skip Intro on the television: install it over the old app. Kinostrata Zidoo is unchanged; the Zidoo's own player has no Skip Intro.

## 4.22.0 - 21 December 2026

- **Preset looks**, on a television in Setup > Layout > Preset looks: Off, Picture on top, Compact, Flicks, Fanart and Scape, each with its own background that you can still change.
- **Scape**: Home becomes a full-screen wall of your films, with a synopsis beside the cover you rest on and its own menu for Films, TV, Collections, Franchises, Search and Setup.
- **Explore films** on every actor's page: every film they acted in, yours first and the rest greyed out.
- **Home Spotlight Hidden** now hides the Spotlight on the library tabs too.
- **TV app 0.2.18 (Fire TV and Shield) is published with it:** install it over the old app. Kinostrata Zidoo is unchanged.

## 4.21.0 - 16 December 2026

- **Home style: Picture on top**, a new choice in Setup > Look on a television: the posters stay as they are, and the highlighted title's picture, details and trailer fill the top of Home and the film and TV tabs. Classic stays the default.
- **Trailers come only from your media server.** Kinostrata no longer contains a trailer downloader; it plays your server's trailers, and a server's online trailer link opens in YouTube's own player.
- **Fixed:** the Setup cards no longer touch each other on a Zidoo; the TV app's Connection page shows one Video quality value.
- **TV app 0.2.17 (Fire TV and Shield) is published with it:** install it over the old app. Kinostrata Zidoo is unchanged.

## 4.20.0 - 21 November 2026

- **Away from home plays the original when your connection can take it.** Kinostrata measures the line to your media server before a film starts and converts only when the original will not fit. Auto is the new default video quality; a quality you choose stays your limit. Plex Relay is held to 2 Mbps.
- **Subtitles follow your language:** off for a film in your language (forced lines still show); English, or your server's subtitle language, for a foreign-language film. A separate .srt beside the film is used.
- **Plex chapter pictures** show in the Scenes menu on the television when Plex has made them.
- **One Setup layout on the television:** the same side menu and text sizes on every page, colours that follow your Background.
- **Seasonal:** a larger Christmas list (2,361 films); the Thanksgiving row is called Thanksgiving.
- **Fixed:** a library under More opens when picked; Search returns to the letters on a television; Setup and Help scroll back to their top; the Plex link QR code shows without scrolling.
- **TV app 0.2.16 (Fire TV and Shield) is published with it:** install it over the old app. Kinostrata Zidoo is unchanged.

## 4.19.0 - 9 November 2026

- **An Update tab beside Setup.** On a television, when a newer Kinostrata TV app is published, an Update tab appears at the top, between the menu and your name; with nothing to update it is not shown. Press OK to update. A TV app older than 0.2.10 cannot update itself, so the tab shows the steps on screen. On Windows and Mac it opens the download page.
- **Plex libraries of more than 10,000 titles are read in full:** film copies, More Like This, person pages and suggestions no longer miss the rest of a large library.
- **Faster and clearer:** "Who's watching" opens at once, a Plex collection's later pages are instant, scene stills are ready sooner, made-up Emby chapters show as times, and a title that will not open says so.
- **TV app 0.2.15 (Fire TV and Shield) is published with it:** pressing Update downloads the update and opens Android's install screen at once. Install it over the old app. Kinostrata Zidoo is unchanged.

## 4.18.0 - 4 November 2026

- **Faster page loads on the television:** the page and every list are compressed on the way to the TV (about a megabyte becomes a quarter of that). Playback is untouched.
- **Fixed:** a television left on kept the seasonal Home after the season ended. Home is re-read on a new day, so the Halloween look leaves by itself.
- **Christmas films stay out of the Spotlight until the Christmas shelf opens on 15 December;** Setup → Layout → Spotlight: Seasonal films and Seasonal backdrop read Auto or Off.
- **A Plex link in progress survives a container restart.**
- **Run as a user of your choice:** set `PUID` and `PGID` (Unraid: 99 and 100, under Advanced) and the container hands its config folder to that user and runs as it. Unset, nothing changes.
- The container serves with waitress (a production web server), reports its health to Docker, and its libraries are updated (Pillow 13 among them). No TV app change.

## 4.17.1 - 29 October 2026

- **Fixed:** the seasonal Home (such as Halloween) could disappear for up to ten minutes once a day, while Kinostrata refreshed its daily film list. No TV app change.

## 4.17.0 - 29 October 2026

- **Search on a television** opens on Kinostrata's own letter grid, so the TV's keyboard no longer covers the page.
- **Feature in Spotlight** from a collection's own page; press it again to go back to the usual mix.
- **Franchises and Collections** sort A–Z without a leading The, A or An.
- **Plex subtitles** start with the track Plex has chosen for you, instead of none.
- **Spotlight:** a still picture no longer fades at the bottom.
- Also published as `ghcr.io/kinostrata/kinostrata`; this template keeps its image and updates as usual. No TV app change.

## 4.16.0 - 21 October 2026

- **CineDock is now Kinostrata:** the new name on every screen, in Help and Setup, in the desktop app and at [kinostrata.com](https://kinostrata.com). Settings, sign-ins, profiles and collections carry over.
- **Nothing to change in Unraid:** the container keeps its image (`ghcr.io/cinedock/cinedock`) and config folder, so it updates as usual.
- **TV apps:** Kinostrata 0.2.13 (Fire TV, Shield), Kinostrata Zidoo 0.2.14 and Kinostrata Playback Helper 1.6.7. Install over the existing apps; on a Zidoo, the helper first.
- **Fixed:** no scroll bar down the right of the television screen while a page loads; on a Zidoo the Connect screen stays above the keyboard.

## 4.15.0 - 17 October 2026

- **TMDB built in:** film details, cast and artwork your server lacks come from TMDB without a key of your own. A key you enter still takes over.
- **Disc art in the Play animation**, from a disc image beside the film or from fanart.tv.
- **Seasonal films and Seasonal backdrop:** near a season its films take the Spotlight and its backdrop frames it, each with an on/off switch (Setup → Layout → Spotlight).
- **Simpler Setup → Layout**, Charcoal and the Spotlight inset for new profiles, three more suggested collections, and pairs collections that show a film only with its companion.
- **Fixed:** a collection page on the television could lose the highlight. No TV app change.

## 4.14.0 - 16 October 2026

- **Suggested collections keep up:** one you have added takes in films from its list as you add them to your library, and keeps to its own rule. Sixteen more suggestions, plus Universal Classic Monsters and Alfred Hitchcock.
- **Studio rules take part of a name:** the studio **Disney** finds every Disney studio.
- **Feature in Spotlight** works for a collection that is not a Home row; the Spotlight recess reaches the library pages.
- **Fixed:** the highlighted tab in Setup lost its name.

## 4.13.0 - 16 October 2026

- **A new look on the television:** season posters and an episodes screen for series, one row of buttons on a film, and Poster wall / Quick info / List library views.
- **Your choice of look:** Black, the highlighted film or thirteen colours behind every page; a Play animation; a Spotlight you can hide or set into the wall.
- **More:** taglines on Home, episode guest stars, rule-based collections that can leave things out and keep up to date, and Chapters on the film page.
- **Help** and the [user guide](https://cinedock.tv/guide) cover all of it.

Container and Windows/Mac 4.13.0. No TV app change.

## 4.12.0 - 9 October 2026

- **Home and away:** standard TV 0.2.12 keeps saved home and Plex/Emby/Jellyfin remote connections, with a clear server/account chooser.
- **Playback:** 1/2/4/8 Mbps film quality, streaming and Jellyfin audio fixes, and safeguards against duplicate playback. Turn trailers off on slow connections.
- **Interface:** clearer film buttons, Watchlist and Setup; corrected sorting and Plex counts.
- **Help:** updated Help/About and a [step-by-step remote viewing guide](https://cinedock.tv/setup/remote-viewing).

Install TV 0.2.12 over the existing app; Android 7+ is required. Dedicated Zidoo releases are unchanged.

## 4.11.0 - 9 October 2026

**Library pages that work the way your server's own do.** Container and Windows/Mac editions move to 4.11.0; there is no television app change. Every library tab reads **Recommended · Library · Genres**. **Library** has **Sort** and **Filter** lists in Plex's own words on Plex, Emby and Jellyfin, offering only what each server can do; choose the ticked sort again to reverse it (Title Z-A, oldest first, lowest rated first), and titles with no date or rating are left out of a reversed view. In a TV library the first button switches between **TV Shows, Seasons and Episodes**; a season or episode opens its show on that season. The Collections tab lists your server's collections beside your own, franchises open at once on Emby and Jellyfin, Back works the same on every screen, and every highlight is the same gold. A separate Plex account with access to someone else's server can now be set up, and a Plex film that stalls at the start recovers by itself. Fixed: Jellyfin and Emby folded films into their collections; two Genres tiles could show the same film. [What changed in detail](https://github.com/cinedock/downloads/releases/tag/desktop-v4.11.0) · [user guide](https://cinedock.tv/guide#browse).

## 4.10.5 - 5 October 2026

**One Setup on every screen.** Container and Windows/Mac editions move to 4.10.5; there is no television app change. A browser or phone now opens the same four-tab Setup as the television (Layout, Collections, Trailers, Settings), headed **Set up your big screen**, so everything you can set up on the television you can set up from a laptop, and your choices follow your profile and reach an open television within a few seconds. You can rename any Home row. Nested collections can hold your server's franchises, a collection needs a name, and leaving a collection with unsaved changes asks first. Setup → Collections now leads to **Collections on your server** and **Playlists**, and a playlist's own page has **Show on Home**. A changed trailer setting now acts on the trailer that is playing. Fixed: a pointer resting on screen could take focus on a Zidoo, and Safari offered your Contacts in the collection name box.

## 4.10.4 - 5 October 2026

**Zidoo can open your original film files without a Home Theater match.** Check your existing CineDock version first. If it is older than 4.10.4, Windows/Mac users download and run the updated CineDock program; Docker users update their container. If already on 4.10.4 or newer, skip that download. On the Zidoo, CineDock Settings → Check for updates updates CineDock Zidoo 0.2.12 + Playback Helper 1.6.3 (helper first); it does not update the copy on your computer or in Docker. **There is also a one-time setup step:** open CineDock on a computer or phone, choose **Settings**, and scroll to **Zidoo path substitution**. Enter your film folder under **Server folder** and the same folder as your Zidoo sees it under **Zidoo folder**. Add a row for each separate folder, then **Save mappings**. [Follow the steps to find both folder addresses and check playback](https://cinedock.tv/guide#zidoo-path-substitution). Installing the update does not fill in these folders or import ZidooPlexMod/PlexToZidoo settings. The helper checks Home Theater first, then your file, and continues streaming if it cannot open it. MKV and MP4 kept chapter controls on the Z9X 8K; a poster in native Info still depended on Home Theater recognizing the file. Windows/Mac editions also move to 4.10.4. Standard Fire TV/Shield remains 0.2.11.

## 4.10.3 - 3 October 2026

**Internal tidy-up.** Container and Windows/Mac editions move to 4.10.3. No visible change and no
television app change.

## 4.10.2 - 3 October 2026

**Internal tidy-up.** Container and Windows/Mac editions move to 4.10.2. No visible change and no
television app change.

## 4.10.1 - 3 October 2026

**Help catches up with the new Settings.** Container and Windows/Mac editions move to 4.10.1. In-app
Help only; no television app change.

- The in-app Help now points to the right places in the four-tab Settings (Layout, then Home rows;
  Trailers; Settings) and describes Franchises and Check for missing films.

## 4.10.0 - 3 October 2026

**Settings in four tabs, Franchises, and more in the series.** Container and Windows/Mac editions move
to 4.10.0. No change to the Fire TV and Shield app: it stays on **CineDock TV 0.2.11**.

- Settings (on a television, choose your name) is now **Layout, Collections, Trailers and Settings**,
  with a help panel and key hints. Layout has poster size, which entries show in the top menu, Home
  rows and the Spotlight. Settings opens on the tab you used last.
- The top menu separates **Franchises** (your server's own film sets, A-Z) from **Collections** (the
  ones you make in CineDock).
- **More in this series** on a film's page, and **Check for missing films** on a franchise, show the
  whole TMDB collection in release order, with the films you do not have greyed. It needs a TMDB key.
- **New collection** (it lands at the top of Home), **Suggested collections**, and **nested
  collections** that hold other collections. Hold OK on a film to add it to a collection or start a
  franchise of your own. **Feature in Spotlight** lets one collection take over the big picture.
- The film page shows how long is left and when the film would end.
- On a television, text boxes wait for OK before the keyboard opens, and inside a section Up no
  longer leaves for the top bar (Back does).
- Fixes: a Settings lock-up on Down from the profile chip, and Jellyfin films added since the
  library index was built no longer show as missing.

## 4.9.8 - 1 October 2026

**Choose the version of the film you want.** Container and Windows/Mac editions move to 4.9.8. No
television change: Fire TV and Shield stay on **CineDock TV 0.2.11**, Zidoo on **0.2.11** with
Playback Helper 1.5.8.

- A film you own in more than one version - different cuts such as the Final Cut and the Theatrical
  Cut, or a 4K and an HD copy - shows once in rows and search, and its More Info screen has a
  **Version** box: OK opens the list and you choose the version to watch.
- Versions are named by their cut, from Plex's edition or the file name; the badges change with the
  version, each keeps its own resume point, and your choice stays until you change it.
- Plex, Emby and Jellyfin. Name files `Title (Year) {edition-Cut Name}`; each version in its own folder
  is recommended (cinedock.tv/guide, More Info).
- More Info gives the synopsis more room, keeps the trailer above the title, and no longer hides
  Country.

## 4.9.7 - 30 September 2026

**Settings from your name, a new Home screen and Collections.** Container and Windows/Mac editions move
to 4.9.7, with **CineDock TV 0.2.11** for Fire TV and Shield (0.2.10 offers it by itself). Zidoo stays
on **0.2.11** with Playback Helper 1.5.8.

- On a television your profile name replaces the settings cog; Settings splits into **Home screen**
  (which rows Home shows and in what order, poster size Standard/Large/Small, and With sound / Silent /
  Off trailers for the Spotlight, rows and Info pages) and **Collections** (Film, TV and Mixed lists,
  44 suggested collections matched to your library, smart TV collections).
- Arrange Home rows: Left on a row opens its options (show or hide, change its place, numbering).
- A series opens on its season posters; the episode screen shows the episode large with the cast.
- Continue Watching is newest first on Plex and Jellyfin, shows each film or episode once even when it
  is in two libraries, and OK on an episode opens on that episode.
- Biographies open at the top, scroll by themselves and list each title once.
- Emby and Jellyfin read a library in about 10 seconds instead of nearly four minutes; Jellyfin is no
  longer sluggish.
- **CineDock TV 0.2.11** plays Info-page trailers in the app's own player, so a Fire TV Cube no longer
  keeps a trailer's sound and loses its picture after some hours.

## 4.9.6 - 28 September 2026

**Jellyfin 12 works again.** Container and Windows/Mac editions move to 4.9.6. No television change:
Fire TV and Shield stay on **CineDock TV 0.2.10**, Zidoo on **0.2.11** with Playback Helper 1.5.8.

- Jellyfin 12.0 (8 September) switched off its older sign-in headers, and a migration switches them
  off on servers that upgrade, so CineDock could not connect: the setup test answered "unexpected
  error (HTTP 400)" with a username and password and "rejected the key/login" with an API key, and an
  already-connected CineDock lost its library after the Jellyfin update. CineDock now signs in the way
  Jellyfin 12 expects while still working with older Jellyfin and with Emby. Reported as issue #10.

## 4.9.5 - 25 September 2026

**Zidoo: Back from a film returns to that film.** Container and Windows/Mac editions move to 4.9.5 with
**CineDock Zidoo 0.2.11** (Playback Helper 1.5.8 unchanged). Fire TV and Shield stay on **CineDock TV 0.2.10**.

- **Back from a film returns to that film's Info page** on Zidoo, not to the spotlight. The Zidoo closes
  CineDock while its own player runs, so the app used to restart on Home; it now remembers the Info page
  you pressed Play on (the series page, for an episode) and reopens it, with nothing else shown in between.
- **Trailers wait ten seconds after you come back from a film** on Zidoo. The HDMI link is still
  re-syncing from the player's mode switch, and a trailer starting inside that window could come back
  silent or drop the picture.
- CineDock Zidoo 0.2.10 offers 0.2.11 by itself; there is nothing to install by hand.

## 4.9.4 - 25 September 2026

**The television app now updates itself, and you can choose audio and subtitles before Play.** Container
and Windows/Mac editions move to 4.9.4 with **CineDock TV 0.2.10** and **CineDock Zidoo 0.2.10** with
Playback Helper 1.5.8.

- **The television app updates itself.** CineDock TV 0.2.10 checks cinedock.tv once a day and, when a
  newer signed build exists, offers to download and install it: Download or Later, Android asks before
  anything installs, and your server address and settings are kept. Every download is checked for size,
  SHA-256, package, version and the CineDock signing certificate before the installer opens. The
  "TV app available" notice beside the wordmark now hands over to that offer.
- **Choose audio and subtitles before Play (Fire TV and Shield).** A film's Info page now has Audio and
  Subtitles below the action buttons. Player default keeps the player's own choice; Subtitles also
  offers Off; a choice applies to that film only. Text subtitle formats are listed; image formats stay in
  the player's own menu. Browser and Zidoo keep their player's track menu.
- **Plex: half-watched films are back in Continue Watching.** CineDock read only Plex's On Deck list,
  which holds next-up episodes, so a film stopped partway never appeared. It now reads Plex's Continue
  Watching list first and adds next-up episodes after it.
- **My collections.** Each profile can make its own collections without touching the media server:
  manual film and series collections, or smart film collections from rules (genre, actor, director,
  studio, year, rating, 4K, HDR) with a preview before saving. Open it from the top of the Collections view.
- **Quit or Stay.** Back from Home now asks before CineDock closes, with Stay selected first.
- **Info page.** The trailer fills a larger box, the title logo is slimmer, and the synopsis starts once
  the title has drawn.
- **Settings: Check for updates** on the television, present only in an app that can update itself.
- **Help** covers all of the above, the self-updating TV app, and the Chromium 80 requirement for other
  Android TV boxes.

## 4.9.3 - 18 September 2026

**A television playback repair: no more black screen at the end of an episode.** Container and
Windows/Mac editions move together to 4.9.3 so Fire TV and Shield are told that **CineDock TV 0.2.9**
is available. Zidoo is unchanged on the **CineDock Zidoo 0.2.9 + Playback Helper 1.2** pair.

- Some direct-play files stop delivering picture a few seconds before their stated length, and the
  television player then waited on a black screen until Back was pressed. CineDock TV 0.2.9 finishes
  the episode normally instead: the next episode starts, including across a season, or the programme
  page returns after a finale.
- CineDock TV 0.2.9 keeps the 0.2.8 fix that stops DTS films crawling on Fire TV. Install it over the
  existing app when the TV app notice appears.
- Search no longer says "No matches" when your media server cannot be reached; it says so and asks you
  to try again, as Home already does.
- Top lists are numbered again: a collection or playlist shelf whose name contains the word "Top"
  shows rank numbers on Home and through See all, in the order the list has on your media server.
- Switching profile no longer leaves the previous profile's library tabs showing (or empty) until the
  page is reloaded.
- Settings → Libraries now sets the order of the library tabs as well as which appear. On a remote,
  ▶ picks a library up, ▲▼ move it and OK puts it down; with a mouse, use the arrows on each row. Back saves.

## 4.9.2 - 14 September 2026

**An urgent repair for watching Emby and Jellyfin away from home.** Container and Windows/Mac
editions move together to 4.9.2. The television apps are unchanged.

- Browser HLS, television direct play and Android TV audio rebuilding now stay behind CineDock
  instead of returning the media server's home-network address.
- The media-server address and API key remain private behind bounded CineDock relay links.
- All three paths delivered real media bytes from a VPS that could not reach the home LAN before
  this release was published.

## 4.9.1 - 10 September 2026

**A repair release for television navigation, playlist rows and accurate Zidoo updates.** Container
and Windows/Mac editions move together to 4.9.1. Fire TV and Shield remain on **CineDock TV 0.2.8**;
Zidoo uses the separately released **CineDock Zidoo 0.2.9 + Playback Helper 1.2** pair.

- **Every D-pad direction now answers.** Dead ends give a short visual nudge, Back unwinds one layer,
  the profile menu carries Exit CineDock, and Left on the first shelf card no longer opens the shelf.
- **Any individual playlist can be a Home row.** Open Settings → Home shelves, find it under
  Your playlists and switch it on. The existing Playlists top-menu tab remains.
- **Playlist work is quicker and more complete.** Creation avoids slow duplicate-name probes.
  Emby supports Move up/Move down; Jellyfin does too with a user login rather than an API key alone.
- **Search finds people and studios.** With TMDB and Seerr configured, a person's broader filmography
  can also show missing titles that are available to request.
- **Library choices now work on Plex, Emby and Jellyfin.** Settings → Libraries controls which
  already-authorised libraries appear in that profile's top menu and library-led Home rows. It does
  not change server permissions.
- **Zidoo follows its own paired update track.** Install Playback Helper first, CineDock Zidoo
  second, then open CineDock Zidoo. Install over existing apps. Do not clear application data,
  uninstall the apps or factory-reset the box. The standard Fire TV / Shield APK remains separate.

## 4.9.0 - 6 September 2026

**Playlists, selected libraries and smoother TV browsing.** Container and Windows/Mac editions
move together to 4.9.0. CineDock TV stays at **0.2.8**; no new APK is needed.

- **Playlists have their own top-menu tab.** Browse video playlists, create a named list, add
  films or episodes, and add a selected season or a whole series with an episode-count preview.
  Existing entries are skipped. Manage entries, remove one, or delete a playlist without deleting
  media. Plex supports moving entries up/down; Emby/Jellyfin ordering is managed in their own clients.
- **Mixed playlist playback follows the saved order.** Start at the top or from an entry's information
  page, then continue to the next film or episode in that playlist. Ordinary series playback keeps
  series order. Resume and watched state remain shared with your selected media-server user.
- **Choose Plex libraries per profile in Settings → Libraries.** The menu, Home, Search and Continue
  Watching follow the saved choice. Plex sidebar pins are separate; server permissions still apply.
- **TV previews keep matching artwork while loading.** Row, Spotlight, series-detail and startup
  previews avoid the brief play-placeholder flash on older TV browsers. Scoped trailer requests keep
  working after changing libraries or profiles.
- **TV libraries lead with shows.** Episode activity keeps its series and episode context. Older
  TV engines use the correct series-hero size, and background Continue Watching refresh preserves focus.
- **Clearer controls and reliable restarts.** Playlist actions sit above the grid, series/season
  buttons follow the visible focus order, empty lists stay discoverable, and playback references
  survive container restarts. Playback errors are reported instead of silently losing progress.
- **Updated help throughout.** The [full user guide](https://cinedock.tv/guide) and in-app Help cover
  setup, profiles, library and Home choices, every playlist action, playback and troubleshooting.
  **Correction, 10 September:** that cache-clear advice did not fix the Zidoo hand-off fault. Current Zidoo use requires the dedicated CineDock Zidoo + Playback Helper pair described in 4.9.1.

## 4.8.9 — 4 September 2026

A fix for the series page, released outside the Friday cycle. The Windows and Mac editions move
to 4.8.9 with the container; the TV app is unchanged at 0.2.8 and does not need reinstalling.

- **Episode images on a series page were cut off top and bottom.** Every episode still was
  cropped: the card's height was tied to the width of the whole screen while its width came
  from the grid of cards, and the two only agreed by coincidence at some screen sizes - at a
  television's 960-pixel page width the image lost 29% of its height. The height now follows
  the card's own width, so every still is shown whole, at 16:9, at every screen size and on
  every television engine.
- **Menu and shelf spacing on older televisions.** Televisions and boxes whose browser has no
  flexbox gap fall back to fixed margins, and those were not updated with 4.8.8's new spacing.
  The menu tabs sat at double the intended gap, so with a long list of libraries the rail
  overflowed and a library tab was folded away behind "More" that newer televisions still show.
  The tabs and the shelf cards now sit at the same spacing everywhere.

## 4.8.8 — 4 September 2026

The first Friday bundle: four fixes and a resized Home screen, measured on the
television. **CineDock TV 0.2.8 is released the same day** and is what makes the audio fix do
anything; this container tells televisions on 0.2.7 or older that it exists. The Windows and Mac
editions move to 4.8.8 with the container.

- **The picture no longer crawls while the sound carries on (Fire TV, DTS films).** A Fire TV Cube
  has no DTS decoder; it passes DTS through to the receiver, and after any seek or a subtitle
  change that output never keeps up - the film advanced three or four seconds for every ten on
  the clock, and a mono DTS track was silent. With TV app 0.2.8 the television tells CineDock
  which formats it can actually decode, and the server hands over the original file unless no
  audio track is decodable - only then is the audio alone rebuilt as 6-channel EAC3 (Emby and
  Jellyfin copy the video untouched; Plex re-encodes HEVC to H.264). Proven on the Cube through
  seven seeks. Older apps, and Zidoo players, which decode DTS themselves, are unchanged.
- **Subtitles follow the viewer's own language on Emby and Jellyfin.** CineDock pre-selected
  English subtitles on every foreign-language film whatever the account was set to; it now reads
  the account's audio and subtitle language and subtitle mode from the server and honours them.
  An account with nothing set behaves as before. The TV app's own player still prefers English;
  that half moves with a later TV release.
- **Marking an episode watched, the Plex way.** A tap of OK plays the highlighted episode; a held
  OK (about two seconds) offers to mark it watched or unwatched, naming the episode; Right and
  Left step episode to episode, one press each. The tick chip 4.8.4 put on every episode card is
  gone. Proven on a Fire TV Cube and a Zidoo Z9X. The television Help and the cinedock.tv guide
  describe the new grammar.
- **Search.** On Plex, searching for a series returned every one of its episodes dressed as
  shows; a series now appears once, and an episode only when its own title matches. An episode
  result names its show - "Man on Fire · Four" rather than "Four".
- **The Home screen.** Posters are smaller and more of them fit across the screen, with a wider
  gap, larger headings and synopsis, and the episode label on the same line as the year and
  rating. Every shelf now scrolls the same way: the focused title stays in line with the row
  heading with the previous title peeking, on short rows and long. Menu tabs are larger and the
  focused one carries a gold underline.
- The Spotlight reel starts at a random featured title. Televisions on TV app 0.2.7 or older are
  offered 0.2.8.

## 4.8.7 — 29 August 2026

The television's Help screen works with a remote. The TV app is unchanged at 0.2.7.

- **Back on the Help screens now undoes one level at a time.** Back from a Help topic threw you all
  the way out to Home instead of back to the list of topics, and left the app in a state where no
  further Back did anything at all. One press now undoes exactly one step, every time: the topic,
  then the list of topics, then Settings, then Home. The cause was a safety net added in 4.8.0 to
  stop a text field swallowing Back and trapping you in a tool screen; it could not tell a Back
  that had worked from one that had failed, so it fired after every successful step that landed
  anywhere except Home. The net still does its original job.
- **The Help topics you could not see or reach.** The bar along the bottom reading "OK open, Back
  Settings" was painted over the last few topics, and moving the highlight onto one of them made
  it vanish underneath.
- **The Windows and Mac editions are on 4.8.7 as well.** They stayed at 4.8.5 for a few days
  through no fault of their own — their build kept finishing and then failing at the final step,
  on a monthly limit that reset on 1 September. Nothing was missing from them; they simply could
  not be handed over. They are published now.

## 4.8.6 — 28 August 2026

Televisions are told that TV app 0.2.7 exists. No other change.

- **Televisions on TV app 0.2.6 or older are now offered 0.2.7.** On boxes that hand playback to
  the device's own player — Zidoo players do this — 0.2.7 is what makes the screen catch up when
  you come back from an episode: until now the one you had just finished was still offered as the
  next, and its tick did not appear until the app was restarted. 4.8.5 put the mechanism in place;
  0.2.7 is the half that lives on the television, and this release is the only thing that tells
  anyone it is there.
- **The television setup guide now says to restart the box after installing the TV app**, and why.
  Installing an app leaves an Android television busy optimising code and reclaiming memory, and
  on boxes that hand playback to their own player that can end CineDock during the first thing you
  play — which looks exactly like a fault in the new version. A restart clears it.

## 4.8.5 — 28 August 2026

A film no longer freezes part-way through. The TV app is unchanged at 0.2.6.

- **The picture no longer stops in the middle of a film or episode.** When a television's own
  player fills its buffer and then reads nothing for a quarter of an hour, the connection behind
  it can be dropped with part of the file still to come. CineDock had no answer to that: the
  picture simply stopped, and only skipping forward brought it back. It now re-opens the file at
  the exact byte it had reached and carries on, so the player never sees the join. Reproduced and
  measured before release: an eighteen-minute silence mid-film, the connection killed with 380 MB
  still owed, and every byte delivered intact.
- **"More like this" works again for anyone signed in.** On Plex, a viewer who signs in with a PIN
  saw an empty More Like This row on every film and programme, permanently — and each visit to a
  series page silently began a scan of the whole library whose result was thrown away when the
  page finished loading. Only the owner's own profile was unaffected, which is why it went unseen.
- **Playback links and error handling.** A playback link now expires once it has gone unused for a
  while, instead of living as long as the app was running — and a link in the middle of delivering
  a film is never touched. When a media server refuses a request, CineDock passes on what it
  actually said instead of reporting a generic failure. A media server's own credentials are no
  longer sent on if a request is redirected to a different machine, port, or an unencrypted
  connection.
- **Televisions still on TV app 0.2.4 or 0.2.5 are now offered 0.2.6** — the release that fixes
  the app closing at the end of an episode. 4.8.4 was still pointing at 0.2.5, which does not
  contain that fix.

## 4.8.4 — 27 August 2026

A remote can mark one episode watched again. The TV app is unchanged at 0.2.5.

- **Marking a single episode from the remote.** On a series page, ▶ on a highlighted episode
  steps onto the episode's own ✓ tick — the card stays lit beneath it — and OK marks that one
  episode watched or unwatched. ◀ steps back to the episode; OK on the episode itself still
  plays it. This route had been missing since the one-page series redesign in 4.6.0: only a
  keyboard's W key and a mouse click survived, so a television remote had no way to correct a
  single episode. The tick is deliberately unlike the season control in the button row, so one
  episode can never be mistaken for a whole season.
- The television Help's "Marking watched" topic and the cinedock.tv guide now describe the new
  grammar.
- **Televisions still on TV app 0.2.4 are now offered 0.2.5** — the update released earlier
  today with WebView-recovery and crash-reporting improvements.

## 4.8.3 — 27 August 2026

Help worth the name. The TV app is unchanged at 0.2.4.

- **The television's Help now carries the full guide.** Every topic screen holds its section of
  cinedock.tv/guide word for word — thirteen topics, from the remote to Requests — with Up/Down
  scrolling the longer ones, and Back returning to the topic you came from.
- **The Help page leads with the route to the real thing:** the guide's address with a QR code
  beside it, so help is point-your-phone-and-you-are-there.
- Pages that depend on something say so large: a TMDB key for biographies, Seerr for Requests,
  local trailer files for reliable trailers on a television.

## 4.8.2 — 27 August 2026

A faster series page, a Help worth the name, and CineDock stops curating. The TV app is unchanged
at 0.2.4.

- **The curated shelves are gone.** Hidden Gems, Top by Actor or Director and Top from a Studio
  have been removed, on a simple principle: your collections are yours to make, and CineDock does
  not curate for you. Recently Watched and Playlists stay — they surface the server's own records —
  and the Seasonal shelves are untouched. A removed shelf simply leaves Home; everything else in a
  saved arrangement stays where it was.
- **Help now covers the whole application.** The television's Help walks every screen — Remote
  basics, Who's watching, Home, Home shelves, Seasonal, Collections, Watchlist, Browse & Search,
  More Info, Playback and Requests — in the same order and words as the rewritten guide at
  cinedock.tv/guide.
- **A series page opens from Continue Watching without the long pause.** On Plex, More Like This
  rebuilt a whole-library inventory inline when its six-hour copy lapsed — ten seconds on a large
  library. It now refreshes behind the request, and Continue Watching tiles prefetch the page OK
  actually opens.

## 4.8.1 — 26 August 2026

Three fixes from 4.8.0's first evening in real use. The TV app is unchanged at 0.2.4.

- **Home's Continue Watching advances by itself.** Watch an episode and the row stayed on the one
  before until you signed out and back in — it refreshed only in the seconds after the player
  closed, before the server had advanced its own On Deck. It now keeps asking for up to two and a
  half minutes and stops the moment the row moves.
- **A deleted library leaves the menu on the next request.** Home is cached for ten minutes, so a
  library deleted on the server could keep its tab well past its funeral. The cache now checks the
  server's library list first and rebuilds immediately when it changed.
- The television help row is now simply **Help**, and the browser card that opens the full
  cinedock.tv guide is **User guide**.

## 4.8.0 — 26 August 2026

Five features and one look. The TV app is unchanged at 0.2.4 — it loads all of this from your
container, no new APK needed.

- **Protected profiles are honoured on Emby and Jellyfin.** A profile with a password on the server
  is asked for it on the Who's watching screen, like a Plex PIN; profiles without one walk straight
  in. Choosing a profile now talks to the server as that user, so per-user library visibility and
  parental limits are enforced by the server itself.
- **A Requests tab, when you run Seerr.** Connect Overseerr or Jellyseerr once in Settings and a
  Requests tab appears: search for anything and press Request — Seerr forwards it to your Radarr or
  Sonarr. No Seerr, no tab.
- **Seasonal shelves.** Around each occasion a themed shelf drawn from your own library appears by
  itself — Fright Night at Halloween, 'Tis the Season at Christmas — and in the days around the
  occasion Home dresses for the party: seasonal featured titles and a backdrop framing the
  billboard. One toggle in the Home-shelves picker switches shelf and look off together.
- **Settings rebuilt.** On the TV: a small D-pad screen — Home shelves, Who's watching, a built-in
  How to use CineDock guide, and a QR code that hands setup to a phone or computer. In a browser:
  what you are connected to, the optional extras, and a Report what I watch switch that no longer
  requires re-running setup. The full guide lives at cinedock.tv/guide.
- **The menu bar scales, and the app introduces itself.** Libraries that do not fit fold behind a
  More entry; on television the wordmark moves to a boot splash — the emblem performs, then the
  name — shown only when there is genuinely loading to cover.
- **One colour scheme throughout**, one selection ring everywhere (the profile picker previously
  had none), true circles on the series page, and the setup wizard finally in CineDock's own
  colours.
- **Back undoes one layer, everywhere.** Choosing a subtitle then pressing Back closes the menu —
  the film keeps playing. In the shelf picker, Back puts a carried shelf down first.

## 4.7.1 — 25 August 2026

Two faults in television series, both reported in use. The TV app is unchanged at 0.2.4.

- **A finished episode shows as watched straight away.** The tick always reached the server, but the
  episode list open behind the player kept the card it was drawn with, so you had to leave the
  programme and come back. It now refreshes from the server when the player closes — and keeps
  looking for up to two and a half minutes, because playback on a Fire TV is not driven by CineDock
  and progress arrives on a two-minute beat.
- **A series resumes where you were, however you reached it.** Continue Watching carried the exact
  episode; arriving from search, a shelf or Browse lost it and started from episode one. Play now
  goes to the same episode, and the button says which — "Resume S1 E2" rather than "Play".
- The brief "what's new" notice on first launch after an update has been removed: too quick to read,
  and its text had to be rewritten by hand each release, so it announced the previous one.
- A series' action icons now match a film's exactly.

## 4.7.0 — 24 August 2026

**Collections.** The Fire TV / Shield / Zidoo app is unchanged at 0.2.4 (`versionCode 6`).

- **Seasonal shelves.** One shelf that appears only inside its season and is named for it —
  *'Tis the Season*, *Fright Night*, *Love Is in the Air*, *Hop To It* and *Gather Round* — showing
  the films you already own that belong to it. Matching is by TMDB id, never by title, so *The
  Snowman* (2017), a crime thriller, cannot arrive in place of *The Snowman* (1982). Outside every
  window there is no shelf at all rather than an empty one. The lists ship inside the image; nothing
  is sent anywhere.
- **Four more kinds of shelf:** Recently Watched, Top by Actor or Director, Top from a Studio, and
  your Playlists — on Emby, Jellyfin and Plex.
- **Collections now appear when you search**, and open the collection rather than an information
  page it does not have. The shelf picker has a search box of its own, which matters if you have
  hundreds.
- **Every smart shelf rotates.** The selection is steady through the day, different tomorrow, and
  different for each person in the house. It used to change on every visit, which moved a card under
  your thumb.
- **Short and Sweet has been removed.**
- **Fixed — a viewer's profile now restricts what they can play, on Emby and Jellyfin.** Choosing a
  profile changed which My List you saw and nothing else, so a child's profile could still play a
  title that profile is not allowed. It cannot now, and a refusal says so plainly instead of
  suggesting you try again. Plex was never affected.
- A television series' buttons are now the same icons a film has, and episode synopses are no longer
  cut off mid-sentence — the focused episode scrolls its own text after a pause.
- Jellyfin owners: the library scan behind the seasonal shelf takes about a third of the time, and
  no index is ever built while you wait for Home.

## 4.6.2 — 22 August 2026

**A maintenance release. Nothing changes on screen**, and the Fire TV / Shield / Zidoo app is
unchanged at 0.2.4 (`versionCode 6`).

- The container and the Windows and Mac editions are back on the same version number, where they
  were before 4.6.1. That release was a Windows-only fix published without a matching container,
  which briefly made "which version am I on?" a question with two answers.
- Behind the scenes, the version number now lives in a single file that every part of the build
  reads, rather than being written into nine separate places. Forgetting one of those nine is what
  made the 4.5.0 release fail after it had already published.

## Desktop 4.6.1 - 21 August 2026

**Windows and Mac editions only. The container stays at 4.6.0 and needs no update.**

- The tray menu's labels are visible again. On Windows the right-click menu appeared with its items
  working but no text on them, so there was no way to tell what any of them did.

## 4.6.0 — 21 August 2026

**Television series, seasons and episodes now live together on one page.**

- Programme details and actions sit beside the fixed, sound-on trailer window instead of being
  stranded at the top-left of the screen.
- Season buttons open their episodes directly, and episodes use wide still images with clear
  watched and focus states.
- Cast, extras and an owned-library **More Like This** shelf remain available further down the page.
- The old **More** prompt and its empty gap are gone. **Remove from Continue Watching** now has a
  centred row of its own so the main action row stays tidy.
- Film pages are unchanged.
- CineDock can now show a quiet, local-only notice when a newer TV app is available. It does not
  add a cloud service or send viewing information anywhere.
- Windows and Mac: running a newer build now replaces an older one that is still sitting in the tray, instead of reopening the old version - so upgrading is once again simply "run the new file". Closing the window for the first time now says, once, that CineDock keeps running in the tray. The tray menu has gained a Help & user guide item.
- Container, Windows and both macOS editions are now 4.6.0. The separately versioned TV app is
  unchanged at 0.2.4 (`versionCode 6`).

## 4.5.1 — 20 August 2026

**The desktop upgrade notice now takes you to the update.** 4.5.0's "Upgrade available" chip
announced a newer build but was not clickable, and older desktops' Settings link pointed at the TV
app's page. The chip now opens the right release page when clicked. Desktop editions only —
containers never show the notice, and nothing else changes.

## 4.5.0 — 20 August 2026

**Collections, and a Home that belongs to the viewer.**

- **Collections merged across libraries.** A collection split over several libraries — the same
  franchise in Films, TV and a box-set library — is now one shelf, with a line saying where its
  titles came from. Works on Emby, Jellyfin and Plex.
- **A Collections tab that is the chooser.** Pick what appears on Home and in what order, from
  everything your server offers — your own collections, genres, library rows and CineDock's
  built-in shelves. Collections you make yourself arrive switched on; anything CineDock guessed at
  arrives off and marked New, so Home never rearranges itself behind you.
- **Home is per viewer.** Each profile keeps its own arrangement.
- **Continue Watching can be moved or switched off.** It stays first by default but is no longer
  locked there; switched off, it returns to the top of the picker so it is easy to find again.
- **Desktop editions announce a newer build beside the version number** in the header, instead of
  only in a line inside Settings.
- Fixed: changing shelves could leave Home showing the old arrangement for up to ten minutes;
  switching Continue Watching back on needed a full reload; row headings sat under the selection
  glow of the row beneath.
- Television polish: a lighter selection band, menus as words rather than chips, and a quieter
  watched tick. Browsers, phones and the TV app (0.2.4) unchanged.

## 4.4.0 — 19 August 2026

**The More Info screen, finished — and a line drawn under 4.3.4 and 4.3.5.** Those two shipped the
redesigned ten-foot info screen; four defects found on a real television the same night pulled them
back within hours. 4.4.0 fixes all of them, fixes what was found checking the fix, and adds the
identity the page was missing. Browsers and phones are unchanged; the TV app is unchanged (0.2.4).

**Fixed (television)**
- The info-screen trailer is now seen, not only heard: on Fire TV the clip played on a hardware plane
  behind the page and the rounded, clipped box never left a hole for it. It now plays in a fixed
  layer over the box, exactly as the row previews always have. No "TRAILER" label.
- Up on a film no longer marks it watched: the ▲ shortcut belongs to the season and episode screens
  only; on the detail screen Up just steps out of the cast rail.
- The Spotlight artwork no longer vanishes after an info screen; the billboard comes back intact and
  its trailer resumes.
- Browse All: the A–Z rail is no longer a dead end; Home from the menu really goes Home; deeper amber
  selection and a slightly enlarged selected poster, so it reads over pale art.
- Plex "Recently Added" shows the programme, not "Season 1" / "Season 18".
- Confirm dialogs open in silence and the trailer returns afterwards; backgrounding the app stops the
  info-screen clip.

**New (television info screen)**
- Clearlogo from your server replaces the typeset title (Plex, Emby, Jellyfin); type stays if none.
- Ratings with their source — IMDb, Rotten Tomatoes critic/audience, TMDB or the plain star — only
  what the server recorded.
- Plex-style action buttons; the director's portrait; the Dolby mark on Dolby badges.

Known and unchanged: on Emby and Jellyfin the info-screen trailer plays only for titles with a local
trailer file; Jellyfin's first Home load is slow.

## 4.3.5 — 18 August 2026

**Completes the redesigned More Info screen released in 4.3.4 earlier the same day.** The trailer
described in that release did not actually play on a television. This fixes it. Nothing else is new.

- **The trailer on the info screen now plays.** In 4.3.4 it was built and guarded but held behind a
  check on a flag that the Plex connection never sets, so on Plex it could never start at all, and
  on Emby it started for only about a third of films. Measured across 25 films on each: Plex
  reported "has a trailer" for none of them while a real trailer existed for 20; Emby agreed with
  itself, 9 and 9. The screen now simply asks for the trailer, exactly as the main billboard has
  always done. Sound on, plays once, still starts after a short pause so browsing stays quiet, and
  still stops the moment you press Play, open the episode list or leave the page.
- **The TRAILER badge follows what is actually playing**, so it no longer stays hidden during a
  trailer or appears when there is none.
- **Audio badges drop the technical qualifier**: `5.1(side)` now reads `5.1`.

Browsers and phones are unchanged, and the Fire TV / Shield / Zidoo app is unchanged (0.2.4).

## 4.3.4 — 18 August 2026

**The More Info screen has been redesigned for televisions.** Browsers and phones are unchanged, and
the Fire TV / Shield / Zidoo app is unchanged (0.2.4 remains current) — this is a container update
only.

- **The whole page fits one screen.** It used to run to one and a half screens for a film and over
  three screens for a long-running series, so Cast, Extras and Episodes sat below the fold. Nothing
  is hidden now, for a film or a twenty-season series alike.
- **It reads from the sofa.** The large picture that took nearly two-thirds of the screen height is
  gone; the artwork is dimmed behind the page and the moving picture is boxed, so text never sits on
  top of a picture. The description is noticeably larger, and the layout uses the full width of the
  screen instead of leaving a third of it empty.
- **Media information is shown** — resolution, HDR or Dolby Vision, video codec, frame rate, and the
  audio format with its channel layout — for a film and for each individual episode. Only what your
  own server reports is shown; nothing is guessed.
- **Director, studio and country** are shown where they are known.
- **Seasons and episodes have their own screens.** The season picker opens on the season you are
  actually watching, marked "You are here", and the episode list opens on the next episode you have
  not seen, marked NEXT. Each season shows its own artwork. Pressing OK on an episode plays it.
- **Marking things watched is now obvious.** Up marks a film, a season or a single episode watched
  or unwatched, and the screen says so. It was always possible; nothing told you.
- **The two actions that cannot be undone now ask first** — marking a whole season watched, and
  removing a title from Continue Watching — with the safe answer already selected.
- **A trailer plays, with sound, on the info screen** when your server holds a trailer file for that
  title; otherwise the still image stays. It starts after a short pause so browsing stays quiet, and
  it stops as soon as you press Play, open the episode list or leave the page.
- Fixed: the close button in the corner could never be reached with a remote control. It is hidden
  on televisions, where Back has always closed the page; mouse and touch keep it.
- Fixed: opening the info screen could leave the main billboard trailer playing behind it, so two
  soundtracks played at once.

## Fire TV / Shield / Zidoo app 0.2.4 — 18 August 2026

A new APK. Installs over any earlier version in place (same signing certificate); your saved
CineDock address is kept.

- **Zidoo players are now supported.** On a Zidoo, pressing Play opens the film in the box's own
  player instead of CineDock's built-in one, so HDR / Dolby Vision, lossless audio passthrough and
  frame-rate switching behave exactly as they do for the box's local files. Your resume position is
  carried in, the finishing position is carried back to your media server, and a finished episode
  offers the next one. Nothing extra to install on the box (no PlexToZidoo or ZidooPlexMod), and
  nothing to configure. Tested on a Zidoo Z9X 8K; other Zidoo models with the same player are
  expected to work but are untested.
- On Fire TV, Shield and every other device the app behaves exactly as 0.2.3 — the Zidoo path is
  used only when a Zidoo player is present.
- Needs container 4.3.3 or later for the interface to display correctly on a Zidoo (below).

## 4.3.3 — 18 August 2026

Zidoo support release for the interface; no new features for other devices. Pairs with app 0.2.4
above.

- The interface now displays correctly on the Zidoo Z9X's built-in browser engine (an older
  Chromium). Two things were wrong there: CineDock mistook the Zidoo for a desktop computer (it
  reports a mouse-style pointer and carries no "Android TV" marker) and showed it the desktop layout;
  and that engine lacks a few newer layout features, so posters in the rows were invisible until a
  card was selected. Both fixed — the TV app now always gets the television layout, and the page
  detects the missing features and uses exact equivalents. Fire TV, Shield and browsers are
  unaffected (verified identical layout).
- Help page and README: Zidoo Z9X 8K added to the tested devices; the old "Zidoo not supported"
  warning replaced. Download links now point at the latest app release.

## 4.3.2 — 17 August 2026

Performance release; no new features. The Fire TV / Shield app is unchanged (0.2.3 is current).

- Fixed the long black wait on first launch. On Plex, building the Home screen asked the server for
  its whole personalised hub set, which Plex computes slowly when it has been idle (measured 10.5 s
  cold) — almost all of the 12–15 seconds a new Fire TV Stick waited for Home. "Recently Released"
  now comes straight from the movie libraries; the row keeps the same titles in the same order.
- Home is never rebuilt in front of you when any copy exists: an expired copy is shown at once and
  refreshed in the background, and Home is pre-warmed a few seconds after the container starts.
  Measured on a Fire TV Stick with an empty cache: whole first screen in under a second, from 15.

## 4.3.1 — 16 August 2026

Bug-fix release; no new features. The Fire TV / Shield app is unchanged (0.2.3 is current).

- Removed a leftover bar that CineDock never used: on a TV app's first three launches an empty navy
  band with a blue line sat over the top menu for up to 45 seconds. New installs saw it every time.
- Fixed the Search and Requests pages opening with their heading and input partly under the header.
- The in-app help page now points at the new support page, cinedock.tv/support.

## Fire TV / Shield app 0.2.3 — 16 August 2026

A new APK. Installs over any earlier version in place (same signing certificate); your saved
CineDock address is kept.

- Fixed the app closing mid-film on 1 GB Fire TV Sticks (Fire TV Stick HD): the player could run
  out of memory because the app was limited to 128 MB of Java heap while holding both the
  interface and up to three minutes of buffered video. The app now requests the large heap and,
  on low-memory devices, buffers 30–90 seconds instead of 50–180 seconds.
- The container is unchanged; the interface still comes from it, so this APK does not need
  reinstalling for container updates.

## 4.3.0 — 16 August 2026

Major feature release: browse your whole library.

- Added **Browse All** — every library opens as a full poster grid of its entire contents, sorted by
  Title A–Z, Recently added, Release date or Rating, with an Unwatched filter and a genre filter.
  The grid is paged and windowed so a 15,000-title library stays usable on a Fire TV Stick.
- Added an **A–Z rail** for jumping straight to any letter; offsets come from the media server, so a
  jump to T lands on the first T.
- Added a **Genres** page listing every genre a library actually contains, with title counts and
  artwork, opening straight into the filtered grid.
- Added **See all** on repeatable-query rows (New Releases, Recently Added, each genre): press Left
  from the first tile of a shelf, or choose the card at the end of the row.
- Added a library sub-menu as a second line of the top menu carrying Browse All and Genres.
- All of the above work on Emby, Jellyfin and Plex, verified against each; the letter index sums
  exactly to the library total on all three.
- Every tab now uses the inset billboard composition Home already used.
- `?tv=1` / `?tv=0` / `?tv=auto` on the address force or restore the ten-foot layout.
- Fixed, from testing on a real Fire TV Stick: the A–Z rail sitting inside the television's
  overscan crop; "#" and "A" falling off the top of the rail; the grid opening a fifth of a
  screen down; the "you are here" letter lagging one behind the selection; the billboard trailer
  playing invisibly while focus was on the library menu; header controls running under the rail.
- CineDock TV app unchanged (0.2.2) — it loads the interface from the container, so existing
  installs pick this up on next launch.

## 4.2.1 — 14 August 2026

- Fixed Plex poster and backdrop delivery: the photo-transcode request now always supplies both
  width and height, so artwork arrives at the requested display size instead of silently falling
  back to full-resolution originals (measured 96.9% smaller posters, 93.0% smaller backdrops;
  shelves paint markedly faster on television devices).
- Versioned the artwork cache key so previously cached full-resolution images are not served after
  the fix.
- Wired the Hidden Gems and Short and Sweet smart collections into the Plex Home screen; the
  recipes shipped in 4.2.0 but were only reachable from Emby and Jellyfin.
- Enabled the "Create CineDock smart collections for me" Settings checkbox for Plex owners and
  removed the stale "(coming to Plex)" notice.

## 4.2.0 — 13 August 2026

Major feature release.

- Added chapter preview images for media available through a read-only local media mount. CineDock
  bundles ffmpeg, discovers common mount layouts automatically and keeps generated images in a
  size-capped cache. Existing Jellyfin trickplay support remains available.
- Added CineDock-managed **Hidden Gems** and **Short and Sweet** smart collections across Plex, Emby
  and Jellyfin, with balanced results from multiple libraries.
- Promoted Watchlist to a first-class top-navigation destination and removed the duplicate Home
  shelf and poster/Spotlight controls. Items can still be added or removed from More Info.
- Retained the faster Plex artwork delivery introduced in 4.1.7.

## 4.1.7 — 12 August 2026

- Fixed Plex poster requests downloading the full original artwork when a small poster was needed.
- Routed Plex artwork through the photo transcoder, reducing a measured 4.8 MB poster to about
  33 KB and removing the recurring 20–30 second delay while television shelves filled in.
- Preserved a fail-soft fallback so artwork still appears if a Plex server cannot transcode it.
- Kept Emby and Jellyfin artwork handling unchanged because those servers already honour their
  requested image size.

## 4.1.6 — 11 August 2026

- Restored transparent navigation over Spotlight artwork at the top of Home, Films and TV.
- Made navigation and the poster-bleed mask turn true black while browsing shelves and on pages
  without a Spotlight.
- Removed the television-only font clamps that caused inconsistent sizing at 720p, 1080p and 4K.
- Adopted field-tested television proportions for posters, rows, navigation
  spacing and library Spotlights while retaining CineDock's gold identity and inset Home layout.
- Corrected device guidance: Fire TV and NVIDIA Shield are identified as tested; other Android TV
  and Google TV devices are described as expected to work but untested; the incorrect Zidoo support
  claim was removed.

## 4.1.5 — 11 August 2026

- Deduplicated simultaneous section requests so the same library work is not repeated in flight.
- Began warming Films and TV after Home becomes usable, reducing the delay on first opening them.
- Rendered large browser libraries progressively in four-shelf chunks instead of constructing every
  card before showing the page.

## 4.1.4 — 10 August 2026

- Added the approved inset Spotlight presentation on Home and persistent true-black navigation with
  a solid shelf mask.
- Improved person biographies, filmography grid navigation and Back history from an actor to the
  previously selected film or series.
- Made labels, dates and profile reporting clearer and more accurate.
- Revised public setup and no-media guidance.

## 4.1.3 — 9 August 2026

- Closed the remaining delayed row-preview race so a trailer lookup that finishes after CineDock is
  backgrounded cannot create media or restart sound over another app.
- Restricted container-stored Plex, Emby and Jellyfin credentials to their matching configured
  server addresses; a browser-supplied address can no longer receive a stored server secret.
- Restricted relayed Plex HLS manifests, segments and redirects to the configured Plex origin so a
  Plex token is never forwarded to a foreign host.
- Repaired the container-configured Plex path: a blank candidate list now uses the configured Plex
  address, and Home-user/PIN switching can use the stored owner token without exposing it to the
  setup page.
- Bound Plex account-link polling and QR codes to the browser session that started them, and
  cancelled abandoned polling when the wizard is closed or the server type changes.
- Preserved TMDB, progress-reporting and collection preferences when changing server or user.
- Added clear handling for servers that return no selectable users.
- Made container publication run the complete test suite and a built-image smoke test before
  publishing multi-architecture images from an immutable release tag.

## 4.1.2 — 9 August 2026

- Added visibility lifecycle handling so active Spotlight and row trailers stop
  immediately when CineDock is backgrounded. The remaining in-flight row lookup race was closed in
  4.1.3.
- Added the boot-hidden media sweep for Android TV WebViews opened without foreground visibility.

## 4.1.1 / CineDock TV 0.2.2 — 9 August 2026

- Added container fields for Plex, Emby and Jellyfin server addresses and credentials, plus TMDB,
  so configured servers can be selected without retyping credentials on the television.
- Improved the television setup wizard's focus visibility, user selection and single-user flow.
- Added secure Plex account linking and clearer TV guidance; account linking remains the fallback
  when a stored Plex-token profile does not open directly on NVIDIA Shield.
- Expanded plain-English setup, trailer, extras and supported-device guidance.
- Published CineDock TV version code 4 with the permanent signing identity used by earlier releases.

## 4.1.0 / CineDock TV 0.2.1 — 8 August 2026

- Reworked Spotlight with a full-bleed presentation.
- Balanced Spotlight choices across releases, anticipated titles and the wider library instead of
  simply mirroring the first shelf.
- Let real trailers run to completion; static artwork advances after 25 seconds.
- Added left/right Spotlight browsing, OK for More Info and right-click for the next title.
- Improved cast biography loading with staged rendering and caching.
- Added the shelf-first phone companion layout without changing the television/desktop layout.
- Replaced the obsolete `BETA` label with the running container version.
- Made CineDock TV claim music audio focus during cold launch and resume so the first trailer does
  not remain silent until a D-pad event.
- Restored self-hosted Spotlight trailers in CineDock TV after a retired Samsung/Tizen flag had
  incorrectly disabled them whenever the native TV bridge was detected.
- Added a user guide explaining recognised trailer and extras layouts, playable sources, television
  limitations and media-server rescanning.

## 4.0.2 / CineDock TV 0.2.0 — 7 August 2026

- Added Plex alongside Emby and Jellyfin, including household users, watch state and collections.
- Added CineDock TV playback with native audio-track, subtitle, surround and HDR handling.
- Added television D-pad navigation, guarded exit and public TV setup/help guidance.
- Published matching AMD64 and ARM64 container images to GHCR and Docker Hub.

## 4.0.1 — 7 August 2026

Initial public launch through Unraid Community Applications.

- Made CineDock installable from the Unraid Apps tab using the public container and persistent
  configuration storage.
- Verified a clean Community Applications installation and first-time connection flow.
- Made **Get CineDock on my TV** the first Settings item so owners could find the television download
  and illustrated setup guide immediately after configuring the container.
- Added structured public support forms for Docker/setup, TV playback and feature requests.
