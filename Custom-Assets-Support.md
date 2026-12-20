**[Download the custom asset pack](https://github.com/isledecomp/isle-portable/releases/download/continuous/isle-assets.zip)** · [Continuous build](https://github.com/isledecomp/isle-portable/releases/tag/continuous)

The SI loader lets you add backgrounds, music, animations and video to *LEGO Island*. Each `.si` file in the ZIP works independently. For higher-resolution textures on 3D models, see [Texture Pack Support](https://github.com/isledecomp/isle-portable/wiki/Texture-Pack-Support).

## Install widescreen backgrounds

1. Download `isle-assets.zip` above. For widescreen backgrounds, extract just `widescreen.si` (36.2 MiB).
2. In `isle-config`, check **Game → Data Path**. Create an `assets` folder there if needed and put `widescreen.si` inside it.
3. Open **Extensions** and select **Enabled** under **Custom Assets**. Use **+** to select `assets/widescreen.si`. If the file is already listed, double-click the entry to check its location.
4. Choose **Save and Launch** and use a widescreen window or display.

**Updating an older installation?** Replace your existing `widescreen.si` and keep just one entry for it in **Custom Assets**. If an older archive contains a zero-byte file, download a fresh copy of `isle-assets.zip` from the continuous build.

![The jukebox screen with the speaker grille and colored reflections extended to both edges](https://raw.githubusercontent.com/wiki/isledecomp/isle-portable/images/jukebox-widescreen.png)

## Play in a browser

Open **Configure → Display** and choose **Widescreen**. Then enable **Widescreen Backgrounds** under **Extras**. If you play offline, select **Install Game** under **Offline Play** to refresh the installed files.

## Configure manually

If you edit `isle.ini` directly, add or update these settings in the corresponding sections.

```ini
[extensions]
si loader = true

[si loader]
files = /assets/widescreen.si
```

The loader looks under `diskpath` first, then `cdpath`. The leading slash is relative to those game directories. To load multiple files, separate the paths with commas, for example `files = /assets/widescreen.si,/assets/hdmusic.si`. Avoid spaces in file and folder names because the loader treats spaces as separators.
