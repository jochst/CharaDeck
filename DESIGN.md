# CharaDeck — Design Document

> Hand this file to a coding agent. It describes what to build, the decisions already made,
> and the questions that are still open. Build locally; nothing here is deployed.

## 1. Summary

CharaDeck is a local Next.js app for assembling anime image-generation prompts from visual cards.
Tags are organised into ordered groups (Character Start → Hair → Eyes → … → Pose → Background).
Each card shows a preview image, an English label, and the Danbooru tag, with two actions:
**Use in Prompt** and **Copy Tag**. A prompt tray collects the selections and outputs a
ready-to-paste prompt for Illustrious / NoobAI / NovelAI.

Reference for look and behaviour: https://charadb-2fi.pages.dev/ (Japanese; a card library of
hairstyles, bangs, hair colours, eyes, outfits and poses, each with a Danbooru tag, a
click-to-build prompt, and a "random build" button). CharaDeck is that idea with:

- a native English UI (written in English, not machine-translated)
- tag data sourced from local Danbooru CSVs instead of a hand-made list
- SFW and NSFW pose libraries read from local folders

## 2. Inputs (all local, none committed to git)

| Input | Location | Notes |
|---|---|---|
| Tag list | `danbooru_tags.csv` | Path set in `.env.local` |
| Tag co-occurrence | `danbooru_tags_cooccurence.csv` | Filename spelling is as on disk. May be very large |
| SFW poses | `D:\Projects\poses\sfw\` | Image files |
| NSFW poses | `D:\Projects\poses\nsfw\` | Image files |

`.env.local`:

```
TAGS_CSV=D:\Projects\<path>\danbooru_tags.csv
COOCCURRENCE_CSV=D:\Projects\<path>\danbooru_tags_cooccurence.csv
POSES_SFW_DIR=D:\Projects\poses\sfw
POSES_NSFW_DIR=D:\Projects\poses\nsfw
PREVIEWS_DIR=D:\Projects\charadeck-previews
```

**First task for the agent: inspect, do not assume.** Print the header row and first 20 lines of
both CSVs, and list the pose folders (subfolders, file naming, any sidecar .txt/.json files).
Record what you find at the top of `docs/DATA_NOTES.md` and adapt the loaders to it.
Common shapes, to be confirmed: tags = `tag, category, post_count, aliases`;
co-occurrence = `tag_a, tag_b, count`.

## 3. Scope

**In scope (v1)**
- Grouped card browser with search and sort by popularity
- Use in Prompt / Copy Tag on every card
- Prompt tray: ordered, removable, reorderable chips; copy; clear; random build
- Output format switch: Illustrious/NoobAI vs NovelAI
- SFW/NSFW toggle (off by default) gating NSFW poses and explicit tags
- "Often used with" suggestions from the co-occurrence data
- Build script that turns the CSVs and pose folders into app-ready JSON and thumbnails

**Out of scope (v1)**
- Accounts, hosting, any remote database
- Generating images inside the app (see Open Question 1 for preview images)
- Artist, copyright and named-character tags

## 4. Decisions (ADR-style)

**D1. Next.js App Router + TypeScript + Tailwind, latest stable.**
Use `create-next-app`. Check current Next.js docs before writing route handlers and dynamic
routes; APIs have changed between major versions.

**D2. Data is precomputed by a build script, not parsed at request time.**
`pnpm build:data` reads the CSVs once and writes compact JSON into `data/generated/`.
The app only reads that JSON. Reason: the co-occurrence file is too big to parse per request,
and this keeps the app database-free. Stream-parse the co-occurrence CSV; never load it whole.

**D3. Groups come from a curated taxonomy file, not from the CSV.**
Danbooru's CSV only knows broad categories (general, artist, copyright, character, meta). It
does not know "hair" from "eyes". `data/taxonomy.ts` defines groups and assigns tags by:
1. pattern rules (e.g. `*_hair`, `*_eyes`, `*_background`, `*_bangs`)
2. explicit include lists for tags no pattern catches (e.g. `ponytail`, `twintails`, `ahoge`)
3. explicit exclude lists for false matches
Only general-category tags are eligible. A tag belongs to exactly one subgroup.
Apply a minimum post-count threshold per group (start at 500, tune per group).

**D4. English labels are derived, then overridable.**
Default label = tag with underscores replaced by spaces, title-cased ("long_hair" → "Long Hair").
`data/labels.overrides.json` holds hand-written fixes. No translation service.

**D5. Co-occurrence is filtered to what the UI needs.**
Keep only pairs where both tags are in the taxonomy. Store the top 12 related tags per tag,
ranked by a normalised score (e.g. count / sqrt(count_a × count_b)) so huge tags like `1girl`
do not dominate. Output: `related.json` as `{ tag: [relatedTag, ...] }`.

**D6. Images are served from local folders through one guarded route.**
`/api/img/[...path]` maps a logical root (`poses-sfw`, `poses-nsfw`, `previews`) to the
configured directory. Resolve and verify the final path stays inside its root (no traversal).
The build script generates 384px WebP thumbnails with `sharp` into `.cache/thumbs/`; cards
load thumbnails, the detail view loads the original.

**D7. NSFW is gated in the server, not just hidden in the UI.**
The toggle state is sent with requests; the image route and data loaders refuse `poses-nsfw`
and tags flagged explicit unless it is on. Default off, remembered in `localStorage`.
Bind the dev server to `127.0.0.1` only.

**D8. Hard blocklist, not user-configurable.**
`data/blocklist.ts` removes tags that sexualise minors or child-like characters (e.g. `loli`,
`shota`, and their variants and aliases) at build time. They never reach the generated JSON,
search, suggestions or random build, in either SFW or NSFW mode.

**D9. Client state in Zustand, persisted to `localStorage`.**
Holds the prompt tray, output format, NSFW toggle and last-opened group.

## 5. Group order (the "flow")

Left sidebar, top to bottom. Selecting within a subgroup marked *single* replaces the previous
choice; *multi* adds.

1. **Character Start** — subject count and type: `1girl`, `1boy`, `solo`, `2girls`… (single)
2. **Hair** — Length (single) · Style (multi) · Bangs (single) · Colour (multi, for two-tone)
3. **Eyes** — Colour (single) · Shape and details (multi)
4. **Face** — Expression (multi) · Features such as freckles, fangs (multi)
5. **Body** — Build, skin, ears, tail, wings (multi)
6. **Outfit** — Tops · Bottoms · Dresses and uniforms · Legwear · Footwear (multi)
7. **Accessories** — Headwear · Eyewear · Jewellery · Held items (multi)
8. **Pose** — SFW library · NSFW library (single)
9. **Camera** — Framing, angle, gaze direction (multi)
10. **Background** — Simple backgrounds · Indoor · Outdoor · Time and weather (multi)
11. **Style and Lighting** — (multi)

The prompt is always emitted in this group order, regardless of click order.

## 6. Pose libraries

The build script scans both pose folders recursively and writes `poses.json`:

```ts
type Pose = {
  id: string;            // stable hash of relative path
  rating: "sfw" | "nsfw";
  file: string;          // path relative to its root
  label: string;         // English, from filename unless overridden
  tags: string[];        // Danbooru tags this pose inserts into the prompt
  subgroup?: string;     // first-level subfolder name, if any
};
```

Tag resolution per image, in order:
1. sidecar file with the same name (`.txt` or `.json`) if present
2. filename stem normalised to a tag (`Arms Up.png` → `arms_up`) if it exists in the tag CSV
3. entry in `data/poses.overrides.json`
4. otherwise the pose is listed in `docs/UNMAPPED_POSES.md` and shown with "Copy Tag" disabled

## 7. UI

```
┌──────────┬──────────────────────────────────────────┬──────────────┐
│ Groups   │ Subgroup tabs   [search]  [sort]  [NSFW] │ Prompt tray  │
│ (flow    ├──────────────────────────────────────────┤ chips by     │
│  order)  │ Card grid                                │ group        │
│          │ ┌────────┐ ┌────────┐ ┌────────┐         │              │
│          │ │ image  │ │ image  │ │ image  │         │ [format ▾]   │
│          │ │ Label  │ │ Label  │ │ Label  │         │ [Copy] [🎲]  │
│          │ │ tag    │ │ tag    │ │ tag    │         │ [Clear]      │
│          │ │[Use][⧉]│ │[Use][⧉]│ │[Use][⧉]│         │              │
│          │ └────────┘ └────────┘ └────────┘         │ Often used   │
│          │                                          │ with: …      │
└──────────┴──────────────────────────────────────────┴──────────────┘
```

- **Card**: thumbnail, English label, monospace tag, post count. Selected cards get a ring.
  Cards without a preview image show a neutral placeholder with the label, never a broken image.
- **Use in Prompt**: toggles the tag in the tray (respecting single/multi rules).
- **Copy Tag**: copies the tag in the current output format; shows a "Copied" toast.
- **Random build** (🎲): picks one item per single-select subgroup, weighted by post count,
  honouring the NSFW toggle.
- **Often used with**: related tags for the current selection; click to add.
- Grid is virtualised (`@tanstack/react-virtual`); groups can hold thousands of tags.
- Dark theme default. Keyboard: `/` focuses search, `Enter` on a card = Use in Prompt.

## 8. Prompt output

| Format | Rules |
|---|---|
| Illustrious / NoobAI | comma-separated, underscores → spaces, escape parentheses as `\(` `\)` |
| NovelAI | comma-separated, underscores → spaces, no escaping |

Put the formatter in `lib/prompt.ts` as a pure function with unit tests.

## 9. Repository layout

```
charadeck/
├─ app/
│  ├─ layout.tsx
│  ├─ page.tsx                     # redirects to first group
│  ├─ g/[group]/page.tsx           # group browser
│  └─ api/
│     ├─ img/[...path]/route.ts    # guarded local image serving (D6, D7)
│     └─ tags/route.ts             # paged tag queries per subgroup
├─ components/                     # Sidebar, CardGrid, TagCard, PromptTray, NsfwToggle
├─ lib/                            # prompt.ts, store.ts, paths.ts, data.ts
├─ data/
│  ├─ taxonomy.ts                  # groups, rules, include/exclude lists (D3)
│  ├─ blocklist.ts                 # (D8)
│  ├─ labels.overrides.json
│  ├─ poses.overrides.json
│  └─ generated/                   # gitignored: groups.json, related.json, poses.json
├─ scripts/
│  ├─ inspect-inputs.ts            # prints CSV headers and folder shape
│  └─ build-data.ts                # CSVs + folders → data/generated + thumbnails
├─ docs/DATA_NOTES.md
├─ .env.local.example
└─ README.md
```

`.gitignore` must cover `data/generated/`, `.cache/`, `.env.local`, and any image folders.

## 10. Build order

1. Scaffold the app; add `.env.local.example`; write `inspect-inputs.ts` and run it.
2. `build-data.ts`: tag CSV → taxonomy → `groups.json` (with blocklist and labels).
3. Group browser with cards, search, sort. Placeholders for images.
4. Prompt tray, Use in Prompt, Copy Tag, formatter + tests.
5. Pose scan, thumbnails, image route, NSFW gating.
6. Co-occurrence → `related.json` → "Often used with".
7. Random build, keyboard shortcuts, polish.

## 11. Acceptance checks

- `pnpm build:data` completes on the real CSVs without exhausting memory.
- Every group in section 5 renders with English labels; no Japanese or raw-underscore labels.
- With NSFW off, a direct request to an NSFW image URL returns 403.
- A request for `/api/img/poses-sfw/../../anything` returns 400/403.
- No blocklisted tag appears anywhere in `data/generated/`.
- Selecting cards then pressing Copy yields a prompt in group order in both formats.

## 12. Open questions for Josh

1. **Preview images for non-pose cards.** The CSVs contain tags, not pictures. The reference
   site rendered one image per tag with the same character and settings. Options: (a) ship v1
   with placeholders for hair/eyes/outfit/background, (b) add a later script that batch-renders
   one preview per tag through a local generator's API into `PREVIEWS_DIR`, keyed by tag name.
   This doc assumes (a) now, (b) later.
2. **Pose file naming.** If filenames are not tag-like and there are no sidecar files, poses
   need a manual pass in `poses.overrides.json`.
3. **Project name.** "CharaDeck" is a placeholder.
