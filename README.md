# AnchorSCAD Browser

[Open the V2 gallery](https://owebeeone.github.io/anchorscad-browser/)

Explore 489 generated examples alongside their construction paths and Python source. Open multiple views of one example to compare parts, inspect components and download the original files.

Use **Copy link** beside Duplicate to share a pane. The link opens the example in a new desktop and restores the view, including the selected path segment or Python line. In **3D**, switch between model and face normals and toggle **World axes** to see millimetre graduations at the model origin. Narrow panes keep these controls under the three-dot menu.

Use the 3D part selector to compare individual parts in separate panes. Save STL creates a binary STL from the selected part or the entire printable assembly in millimetres, excluding anchors. Save STL (shells) keeps distinct meshes separate, without a Boolean union. Save GLB and Save 3MF retain the complete original assembly.

On phones, tap a module to browse its examples. Use the expand button in Models for a full-screen grid. Tap a thumbnail to return to the viewer. The floating menu keeps Models available in fullscreen. You can also install the website from a supported browser for standalone use.

Use **Open in new window** on a tab to move the view into a separate browser window or mobile tab. Select it in **Open views** to bring it forward. Choose **Dock back** to return it to the workspace. Closing the separate window closes that view.

Long press or right-click an inactive desktop in the application menu to remove it. Switch to another desktop first if you want to remove the active one.

## Published snapshot

- [AnchorSCAD Viewer](https://github.com/owebeeone/anchorscad-viewer/tree/d749f38afb9f097e77a993a26b413812713a7b0f)
- [Gryth](https://github.com/owebeeone/gryth-ui/tree/2c661dc4a53b8be7fc2d931001ae3a54ad4f53fc)
- [AnchorSCAD Core and Runner](https://github.com/owebeeone/anchorscad-core/tree/c75f4aa7652bb0e120643f45bb63c82cb3698dd0)
- [AnchorSCAD models](https://github.com/owebeeone/anchorscad/tree/f3e8033b6a94dcd6b59d2aa6ea180316f030a355)
- [Python OpenSCAD exporter](https://github.com/owebeeone/pythonopenscad/tree/081861de1f46dcbd4827af177d175bb61abe55c9)

The combined Runner index covers 185 modules. The Errors panel records an import failure for the Steinman Zachary toy module. All examples that loaded rendered successfully.

## Static distribution

GitHub Pages serves the release branch's docs directory. The root opens the V2 viewer. The original Runner index is preserved. For GLB and generated SCAD, the viewer maps each logical filename to a lossless compressed object and restores the original bytes before display or download. Direct consumers of status.json also need that mapping.

See the [packaging instructions](https://github.com/owebeeone/anchorscad-viewer/blob/d749f38afb9f097e77a993a26b413812713a7b0f/dev-docs/pages-gallery.md) to build a fresh site. Please report viewer or model issues in the corresponding source repository.
