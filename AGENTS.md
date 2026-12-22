# Agent notes

A Newfoundland saltbox house adrift on the open Atlantic: a real-time Three.js scene animated by live weather from MSC GeoMet. Canonical at art.adamsimms.xyz/adrift/experience/. Prefer one issue per chat when the work is mechanical.

Canonical files: [README.md](README.md), `index.html`, `js/`, `weather.php`.

## Private material

Private notes live in the private studio repo (adamsimms/studio). Nothing from studio comes into this repo unless Adam approves it. Never put a phone number or home address here; a global pre-commit guard blocks them.

## Bibliography / Zotero

Zotero is the source library (public library; no project collection yet, ask Adam). Writing to Zotero is publishing: only approved batches. Do not query `~/Zotero/zotero.sqlite`. Do not invent citations.

## Hard rules

- Do not invent weather sources or scene behavior that is not in the README or code.
- The site deploys from this repo (`.github/workflows/deploy.yml`); test in `dev.html` before changing the live scene.
- Secrets only via `.env`; see `.env.example`.

Docs policy and the decisions rule (work decision vs proposal choice vs option): [`.cursor/rules/docs.mdc`](.cursor/rules/docs.mdc).

## GitHub

Issues here are about the work. Applications, calls and their deadlines are tracked in the private studio repo, not here. Issue titles have no kind prefix; kind lives on labels.

## Project media

Photos, renders, sound and video never stay in this repo's ignored folders: they are not backed up. They go to the project's media folder, `$MEDIA_DIR` (`30 STUDIO/32 PROJECTS/ADRIFT/`), a local outbox that a daily job copies to off-site storage and clears 14 days after the copies are verified. Older media is fetched from that storage, not read back from `$MEDIA_DIR`. Layout, as in the other studio projects: `PHOTOGRAPHS/{RAW,EDITS,EXPORTS}`, `3D/{MODELS,RENDERS}`, `VIDEO/{RAW,EDITS,EXPORTS}`, `AUDIO/`, `RESEARCH/`, `DOCUMENTATION/` (one folder per activity). Inside `3D/MODELS`, `3D/RENDERS` and `DOCUMENTATION`, one dated folder per piece of work: `<YYYY-MM>-<NAME>`. The Blender models and their texture folders stay together in `3D/MODELS/2020-09-YELLOW-HOUSE/`: the `.blend` files link the textures by relative path. The AR filter's source is in its own repo, [adrift-ar](https://github.com/adamsimms/adrift-ar), and uses the same `YellowHouse_Barge.fbx`. The old `ADRIFT-02` folder is merged into `ADRIFT`.

## Support

Funder acknowledgements are not recorded here yet. Ask Adam before adding any.
