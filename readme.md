# ARGUS Wrynose BSP manifest

`feature/wrynose-bsp` uses the released Variscite BSP
`mx8mp-yocto-wrynose-6.18.20_2.0.0-v1.1` with Linux 6.18.20 and U-Boot 2026.04.
The manifest pins every source project to the verified release commit and adds
the Mountz `meta-argus-apps` hardware bring-up branch.

Use a new Yocto workspace for Wrynose. The existing Kirkstone workspace and
manifest branch remain independent.

```bash
repo init -u git@github.com:Mountz/mountz-Emb-Linux.git \
  -b feature/wrynose-bsp -m default.xml
repo sync -j8 --current-branch
```

For a stock Variscite checkout, use `-m wrynose-stock.xml` in its own directory.

Build and start the Wrynose Docker image from the builder repository's
`feature/wrynose-builder` branch:

```bash
./build-container.sh --wrynose
./run-yocto-builder.sh --wrynose /path/to/wrynose-workspace
```

Inside the container, from the workspace root:

```bash
MACHINE=imx8mp-var-dart DISTRO=fsl-imx-xwayland . ./var-setup-release.sh build_xwayland
bitbake-layers add-layer ../sources/meta-argus-apps
bitbake fsl-image-argus-bsp
```

The vendor setup prompts for the NXP BSP license on first use. For the stock
manifest, omit `bitbake-layers add-layer` and build `fsl-image-gui` instead.
On subsequent sessions use `source setup-environment build_xwayland`.
The development image uses the stock Variscite partition layout and is for
hardware bring-up. The ARGUS application and A/B update system are pending port.
