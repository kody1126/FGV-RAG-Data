# FGV-RAG evaluation data

These two archives provide the inputs for local FGV-RAG evaluation. Each notebook needs only the archive for its dataset. Keep the ZIP files compressed. A local run checks the SHA-256 digest before reading the data.

| Dataset | Input archive | SHA-256 |
| --- | --- | --- |
| [NQ-open](https://github.com/google-research-datasets/natural-questions/tree/master/nq_open) | [nq_inputs.zip](https://raw.githubusercontent.com/kody1126/FGV-RAG-Data/main/nq_inputs.zip) | 7469e299754f04897b4cf3df01e4e994fedbb0138415207ae6560b75a6857017 |
| [HotpotQA](https://huggingface.co/datasets/hotpotqa/hotpot_qa) | [hotpot_inputs.zip](https://raw.githubusercontent.com/kody1126/FGV-RAG-Data/main/hotpot_inputs.zip) | 9c55d07b823cf0a166bc07e3d897327e1677cf1739c8cb4594d2658daef33af1 |

The main evaluation uses 100 calibration questions and 300 test questions per dataset. The archives contain selected questions, reference answers, simulated client collections, retrieval vectors, reranking scores, recorded model replies and supplementary evaluation inputs.

Some passages were deliberately constructed to support incorrect answers. Use them only for controlled experiments. The linked dataset pages identify the original authors and describe the underlying datasets.
