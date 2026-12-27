# How Foresight ranks procurement leads

Foresight starts with a practical question. Which passages in public documents are worth an analyst’s time?

## From a document to a case

The [extraction code](foresight/extract.py) identifies buyers, references, dates and buildings. The [detection rules](foresight/rules.py) then flag relevant sentences and table rows. For example, a school renovation plan can name equipment that has its own budget. Foresight keeps the passage alongside each suggested purchase so an analyst can check the context.

The [case builder](foresight/cases.py) groups related signals using information such as a shared reference, building or buyer and product. It records why it linked the documents.

## Ranking and timing

The [ranking rules](foresight/scoring.py) give weight to historical follow-up rates, named products, dates and supporting evidence. A case with an AI assessment gets the average of the rule score and the AI estimate. Otherwise, the rule score stands on its own. The 0–100 scale indicates review priority. A score of 80 does not imply an 80% chance of publication.

Timing estimates use dates in the source documents, historical lead times or default ranges when observations are sparse. An optional AI review can narrow the estimate.

## Historical results

The [sample](docs/evidence/replay_signals.csv) contains 2,037 signals. The table shows how often the dataset records a later tender match for three common types of signal, before any AI adjustment.

| Signal | Recorded matches | Share |
| --- | ---: | ---: |
| Market consultation | 307 of 514 | 59.7% |
| Cancelled procurement | 77 of 136 | 56.6% |
| Contract modification | 91 of 747 | 12.2% |

In this sample, market consultations and cancellations gave analysts more promising starting points than contract modifications.

The [historical replay](foresight/replay.py) compares a fixed 15% estimate with an estimate updated from earlier outcomes for each signal type. It assumes outcomes become available after 180 days. Across the 1,865 signals dated from January 2025 onward, the Brier score improved from **0.215 to 0.169**. Lower scores mean smaller probability errors.

This comparison measures the value of using historical rates by signal type. It does not evaluate the full app’s AI assessments or tender dates.

[Back to Foresight](README.md)
