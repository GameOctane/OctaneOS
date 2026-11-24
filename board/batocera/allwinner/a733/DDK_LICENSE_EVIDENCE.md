# PowerVR DDK License Evidence

This file records the provenance and licensing basis for the PowerVR BXM-4-64 DDK
userspace libraries bundled in `fsoverlay/usr/local/lib/` and `fsoverlay/usr/lib/`.

## Package Details

| Field | Value |
|-------|-------|
| Package | `xserver-xorg-img-bxm` |
| Version | `1.21.1-2` |
| Architecture | `arm64` |
| DDK Version | `24.2.6603887` |
| BVNC | `36.56.104.183` |
| **Section** | **`free`** |
| **Maintainer** | **`Allwinnertech`** |
| Source repo | Radxa a733-bullseye apt repository |

## Status (updated 2026-11-24): no redistribution grant found

We have not found any license or redistribution grant for these binaries. Nothing in this file
should be read as permission. What we know:

- The package has **no copyright or license file**. Its control file says `Section: free` and
  `Maintainer: Allwinnertech`.
- `Section: free` is a label in a vendor package. It is not a license grant, and nothing inside the
  package backs it up.
- The Deepin project (`deepin-community/img-gpu-bin`) hosts the same DDK 24.2 binaries
  (`bin/ddk242/36.56.104.183/arm64/`). An earlier version of this file used that as supporting
  evidence. It is not: Deepin's own `debian/copyright` for that repo reads, in full,
  **"Closed source."** Public hosting is not a grant.
- The kernel module (`pvrsrvkm`) is a separate matter: its source is MIT licensed.
- The userspace libraries listed below are therefore treated as proprietary, with
  redistribution rights **unconfirmed**.

Not found: any EULA for the Allwinner DDK userspace, any Radxa apt repository terms, and how other
distributions (Armbian, Batocera) treat these files. Any of these could change the picture.

This is a record of facts, not legal advice.

### Questions sent

On 2026-11-24 the maintainer asked Allwinner (`product.consumer@` and `service@allwinnertech.com`)
and Radxa (`support@radxa.com`) whether these binaries (and Allwinner's `libcedarc` 2.0.0, which
is not in the image) may be redistributed in a free image, or whether users should fetch them from
Radxa's repository. No reply yet. Record any answer here.

### Contrast: another PowerVR package

The Batocera upstream `img-gpu-powervr` package for StarFive/JH7110 states:
```
IMG_GPU_POWERVR_LICENSE = Strictly Confidential
IMG_GPU_POWERVR_REDISTRIBUTE = NO
```
That shows PowerVR userspace is often restricted. Ours is unknown, not known to be free.

### If the answer is no

The fallback is a preparation step on the user's own computer that downloads the files from
Radxa's repository and inserts them while writing the card, so the project never hosts them. A
download on first boot cannot work, because setting up Wi-Fi needs the screen, which needs this driver.

## Git Commit Recording Inclusion

The DDK was added to OctaneOS in commit `a3a6c84`:

```
feat: bake PowerVR DDK into image and re-enable xpad LEDs

Bundle Radxa a733-bullseye xserver-xorg-img-bxm DDK v24.2.6603887
(Section: free, Maintainer: Allwinnertech) directly into the fsoverlay.
```

Date: Tue Jun 23 22:33:57 2026 -0700

## Files Included

From `xserver-xorg-img-bxm_1.21.1-2_arm64.deb`:

**`/usr/local/lib/`**
- `libEGL.so.1.0.0`
- `libGLESv2.so.2.0.0`
- `libGLESv1_CM.so.1.1.0`
- `libgbm.so.1.0.0`
- `libglapi.so.0.0.0`
- `libvulkan.so.1.3.280`
- `libpvr_mesa_wsi.so`
- `dri/pvr_dri.so`
- `dri/sunxi-drm_dri.so`
- `dri/swrast_dri.so`

**`/usr/lib/`**
- `libGLESv2_PVR_MESA.so.24.2.6603887`
- `libGLESv1_CM_PVR_MESA.so.24.2.6603887`
- `libsrv_um.so.24.2.6603887`
- `libglslcompiler.so.24.2.6603887`
- `libpvr_dri_support.so.24.2.6603887`
- `libPVROCL.so.24.2.6603887`
- `libPVRScopeServices.so.24.2.6603887`
- `libsutu_display.so.24.2.6603887`
- `libufwriter.so.24.2.6603887`
- `libusc.so.24.2.6603887`
- `libVK_IMG.so.24.2.6603887`
