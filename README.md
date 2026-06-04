# icons

A small collection of stroke-based icons in two formats:

- **`svg/`** — editable Lucide-style sources, 24×24 viewport, `stroke-width=2`, `stroke-linecap="round"`, `stroke-linejoin="round"`. Each icon ships with its own stroke colour so it works on both light and dark backgrounds without recolouring.
- **`png/`** — 96×96 rasterised versions, transparent background, ready to drop into a README via `<img>`.

Every PNG is rendered from the matching SVG with `rsvg-convert -w 96 -h 96`. The two sets stay in lockstep.

## Catalogue

| | Name | Stroke | | | Name | Stroke |
| :---: | :--- | :---: | :---: | :---: | :--- | :---: |
| <img src="png/activity.png" width="32"> | `activity` | `#0EA5E9` | | <img src="png/list-plus.png" width="32"> | `list-plus` | `#14B8A6` |
| <img src="png/audio-lines.png" width="32"> | `audio-lines` | `#EC4899` | | <img src="png/music.png" width="32"> | `music` | `#8B5CF6` |
| <img src="png/cpu.png" width="32"> | `cpu` | `#F97316` | | <img src="png/package.png" width="32"> | `package` | `#B45309` |
| <img src="png/download.png" width="32"> | `download` | `#14B8A6` | | <img src="png/scale.png" width="32"> | `scale` | `#EAB308` |
| <img src="png/file-code.png" width="32"> | `file-code` | `#3B82F6` | | <img src="png/shield-check.png" width="32"> | `shield-check` | `#10B981` |
| <img src="png/folder.png" width="32"> | `folder` | `#F97316` | | <img src="png/sliders-horizontal.png" width="32"> | `sliders-horizontal` | `#A855F7` |
| <img src="png/globe.png" width="32"> | `globe` | `#3B82F6` | | <img src="png/tag.png" width="32"> | `tag` | `#E11D48` |
| <img src="png/hard-drive.png" width="32"> | `hard-drive` | `#8B5CF6` | | <img src="png/terminal.png" width="32"> | `terminal` | `#22C55E` |
| <img src="png/key-round.png" width="32"> | `key-round` | `#EAB308` | | <img src="png/triangle-alert.png" width="32"> | `triangle-alert` | `#DC2626` |
| <img src="png/layers.png" width="32"> | `layers` | `#6366F1` | | <img src="png/webhook.png" width="32"> | `webhook` | `#06B6D4` |
| <img src="png/media-session.png" width="32">  | `media-session` | `#D946EF` | | <img src="png/wrench.png" width="32"> | `wrench` | `#64748B` |
| | | | | <img src="png/zap.png" width="32"> | `zap` | `#F59E0B` |

## Usage

Reference any PNG directly from a Markdown or HTML `<img>` tag:

```markdown
<img src="https://raw.githubusercontent.com/<user>/icons/main/png/package.png" width="32">
```

Or include the SVG inline if you need to recolour it or animate it.

## Adding a new icon

1. Drop the SVG into `svg/`. Keep the 24×24 viewport and `stroke-width=2` so it sits next to the rest visually.
2. Re-render the PNG:
   ```bash
   rsvg-convert -w 96 -h 96 svg/<name>.svg -o png/<name>.png
   ```
3. Add a row to the table above.

## License

CC0 — public domain. Use freely.
