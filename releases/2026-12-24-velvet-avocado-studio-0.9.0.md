# Velvet Avocado Studio 0.9.0

Released 24 December 2026

## From screenplay to first shot with Chat

Open **Chat**, choose a model and tell it what you want to make. You can start with a finished screenplay, a few lines of dialogue or just a picture in your head. Chat can work directly with your project, so the characters, scenes and reference images you create are there when you open the rest of Velvet Avocado Studio.

### Use the account you already have

If your Claude or ChatGPT plan includes the corresponding tool, you can use that account for Chat. Choose your connection in Settings and sign in when prompted.

- **ChatGPT** — Install the ChatGPT desktop app and sign in. Choose **Codex** in Velvet Avocado Studio. It uses the Codex command-line tool that comes with supported desktop installations. If Settings can’t find it, you can also select an installed Codex CLI. [Check ChatGPT plan access](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan).
- **Claude** — Install the Claude Code command-line tool and sign in with your Claude account. Choose **Claude Code** in Velvet Avocado Studio. You don’t need the Claude desktop app. [Check Claude plan access](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan).
- **OpenRouter** — Connect your OpenRouter API key and pick a compatible Chat model. You can try different models through the same connection.
- **Ollama** — Choose a compatible model running on your own computer.

Your plan’s usage limits still apply. Image, video and audio generation use the provider you choose for that task and may cost extra.

### Start with a screenplay

Attach your screenplay or story and choose **Break down screenplay**. You’ll get a breakdown of the scenes, characters, locations, props and costumes. Scene numbers such as 12A stay intact, so you can go back to the script and ask about a specific moment.

Imagine your script opens with Alice waiting for the last ferry. Here’s one way to work through that scene in Chat.

> Create a character for Alice and a location for the ferry terminal. Use the descriptions in the screenplay. Then create Scene 12A.

> Write an image prompt for Alice based on how she’s described in that scene. Keep the red coat, but make it look like she’s been standing in the rain for an hour.

> Generate a reference image from that prompt and save it with Alice.

Before you approve the image, you can review the prompt, model, destination and estimated cost. Edit the wording right there if the picture in your head is a little different. When the image is ready, it appears in the conversation and in Alice’s project folder.

### Or start with an idea

You can skip the screenplay entirely. Describe a character, ask for a scene, or use Chat to try out a shot before creating anything.

> A lighthouse keeper hears a knock at the door halfway through a storm. Give me three ways to frame that moment, then turn the second one into a five-second video prompt.

Choose **Suggest visual style** to develop a look for the project. **Improve still prompt** helps refine a single frame, while **Improve moving prompt** adds camera movement, action and timing. If you find yourself repeating the same steps, describe them to **Create Workflow** and review the draft before saving it.

### Compare images and reuse a prompt

When you generate several images together, you can browse the variations in Chat. Enlarge one, zoom in and use the arrow keys to compare details. Press Escape to return to the same image in the conversation.

If you like the framing but want different lighting, reuse the prompt. You can change just the lighting, keep the same character or scene as the destination and save the draft. Saving an edit won’t start another generation.

### Keep working in the conversation

- Ask Chat to find the harbour shots from a scene, play a clip or show you a reference image. You can also ask it to assign existing media to a character, location or scene.
- Turn actions off when you’re brainstorming, ask to approve actions yourself or let Chat handle eligible low-risk steps. You can see what it’s doing and how long it’s been working.
- Edit your latest message, copy a question or export the conversation as Markdown. Chat warns you when a long conversation is approaching the model’s limit.

## Set up your favourite models once

You might prefer one model for creating a shot, another for extending it and a third for upscaling the final cut. You can now save each choice separately.

1. Open guided setup from **Getting Started** or **Settings → Generation**. Choose from model families available through your connected providers.
2. Review which model and provider will handle each task. Set a default, keep preferred alternatives and adjust settings for individual tasks.
3. In **Generate Media**, choose **Simple** to start with your defaults and shortlist. Switch to **Advanced** whenever you want the full catalogue. Your prompt and reference files stay in place.

You can change one default later without repeating setup. If a generation fails, you choose whether to try another provider.

## Choose a video length and check the cost

Pick a duration your model supports, or choose **Auto** where available and let the model decide how long the shot needs to be. When the final length is unknown, you may see a price range. Estimates for supported fal.ai and WaveSpeed models now take more of the shot into account, including resolution, reference footage and available account pricing.

## Write notes and screenplays inside your project

Start a treatment in Markdown, jot down a plain text location list or write a Fountain screenplay directly in a scene. The new document editor lets you format text, add links and switch to the source. Fountain understands screenplay elements such as scene headings, character cues and dialogue.

A script saved with a scene also appears in **Documents**. Filter by location to find it again. Both views open the same file, so you can revise a line without keeping two copies in sync. If another application changes the file while you’re editing, you can save your work as a copy and keep both versions.

## Give each character a voice

**Character Voices** brings your cast and their saved voices together. Audition provider voices, reuse a saved voice or create one from a recording with a supported provider. Set a default for each character so you can return to the same voice across scenes.

In **Recording Booth**, paste a block of dialogue or Fountain text, review the lines and match the speakers to characters. You can create missing characters as you go. After cleaning up a recording, switch between versions to hear the difference. You can restore an earlier version without losing the original performance.

The **Speech** panel in the Editor lets you audition voices, generate a line and place it on a new audio track. You can also select a performance on the timeline and convert its voice while keeping the source recording.

## Keep track of every take

Open **List** view to compare your media in a table. Choose the columns you need, drag them into order and click a cell to edit it. Sort by Scene, then Shift-click Shot and Take to put each setup’s performances together. Each folder remembers its sort order.

Rate your clips, mark a **Good take** or flag a reject. When you generate another version, use **Auto** to pick the next take number. An upscale keeps the original scene, shot and take, with a link back to its source.

Production details can travel with supported files, including JPEG, PNG, MOV, MP4, WAV and MP3. Which fields appear in another editor depends on the format and the editor. For unsupported formats, the details stay in your project.

## Skim footage without opening every clip

Move across a video thumbnail to scrub through a silent preview. When you spot the moment you want, press **V** with the tile focused to play the original in the sidebar. Use the arrow keys to scrub and Escape to stop. Project indexing runs in the background while you work.

## More models and provider support

The bundled media catalogues have grown from 2,844 to 3,402 entries across providers. That count includes different ways to use the same model, such as creating, editing and extending a video. Availability depends on your provider and account.

- Generate music and sound effects directly through ElevenLabs. The new options include ElevenLabs Music v2.5, Sound FX v3, Eleven v4 and Voice Changer v2.
- Explore updated image, video and audio catalogues from Atlas Cloud, fal.ai, Higgsfield, OpenRouter and WaveSpeed. Guided setup includes options such as GPT Image 2.5, Seedance 2.5 and separate image and video upscalers where supported.
- Check Higgsfield credit estimates before submitting a request.

## Fixes and improvements to existing services

- Provider catalogues now load missing model details before marking a saved choice unavailable. Refreshing a catalogue handles expired sign-ins more reliably.
- Chat remembers the model you used in each conversation. Codex and Claude Code connections have clearer sign-in and recovery options, and Ollama applies your context setting to screenplay breakdowns and prompt work.
- On smaller screens, Chat keeps the conversation visible while you review an image request. Reusing a prompt brings the editable copy into view.
- Windows now retries saving preferences such as folder sorting if another program briefly locks the file.
- On Mac, you can retry saving a provider key if you declined the Keychain request during setup.
- Choose a frame rate for your edit and adjust the timeline to match.
- Use the **View** menu to zoom the whole interface from 50% to 200%. Press Command+0 on Mac or Ctrl+0 on Windows to return to actual size.
- The official build sends an app-open event to PostHog with a random installation identifier, operating system, app version and whether it’s the first recorded launch. The event contains no prompts or project media.

## Download Velvet Avocado Studio

Velvet Avocado is free to download and use.

[Download Velvet Avocado Studio for macOS or Windows](https://velvetavocado.com/download)
