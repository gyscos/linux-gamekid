# linux-gamekid

Arch Linux's `linux` kernel package with one patch for the GameKid, a mini-PC game console whose
HDMI display loses the picture for up to ~2.6 s when the i915 driver takes over from the firmware
at boot:

- `i915-infoframe-fastset.patch`: i915 takes over the firmware's HDMI output with a fastset even
  when the firmware's infoframes (GCP, AVI, SPD, vendor) differ from the driver's, rewriting them
  on the live pipe instead of doing a full modeset, which blanks the display.

Everything else is Arch's package at the same release. It builds `linux-gamekid` and
`linux-gamekid-headers` (for DKMS modules), without the docs package, and its kernel release ends
in `-gamekid`, so it installs next to `linux`.

## Updating

`./update` brings the PKGBUILD to the `linux` release in Arch's `[core]`: it checks that the
patches still apply, regenerates `PKGBUILD` from Arch's packaging (`generate.py`), commits, pushes,
and has AURCache check the package, which builds and publishes the new version. It does nothing
when the PKGBUILD is already current. A changed patch for the same release bumps `pkgrel` (1.1,
1.2...).

Don't edit `PKGBUILD`, `config.x86_64` or `keys/` by hand: they are regenerated.

## Licenses

The packaging files come from Arch Linux, under 0BSD (`LICENSE`). The patch is for the Linux
kernel, under GPL-2.0-only.
