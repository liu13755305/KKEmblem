<p align="center"><img src="./docs/images/kkemblem.png" width="68" alt="KKEmblem"></p>

<h1 align="center">KKEmblem</h1>

<p align="center">GBA Fire Emblem recompiler · Windows / Android</p>

<p align="center"><a href="https://github.com/liu13755305/KKEmblem/releases">Download KKEmblem</a> · <a href="#index">Features</a> · <a href="#start">Getting started</a> · <a href="./docs/Feature-Gallery.en.md">Screenshot gallery</a> · <a href="./README.md">简体中文</a></p>

KKEmblem runs The Binding Blade, The Blazing Blade, The Sacred Stones and compatible ROM hacks. It supports mouse, touch, keyboard and controller input, with an expanded battlefield, direct attacks, battle history, growth projections and side panels.

3.4.390 Alpha · [Release notes](https://github.com/liu13755305/KKEmblem/releases)

<a name="panels"></a>

## Side panels

<p align="center"><img src="./docs/images/gallery/panels-en.png" width="780" alt="Unit stats · Weapons and items"></p>

Choose the panels under **Settings → Screen layout**. Select a unit to see its inventory at the top right and its stats below.

[**Unit stats**](./docs/Feature-Gallery.en.md#pic-69)  The first panel shows class, level, experience, HP and stats. It follows the selected unit during movement.

[**Weapons and items**](./docs/Feature-Gallery.en.md#pic-69)  The second panel lists inventory, durability and combat stats with the current equipment. Both panels update when you change units.

<details>
<summary><strong>Panel layouts, help and artwork</strong> · 7 features</summary>

[**Panel layout**](./docs/Feature-Gallery.en.md#pic-68)  In Screen layout, choose Off, Side by side, Mixed or Independent for each panel. Use one panel or both.

[**Side by side and mixed**](./docs/Feature-Gallery.en.md#pic-68)  Place a panel beside the map. In mixed landscape mode, the inventory sits above the stats panel on the right.

[**Portrait and landscape**](./docs/Feature-Gallery.en.md#pic-68)  Android remembers each orientation separately. In portrait mode the map can sit above the stats and inventory pages.

[**Orientation and aspect ratio**](./docs/Feature-Gallery.en.md#pic-68)  Adjust rotation and aspect ratio. On Android, choose separate orientations for the launcher and game.

[**Independent panels**](./docs/Feature-Gallery.en.md#pic-68)  On Windows, open panels in separate windows. With one external display on Android, both independent panels can share it side by side.

<p align="center"><img src="./docs/images/gallery/portrait-en.png" width="320" alt="Panel layout · Side by side and mixed · Portrait and landscape · Orientation and aspect ratio · Independent panels"></p>

*In portrait mode the map sits above the unit’s stats and inventory. Rotate to landscape to use the mixed layout shown above.*

[**Panel help**](./docs/Feature-Gallery.en.md#pic-70)  Select a stat, weapon or item to read its in-game help. The main screen keeps your current selection or menu.

<p align="center"><img src="./docs/images/gallery/item-help-en.png" width="49%" alt="Panel help (1/2)"> <img src="./docs/images/gallery/stat-help-en.png" width="49%" alt="Panel help (2/2)"></p>

[**Panel artwork**](./docs/Feature-Gallery.en.md#pic-71)  When unit details are unavailable, the panel shows the game cover. Long-press a game and choose Auxiliary screen image to pick, crop or reset its artwork.

<p align="center"><img src="./docs/images/gallery/artwork.png" width="780" alt="Panel artwork"></p>

[View screenshots](./docs/Feature-Gallery.en.md#panels) · [Back to features](#index)

</details>

<a name="index"></a>

## Features

[Side panels](#panels) · [Battlefield display](#field) · [Smart actions and combat forecasts](#combat) · [Battle history and saves](#saves) · [Unit growth and supports](#units)

[Map markers](#hints) · [Preparations and menus](#prep) · [Fast-forward and phase skip](#speed) · [Mouse, touch and controller input](#controls)

[Screen layout and scaling](#display) · [Video, sound and vibration](#effects) · [Game library](#library) · [Game preferences and cheats](#options)

<a name="field"></a>

## Battlefield display

[**Expanded battlefield**](./docs/Feature-Gallery.en.md#pic-63)  Show more rows and columns of the map while keeping units and terrain in proportion.

[**Minimap**](./docs/Feature-Gallery.en.md#pic-63)  Press Start to view the whole map. The viewport outline follows the expanded field of view.

<p align="center"><img src="./docs/images/gallery/map.png" width="49%" alt="Expanded battlefield · Minimap (1/2)"> <img src="./docs/images/gallery/en-mini.png" width="49%" alt="Expanded battlefield · Minimap (2/2)"></p>

<details>
<summary><strong>Portraits, HP bars and enemy ranges</strong> · 7 features</summary>

[**HP bars**](./docs/Feature-Gallery.en.md#pic-35)  Display HP beneath units and use color to highlight low health.

[**Unit portraits**](./docs/Feature-Gallery.en.md#pic-35)  Show portraits above your units, allies and enemy bosses.

[**Pinned enemies**](./docs/Feature-Gallery.en.md#pic-35)  Keep a specific enemy’s range visible after moving the cursor away.

[**Enemy range**](./docs/Feature-Gallery.en.md#pic-35)  Highlight the combined attack range of all visible enemies.

<p align="center"><img src="./docs/images/gallery/portraits.png" width="49%" alt="HP bars · Unit portraits · Pinned enemies · Enemy range (1/2)"> <img src="./docs/images/gallery/range-en.png" width="49%" alt="HP bars · Unit portraits · Pinned enemies · Enemy range (2/2)"></p>

[**Movement and attack range**](./docs/Feature-Gallery.en.md#pic-39)  Hover over a unit to see where it can move and attack.

[**Threat lines**](./docs/Feature-Gallery.en.md#pic-39)  Trace attacks back to individual enemies and identify effective weapons and high critical hit rates.

[**Danger tiles**](./docs/Feature-Gallery.en.md#pic-39)  Purple tiles mark destinations within enemy reach.

<p align="center"><img src="./docs/images/gallery/route-en.png" width="480" alt="Movement and attack range · Threat lines · Danger tiles"></p>

[View screenshots](./docs/Feature-Gallery.en.md#field) · [Back to features](#index)

</details>

<a name="combat"></a>

## Smart actions and combat forecasts

[**Attack route and silhouette**](./docs/Feature-Gallery.en.md#pic-28)  Select a unit and hover over an enemy. Gold arrows trace the route, and a translucent silhouette shows where your unit will stand and which way it will face.

[**Direct attacks**](./docs/Feature-Gallery.en.md#pic-28)  Select a unit and click or tap an enemy. Your unit moves into position and shows the forecast before you confirm.

<p align="center"><img src="./docs/images/gallery/silhouette.png" width="480" alt="Attack route and silhouette · Direct attacks"></p>

*The mounted silhouette just left of the brigand marks Alen’s attack position.*

[**Modern combat forecast**](./docs/Feature-Gallery.en.md#pic-33)  Compare weapons, durability, HP, damage, hit rates and critical rates side by side. Portraits appear when available.

[**Damage preview**](./docs/Feature-Gallery.en.md#pic-33)  The flashing part of the HP bar shows the expected loss if the attack hits.

<p align="center"><img src="./docs/images/gallery/steel-en.png" width="720" alt="Modern combat forecast · Damage preview"></p>

*White markers on the HP bars show how much health each unit will have left.*

<details>
<summary><strong>Switching targets and weapons, staves and dancing</strong> · 4 features</summary>

[**Target switching**](./docs/Feature-Gallery.en.md#pic-31)  Switch targets in the forecast to compare matchups.

[**Weapon and staff switching**](./docs/Feature-Gallery.en.md#pic-31)  Press L or R to cycle through available weapons or staves and update the forecast.

<p align="center"><img src="./docs/images/gallery/weapons-en.png" width="49%" alt="Target switching · Weapon and staff switching (1/2)"> <img src="./docs/images/gallery/silver-en.png" width="49%" alt="Target switching · Weapon and staff switching (2/2)"></p>

[**Staff targeting**](./docs/Feature-Gallery.en.md#pic-29)  Select a staff user and choose a target directly. For Warp, choose the destination next.

[**Dance and Play**](./docs/Feature-Gallery.en.md#pic-29)  Select a dancer or bard and choose an ally who has already acted to grant another action.

<p align="center"><img src="./docs/images/gallery/staff.png" width="49%" alt="Staff targeting · Dance and Play (1/2)"> <img src="./docs/images/gallery/dance.png" width="49%" alt="Staff targeting · Dance and Play (2/2)"></p>

[View screenshots](./docs/Feature-Gallery.en.md#combat) · [Back to features](#index)

</details>

<a name="saves"></a>

## Battle history and saves

[**Battle history**](./docs/Feature-Gallery.en.md#pic-58)  Browse turns and actions, preview the map and return to a selected point. Press F8 on Windows or choose Battle history in the Android sidebar.

<p align="center"><img src="./docs/images/gallery/history-en.png" width="720" alt="Battle history"></p>

<details>
<summary><strong>Rewind, save states and backups</strong> · 8 features</summary>

[**Rewind**](./docs/Feature-Gallery.en.md#pic-59)  Step back a few seconds. The default Windows shortcut is F3.

[**Rewind preview**](./docs/Feature-Gallery.en.md#pic-59)  Browse recent snapshots in order and confirm the moment to restore.

<p align="center"><img src="./docs/images/gallery/rewind-en.png" width="780" alt="Rewind · Rewind preview"></p>

[**Auto-resume**](./docs/Feature-Gallery.en.md#pic-53)  Save progress on normal exit and resume at the same point on the next launch.

[**Save states**](./docs/Feature-Gallery.en.md#pic-53)  Save and load progress during play using multiple slots.

<p align="center"><img src="./docs/images/gallery/slots-en.png" width="480" alt="Auto-resume · Save states"></p>

[**Save import and export**](./docs/Feature-Gallery.en.md#pic-56)  Import and export .sav files in File management. Back up your current save before importing.

[**Per-game backup**](./docs/Feature-Gallery.en.md#pic-56)  Export a game and its saves together as a ZIP file from File management.

<p align="center"><img src="./docs/images/gallery/files-en.png" width="320" alt="Save import and export · Per-game backup"></p>

[**Android save sync**](./docs/Feature-Gallery.en.md#pic-57)  Choose an external folder to receive in-game saves in the background.

[**Backup and restore**](./docs/Feature-Gallery.en.md#pic-57)  Back up the library, saves and settings. Preview a backup and select which items to restore.

<p align="center"><img src="./docs/images/gallery/sync.png" width="67%" alt="Android save sync · Backup and restore (1/2)"> <img src="./docs/images/gallery/backup-en.png" width="29%" alt="Android save sync · Backup and restore (2/2)"></p>

[View screenshots](./docs/Feature-Gallery.en.md#saves) · [Back to features](#index)

</details>

<a name="units"></a>

## Unit growth and supports

[**Unit growth**](./docs/Feature-Gallery.en.md#pic-47)  View a recruited unit’s class, current stats, growth rates, expected stats and caps.

[**Promotion planner**](./docs/Feature-Gallery.en.md#pic-47)  Compare promotion bonuses and projected stats across class paths.

<p align="center"><img src="./docs/images/gallery/growth-en.png" width="49%" alt="Unit growth · Promotion planner (1/2)"> <img src="./docs/images/gallery/promotion-en.png" width="49%" alt="Unit growth · Promotion planner (2/2)"></p>

<details>
<summary><strong>Level-up preview, records and supports</strong> · 4 features</summary>

[**Level-up preview**](./docs/Feature-Gallery.en.md#pic-49)  See projected stat gains in the forecast when a unit is about to level up.

[**Combat records**](./docs/Feature-Gallery.en.md#pic-49)  Sort battles, victories and healing records for the current chapter or the full campaign.

<p align="center"><img src="./docs/images/gallery/level-up.png" width="49%" alt="Level-up preview · Combat records (1/2)"> <img src="./docs/images/gallery/records-en.png" width="49%" alt="Level-up preview · Combat records (2/2)"></p>

[**Support partners**](./docs/Feature-Gallery.en.md#pic-51)  View existing and potential partners, along with current and maximum support ranks for each pair.

[**Support rings**](./docs/Feature-Gallery.en.md#pic-51)  Find groups of units who can support each other and view their connections.

<p align="center"><img src="./docs/images/gallery/partners-en.png" width="49%" alt="Support partners · Support rings (1/2)"> <img src="./docs/images/gallery/rings-en.png" width="49%" alt="Support partners · Support rings (2/2)"></p>

[View screenshots](./docs/Feature-Gallery.en.md#units) · [Back to features](#index)

</details>

## More features

<a name="hints"></a>

<details>
<summary><strong>Map markers</strong> · 5 features</summary>

[**Chapter conversations**](./docs/Feature-Gallery.en.md#pic-42)  See who has special dialogue during preparations. Hover over a friendly or enemy unit to mark potential conversation partners with speech bubbles.

<p align="center"><img src="./docs/images/gallery/talk.png" width="480" alt="Chapter conversations"></p>

[**Support indicators**](./docs/Feature-Gallery.en.md#pic-43)  See each partner’s support rank and whether the bonus is active at the current distance.

[**Hidden items**](./docs/Feature-Gallery.en.md#pic-43)  Mark tiles where items are hidden.

[**Stealable items**](./docs/Feature-Gallery.en.md#pic-43)  Identify enemies carrying items that thieves can steal.

[**Secret shops**](./docs/Feature-Gallery.en.md#pic-43)  Locate secret shops on the map.

<p align="center"><img src="./docs/images/gallery/support-rank.png" width="49%" alt="Support indicators · Hidden items · Stealable items · Secret shops (1/2)"> <img src="./docs/images/gallery/secret-shop.png" width="49%" alt="Support indicators · Hidden items · Stealable items · Secret shops (2/2)"></p>

*Letters beside allies show support ranks. Weapons and bags mark buried treasure, and the enemy at the western castle has a stealable item. On the indoor map, the gold Member Card below the pegasus marks the secret shop.*

[View screenshots](./docs/Feature-Gallery.en.md#hints) · [Back to features](#index)

</details>

<a name="prep"></a>

<details>
<summary><strong>Preparations and menus</strong> · 6 features</summary>

[**Deployment**](./docs/Feature-Gallery.en.md#pic-22)  Scroll through the roster and select units for deployment.

[**Starting positions**](./docs/Feature-Gallery.en.md#pic-22)  Select two deployment positions on the map and confirm to swap the units.

<p align="center"><img src="./docs/images/gallery/deploy.png" width="49%" alt="Deployment · Starting positions (1/2)"> <img src="./docs/images/gallery/positions.png" width="49%" alt="Deployment · Starting positions (2/2)"></p>

[**Unit list and information**](./docs/Feature-Gallery.en.md#pic-24)  Select a unit to view details. Scroll or swipe through the roster and information pages.

[**Menu controls**](./docs/Feature-Gallery.en.md#pic-24)  Click or tap commands, save slots, options and confirmation buttons.

<p align="center"><img src="./docs/images/gallery/roster-en.png" width="49%" alt="Unit list and information · Menu controls (1/2)"> <img src="./docs/images/gallery/commands-en.png" width="49%" alt="Unit list and information · Menu controls (2/2)"></p>

[**Convoy**](./docs/Feature-Gallery.en.md#pic-25)  Select an item category directly and scroll through its contents.

[**Shops**](./docs/Feature-Gallery.en.md#pic-25)  Browse the stock, select an item and confirm the purchase or sale.

<p align="center"><img src="./docs/images/gallery/convoy.png" width="49%" alt="Convoy · Shops (1/2)"> <img src="./docs/images/gallery/shop.png" width="49%" alt="Convoy · Shops (2/2)"></p>

[View screenshots](./docs/Feature-Gallery.en.md#prep) · [Back to features](#index)

</details>

<a name="speed"></a>

<details>
<summary><strong>Fast-forward and phase skip</strong> · 7 features</summary>

[**Fast-forward**](./docs/Feature-Gallery.en.md#pic-86)  Choose a speed multiplier and either hold or toggle fast-forward.

[**Battle speed**](./docs/Feature-Gallery.en.md#pic-86)  Set a separate playback speed for battle animations.

[**Animation skip**](./docs/Feature-Gallery.en.md#pic-86)  Skip all battle animations or just those on enemy and allied phases. A shortcut can temporarily enable animations.

<p align="center"><img src="./docs/images/gallery/battle-en.png" width="480" alt="Fast-forward · Battle speed · Animation skip"></p>

[**Enemy and ally speed**](./docs/Feature-Gallery.en.md#pic-88)  Speed up enemy and allied phases automatically and return to normal speed on the player phase.

[**Phase skip**](./docs/Feature-Gallery.en.md#pic-88)  Press Start once to skip through the current enemy or allied phase. Level-ups still appear. Press Start or B to cancel.

<p align="center"><img src="./docs/images/gallery/phase-skip.png" width="780" alt="Enemy and ally speed · Phase skip"></p>

[**Dialogue advance**](./docs/Feature-Gallery.en.md#pic-89)  Hold A to advance dialogue until a choice appears.

[**Music during fast-forward**](./docs/Feature-Gallery.en.md#pic-89)  Keep map music at its original tempo during fast-forward.

<p align="center"><img src="./docs/images/gallery/dialogue-en.png" width="49%" alt="Dialogue advance · Music during fast-forward (1/2)"> <img src="./docs/images/gallery/fast-en.png" width="49%" alt="Dialogue advance · Music during fast-forward (2/2)"></p>

[View screenshots](./docs/Feature-Gallery.en.md#speed) · [Back to features](#index)

</details>

<a name="controls"></a>

<details>
<summary><strong>Mouse, touch and controller input</strong> · 10 features</summary>

[**Point-and-click controls**](./docs/Feature-Gallery.en.md#pic-10)  Select units, tiles and targets directly. Hover to preview, left-click to confirm and right-click to go back.

[**Touch gestures**](./docs/Feature-Gallery.en.md#pic-10)  Swipe left to leave a menu and vertically to scroll. Tap with two fingers to press R.

[**Map scrolling**](./docs/Feature-Gallery.en.md#pic-10)  Move the pointer to a screen edge to scroll, or drag the map with one finger.

<p align="center"><img src="./docs/images/gallery/pointer-en.png" width="480" alt="Point-and-click controls · Touch gestures · Map scrolling"></p>

[**Button mapping**](./docs/Feature-Gallery.en.md#pic-13)  Remap GBA controls and shortcuts for fast-forward, battle history and save states on keyboards and controllers.

[**Control profiles**](./docs/Feature-Gallery.en.md#pic-13)  Save and switch layouts. Choose a D-pad or stick for directional input.

<p align="center"><img src="./docs/images/gallery/keys-en.png" width="39%" alt="Button mapping · Control profiles (1/2)"> <img src="./docs/images/gallery/pad-en.png" width="39%" alt="Button mapping · Control profiles (2/2)"></p>

[**On-screen buttons**](./docs/Feature-Gallery.en.md#pic-16)  Show, hide or resize virtual buttons and adjust their opacity.

[**Layout editor**](./docs/Feature-Gallery.en.md#pic-16)  Drag, add or remove buttons and snap them to a grid.

[**Virtual D-pad**](./docs/Feature-Gallery.en.md#pic-16)  Choose a D-pad or a circular pad that stays in place or follows your thumb.

<p align="center"><img src="./docs/images/gallery/buttons.png" width="29%" alt="On-screen buttons · Layout editor · Virtual D-pad (1/2)"> <img src="./docs/images/gallery/layout.png" width="67%" alt="On-screen buttons · Layout editor · Virtual D-pad (2/2)"></p>

[**Pause and resume**](./docs/Feature-Gallery.en.md#pic-19)  Press Esc on Windows or open the Android sidebar to pause or resume play.

[**Reset**](./docs/Feature-Gallery.en.md#pic-19)  Restart the current game from its opening sequence.

<p align="center"><img src="./docs/images/gallery/drawer-en.png" width="320" alt="Pause and resume · Reset"></p>

[View screenshots](./docs/Feature-Gallery.en.md#controls) · [Back to features](#index)

</details>

<a name="display"></a>

<details>
<summary><strong>Screen layout and scaling</strong> · 3 features</summary>

[**Integer scaling**](./docs/Feature-Gallery.en.md#pic-66)  Enlarge the image by whole-number multiples for evenly sized pixels.

[**Window sizing**](./docs/Feature-Gallery.en.md#pic-66)  Resize the Windows game window and optionally lock its aspect ratio.

<p align="center"><img src="./docs/images/gallery/en-scale.png" width="720" alt="Integer scaling · Window sizing"></p>

*Integer scaling keeps pixels evenly sized. Lock the aspect ratio to preserve the shape of the picture when resizing the window.*

[**Landscape borders**](./docs/Feature-Gallery.en.md#pic-72)  Add decorative borders on both sides of the 3:2 game image in Android landscape mode.

<p align="center"><img src="./docs/images/gallery/borders.png" width="780" alt="Landscape borders"></p>

[View screenshots](./docs/Feature-Gallery.en.md#display) · [Back to features](#index)

</details>

<a name="effects"></a>

<details>
<summary><strong>Video, sound and vibration</strong> · 7 features</summary>

[**Pixel filters**](./docs/Feature-Gallery.en.md#pic-74)  Use filters such as HQ2x, Scale2x or xBR to change how sprite and terrain edges appear when enlarged.

[**Live previews**](./docs/Feature-Gallery.en.md#pic-74)  Compare sprite and terrain details while choosing a filter. You can also preview screen layouts and map markers.

<p align="center"><img src="./docs/images/gallery/filter.png" width="780" alt="Pixel filters · Live previews"></p>

[**Handheld display simulation**](./docs/Feature-Gallery.en.md#pic-76)  Reproduce handheld color tones, brightness and frontlighting.

[**Screen textures**](./docs/Feature-Gallery.en.md#pic-76)  Add scanlines, an LCD grid or a CRT pattern and adjust its intensity.

[**Panel display effects**](./docs/Feature-Gallery.en.md#pic-76)  Side panels follow the main screen’s filter, colors and screen texture, including in separate windows.

<p align="center"><img src="./docs/images/gallery/handheld.png" width="780" alt="Handheld display simulation · Screen textures · Panel display effects"></p>

[**Game volume**](./docs/Feature-Gallery.en.md#pic-82)  Adjust the game volume independently of the device volume.

[**Haptic feedback**](./docs/Feature-Gallery.en.md#pic-82)  On Android, enable vibration for virtual buttons and phase changes. Compatible controllers take priority over phone vibration.

<p align="center"><img src="./docs/images/gallery/feedback.png" width="320" alt="Game volume · Haptic feedback"></p>

[View screenshots](./docs/Feature-Gallery.en.md#effects) · [Back to features](#index)

</details>

<a name="library"></a>

<details>
<summary><strong>Game library</strong> · 9 features</summary>

[**Supported games**](./docs/Feature-Gallery.en.md#pic-1)  Play The Binding Blade, The Blazing Blade, The Sacred Stones and compatible ROM hacks on Windows and Android.

[**Search and sorting**](./docs/Feature-Gallery.en.md#pic-1)  Search by name, sort by title, last played or playtime and switch between list and grid views.

[**Playtime**](./docs/Feature-Gallery.en.md#pic-1)  View and edit total playtime for each game.

[**Launch last game**](./docs/Feature-Gallery.en.md#pic-1)  Open the most recently played game when KKEmblem starts.

<p align="center"><img src="./docs/images/gallery/library-en.png" width="39%" alt="Supported games · Search and sorting · Playtime · Launch last game (1/2)"> <img src="./docs/images/gallery/playtime.png" width="39%" alt="Supported games · Search and sorting · Playtime · Launch last game (2/2)"></p>

[**Add games**](./docs/Feature-Gallery.en.md#pic-2)  Choose a .gba file or add a whole folder. Rescan the folder after adding more games.

[**ZIP import**](./docs/Feature-Gallery.en.md#pic-2)  Import games directly from a ZIP archive.

<p align="center"><img src="./docs/images/gallery/import.png" width="320" alt="Add games · ZIP import"></p>

[**Favorites and groups**](./docs/Feature-Gallery.en.md#pic-5)  Create groups for your games. Android also has a dedicated Favorites view.

[**Custom covers**](./docs/Feature-Gallery.en.md#pic-5)  Use the title screen, the last screen before exit or an image of your own as the cover.

[**Game shortcuts**](./docs/Feature-Gallery.en.md#pic-5)  Launch individual games from the Windows desktop or Android home screen.

<p align="center"><img src="./docs/images/gallery/groups.png" width="31%" alt="Favorites and groups · Custom covers · Game shortcuts (1/3)"> <img src="./docs/images/gallery/cover.png" width="31%" alt="Favorites and groups · Custom covers · Game shortcuts (2/3)"> <img src="./docs/images/gallery/shortcut-en.png" width="31%" alt="Favorites and groups · Custom covers · Game shortcuts (3/3)"></p>

[View screenshots](./docs/Feature-Gallery.en.md#library) · [Back to features](#index)

</details>

<a name="options"></a>

<details>
<summary><strong>Game preferences and cheats</strong> · 3 features</summary>

[**Per-game settings**](./docs/Feature-Gallery.en.md#pic-92)  Customize an individual game or switch it back to global settings.

[**Cheat manager**](./docs/Feature-Gallery.en.md#pic-92)  Add, edit and toggle codes for each game. Import and export code lists.

[**Interface language**](./docs/Feature-Gallery.en.md#pic-92)  Switch the KKEmblem interface between Simplified Chinese and English.

<p align="center"><img src="./docs/images/gallery/game-menu.png" width="39%" alt="Per-game settings · Cheat manager · Interface language (1/2)"> <img src="./docs/images/gallery/english.png" width="39%" alt="Per-game settings · Cheat manager · Interface language (2/2)"></p>

[View screenshots](./docs/Feature-Gallery.en.md#options) · [Back to features](#index)

</details>

<a name="start"></a>

## Getting started

1. [Download KKEmblem](https://github.com/liu13755305/KKEmblem/releases). On Windows x64, extract the entire ZIP and run `KKEmblem.exe`. On Android, install the APK.
2. Choose **Add game** in the library and select a legally obtained `.gba` file or a folder of games. The download does not include games.
3. Select a game cover to play. KKEmblem prepares game resources locally on first launch.

---

[Report an issue](https://github.com/liu13755305/KKEmblem/issues) · [Notices](https://github.com/liu13755305/KKEmblem/blob/main/NOTICE.txt) · [Back to features](#index)

KKEmblem is a free, unofficial project by ming_li_wu_hua, built on [GBA-Recomp](https://github.com/JRickey/gba-recomp).
