# AI-LABS

Consolidated AI / machine-learning lab coursework — **Lab 1 through Lab 10**.

This repository is now the single source of truth. The original per-lab repositories were
migrated here and deleted from GitHub.

| Lab | Folder | Contents |
|-----|--------|----------|
| 01 | [`Lab-01`](Lab-01) | Jupyter notebook (`lab1.ipynb`) |
| 02 | [`Lab-02`](Lab-02) | Web scraping & EDA notebook |
| 03 | [`Lab-03`](Lab-03) | Image-feature code + screenshots |
| 04 | [`Lab-04`](Lab-04) | README |
| 05 | [`Lab-05`](Lab-05) | README |
| 06 | [`Lab-06`](Lab-06) | README |
| 07 | [`Lab-07`](Lab-07) | CNN forward pass from scratch (NumPy) + demo image |
| 08 | [`Lab-08`](Lab-08) | Digits Recognition CNN + Keras model |
| 09 | [`Lab-09`](Lab-09) | Seq2Seq LSTM abstractive text summarization |
| 10 | [`Lab-10`](Lab-10) | CrewAI notebook + Tavily research app |

## Run Lab 10's app

```bash
cd Lab-10/app
export TAVILY_API_KEY="tvly-…"   # or put it in Lab-10/app/.env
python3 app.py                   # http://localhost:8000
```

## Notes

- Consolidated on 2026-11-30. The original per-lab repositories were deleted after the
  migration, so this repo is the only copy.
- Lab 07 and Lab 09 were imported on 2026-12-31 from
  [`codesbyahmad/intro-to-ai-lab-works`](https://github.com/codesbyahmad/intro-to-ai-lab-works)
  (MIT License, © Ahmad Sheraz). Their original commits, authors and dates are preserved,
  and a copy of the license sits in each lab folder.
- Generated `.gitattributes` files and a stray Colab sample-data README were omitted
  during the migration.
