# Velvet Avocado Studio 0.9.2

Released 25 December 2026

## Bug fixes

This patch fixes problems with image quality settings, Kling 4 image counts and provider pricing checks.

### Image quality changed with project resolution

Changing the resolution of a project could affect the quality setting used for image generation. Chat and Generate Media now respect the quality you saved for the model and task under **Preferences → Generation → Image**, even when you change the project resolution.

If you choose a different quality for a single request, that choice applies only to that image. The next request uses your saved setting again. If you haven’t saved a quality setting, the provider’s default applies.

### Kling 4 used the wrong series size

When you requested a series of images with Kling 4 on fal.ai, the image count could be lost between choosing your settings and submitting the request. Both the cost estimate and the generation request now respect your selection of **Auto** or a specific count. The fix covers prompts with and without a reference image.

### Missing price estimates blocked generation

A provider’s failure to return a price estimate could prevent you from starting a generation. You can proceed when an estimate is unavailable. Provider charges still apply.

### Cost checks interrupted active jobs

A timeout while checking the final charge for an earlier job could interrupt a generation in progress. The two jobs now run independently.

Velvet Avocado Studio also stops retrying unresolved charges after ten checks or seven days, whichever comes first. Reopening a project preserves that limit. If a charge is still missing, use **Cost and Usage → Resync costs** to check again.

**Before updating** — Opening a project for editing in 0.9.2 updates its database. If you need to keep using an older version, make a backup of the project first.

[Download Velvet Avocado Studio](https://velvetavocado.com/download)
