# babbel-analyse

Weekly quality measurement of the AI-generated read-aloud text in [Babbel](https://github.com/oszuidwest/zwfm-babbel).
Compares `metadata.original_speech_text` (AI output) to `text` (after editing) and aggregates per ISO week in `weekly.json`. Only stories that finished airing and were not deleted count.

A GitHub Action runs every Monday night at 03:00 NL time, refreshes the data and commits `weekly.json` if anything changed.

<!-- BEGIN:STATS -->
## Latest results

**Last week (2026-W52, n=37):**

- 59% accurate
- 35% edited
- 5% rewritten

![Share of accurate / edited / rewritten per week](chart-buckets.svg?v=3d9198ab)

![Mean word count AI vs. published per week](chart-words.svg?v=07422ec9)

| Week | n | % accurate | % edited | % rewritten | Words AI | Words pub. | % AI > 65 | % pub. > 65 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2026-W52 | 37 | 59% | 35% | 5% | 70 | 71 | 89% | 92% |
| 2026-W51 | 49 | 51% | 39% | 10% | 70 | 72 | 90% | 86% |
| 2026-W50 | 51 | 47% | 41% | 12% | 70 | 70 | 80% | 78% |
| 2026-W49 | 44 | 55% | 41% | 5% | 70 | 70 | 82% | 86% |
| 2026-W48 | 44 | 52% | 41% | 7% | 69 | 69 | 89% | 80% |
| 2026-W47 | 53 | 49% | 47% | 4% | 63 | 66 | 6% | 40% |
| 2026-W46 | 48 | 27% | 46% | 27% | 64 | 68 | 6% | 62% |
| 2026-W45 | 55 | 42% | 47% | 11% | 64 | 66 | 2% | 40% |
| 2026-W44 | 58 | 48% | 43% | 9% | 63 | 65 | 7% | 43% |
| 2026-W43 | 39 | 36% | 31% | 33% | 63 | 65 | 5% | 38% |
| 2026-W42 | 57 | 51% | 39% | 11% | 63 | 65 | 4% | 40% |
| 2026-W41 | 49 | 69% | 20% | 10% | 63 | 65 | 4% | 31% |
<!-- END:STATS -->

## Kinds of change

`label.py` labels the kinds of change (see `KINDS`) in each finished story of the last 92
days with over 5% of words changed, into `labels.json`. A run makes at most `MAX_CALLS`
calls (default 5), each with a capped article and answer. A week shows a kind only when
all its edited stories have a label, and only for kinds in `PUBLISHED_KINDS`, which stays
empty until an editor has checked a sample. Older stories need `--articles`, the articles
rebuilt from WordPress revisions; without an article a story stays unlabelled.

## Running locally

```sh
export BABBEL_USERNAME=...
export BABBEL_PASSWORD=...
python3 fetch_all.py   # writes stories.json
python3 analyze.py     # writes weekly.json
```

## Secrets

- `BABBEL_USERNAME`
- `BABBEL_PASSWORD`
- `OPENAI_API_KEY`: for `label.py`
