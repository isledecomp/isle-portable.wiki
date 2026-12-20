**[Download the HD texture pack](https://raw.githubusercontent.com/wiki/isledecomp/isle-portable/downloads/hd-textures.zip)** · 14.4 MiB ZIP · 87.4 MiB extracted

The pack replaces 114 textures used in *LEGO Island*, including the jukebox, character prints, signs, roads and terrain. The game keeps its original textures wherever the pack has no replacement.

For wider room backgrounds, install [widescreen backgrounds](https://github.com/isledecomp/isle-portable/wiki/Custom-Assets-Support) separately. You can use either pack on its own or both together.

## Install on desktop

1. In `isle-config`, open **Game** and check **Data Path**. This is the folder containing your extracted game files.
2. Extract `hd-textures.zip` into that folder. The ZIP already contains a `textures` folder. Check that you have `textures/jfrnt.gif.bmp` directly under **Data Path**.
3. Open **Extensions** and select **Enabled** under **Texture Loader**. Use **Open** to select the extracted `textures` folder.
4. Choose **Save and Launch**.

**Upgrading from an older pack?** Back up your existing `textures` folder and put the new folder in its place. The download includes every texture in a single archive.

## Play in a browser

Open **Configure → Extras** and enable **HD Textures**. The browser downloads the textures automatically. If you play offline, select **Install Game** under **Offline Play** to download any missing or updated files.

## Configure manually

If you edit `isle.ini` directly, add or update these settings in the corresponding sections.

```ini
[extensions]
texture loader = true

[texture loader]
texture path = /textures
```

The loader looks under `diskpath` first, then `cdpath`. The leading slash is relative to those game directories.

## Make a texture pack

Keep the texture’s original filename and append `.bmp`. For example, the jukebox front uses `jfrnt.gif.bmp`. The loader supports 8-bit, 24-bit and 32-bit BMPs, alpha transparency and RLE compression.

[View the 114 filenames](https://raw.githubusercontent.com/wiki/isledecomp/isle-portable/downloads/texture-names.txt) · [Browse the source bitmaps](https://github.com/isledecomp/isle-portable/tree/master/assets/hdtextures)

## Jukebox preview

| Original textures | HD textures |
| --- | --- |
| ![Original jukebox on the game model](https://raw.githubusercontent.com/wiki/isledecomp/isle-portable/images/jukebox-original.png) | ![HD jukebox with the album cover, controls and chrome trim](https://raw.githubusercontent.com/wiki/isledecomp/isle-portable/images/jukebox-hd.png) |

Both previews use the same game model and camera with approximate lighting.
