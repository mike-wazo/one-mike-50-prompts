# one-mike-50-prompts

50 duct-taped image prompts for testing same-character consistency across wildly different visual styles.

Tested with `gpt-image-2` using one Mike Wazowski reference image.

![50 generated Mike style examples](./images/hero-grid.png)

## What's Inside

- `prompts/styles.json` - English prompt catalog for all 50 styles.
- `images/` - generated example images for each prompt.
- `images/hero-grid.png` - overview grid of all 50 results.

## Prompt Format

Each item in `prompts/styles.json` has:

- `id` - two-digit display order.
- `slug` - stable file-friendly name.
- `title` - readable style name.
- `category` - rough grouping.
- `bestFor` - what the prompt is trying to stress-test.
- `prompt` - the style-specific prompt text.

The prompts were written to test whether a model can keep the same character identity while forcing unusual media, UI, object, game, photo, and craft contexts.

## Note

This is an unofficial fan prompt experiment.
