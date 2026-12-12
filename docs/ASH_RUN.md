# ASH 2026 abstract bundle and scoring guide

[Download the v2 release](https://github.com/ValiusSciences/abstract-sift/releases/tag/ash2026-corpus-v2) · [Full TSV](https://github.com/ValiusSciences/abstract-sift/releases/download/ash2026-corpus-v2/ash2026-abstracts.tsv) · [Compressed TSV](https://github.com/ValiusSciences/abstract-sift/releases/download/ash2026-corpus-v2/ash2026-abstracts.tsv.gz) · [Six late-breaking abstracts](https://github.com/ValiusSciences/abstract-sift/releases/download/ash2026-corpus-v2/ash2026-late-breaking.tsv)

Version 2 contains **6,382 full-text abstracts** from 415 sessions in the [official ASH program](https://onlineprogram.hematology.org/). On December 12, 2026, we checked the [late-breaking session](https://onlineprogram.hematology.org/session-details.aspx?sid=119600) and added all six listed papers, LBA-1 through LBA-6. The [November release](https://github.com/ValiusSciences/abstract-sift/releases/tag/ash2026-corpus-v1) contributed 6,370 oral and poster abstracts and six plenaries. Its records and scores are unchanged.

## Download and verify

The release includes the import corpus, metadata compilation, separate provider scores, exact screening criteria, offline explorer, guides and checksums. Run these commands from the abstract-sift checkout with the GitHub CLI installed.

```bash
BUNDLE="$PWD/data/ash2026-corpus-v2"
mkdir -p "$BUNDLE"
gh release download ash2026-corpus-v2 --repo ValiusSciences/abstract-sift --dir "$BUNDLE"
(
  cd "$BUNDLE" && shasum -a 256 -c SHA256SUMS && shasum -a 256 -c TSV_SHA256SUMS
)
gzip -dk "$BUNDLE/ash2026-explorer.html.gz"
```

Open `ash2026-explorer.html` in a browser and search for `LBA-`. Viewing the saved results requires no provider calls. The file contains the complete texts and has no access controls.

Use the plain or gzip-compressed `ash2026-abstracts.tsv` for the complete table. Both contain the same five fields as the JSONL corpus, in the same order. The six rows in `ash2026-late-breaking.tsv` are already included in the full table. Import IDs as text and use a TSV parser that supports quoted multiline fields. The TSVs exclude scores. Use the score CSV or JSONL to inspect model outputs.

## Screening results

The [criteria](https://github.com/ValiusSciences/abstract-sift/releases/download/ash2026-corpus-v2/ash2026-interest.txt) seek new clinical results for specified therapies in solid tumors with explicit patient or tumor biomarkers. Hematologic-only studies remain excluded by these criteria. Both providers scored all 6,382 papers under rubric `relevance-v1`, using OpenAI Decisions `gpt-6-luna` and TypeSafe JEV `jev-1.14.0`. Scores at or above 0.7 receive the relevant label, scores at or below 0.3 receive the low label, and intermediate scores receive the review label. Keep the scores separate and check the source before drawing scientific conclusions.

| Model results | Papers |
| --- | ---: |
| Both relevant | 1 |
| Opposite labels | 6 |
| At least one review label | 11 |
| Both low | 6,364 |

Both models assigned a low score to each late-breaking abstract. **Thirteen papers have at least one score strictly above 0.5**, unchanged from v1.

The December run `run_8b8ca18b5fc545e5` reused all 6,376 prior score pairs after matching each five-field record, criteria, rubric and model. New requests cost an estimated $0.001325066. The original pilot `run_ecee02ef52b044c1` and full run `run_ea52fa427dba43b4` together cost an estimated $1.105192166. The combined estimate of $1.106517232 uses reported usage and saved prices. Run IDs refer to the originating database.

## Reproduce with abstract-sift

Keep the `BUNDLE` variable from the download step. From the checkout, unpack the JSONL file and estimate a full screening run.

```bash
gzip -dk "$BUNDLE/ash2026-abstracts.jsonl.gz"
uv sync --locked
uv run abstract-sift import "$BUNDLE/ash2026-abstracts.jsonl" --corpus ash2026-v2
uv run abstract-sift estimate --corpus ash2026-v2 --query-file "$BUNDLE/ash2026-interest.txt" --provider both --batch-size 32
```

To run the models again, configure both providers locally and set `BUDGET` in USD after reviewing the estimate. A new installation has no cached scores. The December incremental cost applies only to the database that already held the November results.

```bash
uv run abstract-sift score --corpus ash2026-v2 --query-file "$BUNDLE/ash2026-interest.txt" --provider both --batch-size 32 --concurrency 2 --rpm 60 --tpm 200000 --max-cost-usd "$BUDGET"
```

Set `RUN_ID` to the identifier printed by that command. To continue an interrupted run, set an additional budget and run `uv run abstract-sift resume "$RUN_ID" --max-additional-cost-usd "$ADDITIONAL_BUDGET"`. Application limits cannot guarantee provider charges. New scores and costs may vary.

```bash
uv run abstract-sift status "$RUN_ID"
uv run abstract-sift compare "$RUN_ID"
uv run abstract-sift cost "$RUN_ID"
uv run abstract-sift export "$RUN_ID" --format csv --include-text --output ash2026-scores.csv
uv run abstract-sift export "$RUN_ID" --format jsonl --include-text --output ash2026-scores.jsonl
uv run abstract-sift site "$RUN_ID" --output ash2026-explorer.html --title "ASH 2026 Abstract Explorer"
```

## Provenance and limitations

Only the late-breaking session was collected in December. Other texts remain as collected on November 6. The original collection reconciled all 413 oral and poster sessions and checked the remaining program categories for submitted research. Unnumbered invited presentations are excluded.

The compilation separates the scientific abstract from authors, affiliations, session metadata and disclosures. It includes each paper's URL, archived HTML path and SHA-256 hash. Source HTML remains outside the bundle. The November pages for `1155.1` and `4445.1` had no separate author block, so those fields remain empty. Image-only content was not transcribed.

The release excludes private annotations, provider state and scientist votes. Abstract rights remain with the original holders. The software license covers the tool only.

See the [conference workflow](https://github.com/ValiusSciences/abstract-sift/blob/main/docs/CONFERENCE_WORKFLOW.md) for collection and verification steps.
