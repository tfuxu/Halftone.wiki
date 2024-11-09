**What to do before making a new tag (release):**
1. Update changelogs in [`CHANGELOG.md`](https://github.com/tfuxu/Halftone/blob/main/CHANGELOG.md) and [`metainfo.xml`](https://github.com/tfuxu/Halftone/blob/main/data/io.github.tfuxu.Halftone.metainfo.xml.in.in)
2. Update version number in [`pyproject.toml`](https://github.com/tfuxu/Halftone/blob/main/pyproject.toml)
2. Update project's version in [`meson.build`](https://github.com/tfuxu/Halftone/blob/main/meson.build)

**How to manually update translation file:**
```shell
ninja -C builddir halftone-update-po
```