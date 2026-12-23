# Transparent PNGs: Generate a Sheet or Extract Layers?

<!-- adc-guide-date=2026-12-23 -->

Your storefront needs nine fruit icons. If you're making them from scratch, one transparent 3×3 sheet may be enough: export the sheet as-is or crop it locally. If the icons must match an already approved poster, start from that poster and extract separate layers. A similar-looking generated apple is not the same asset.

## Pick the deliverable first

| What you need | Start here | Check before shipping |
| --- | --- | --- |
| One transparent illustration | Generate one PNG with native transparency | The background uses real alpha, not painted white or checkerboard squares. |
| Nine new icons in non-touching cells | Generate one transparent sheet, then crop it locally | Nothing crosses a cell boundary and each crop retains useful resolution. |
| Individual objects from an existing layout | Run Seedream 5.5 layer decomposition on the source image | Each intended object has its own file; inspect occlusions and edges. |
| Exact logos, packaging text, or hidden details | Use the original design assets or a manually reviewed mask | Layer decomposition may reconstruct pixels rather than preserving them. |

## Try it locally: Validate and cut a transparent sheet

**Prerequisites:** ImageMagick 7 (`magick`), a POSIX-compatible shell, and a PNG sheet named `fruit-grid.png`. Use your own artwork or save Figure 1's original PNG from the source article below. The sheet must have three equally spaced rows and columns, with each subject fully inside its cell. No API key or paid request is needed for this exercise.

```sh
magick identify -format '%m %wx%h\n' fruit-grid.png
magick fruit-grid.png -alpha extract -format 'minimum alpha=%[fx:minima]\n' info:
mkdir -p crops
magick fruit-grid.png -crop 3x3@ +repage +adjoin 'crops/fruit-%02d.png'
magick montage crops/fruit-*.png -thumbnail 128x128 -tile 3x3 -geometry +8+8 \
  -background '#222222' preview-dark.png
magick montage crops/fruit-*.png -thumbnail 128x128 -tile 3x3 -geometry +8+8 \
  -background '#f4f4f4' preview-light.png
```

**Expected output:** If you use Figure 1, the reported dimensions are `1536x1024`. Minimum alpha should be `0` for that sample; `1` means the input is fully opaque. With a valid grid and a fresh `crops` directory, expect nine numbered PNG files and two contact sheets. The alpha check alone doesn't prove that the *intended* background is transparent. Open both contact sheets and look for halos, clipped stems, and missing gaps between objects. If one cell clips the asset, adjust the grid, use manual crops, or try layer decomposition instead.

## When to use the API instead

- **New sheet:** The source experiment used GPT Image 1.5 with `background: "transparent"` and PNG output. Ask for equal cells, generous margins and gutters, and no grid lines or overlaps. This generates one PNG, not one PNG per object. Model and channel support matters: the source reports that the tested `gpt-image-2` configuration rejected the same background setting. Check the current model and channel in the generation reference before sending a request.
- **Existing composition:** Start with one approved input image. The Seedream endpoint is `POST /seedream/images`; the public endpoint metadata lists `doubao-seedream-5.5` and the `layer_decomposition` flag. Choose the 5.5 model and enable decomposition rather than asking a text-to-image model to redraw the poster. Use the reference below for the full input schema and credential setup. In the source test, the response produced one background and nine separate transparent assets. Treat that count as an observation, not a guarantee. Map layers by inspecting the contents, not by assuming an output order.

The Ace Data Cloud experiment recorded **0.55 Credits** for the newly generated transparent sheet and **3.53 Credits** for decomposition starting from an existing source. These were different deliverables in one experiment, not present-day pricing or a controlled edge-quality comparison. This README makes no live generation requests.

## Troubleshooting

- **The PNG looks transparent in a preview but alpha is fully opaque.** Open the original download, not a screenshot or a flattened preview. Verify the file's alpha rather than relying on the viewer's background.
- **Crops contain parts of neighboring subjects.** The crop command divides by position; it doesn't detect objects. Use an aligned grid with wider gutters, or extract layers from the existing design.
- **The extracted object has invented details.** Occluded parts may be filled in. Compare against the approved asset and use original artwork or a reviewed mask when fidelity is mandatory.
- **The API rejects the requested model or parameter.** Recheck the selected model, calling channel, and endpoint schema before retrying. Don't swap to an unverified model and assume the same transparency behavior.

## Sources

- [Ace Data Cloud's transparent PNG experiment](https://platform.acedata.cloud/blog/transparent-png-generation-vs-layer-decomposition?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=transparent_png_assets_readme_source_blog)
- [Ace Data Cloud OpenAI Images Generations API](https://platform.acedata.cloud/documents/openai-images-generations?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=transparent_png_assets_readme_docs)
- [Ace Data Cloud Seedream Images API](https://platform.acedata.cloud/documents/seedream-images?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=transparent_png_assets_readme_docs)
