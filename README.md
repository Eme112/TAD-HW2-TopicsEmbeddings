# Homework 2: Topic Modelling and Word Embeddings

**Emérico Pedraza**, Text as Data

**Question:** do presidents talk about health as a matter of clinical care or of cost and financing?

## Main decisions

- **Preprocessing:** lowercase alphabetic tokens, English stopwords removed, no stemming. The same tokens feed both methods.
- **LDA:** word counts, `min_df=10`, `max_df=0.5`, K = 5 and 10, seed 2026. I chose K = 10 because health appears as its own topic (topic 9, mixed with welfare).
- **Semantic axis:** care (`doctors`, `medicine`, `hospitals`) against cost (`insurance`, `spending`, `afford`). Positive scores mean care.
- **Result:** no clear lean. The axis also cannot fully separate health costs from other spending.

## Running it locally

From this folder:

```
uv sync
uv run python -m ipykernel install --user --name hw2-tad --display-name "Python (hw2-tad)"
uv run jupyter lab
```

Open `hw2_journal.ipynb` and choose **Restart Kernel and Run All Cells**. Figures are saved to `outputs/`.
