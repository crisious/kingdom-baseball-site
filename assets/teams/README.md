# Season team emblems

Ten original round badges, one per Season V1 team (`src/data/fixtures/season-v1/season-v1.manifest.json` `teamOrder`). The web shows them next to team names in the Manager season panel (24 px in the standings, 20 px in the next-opponent line). The file name is the teamId; `src/season-v1/config-v1.ts` requires `emblemKey === teamId`. Pictures carry no season data — order, names and records stay server DTOs.

Design and decisions: `docs/superpowers/specs/2026-10-02-season-team-emblems-design.md`. Verification: `docs/verification/2026-10-02-season-team-emblems-qwen.md`.

## How they were made

Regenerated locally on 2026-10-28 with MOSS-Image SFT. The actual ComfyUI API graphs, prompt text, seeds, output filenames and PNG SHA-256 values are recorded in `docs/team-emblems-moss-generation.v1.json`. Team motifs and colours reuse `scripts/build-team-emblems-qwen.ts`; the dragon prompt adds an instruction for an unbroken ring.

- local ComfyUI 0.43.0 on RTX 5090; all workflow nodes run locally, without hosted API nodes
- `moss_image_sft_int8_convrot.safetensors` (SHA-256 `b4d1475bc7eeffd7b809e82ea13a1fba1fb85c4e18365af3813722faa5c0fe4f`), `qwen3.5_9b_int8_convrot.safetensors` (SHA-256 `32e3787472f708fa5f83624acbf5ef23f7fc89c439e05065ea57cfe5a97f025a`), and `flux2-vae_small.safetensors` (SHA-256 `d8d52ba036475f5fb07c8b435e176d3d97ebfa82f0d1a1c317f9cc1e25bd013b`), from [Comfy-Org/MOSS-Image](https://huggingface.co/Comfy-Org/MOSS-Image)
- 1024×1024, er_sde/simple, 25 steps, CFG 2.5; no reference image and no manual painting
- `node scripts/stage-team-emblems-moss.mjs <ComfyUI output/kingdom-nine directory>` checks the source PNG hashes and stages the ten converted badges plus manifest in `output/moss-team-emblems`; it does not install them

The alpha channel is not the model's. The badges were generated opaque on white and matted by `scripts/team-emblem-matte.ts`: the near-white background connected to the frame edge is removed, the largest remaining region is kept, eroded by one pixel, normalised so the badge spans 252 px of a 256×256 canvas, and downscaled with premultiplied area averaging in linear light. The matte refuses a badge whose ring is broken — a detached piece larger than 0.5 % of the badge, a rim that leaves its fitted circle (max residual over 3 % or RMS over 1.5 % of the radius) or a coverage below 0.9 means the background leaked inside. The files are WebP quality 90 with lossless alpha; `manifest.json` records byte size, SHA-256, seed, prompt SHA-256, source PNG SHA-256, the circle-fit residuals and the coverage of every file. `apps/web/src/presentation/season-team-emblems-v1.test.ts` locks manifest, files and the presentation contract together.

The manifest records each output's source PNG and prompt hashes. Staging checks the recorded source hash and the ComfyUI graph embedded in the PNG before processing. It verifies the decoded WebP alpha byte for byte, the per-file budget and the total budget.

Production serves public files with a one-year immutable cache, so the presentation contract appends `?v=<first 8 hex of the file's SHA-256>` to every emblem URL. The presentation test fails until the contract matches the installed files.

| team | display name | motif | ring |
| --- | --- | --- | --- |
| `player-club` | 내 구단 | baseball in a gold home plate, gold star | navy · gold |
| `npc-wei-tigers` | 위 호표기 | tiger head | royal blue · silver |
| `npc-shu-dragons` | 촉 오호장 | angular modern dragon head | crimson · gold |
| `npc-wu-marines` | 오 강동수군 | anchor and wave | emerald · white |
| `npc-qun-riders` | 군웅 연합 | horse head | violet · silver |
| `npc-jingzhou-phoenix` | 형주 봉황단 | flame phoenix | orange · gold |
| `npc-hanzhong-shields` | 한중 철벽대 | steel shield | slate · ice blue |
| `npc-hebei-halberds` | 하북 대극단 | crossed bats and lightning (no weapons) | black · yellow |
| `npc-xiliang-wolves` | 서량 철기대 | wolf head | charcoal · bronze |
| `npc-central-command` | 중원 책사단 | owl | burgundy · gold |

The prompts follow the card-art banned vocabulary (`docs/card-art-prompts.v1.json` `policy.bannedVocabulary`) except the three mascot animals the team names need (dragon, phoenix, horse), and never name a real league, club or person.

## Licence

The [MOSS-Image SFT model card](https://huggingface.co/OpenMOSS-Team/MOSS-Image-SFT) and [ComfyUI-format model repository](https://huggingface.co/Comfy-Org/MOSS-Image) state Apache-2.0. The prior Qwen Research License non-commercial restriction described in the 2026-10-02 history applies to the replaced Qwen-Image 2.1 outputs, not this generation. Model licensing does not replace the pending human review of the resulting marks.

## Open human review

Before a public release, check by eye at full size that no emblem resembles a real club's mark and that the dragon and phoenix read as modern sports mascots rather than oriental motifs.
