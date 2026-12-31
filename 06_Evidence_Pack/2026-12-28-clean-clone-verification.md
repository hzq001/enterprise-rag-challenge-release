# Clean-clone grader verification — 2026-12-28

## Environment

- Environment: fresh OpenAI-managed cloud workspace
- Python: 3.12.16
- Repository: `hzq001/enterprise-rag-challenge-release`
- Clone state: default branch, shallow clone of recent history
- Verified HEAD at run time: `134423f63010ec29ff0375ce0e3fce67e2582937`

## Command

```bash
python3 04_评分/grade.py \
  --questions 03_测试集/round2/round2_questions.json \
  --key 03_测试集/round2/round2_answers_key.json \
  --submission 03_测试集/round2/round2_被测方提交.json \
  --show-wrong
```

## Observed result

- Questions: 100
- Submission rows: 100
- Answer-key rows: 100
- Boolean: 48.00/48
- Name: 17.00/17
- Names: 15.00/15
- Number: 71.00/75
- **Total: 151.00/155 = 97.42%**

The grader reported two remaining misses:

- Q26, Elixir Energy: expected 39.3, submission N/A.
- Q27, Kiniksa Pharmaceuticals: expected 112.0, submission N/A.

## Boundary

This verifies the public repository, the added Evidence Pack, the grader, the test data, and the existing submission from a clean clone. It is **not** a fresh vision-model run over the PDF corpus, and it does not verify a live URL or external deployment.

## Provenance clarification — 2026-12-31

The saved submission at the clean-clone HEAD matches blob `5362d3d4c43a3166f61841fea76495113fa663af` from [August 31 `1fbfa2c`](https://github.com/hzq001/enterprise-rag-challenge-release/commit/1fbfa2c2e919c95fc498a1fe002705b40c1e3edd). Earlier [August 31 `929e180`](https://github.com/hzq001/enterprise-rag-challenge-release/commit/929e180fe7bd8fa976fcfdef67552fca121ed20b) produces 143/155 using the local answer-value checker. Both historical totals were reproduced by independently implementing the local comparisons on December 31. This does not verify any new model generation, citation accuracy, or a leaderboard score. The upstream ranking includes reference scoring, whereas the local grader scores only answer values. See [the score provenance table](README.md#existing-validation-evidence--offline-replay-of-saved-answers).
