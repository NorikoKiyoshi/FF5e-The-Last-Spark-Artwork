# The Last Spark — GitHub artwork upload

Repository: https://github.com/NorikoKiyoshi/FF5e-The-Last-Spark-Artwork

1. Extract the ZIP.
2. Open the repository and select the `main` branch.
3. Open the existing `GM` folder (case sensitive).
4. Choose **Add file > Upload files**. Drag only the 11 `TLS_ART_*.png` files into the upload area. Do not upload the ZIP itself.
5. Check for filename conflicts before committing. Use commit message `Add final 11 Last Spark profile illustrations`. Commit to main if permitted, otherwise create a branch and pull request.
6. Open each uploaded PNG and select Raw or Download raw file to verify it loads.
7. Use the proposed raw URLs in `Artwork_Mapping.csv` to attach the art to the corresponding stat blocks in both books. Verify URLs after upload; they are not live-verified.

Example Homebrewery HTML:

```html
<img src="https://raw.githubusercontent.com/NorikoKiyoshi/FF5e-The-Last-Spark-Artwork/main/GM/TLS_ART_checkpoint_warden.png" alt="Checkpoint Warden" style="display:block;width:auto;max-width:100%;height:300px;object-fit:contain;margin:0 auto;">
```

Place immediately above or beside the matching profile, without a colored artwork-only panel. Adjust figure size to fit; preserve stat text and all existing art. Re-export and check page clearance.

The PNGs preserve the approved composite at native pixel resolution. No newly rendered detail or missing edge content has been invented.
