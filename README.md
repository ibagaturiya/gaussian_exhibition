# gaussian_exhibition

A browser-based virtual exhibition for 3D scans. Drop gaussian splats, point clouds and meshes into the page and walk through them laid out as an exhibition.

**Open it:** https://ibagaturiya.github.io/gaussian_exhibition/

Supported files: `.ply` `.splat` `.ksplat` `.spz` · `.glb` `.gltf` `.obj` (+`.mtl`) `.fbx` `.stl` `.3dm` `.pcd` `.xyz` `.pts`

Drop, paste (⌘V / Ctrl+V) or choose files. On phones and tablets: one finger orbits, pinch flies in and out, twist rotates, double-tap flies to a model. The Paste button next to + Add loads a copied link to a model file (phones only let web pages paste links, not files).

**Floaters:** the **Remove floaters** switch in the toolbar (Shift+X) takes loose splats and small cut-off clouds out of every splat, e.g. the sky dome that makes a Scaniverse scan look like a ball, and fits each exhibit to what is left; off shows the scans as they are. It is off by default (floaters shown) and applies to everything you add; the first time takes a few seconds per splat, switching after that is instant. Strength (light / medium / strong) is in the ☰ menu. To erase more by hand, select a splat and click **Erase** in its row (X), then click on floaters (`[` `]` brush size, ⌘Z undoes). The files are not changed; the switch and the erased spots are saved and published with the exhibition.

**Intro:** when a scene opens (files dropped into an empty viewer, a saved or published exhibition, the demo), 4 seconds play for all of it: the camera turns half around the main object while it flies in close, into its floaters; its points pop up and join into a mesh, then a wave of light grows out from each object's core, shaped like the object, and turns the mesh into splats as it passes; the floaters come in last. Touching anything ends it where it is. ☰ → View → Intro switches it off or plays it again; it is skipped when the system asks for reduced motion. Both viewers.

**Menu:** ☰ holds all settings in foldable sections (Floaters, Gumball, View, Detail, Points, Keys); H opens the keys. The exhibition list folds by its title.

**Gumball:** ☰ → Gumball → Show (Shift+G) puts rings on the selected exhibit to turn it freely (snap free / 15° / 90°); it stays standing on the floor in its place. *Flip* (F) puts a scan that sits on the ceiling the right way up, *Turn 90°* (R), *Tip 90°* (T) for one lying on its side, *Reset* back to how it was loaded. ⌘Z undoes. Turns are saved and published with the exhibition.

**Library:** prepared GLB assets (plinths, lamps, …) listed in `library/index.json` can be placed from the Library button, at real scale. Each collection has a `library/<collection>/manifest.json`:

```json
[ { "file": "lamp.glb", "name": "Floor lamp", "group": "Lighting", "thumb": "lamp.jpg",
    "meta": { "height": "1.6 m", "light": { "type": "point", "color": "#ffd9a0", "intensity": 3 } } } ]
```

GLBs are in metres, Y up, with the origin as insertion point. `meta` is free-form and shown when the asset is selected; only `meta.light` (`point` or `area`, optional `position`, `distance`, `width`, `height`) adds a light, switched by Settings → Lights (8 nearest at most). Drag a selected library asset to move it. Without `library/index.json` the button stays hidden.

**Save:** the Save button downloads the exhibition as a zip, with every model, its position and the settings. To share it, send the zip: the receiver unzips it and double-clicks `exhibition.html` (internet needed for the 3D engine), or drops the zip onto the viewer page (phones and tablets). Large scans make large zips.

**Publish a link:** Publish puts the exhibition online for 1–30 days (or until you delete it) and gives you a link that opens it directly, on phones too. Shows are stored in the public repo [ibagaturiya/exhibitions](https://github.com/ibagaturiya/exhibitions), served by GitHub Pages. A daily job there deletes expired shows and clears the history so the space is freed. Large scans are uploaded in parts, so GitHub's 100 MB file limit doesn't matter, but all live shows together must stay under about 1 GB.

The Publish panel also lists what is **online now**: preview, name, size, publish and end date, how much of the ~1 GB is used, with Open, Copy link and Delete (asks once more; needs the token).

Opening a link needs nothing: no account, no token. Only publishing needs a GitHub token with write access to the `exhibitions` repo (the owner, or collaborators added to that repo). To make one:

1. Open [github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new) (Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token).
2. Give it a name, e.g. `exhibition publish`, and an expiration (e.g. 1 year; make a new one when it runs out).
3. **Repository access:** *Only select repositories* → `ibagaturiya/exhibitions`.
4. **Permissions:** click **+ Add permissions**, choose **Contents**, and set it to **Read and write**. (*Metadata: Read-only* is added by itself.)
5. **Generate token** and copy it (`github_pat_…`). GitHub shows it only once.
6. In the viewer click **Publish**, paste it into *GitHub token* and publish. The token is kept in that browser only, so this is once per device; *Forget the token* removes it. Never share it or put it in a link.

**Publish to your own GitHub instead:** anyone with a GitHub account can keep their own shows in their own repo:

1. On [ibagaturiya/exhibitions](https://github.com/ibagaturiya/exhibitions) click **Use this template → Create a new repository**, make it **Public**, any name (e.g. `exhibitions`).
2. In the new repo: **Settings → Pages → Branch: `main`, `/ (root)` → Save**.
3. Make a token as above, but for *your* new repo.
4. In the viewer's Publish panel, enter your repo as `your-name/exhibitions`, paste the token, publish. Links then point to `your-name.github.io/exhibitions/`, and the cleanup in your repo deletes expired shows.

Any saved exhibition can also be opened by URL: `exhibition_viewer.html?open=<url of the zip, or of the unzipped folder>`, from any host that allows cross-site downloads.

## Site viewer

`site_viewer.html` is for several scans of **one place**, e.g. a street captured in many Scaniverse scans: put them together where they belong and see where coverage is missing.

- **Drop** `.ply` `.spz` `.splat` `.ksplat` (Finder-numbered exports like `Bad Zurzach.spz 2` work too). New scans are placed next to the others.
- **Align:** click a scan, then drag the arrows (**Move**, M) or the ring (**Turn**, R), type values, or nudge with the arrow keys and `,` `.`. **Align by points:** click a sharp spot on the selected scan, then the same spot on another scan; 2 pairs are enough (scans from a phone are level already), more pairs make it more exact. ⌘Z undoes.
- **Crop:** Scaniverse puts a dome of far splats (sky, distant houses) around every scan. Each scan is cropped to a sphere around its centre (automatic radius, `crop m` to change, 0 = off). **Sky** draws one scan's dome behind the whole site, around the camera.
- **Floaters:** the **Remove floaters** switch in the top bar (Shift+X) takes loose splats and small cut-off clouds out of every scan, inside its crop; off shows the scans as they are. On by default; the first time takes a few seconds per scan, switching after that is instant. Strength is in the ☰ menu. **Erase** (X) does it by hand on the selected scan: click on a floater and everything within the brush (`brush m`, `[` `]`) is hidden; ⌘Z undoes, *Clear* brings it all back. The files are not changed; the switch and erased spots are saved with the alignment.
- **Menu:** ☰ holds Floaters, View (scan colours, grid, theme, sky), Detail, Coverage and Keys (H).
- **Coverage** (C): a map on the ground, counted from the splats of all shown scans: *density* (holes in red, thin squares in orange), *overlap* (how many scans cover each square), *scans* (which one). *Up to* leaves out roofs and trees. Hover for details. **Top view** (T) looks straight down.
- **Detail:** *Splats* is how many Spark draws at most (it picks the nearest and on-screen ones first), *Coarser* merges small splats for speed, *Full detail* / *Hide beyond* draw far scans coarse or not at all.
- **Save alignment** downloads a `.json` with every scan's place; drop it together with the scans to get the same layout back. The layout is also remembered in the browser, by file name.

Everything runs locally in your browser; files are only uploaded when you click Publish. Press **H** in the viewer for controls.

## License

- **Code:** © 2026 Ivan Bagaturiya, licensed under the [GNU Affero General Public License v3.0 or later](LICENSE). You may use, study, change and host it. If you run a modified version for others, e.g. on a website, you must make your source code available under the same license.
- **Demo scan** (`demo/demo_model.ply`): © 2026 Ivan Bagaturiya, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Free to reuse with credit.
- **Libraries** loaded from jsDelivr (three.js, Spark, meshoptimizer, rhino3dm) are under their own MIT licenses.
