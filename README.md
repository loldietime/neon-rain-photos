# Neon Rain photo frames

This folder is the photo website for the 20 picture frames in the Neon Rain Apartment.
The world loads pictures from this fixed address:

    https://loldietime.github.io/neon-rain-photos/photos/01.jpg ... 20.jpg
    https://loldietime.github.io/neon-rain-photos/frames.json   (captions, which frames are on)

`*.github.io` is on VRChat's trusted image and string lists, so everyone sees the photos without
turning on "Allow Untrusted URLs".

## Publish it the first time (about 10 minutes)

1. Sign in to https://github.com as **loldietime**.
2. Top right **+** > **New repository**.
   - Repository name: `neon-rain-photos` (exactly this; the world uses it).
   - **Public** (GitHub Pages on a free account needs a public repo, and anyone can see these photos).
   - Leave "Add a README" unticked. Click **Create repository**.
3. On the new empty repo page, click **uploading an existing file**.
4. In Explorer, open `E:\games2\neon-rain\photos-site\`. Select **everything inside it**: the `photos` folder,
   `frames.json`, `.nojekyll` and this `README.md`, then drag it all onto the GitHub page.
   (`.nojekyll` is hidden: in Explorer, View > Show > Hidden items. Without it, uploads still work; it just
   tells GitHub not to process the files.)
5. Wait for the upload to finish, then click **Commit changes**.
6. Open **Settings** (the repo's tab) > **Pages** (left menu).
   - Source: **Deploy from a branch**. Branch: **main**, folder **/ (root)**. Click **Save**.
7. Wait 1 to 2 minutes. Refresh the Pages settings page until it says "Your site is live at
   https://loldietime.github.io/neon-rain-photos/".
8. Test it in your browser: open https://loldietime.github.io/neon-rain-photos/photos/01.jpg
   (you should see the frame-01 placeholder) and https://loldietime.github.io/neon-rain-photos/frames.json.
9. In the world, press the **Refresh photos** button in the hallway, or just rejoin.

## Put your own photos in

1. Copy your pictures (jpg or png) into `E:\games2\neon-rain\photos\inbox\`.
   - To choose the frame, start the file name with its number: `07 Night market.jpg` goes into frame 07
     with the caption "Night market". Other files fill the free frames in name order, hallway (01 to 14) first.
   - Frames 01 to 14 are in the hallway, 15 and 16 in the living room, 17 and 18 in the bedroom,
     19 in the den, 20 in the kitchen.
2. In a terminal in `E:\games2\neon-rain`, run:

       powershell -ExecutionPolicy Bypass -File tools\make-photos.ps1

   It crops each picture to its frame's shape (portrait, landscape or square), scales it to 1536 px at most,
   saves it as `photos-site\photos\NN.jpg` and updates `frames.json`.
   Other options:
   - `-Off 5,12` turns frames 5 and 12 off (they show an empty frame); `-On 5` turns one back on.
   - `-Caption "3=Grandma's garden"` changes a caption without changing the picture.
   - `-Placeholders` redraws all 20 placeholders.
3. Upload the changed files: on the repo page, **Add file** > **Upload files**, drag in the changed
   `photos\NN.jpg` files (into the `photos` folder: open it first on GitHub, then upload) and `frames.json`,
   then **Commit changes**. Same names replace the old files.
4. Wait a few minutes: GitHub Pages updates in about a minute, but browsers and VRChat may keep the old
   copy for up to about 10 minutes.
5. In the world, press **Refresh photos** (it can be pressed once every 10 seconds).

## Good to know
- The world loads one picture every 5.5 seconds (VRChat allows one every 5 seconds), so all 20 take about
  2 minutes. The hallway loads first. Frames show a neon placeholder until their picture arrives.
- Anyone who knows the address can see these photos, and the repo is public. Don't upload anything private.
- Keep the file names `01.jpg` to `20.jpg`; the world only looks for those.
