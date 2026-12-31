# Codex Evidence Pack

## Project

- **Repository:** [hzq001/enterprise-rag-challenge-release](https://github.com/hzq001/enterprise-rag-challenge-release)
- **Purpose:** A human-style Vision RAG workflow for answering enterprise annual-report questions with physical-page evidence.
- **Evidence snapshot:** 2026-12-31 (score provenance clarification)
- **Submission status:** Not submitted. The official submission form is saved separately; do not submit until the runnable release and exact form fields are verified.

This pack distinguishes repository evidence from work that still needs to be captured. Existing scores below are reported by repository artifacts; the clean-clone grader result is recorded separately below.

## Lifecycle evidence

The challenge page asks for coverage of the lifecycle from Understand to Automate. The following mapping is the working evidence map for this release.

| Stage | Repository evidence | What is demonstrated | Status |
|---|---|---|---|
| Understand | `README.md`, `00_方案/人式读文档方案.md` | Problem definition, annual-report PDF inputs, question types, local scoring scope, and failure modes. | Verified from repository |
| Plan | `00_方案/人式读文档方案.md` | Deliberate workflow: locate pages, inspect text/visuals, deepen search, then verify. | Verified from repository |
| Build | `01_skill/SKILL.md`, `01_skill/scripts/` | Reusable tools for index scanning, text/vision reading, answer contracts, and evidence checks. | Verified from repository |
| Test | `03_测试集/round2/` through `round5/` | Official and self-authored question sets, answer keys/templates, and repeatable grading inputs. | Verified from repository |
| Review | `05_结果/` and the round review reports | Cross-checks, failure analysis, corrections, and documented limitations. | Verified from repository |
| Document | `README.md`, `01_skill/SKILL.md`, this pack, and `AGENTS.md` | Setup, workflow, rules, results, and safe contribution instructions. | Verified from repository |
| Share | Public default branch and public Git history | The project is publicly readable and has a meaningful commit history. | Verified from repository |
| Automate | `01_skill/scripts/` and `04_评分/grade.py` | Reusable deterministic helpers and grading commands without claiming an unattended batch pipeline. | Verified from repository; no live automation claim |

## Existing validation evidence — offline replay of saved answers

Two historical, pinned Round 2 submissions use the organizer's 100-question set and answer key. The **local** weighted answer-value grader, `04_评分/grade.py`, does not award citation points.

| Saved submission snapshot | Local result | Evidence |
|---|---|---|
| [2026-08-31 `929e180`](https://github.com/hzq001/enterprise-rag-challenge-release/commit/929e180fe7bd8fa976fcfdef67552fca121ed20b) | 143/155 = 92.26% | 100 distinct matches; historical result |
| [2026-08-31 `1fbfa2c`](https://github.com/hzq001/enterprise-rag-challenge-release/commit/1fbfa2c2e919c95fc498a1fe002705b40c1e3edd) | 151/155 = 97.42% | 100 distinct matches; same submission blob as the December clean-clone run (`5362d3d4c43a3166f61841fea76495113fa663af`) |

The eight-point difference comes from four changed answer values (Q39 revenue 196,621,000 → 206,147,000; Q52, Q78 and Q83 True → False), each worth two local points. A December 31 independent implementation of the local comparisons reproduced both totals. The December evidence-pack work did not create this improvement; how the August answers were edited is not established here.

The [upstream Round 2 `rank.py`](https://github.com/trustbit/enterprise-rag-challenge/blob/a4abdb9478c7c1021a916006d56605cc94bd4dde/rank.py#L145-L195) accumulates answer-value scores and a separate reference score (half weight in the final sum). Its comparison rules also differ in some edge cases. This release's saved JSON is an array with 124 label/page pairs in 99 answers, not an upstream-ranked submission with PDF hash and zero-based physical page references. Do not infer a leaderboard rank, official score, or citation accuracy from these local totals.

- **Self-authored rounds:** round3 69.35%, round4 75.81%, round5 85.71% are repository-recorded local results, not independently replayed in this check.

### Clean-clone verification

On 2026-12-28, the public repository was cloned into a fresh OpenAI-managed cloud workspace and the local round2 grader was run against its checked-in question set, key, and saved submission:

- 100 questions / 100 submission rows / 100 key rows.
- Boolean 48/48, name 17/17, names 15/15, number 71/75.
- **Observed local total: 151/155 = 97.42%.**
- Remaining misses were Q26 (Elixir, expected 39.3, submitted N/A) and Q27 (Kiniksa, expected 112.0, submitted N/A).

Full command and scope: [2026-12-28 clean-clone verification](2026-12-28-clean-clone-verification.md). This is an offline replay of the later August artifact, not a new vision-model run over the PDFs or an upstream ranking.

## Model and tool evidence

The repository documents:

- Default vision model: `deepseek-v4-flash-vision-exp`.
- Configurable model/interface through `VISION_MODEL`, `VISION_BASE_URL`, and `VISION_INPUT_MODE`.
- macOS Vision OCR as the default OCR engine for the `auto` route, with VLM routing for tables/graphics.
- Core tools: `scan_index`, `read_text`, `read_vision`, `search_pages`, `verify_quote`, and `verify_answer`.

The exact model, endpoint, input mode, OCR engine, and date for any new Codex-assisted run must be recorded in `run-log-template.md`; this pack does not invent a model-run receipt.

## Reproduction commands

From the repository root:

```bash
# Install the documented dependencies as needed.
pip install openai pymupdf pdf-inspector

# Run the documented round2-style grader against an existing submission.
cd 04_评分
python grade.py \
  --questions ../03_测试集/round2/round2_questions.json \
  --key ../03_测试集/round2/round2_answers_key.json \
  --submission ../03_测试集/round2/round2_被测方提交.json
```

The PDF corpus and large visual-index cache are intentionally not bundled in this public release. Follow the README and the public challenge data instructions to obtain them.

## Submission checklist

- [x] Public GitHub repository.
- [x] Existing commit history.
- [x] `AGENTS.md` present on the default branch.
- [x] Evidence Pack present on the default branch.
- [x] Existing validation results linked to repository files.
- [ ] Exact Codex run log completed with model and reasoning-effort details.
- [x] Clean-clone grader verification recorded.
- [ ] Full VLM workflow externally verified from a clean environment.
- [ ] Live URL verified, if the form requires one.
- [ ] Official Google submission form completed.

## Honesty boundary

Do not describe the project as deployed, live, or independently rerun beyond the exact clean-clone grader scope recorded above. Do not submit the form until the unchecked items are resolved or the organizer confirms that the existing public repository and documented commands are sufficient.
