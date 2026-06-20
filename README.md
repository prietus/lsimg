# lsimg

Like `ls`, but for images — show a grid of labelled thumbnails directly in your
terminal.

`lsimg` is inspired by [lsix](https://github.com/hackerb9/lsix), but it isn't
limited to sixel terminals. It **autodetects** which graphics protocol your
terminal speaks and uses the right one:

| Protocol | Terminals |
| --- | --- |
| **kitty graphics** | kitty, Ghostty, WezTerm |
| **iTerm2 inline images** | iTerm2, VS Code terminal |
| **sixel** | xterm (vt340), foot, mlterm, … |

## Requirements

- [ImageMagick](https://imagemagick.org) (`magick` / `montage`)
- For kitty-protocol terminals, the `kitten` helper (ships with kitty) is used
  when available; otherwise a built-in native fallback is used.

On macOS:

```sh
brew install imagemagick
```

## Install

```sh
git clone <this-repo> lsimg && cd lsimg
chmod +x lsimg
ln -s "$PWD/lsimg" /opt/homebrew/bin/lsimg   # or anywhere on your PATH
```

## Usage

```sh
lsimg                      # all images in the current directory
lsimg *.png photo.jpg      # specific files
lsimg ~/Pictures some/dir  # recurse into directories
lsimg -t                   # transparent background (see below)
lsimg --help
```

With no arguments, `lsimg` shows every image in the current directory. Given
directories, it lists each one in turn.

### Transparent terminals

There is no escape sequence that reports whether your terminal background is
transparent (`OSC 11` returns an opaque RGB triple with no alpha), so it can't
be autodetected. Instead, pass `-t` / `--transparent` to render the thumbnail
grid with a transparent background, so a transparent terminal shows through the
gaps and behind the labels:

```sh
lsimg -t ~/Pictures
```

This works best on kitty and iTerm2 (both honor PNG alpha). Sixel transparency
depends on the terminal.

## Configuration

Everything is autodetected, but you can override via environment variables:

| Variable | Description | Default |
| --- | --- | --- |
| `LSIMG_PROTOCOL` | Force `kitty`, `iterm`, or `sixel` | autodetect |
| `LSIMG_TRANSPARENT` | `1` = transparent background (same as `-t`) | `0` |
| `LSIMG_TILESIZE` | Thumbnail size in pixels | `120` |
| `LSIMG_WIDTH` | Screen width in pixels | autodetect |
| `LSIMG_FONT` | Label font (name or path; see `magick -list font`) | autodetect |
| `LSIMG_FONTSIZE` | Label point size | derived from tile size |
| `LSIMG_BACKGROUND` | Montage background color | from terminal |
| `LSIMG_FOREGROUND` | Label text color | from terminal |

Example:

```sh
LSIMG_TILESIZE=160 LSIMG_PROTOCOL=kitty lsimg ~/Pictures
```

## Notes

- Supports JPEG, PNG, GIF, WebP, TIFF, BMP, ICO, SVG, EPS, HEIC, AVIF, and more
  (anything ImageMagick can read).
- Multi-frame images (GIF/WebP/AVIF/HEIC) show only the first frame in directory
  mode; pass a filename explicitly to see all frames.
- Works through `tmux` (escape-sequence passthrough) and over SSH.
- On macOS, ImageMagick often ships without registered fonts; `lsimg` detects a
  system font file automatically so labels still render.

## License

[MIT](LICENSE)
