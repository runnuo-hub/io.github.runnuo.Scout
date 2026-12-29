# Scout

Monitor public sources and report changes with supporting evidence.

This repository maintains the Nuo Hub distribution recipe for `io.github.runnuo.Scout` as a portable bundle of independently versioned packages. Desktop identifies this package as `scout-suite`. The publisher maintains the implementation separately.

- [Package recipe](package.toml) records the runtime ID, version, bundle digest and file hashes.
- [Listing](metainfo.toml) supplies the display name, summary and developer namespace.
- [Listing icon](icon.png) and [editable SVG](icon.svg).
- [Nuo Hub](https://runnuo-hub.github.io/registry/) distributes approved builds. Open **Extensions** in a compatible Nuo Desktop build and search for `scout-suite`.

## Rebuild the icon

After editing `icon.svg`, run the following command with librsvg and ImageMagick 7.

```sh
rsvg-convert -w 512 -h 512 icon.svg | magick - -filter Lanczos -resize 128x128 -strip -depth 8 -define png:exclude-chunk=all -define png:compression-level=9 PNG32:icon.png
```

## Updates

Submit changes by pull request. Follow the [review guide](https://github.com/runnuo-hub/hub). Changes are eligible for publication after review and inclusion in the [signed registry](https://github.com/runnuo-hub/registry). The distribution ID identifies the integration and implies no endorsement by upstream projects.
