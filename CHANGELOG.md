# Changelog

## v1.4.14
### Fixed
- Artist discography (list view): the line under each release ("Album • 2025 • 30 songs") was white on white in the Light scheme. It takes the scheme's text colour now, with a single dot between its items.
- "Add to playlist" sheet: hovering "Done" turned the black button white, white text on white, in the Light scheme. The button stays dark on hover, a touch softer. Lyrics' "Sync" button gets the same fix.
- Full-screen view: Lyrics' "Sync" button (shown once you scroll the lyrics) sat behind the player capsule. It floats above it now, as it already did in the Lyrics page.
- macOS (Spotify 1.3.13): Spicetify 2.46.7 has no macOS name for the classes of the header band (#8, dynamic colours on) and of the header's separators, so on the latest Mac build the band could come back and the profile showed "• •" again. Both are found without class names now, on every platform.

## v1.4.13
### Fixed
- Profile page: the tinted band under the header was still there for accounts with Spotify's dynamic colours on (#8). Spotify then draws the band another way, with a gradient built from the header's colour, which v1.4.12 did not cover. It is gone too now, on every page that has it, in Dark and Light.

## v1.4.12
### Fixed
- Profile page: a tinted band ran under the header, behind the settings and "..." buttons, and in the Light scheme it was dark, with those buttons nearly invisible on it (#8). The band is gone: the page colour runs on from the header, in Dark and Light.
- Profile page: on some builds the stats line showed two dots between each item ("• •"). It shows one.

## v1.4.11
### New
- The theme's version shows in the accent dot's tooltip ("Accent colour · v1.4.11"), to check which one you run when reporting a bug.

### Fixed
- macOS: a second capsule still went round the bell / friends capsule and the profile photo (#7). Spotify's class name for that capsule lands on the box holding the photo on some macOS builds. The two capsules are no longer found from Spotify's class names or from their place in the bar: the theme tags them from the buttons they hold, and the box holding the photo is always kept clear.

## v1.4.10
### Fixed
- Spicy Lyrics' notices (the terms shown at startup, among others) were a purple card with glass boxes inside it: the heading, the text and the buttons row each got a frame of their own, and the text touched their edge. The notice is one glass sheet now, like the other dialogs, in the scheme's colours, with the accent on its main button.

## v1.4.9
### Fixed
- Right-click and "..." menus had lost their blur since Spotify 1.3.10: the page showed through them sharp and hard to read (#5). Spotify now puts a scroll shadow and a drop-shadow filter on its menus, which hid the theme's blur. The menus are frosted glass again, with the same transparency as before.
- The "Add to playlist" sub-menu of the right-click menu was a glass list inside an opaque frame (#5). The whole sub-menu is one glass pane now.
- Confirm dialogs ("Already added", and the others like it) had black text on the dark glass (#6): Spotify draws them for a white card. They take the scheme's colours now.
- macOS: the profile photo broke out of the bell / friends capsule (#7). The capsule is now found from the profile button, whatever the depth of the top bar.

## v1.4.8
### Changed
- Listening activity: the icon next to a friend who is playing something right now is animated, like the "now playing" bars next to your own track, in the accent colour.

### Fixed
- Light scheme: hovering a cover in the library, or a friend's photo in Listening activity, showed a black play glyph on the dark veil, nearly invisible. It is white now, in both schemes.
- "Playing on <device>" was a full-width band in Spotify green under the player. It is a small glass pill centred above the player now, its icon and text in the accent colour.
- The play button of search's top result sat in an accent square: Spotify 1.3.10 moved the play button's marker to a square cell around it. Only the round button is painted now.

## v1.4.7
### Fixed
- Hovering the Marketplace icon in the top bar cut its round button into a square: Spicetify keeps custom links in a scroller exactly as big as the button, which clipped it when it grew. The button now has room around it, keeps its full circle on hover and gets back the soft shadow of the other controls. Nothing moves, and the page under the bar still takes its clicks.
- The animated "now playing" bars next to the playing track stayed Spotify green whatever the accent (#4). They take the accent colour now, animated or still. The white bars over cover art stay white.

## v1.4.6
### New
- Each scheme remembers its own accent: pick Green in Dark and Blue in Light, and the sun / moon button brings back the right one every time, after a restart too. A scheme you never picked an accent for follows the current one, as before. Choices saved by earlier versions load as they were.

### Fixed
- Every floating container was reviewed, in Dark and Light, for glass that was only half there:
  - Dialogs (Marketplace settings, extensions' pop-ups): once the Marketplace had been opened, its stylesheet put an opaque frame around the glass sheet. The frame is clear now.
  - "Sort by / View as" menus (library, playlists): two separate glass boxes and an opaque grey view switch. One pane now, with a hairline between its two sections.
  - Tooltips and toasts were opaque. They wear the glass now, on Windows and macOS.
  - The Marketplace's sort box was an opaque field over an opaque list. Both are glass now, like every other menu.
  - The search field of the "Add to playlist" sub-menu is a pill, like the one in the sheet.

## v1.4.5
### Fixed
- While search suggestions were loading, their panel was an opaque grey box: Spotify shows the loading state in a different container. It now wears the same glass as the loaded suggestions.
- The "Add to playlist" sheet (the + next to the playing title) was a glass list inside an opaque frame. The whole sheet is one glass pane now, and its search field is a pill like the one in the top bar.
- Checked on Spotify 1.3.10 (Windows and macOS).

## v1.4.4
### New
- Accent switch: a coloured dot sits first in the bell / friends capsule, the mirror of the Light/Dark button. Clicking it opens a glass pill with the six accents (Red, Pink, Orange, Blue, Purple, Green); the whole app follows, in Dark and in Light, and the choice is remembered. Works with the mouse and the keyboard (arrows, Escape).

### Fixed
- Hovering the play/pause button hid it in the Light scheme: Spotify painted its own near-white disc under the white glyph. The disc keeps its colour on hover now.

### Changed
- The theme is now licensed under the GNU General Public License v3.0 (previously MIT).
- New README: banner, before/after and accent animations, install guide and FAQ.

## v1.4.3
### Fixed
- Right-click and "..." menus were almost opaque next to the rest of the theme (14px blur, dense tint). They now use the same sharp glass as the search suggestions and the top bar controls, so the page shows through them. Dialogs keep their denser glass.

## v1.4.2
### Fixed
- The right panel had rounded corners against the window edge (added by Spicy Lyrics), which showed white notches in the Light scheme. It is square again.
- Search suggestions use the same sharp glass as the rest of the theme (4px blur instead of 14px), like the search field above them.
- The last rows of a page, the library and the right panel were hidden under the player and could not be clicked. Every page now scrolls far enough to clear it, and the three columns stop at the same height above the player.
- The library and the right panel could not be resized: with no gap between panels, their grips were 0px wide. They are grabbable again.
- Home's large video cards ("Made for you", playlist promos) had dark titles over their dark video in the Light scheme. They are light again.
- With Spicy Lyrics, the right panel's secondary text (credits, tour dates, "Show all") was dark on its dark background in the Light scheme. It is light again.

## v1.4.1
### Fixed
- macOS: the Light/Dark button did not show up. Spicetify's top bar API looks for class names the macOS build doesn't have, so the theme now places the button itself, next to the back and forward arrows (#3).
- Switching scheme in the Marketplace kept the colours forced by the button until a restart. The new scheme now applies right away.
- Icons in the top bar capsules are spaced evenly: the sun no longer sits against the rim.

## v1.4
### New
- Light/Dark switch: a button in the top bar flips the current scheme to its twin (`Dark-Orange` becomes `Light-Orange`) and keeps your accent. The choice is remembered across restarts.

### Changed
- Cleaner top bar: no more full-width glass slab. The bar is solid in the page colour and the glass lives on the controls: back / forward / theme buttons share one capsule, so do the bell and friends buttons, and the search field and round buttons get the same lit rim.
- Sticky bars are solid too: a page's title bar (play button and name), the track list column header and the filter bars on Home and on search results meet without a seam and fade out below the last one.
- Sharper liquid glass: the player and the controls blur much less (4px instead of 18px) and tint less, so you can see what is underneath. The edge catches the light all round. Menus and dialogs, which carry text, keep a stronger blur and a denser tint.
- On the lyrics page, the blurred cover now runs up behind the top bar, and the lyrics fade out under it.

### Fixed
- Notification dots on the bell, on the profile photo and in the What's New feed were grey. They take the accent colour now.
- Rows showed through a playlist's title bar while it faded in, and between the title bar and the column header.
- Grey square behind the Marketplace button.
- macOS: the top bar's glass capsules, the round Marketplace button and the solid filter bar on Home did not apply, because Spotify's class names differ on macOS. They now match on structure.

## v1.3.1
Fixes for Spotify 1.3.9 and Spicetify 2.46.7, which renamed some internal classes.

### Fixed
- Play buttons showed as permanent accent squares on the Home shortcuts. They are round again and only appear on hover.
- Artist and profile photos were square in search results. They are round again.
- Cards lost their hover background.
- Entity titles lost their halo over hero photos on the Light scheme.

### Changed
- Artist and profile cards are now found by their `spotify:artist:` / `spotify:user:` id, which does not change between Spotify updates.
- Card and title rules accept both the old and the new class names, so the theme works with older Spicetify versions too.

## v1.3
### New
- Accent colours: Pink, Orange, Blue, Purple and Green, for both Dark and Light. Red stays the default.

### Fixed
- The "Added to queue" toast went under the player.
- White line on the search bar when focused.
- Home and Marketplace buttons turned white on hover.
- The "..." menu dots on Windows were off-centre in their pill.

## v1.2
### New
- Clearer liquid glass: lighter tint and blur, lit rim and soft sheen.
- Listening activity: the friend who is playing now stands out.

### Fixed
- Context-menu sub-menus were cut off.
- Fullscreen lyrics stayed stuck at the top.
- Square corners on the title bar and the library.
- Dark gap under the filter chips on Home.
- 1px line under the top bar.
- Page scrollbar thumb always visible and at least 64px tall.

## v1.1
### New
- Complete Light scheme, lyrics and fullscreen views included.
- Glass search suggestions and results filter bar.
- Brighter lyrics background.

### Fixed
- Canvas videos fade into the page.
- Flat colour background in the fullscreen view.
- Unreadable text in the Light scheme.
