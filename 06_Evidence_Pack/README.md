# Codex Evidence Pack

## Project

- **Repository:** [hzq001/enterprise-rag-challenge-release](https://github.com/hzq001/enterprise-rag-challenge-release)
- **Purpose:** A human-style Vision RAG workflow for answering enterprise annual-report questions with physical-page evidence.
- **Evidence snapshot:** 2026-12-28
- **Submission status:** Not submitted. The official submission form is saved separately; do not submit until the runnable release and exact form fields are verified.

This pack distinguishes repository evidence from work that still needs to be captured. Existing scores below are reported by repository artifacts; the clean-clone grader result is recorded separately below.

## Lifecycle evidence

The challenge page asks for coverage of the lifecycle from Understand to Automate. The following mapping is the working evidence map for this release.

| Stage | Repository evidence | What is demonstrated | Status |
|---|---|---|---|
| Understand | `README.md`, `00_方案/人式读文档方案.md` | Problem definition, annual-report PDF inputs, question types, scoring rules, and failure modes. | Verified from repository |
| Plan | `00_方案/人式读文档方案.md` | Deliberate workflow: locate pages, inspect text/visuals, deepen search, then verify. | Verified from repository |
| Build | `01_skill/SKILL.md`, `01_skill/scripts/` | Reusable tools for index scanning, text/vision reading, answer contracts, and evidence checks. | Verified from repository |
| Test | `03_测试集/round2/` through `round5/` | Official and self-authored question sets, answer keys/templates, and repeatable grading inputs. | Verified from repository |
| Review | `05_结果/` and the round review reports | Cross-checks, failure analysis, corrections, and documented limitations. | Verified from repository |
| Document | `README.md`, `01_skill/SKILL.md`, this pack, and `AGENTS.md` | Setup, workflow, rules, results, and safe contribution instructions. | Verified from repository |
| Share | Public default branch and public Git history | The project is publicly readable and has a meaningful commit history. | Verified from repository |
| Automate | `01_skill/scripts/` and `04_评分/grade.py` | Reusable deterministic helpers and grading commands without claiming an unattended batch pipeline. | Verified from repository; no live automation claim |

## Existing validation evidence

The repository records:

- **Official round2:** 143.0/155 = **92.26%** under the strict grading result in `05_结果/round2官方数据集验证.md`.
- **Self-authored rounds:** round3 69.35%, round4 75.81%, and round5 85.71% in the repository's validation summaries.
- The repository explicitly records six remaining round2 misses and the reasons, rather than presenting the result as perfect.

These are repository-recorded results. A future submission should link the exact result files and, if required by the organizer, attach a fresh run log.

### Clean-clone verification

On 2026-12-28, the public repository was cloned into a fresh OpenAI-managed cloud workspace and the documented round2 grader was run against the checked-in question set, key, and submission:

- 100 questions / 100 submission rows / 100 key rows.
- Boolean 48/48, name 17/17, names 15/15, number 71/75.
- **Observed total: 151/155 = 97.42%.**
- Remaining misses were Q26 (Elixir, expected 39.3, submitted N/A) and Q27 (Kiniksa, expected 112.0, submitted N/A).

Full command and boundary notes: [2026-12-28 clean-clone verification](2026-12-28-clean-clone-verification.md).

This is a clean-clone grader verification of the checked-in release, not a fresh vision-model run over the PDF corpus.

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
