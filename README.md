# Neon Rain photo frames

This folder is the photo website for the picture frames in the Neon Rain Apartment.
The world has 20 frames and a pool of up to 60 photos. Every visit it shuffles the pool onto the frames,
so the walls look different each time. Everyone in the same instance sees the same arrangement.

The world loads from this fixed address:

    https://loldietime.github.io/neon-rain-photos/photos/01.jpg ... 60.jpg     (the pool, one photo per file)
    https://loldietime.github.io/neon-rain-photos/sheets/g1-01.jpg ... g3-12.jpg (photo sheets: several photos per file)
    https://loldietime.github.io/neon-rain-photos/frames.json                  (captions, shapes, which are on, the sheets)

`*.github.io` is on VRChat's trusted image and string lists, so everyone sees the photos without
turning on "Allow Untrusted URLs".

## Add your own photos

1. Copy your pictures into the world project's `photos\inbox\` folder. Any file names work; you don't
   need to number them. jpg, jpeg, png, bmp, gif and tif are fine, and webp and heic too on Windows 11.
2. In a terminal in the world project's folder, run:

       powershell -ExecutionPolicy Bypass -File tools\make-photos.ps1

   For each picture, the script:
   - turns it upright (phone photos store their rotation separately);
   - scales it down so the long side is at most 1536 px, without cropping (the frames crop on their own);
   - saves it as `photos-site\photos\01.jpg`, `02.jpg` and so on, in file-name order;
   - removes all hidden information from the copy: GPS location, camera, date and so on. Then it checks
     every file and stops if anything is left;
   - packs the photos into "photo sheets" in `photos-site\sheets\` (see below), checked the same way.

   Your originals in the inbox stay as they are. The world holds up to 60 photos; the script warns if
   there are more.
3. The manager uploads `photos-site` to GitHub for you. GitHub updates within a minute or two;
   VRChat may keep old copies for up to about 10 minutes.
4. In the world, press **Shuffle photos** in the hallway, or rejoin.

### Captions
A photo's caption is its file name without the extension: `Night market.jpg` shows "Night market".
Underscores become spaces. Camera-style names (`IMG_1234`, `DSC…`, `PXL_…`, `Screenshot…`, `VRChat_…`,
dates or plain numbers) get no caption. To rename a photo's caption, rename the file, or use `-Caption`.

### Options
The numbers are pool photo numbers (the `NN` in `photos\NN.jpg`), not frame numbers.
- `-Caption "3=Grandma's garden"` sets photo 3's caption; `-Caption "3="` removes it.
- `-Off 5,12` stops using photos 5 and 12; `-On 5` uses one again.
- `-FrameOff 19` switches frame 19 off (it shows a dimmed empty frame); `-FrameOn 19` switches it back.
- `-Placeholders` replaces the pool with 24 neon placeholder pictures ("Photo 01" to "Photo 24").
- `-Groupings 2` makes 2 different packings of the photos into sheets instead of 3 (1 to 3).
- `-Sheet` also saves contact sheets of the pool and of the photo sheets in `art\previews\photos-pool\`.

Captions and on/off stay with the picture, not the number, so they still apply after you add more pictures.
The script keeps these notes in `photos\pool-state.json` on your PC; that file is never uploaded.
If the new pool is smaller than the old one, the extra old files (and sheets no longer needed) go to
`archive\photos-site\<date>\` rather than being deleted.

## How the world uses it
- When an instance starts, its owner picks a random shuffle; people who join later get the same one.
  **Shuffle photos** (anyone can press it, once every 10 seconds) picks a new one for everyone.
- Frames prefer photos of their own shape: portrait photos go to portrait frames, landscape to landscape,
  square to square, then whatever is left. Each frame crops its photo to fit, without stretching.
- A photo is never shown twice at once. With fewer photos than frames, the hallway fills first and the
  other frames show a neon placeholder.
- VRChat allows one picture download every 5 seconds for the whole world. So the world downloads photo
  sheets, each holding up to 6 photos (9 square ones), and one download fills every frame that uses that
  sheet: 4 or 5 downloads, 5.5 seconds apart, fill all 20 frames in about 20 to 30 seconds. The frames
  nearest you load first. After Shuffle, sheets already downloaded are reused.
- If a sheet is missing or fails to load, the frames it would have filled load their single photos instead.

## Photo sheets
- Each sheet is one jpg of at most 2048 x 2048 pixels with photos of one shape: landscape (2 x 3 photos of
  up to 960 x 540), portrait (3 x 2, up to 540 x 960) or square (3 x 3, up to 608 x 608).
- Around every photo, its edge pixels are repeated for at least 32 pixels, so the frames never show a strip
  of the photo next to it, even from far away.
- There are 3 different packings ("groupings") of the same photos, so the same photos aren't always
  shown together. Each visit picks one.

## frames.json (version 3)
- `photos`: one entry per pool file: `file`, `caption`, `aspect` (width / height), `width`, `height`, `on`.
- `frames`: one entry per frame: `slot`, `shape`, `room`, `on`. Their `file` and `caption` are only for
  the first world version, which showed photo NN in frame NN.
- `groupings`: how many packings there are.
- `sheets`: one entry per sheet: `file`, `grouping`, `shape`, `width`, `height`, `bleed` (pixels of repeated
  edge round each photo) and `cells`: `photo` (the pool number) and `x`, `y`, `w`, `h`, the photo's
  pixels in the sheet, counted from the top-left corner.
- Older world versions ignore `sheets` and load the single photos, as before.

## Good to know
- Anyone who knows the address can see these photos, and the repo is public. Only add pictures you're happy
  to share, including any people in them.
- Keep the file names `01.jpg` to `60.jpg` and `g1-01.jpg` to `g3-12.jpg`; the world only looks for those.
