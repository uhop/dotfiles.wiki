# imop

Optimize and convert images for the web. Automatically selects the best available tool for each format with fallback chains.

## Usage

```
imop photo.jpg                # Optimize in place
imop photo.jpg out.jpg        # Optimize to new file
imop photo.jpg photo.webp     # Convert to WebP
imop images/                  # Batch optimize in place
imop images/ output/          # Batch to output dir
imop --to webp images/        # Batch convert to WebP
```

## Commands

| Command | Description |
|---|---|
| `optimize`, `o` | Re-compress in same format (default) |
| `convert`, `c` | Convert to format of output file |
| `batch`, `b` | Process all images in a directory |

Commands can be omitted &mdash; `imop` infers the operation from arguments (file vs directory, same vs different extension).

## Options

| Option | Description |
|---|---|
| `-q, --quality N` | Quality 0&ndash;100 (default: 80) |
| `--lossy` | Force lossy compression |
| `--lossless` | Force lossless compression |
| `--best` | Use slow-but-best compressor (`guetzli`/`zopflipng`) |
| `--to EXT` | Target format for batch conversion |
| `--suffix TAG` | Append tag to output names |
| `-j, --jobs N` | Parallel jobs for batch (default: 1, 0 = nproc) |
| `-n, --dry-run` | Show commands without running |

## Supported formats and tools

Supported formats: **JPEG**, **PNG**, **WebP**, **AVIF**.

| Format | Mode | Tools (preference order) |
|---|---|---|
| JPEG | lossless | `jpegoptim` |
| JPEG | lossy | `mozjpeg` (cjpeg) > `jpegoptim` |
| JPEG | best | `guetzli` (very slow, quality &ge; 84) |
| PNG | lossless | `oxipng` > `optipng` |
| PNG | lossy | `pngquant` + `oxipng` > `pngquant` + `optipng` |
| PNG | best | `zopflipng` (very slow) |
| WebP | | `cwebp` |
| AVIF | | `avifenc` |

### Installing tools

```bash
brew install jpegoptim mozjpeg oxipng pngquant webp libavif
brew install guetzli zopfli    # slow-but-best compressors (optional)
```

## Sibling: cxop

For general compression (`.gz`/`.br`/`.zst` sibling variants for HTTP content negotiation), reach for [cxop](Cxop). `imop` handles raster images (JPEG/PNG/WebP/AVIF); `cxop` produces generic compression siblings for anything else worth compressing. Same scaffolding (options.bash, batch + parallel + dry-run), different codecs.
