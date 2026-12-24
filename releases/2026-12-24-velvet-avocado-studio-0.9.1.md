# Velvet Avocado Studio 0.9.1

Released 24 December 2026

## Minor Chat compatibility fixes

Chat is better at matching your request to the models and settings you’ve saved for different tasks. The biggest difference is how it uses the images, video and audio you attach.

### Use the same images in different ways

Imagine you attach a portrait of a character and a photo of a train station. What Chat does with those two images depends on what you ask for.

- **Create a still.** “Show this character waiting on the platform.” Chat can use both pictures to compose a new image with your saved image editing model.
- **Animate between frames.** “Start on the portrait and end on the empty station.” Chat treats the pictures as the opening and closing frames of a video.
- **Guide the look of a shot.** “Use these as references for a tracking shot through the station.” Chat can use both images to guide the scene while leaving the camera free to start and finish elsewhere.

If you want to animate a single still, Chat now uses it as the starting frame when the model offers separate start and end frames.

### Keep your framing consistent

Chat and Generate Media now use the same rules for aspect ratios. If you ask for a widescreen shot and your project already uses a matching size, Chat keeps that size. For models that offer only preset dimensions, Chat looks for a preset that matches your framing.

### Match sound to a scene

Chat also does a better job of choosing between music and sound effects when you attach a video. Try asking for the sound of a train pulling in. With a compatible model, the clip guides the timing and your description guides the sound.

[Download Velvet Avocado Studio](https://velvetavocado.com/download)
