# skills

Reusable agent skills for Codex and other Agent Skills-compatible tools.

[![skills.sh](https://skills.sh/b/mameli/skills)](https://skills.sh/mameli/skills)

## Install

List the available skills:

```sh
npx skills@latest add mameli/skills --list
```

Install every skill globally for Codex:

```sh
npx skills@latest add mameli/skills --skill '*' --global --agent codex --yes
```

Add another explicit `--agent` option when a device should share the same
skills with another compatible agent. Avoid `--all`: agent selection is a
per-device decision.

Update installed global skills:

```sh
npx skills@latest update --global
```

Installed copies are downstream artifacts. Make changes in this repository,
commit and push them, then run the update command on each device.

## Included skills

- `dimmela-prompt-sync`: Safely sync Markdown prompts from dimmela-config into Handy on macOS.
- `editor`: Proofread or simplify prose and technical Markdown.
- `file-to-markdown`: Convert local PDF and Office files to Markdown.
- `infuse-metadata-season`: Rename TV and anime files for Infuse matching.
- `italian-english-translator`: Translate between Italian and English.
- `markdown-to-pdf-export`: Export Markdown with a compact Pandoc/XeLaTeX profile.
- `megacooking`: Go full super-overlord mode on a build, game, or tough engineering task with parallel candidates, adversarial swarming, invariant checks, and strict empirical verification.
- `playwright-cli`: Automate a browser when Playwright CLI is explicitly requested.
- `skill-usage`: Count how often each installed skill is used, from local Claude Code and Codex transcripts, and suggest a cleanup.
- `ste-writer`: Write technical English in a simplified, controlled style inspired by [ASD-STE100](https://www.asd-ste100.org/).
- `vtt-transcript-recap`: Validate local VTT transcripts, review ASR corrections, and produce meeting recaps or study documents.
- `whisper-audio-transcriber`: Transcribe local audio with whisper.cpp.
- `yagni`: Apply explicit YAGNI-focused simplification to software work.
- `youtube-to-markdown`: Convert a YouTube video into a Markdown file with metadata, chapters and transcript (captions, or Takku from the audio).

## External skills

Skills maintained in other repositories that pair well with this set:

```sh
npx skills@latest add blader/humanizer --skill humanizer
```

```sh
npx skills@latest add mattpocock/skills --skill=setup-matt-pocock-skills
```

```sh
npx skills@latest add anthropics/skills --skill frontend-design
```

A selection from [pstack](https://github.com/cursor/plugins/tree/main/pstack)
(cursor/plugins) that does not depend on its model configuration or on
Cursor-only features:

```sh
npx skills@latest add cursor/plugins --skill how why teach architect \
  blast-radius correct sharpen in-your-own-words bro ketchup technical-writing \
  principle-fix-root-causes principle-prove-it-works \
  principle-attack-the-premise principle-type-system-discipline statechart \
  principle-explain-the-number benchmark-checklist
```

`statechart` needs Node 22.18 or later (or Bun, or Deno) and
[mise](https://mise.jdx.dev/): the first run uses mise to install TLC and Java.

The skill names must reach the CLI as separate arguments. If none match, it
installs every skill in the repository, all 60, including a `tdd` that replaces
Matt Pocock's.

## Layout

Each skill lives in `skills/<name>/` and contains a required `SKILL.md` plus
optional scripts, references, assets, and OpenAI metadata.

## Site

`site/` is a static page that lists the skills and builds the install command.
GitHub Pages publishes it at <https://mameli.github.io/skills/> through
`.github/workflows/pages.yml` on every push to `main` that touches `site/`. When
you add a skill, add it to the `groups` list in `site/index.html`.

## Requirements

Individual skills document their own optional command-line dependencies. Review
skill instructions and bundled scripts before use.

## License

MIT
