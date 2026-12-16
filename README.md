# Mac Mock

Gary McEneaney's mockup skill for Claude and other agents. Turns a brief or photo into product mockups and delivers a layered Photoshop PSD with editable Smart Objects, a `.mckp` project and/or a final PNG. Image generation runs through Magnific with Nano Banana 3 by default; compositing and export run locally.

## Install

```sh
npx skills add YOUR-USERNAME/Mac-Mock --skill macmock
```

Add `-g` to install globally. Needs Node.js 22.20+ and Chrome/Chromium for local export.

For Claude: download `skills/macmock` as a ZIP and upload it under **Customize → Skills**.

## Layout

```
skills/macmock/
├── SKILL.md                 # instructions the agent follows
├── references/production.md # provider, preparation and export steps
├── scripts/macmock.mjs      # local renderer CLI (plan / inspect / export)
└── assets/                  # bundled WebGL/WASM renderer + licences
```

## Credit and licence

Adapted from [Mockup Vision](https://github.com/LuzcasLuz/Mockup.Vision) by its contributors, licensed under the Mozilla Public License 2.0. The bundled renderer is unmodified. See `LICENSE` and `skills/macmock/assets/` for notices.
