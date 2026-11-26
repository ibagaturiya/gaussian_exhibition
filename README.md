# gaussian_exhibition

Show a client their future project in its real place, in the browser. Drop the scans of the site (gaussian splats, e.g. from Scaniverse) and the project model (mesh), align them, and send a link: the client walks through it in first person, or flies.

**Open it:** https://ibagaturiya.github.io/gaussian_exhibition/

Supported files: `.ply` `.splat` `.ksplat` `.spz` · `.glb` `.gltf` `.obj` (+`.mtl`) `.fbx` `.stl` `.3dm` `.pcd` `.xyz` `.pts`

Drop, paste (⌘V / Ctrl+V) or choose files. Everything is shown at real size; a new file is placed next to what is there, and remembered in its place by file name.

**Walk | Fly** (toolbar, keys 1 2): *Walk* is first person at eye height on the ground: W A S D or the arrows, drag to look around, Shift runs, Space jumps, double-click walks there. The ground is read from the scans and from meshes (floors, stairs), and the walls of meshes stop you. *Fly* is free: drag orbits around the point you grab, W A S D Q E fly, the wheel moves towards the cursor. On phones and tablets a stick appears for the thumb in Walk; drag looks around, pinch walks.

**The link for clients:** a published link (or any `?open=` link) opens without the tools, only Walk / Fly, help and the menu; it starts in Walk (in Fly when the scene is a single small object). ☰ → *Edit this scene* brings the tools back.

On phones and tablets in Fly: one finger orbits, pinch flies in and out, twist rotates, double-tap flies there. The Paste button next to + Add loads a copied link to a model file (phones only let web pages paste links, not files).

**Floaters:** the **Show floaters** switch in the toolbar (Shift+X) is on by default and shows the scans as they are. Switched off, it takes loose splats and small cut-off clouds out of every splat, e.g. the sky dome that makes a Scaniverse scan look like a ball, It applies to everything you add; the first time takes a few seconds per splat, switching after that is instant. Strength (light / medium / strong) is in the ☰ menu. To erase more by hand, select a splat and click **Erase** in its row (X), then click on floaters (`[` `]` brush size, ⌘Z undoes). The files are not changed; the switch and the erased spots are saved and published with the exhibition.

**Intro:** when a scene opens (files dropped into an empty viewer, a saved or published exhibition, the demo), 4 seconds play for all of it: the camera turns half around the main object while it flies in close, into its floaters; its points pop up and join into a mesh, then a wave of light grows out from each object's core, shaped like the object, and turns the mesh into splats as it passes; the floaters come in last. Touching anything ends it where it is. ☰ → View → Intro switches it off or plays it again; it is skipped when the system asks for reduced motion.

**Menu:** ☰ holds all settings in foldable sections (Floaters, View, Detail, Coverage, Alignment, Keys); H opens the keys. The list of scans folds by its title.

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

## Putting the site together

Several scans of **one place**, e.g. a street captured in many Scaniverse scans, and the project model: each at real size, put where it belongs. The old `site_viewer.html` link leads to the viewer, and places aligned there are kept.

- **Drop** scans and models (Finder-numbered exports like `Bad Zurzach.spz 2` work too). New ones are placed next to the others; each place is remembered by file name.
- **Align:** click a scan, then drag the arrows (**Move**, M) or the ring (**Turn**, R), type values, or nudge with the arrow keys and `,` `.`. **Align by points:** click a sharp spot on the selected scan, then the same spot on another scan; 2 pairs are enough (scans from a phone are level already), more pairs make it more exact. ⌘Z undoes.
- **Crop:** Scaniverse puts a dome of far splats (sky, distant houses) around every scan. Each scan is cropped to a sphere around its centre (automatic radius, `crop m` to change, 0 = off). **Sky** draws one scan's dome behind the whole site, around the camera.
- **Floaters and Erase** work inside each scan's crop. **Flip** (F) turns a scan that loaded upside down.
- **Coverage** (C): a map on the ground, counted from the splats of all shown scans: *density* (holes in red, thin squares in orange), *overlap* (how many scans cover each square), *scans* (which one). *Up to* leaves out roofs and trees. Hover for details. **Top view** (T) looks straight down.
- **Detail:** *Splats* is how many Spark draws at most (it picks the nearest and on-screen ones first); scans farther than about 30 m are drawn coarser.
- **Save** (in the bar) keeps the scans and models with their places in one zip; **Publish** makes the link for the client. ☰ → Alignment → **Save alignment** downloads only the places as a small `.json`; drop it together with the scans to get the same layout back.

Everything runs locally in your browser; files are only uploaded when you click Publish. Press **H** in the viewer for controls.

## License

- **Code:** © 2026 Ivan Bagaturiya, licensed under the [GNU Affero General Public License v3.0 or later](LICENSE). You may use, study, change and host it. If you run a modified version for others, e.g. on a website, you must make your source code available under the same license.
- **Demo scan** (`demo/demo_model.ply`): © 2026 Ivan Bagaturiya, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Free to reuse with credit.
- **Libraries** loaded from jsDelivr (three.js, Spark, meshoptimizer, rhino3dm) are under their own MIT licenses.
