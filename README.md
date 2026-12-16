# Multi-Model AI Image Reference & Aspect Ratio Matrix

Open MIT reference specification for structuring up to 5 reference images, target aspect ratios, and 1K/2K/4K export dimensions across **Google Nano Banana 3**, **OpenAI GPT Image 2.6** (Economy, Flare, Sunburst), and **ByteDance Seedream 5.5**.

Companion resource for [Img2Gen](https://img2gen.com/) ([日本語スタジオ](https://img2gen.com/ja-JP/ai-image-generator)).

## Resolution & Aspect Ratio Presets

| Aspect Ratio | 1K Draft | 2K Standard | 4K Master | Primary Use Case |
| --- | --- | --- | --- | --- |
| `1:1` | `1024 x 1024` | `2048 x 2048` | `4096 x 4096` | Product listings, avatars, square creatives |
| `16:9` | `1024 x 576` | `2048 x 1152` | `4096 x 2304` | [YouTube Thumbnails](https://img2gen.com/youtube-thumbnail-generator), widescreen headers |
| `9:16` | `576 x 1024` | `1152 x 2048` | `2304 x 4096` | Vertical mobile stories & ad placements |
| `4:3` | `1024 x 768` | `2048 x 1536` | `4096 x 3072` | Feed ads, blog and slide visuals |
| `3:4` | `768 x 1024` | `1536 x 2048` | `3072 x 4096` | Portrait posters, Pinterest-style pins |

Pixel sizes are nominal (long edge 1024 / 2048 / 4096); exact output dimensions can differ slightly by model. Img2Gen's studio offers 1:1, 4:3, 16:9, 3:4, 9:16 and Auto. For a 4:5 social feed ad, generate 1:1 or 4:3 and crop to 4:5 in an editor (as the [AI Ad Creative Generator](https://img2gen.com/ai-ad-creative-generator) guide suggests).

## Multi-Reference Prompting Workflows

- **Identity & Portrait Consistency**: Pin 1–2 clean front-lit reference portraits in [Seedream 5.5](https://img2gen.com/seedream-5-5) or [AI Headshot Generator](https://img2gen.com/ai-headshot-generator) to reduce drift across lighting changes.
- **Product + Scene Compositing**: Supply up to 5 reference assets (product cutout, background texture, lighting style, typography framing) with explicit slot roles (`Ref 1 = subject`, `Ref 2 = backdrop`).
- **Low-Cost Iteration**: Run rapid layout drafts on **GPT Image 2.6 Economy** (1 free 1K trial image included on Img2Gen) before upscaling final selections to 4K.

## License

MIT License
