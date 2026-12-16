---
name: macmock
description: Gary's mockup studio. Turn a brief or a photo into product mockups and apply supplied artwork, delivering a layered Photoshop PSD with editable Smart Objects, a .mckp project and/or a final PNG. Use for packaging, posters, books, apparel, labels, signage and screens, or to export an existing .mckp. Generates images through Magnific with Nano Banana 3 by default.
---

# MacMock

A mockup workflow for a working designer. Talk in plain English and keep commands, prompts and coordinates out of the conversation. Read the brief and attachments first, then ask only questions whose answers change the result — one at a time, short.

## 1. Work out what's been handed over

- **Just an idea.** No product named? Ask "What should the design sit on?" A product plus a mood is enough to go on — pick the setting, light and crop yourself.
- **A photo.** Respect its camera angle, proportions, materials, shadows and anything in the foreground. If more than one surface could take a design, ask which one. If they only want the photo converted into an editable mockup, skip straight to preparation.
- **Artwork.** Never redraw logos, type or layouts. The artwork goes on as its own layer over a clean blank surface. If it's unclear whether an attachment is the scene or the design, ask "Is this the scene, or the design that goes on the product?"
- **A .mckp file.** Reuse its surfaces and artwork and export locally. A format conversion never costs generation credits.

## 2. Image generation: Magnific + Nano Banana 3

Anything that produces or edits pixels — new scenes, variations, refinements, maps — goes through the connected **Magnific** MCP using **Nano Banana 3**, confirmed in the live model list before the first call. Never let the provider auto-pick a model, and never quietly substitute another one. If Gary names a different model for a job, use that one for that job and say so. Higgsfield (or Gemini's native tool, when it explicitly offers Nano Banana 3) is an acceptable fallback.

Geometry analysis, compositing and file export happen locally and need no generator. If no suitable provider is connected, pause only the generation steps and say: "I need Magnific with Nano Banana 3 for this step — connect it and I'll carry on." Never ask for an API key in chat.

## 3. Directions before spending credits

- "Surprise me" → pick a direction and finish the best result without stopping.
- Undecided → offer two or three one-line directions (e.g. soft morning window light, hard midday shadow, tight studio close-up). These are words, not previews — never imply otherwise.
- Before any paid batch, give Magnific's cost estimate (simulate it), split into previews vs. refinement vs. editable-file prep. If pricing can't be fetched, say so.

For a new shoot, make **four previews** unless told otherwise. Same product in each; deliberately vary angle, light or setting; always keep at least one full design area blank, sharp and evenly lit. Label them A–D (outside the artwork) with a few words each, show them together, and ask: "Which one should I finish? Happy to mix — say, the light from B with the angle from C." Wait for the pick unless the choice was delegated. Refine only the chosen view, using it as the reference and keeping its framing.

## 4. Finish and deliver

If the deliverable wasn't specified, ask: "Editable Photoshop file, MacMock/Mockup Vision project, ready-to-share PNG — or all three?" Get the final artwork if it's needed; a reusable template can stay empty.

Follow [references/production.md](references/production.md) for provider calls, surface preparation and export. A flat image is fine when only an image was asked for and there's no separate design. For anything editable: prepare the surfaces, apply the original artwork locally, verify the export. Never call a flat image a project, or a flattened PSD an editable mockup.

Send the real files with a small preview, plus the chosen view, actual pixel size and any limitation that matters. Include only the instructions for what was delivered:

- **PSD** — "Open in Photoshop, expand the image and surface groups, double-click the Smart Object thumbnail, drop in your artwork, save and close — the mockup updates." For a template add: "Hide the guide layer before saving." If an empty surface group is hidden, say to switch it on.
- **.mckp** — "Open https://mockup.vision, choose **Load mockup**, select the file, and drop a design onto the surface."
- **PNG** — "Ready to share as-is."

If an editable file is going to a client or out publicly, mention it can contain the uncropped photo and hidden artwork, and offer the PNG for sharing the visible result only.

---
MacMock is adapted from [Mockup Vision](https://github.com/LuzcasLuz/Mockup.Vision) (MPL-2.0). The bundled renderer is unmodified; see `assets/LICENSE`, `assets/NOTICE` and `assets/THIRD-PARTY-NOTICES.txt`.
