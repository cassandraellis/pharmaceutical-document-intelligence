# Evaluation and validation

The original sample is a 10-page pharmaceutical documentation package. The completed original run reported 90% answer accuracy, 90% page-level Recall@5, 46% page-based Precision@5, MRR 0.90 and mean response time 3.02 seconds.

## Test coverage

The notebook contains ten question-answer cases covering storage temperature, low-flow and high-flow lot numbers, blister material, packaging revision, BSE/TSE expiry, operating pressure, supplier qualification, delivery performance and manufacturing location. Each has an expected answer and relevant page.

## Measurement method

- Answer accuracy: manually compare generated answers with expected values.
- Page-level Recall@5: fraction of questions with the expected page among retrieved sources.
- Page-based Precision@5: count of retrieved chunks from the expected page divided by five, averaged across questions.
- MRR: mean reciprocal rank of the first retrieved chunk from the expected page.
- Response time: elapsed wall-clock time for answer generation including routing and retrieval.

These page-based metrics are proxies, not independently annotated chunk-level relevance or citation correctness.

## Debugging and improvements

An earlier rerun routed storage and lot-number questions to incorrect document types and encountered a hosted API rate limit. The revised routing prompt provides document-type descriptions and distinctions between related concepts. API calls retry on RateLimitError, waiting 60 seconds between attempts.

The original test set was used to guide these changes, so subsequent scores are development-set results, not independent generalization evidence. See the README for reported run comparisons.

## OCR validation

The notebook also generates a simulated scanned page to exercise the OCR fallback. This is a component test, separate from the original pharmaceutical PDF. It does not establish accuracy on real scanned supplier records.

## Further validation

Evaluate unseen document packages, independently label relevant chunks, test real scans, measure classification and segmentation separately, and repeat latency measurements under controlled API conditions.

[Back to project](../README.md)
