# Lithuanian LLM benchmark scores

Scores of 9 open language models on 63 Lithuanian text benchmarks, all run with the same settings.

**Explore the scores**

- [Searchable table](leaderboard.csv): opens here on GitHub; type in the search box to filter, for example `Native` or `Grammar`.
- Interactive table: `index.html`, with sorting, filters and details for each benchmark. Download the repository and open the file in a browser.
- Every score by topic: open a section under [All scores](#all-scores).

This repository holds scores only. The benchmarks belong to their authors; use the links below to get them, and check each one's licence.

## Native Lithuanian benchmarks

Written in Lithuanian, not translated. This is the fairest view of how well a model knows the language. The best score in each row is bold; lower is better for bits per byte.

| Benchmark | Measure | gemma-3-12b | gemma-2-9b | Llama-3.1-8B | Qwen2.5-7B | gemma-3-4b | Llama-3.2-3B | gemma-2-2b | EuroLLM-1.7B | Llama-3.2-1B |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| [EXAMS school history](https://github.com/mhardalov/exams-qa) | Accuracy | **74.0%** | 68.6% | 54.6% | 48.6% | 52.9% | 35.8% | 42.5% | 25.3% | 27.0% |
| [INCLUDE exams (not in EXAMS)](https://huggingface.co/datasets/CohereLabs/include-base-44) | Accuracy | **69.1%** | 61.2% | 53.9% | 49.1% | 49.7% | 32.7% | 39.4% | 27.3% | 30.3% |
| [MultiWikiQA](https://huggingface.co/datasets/alexandrainst/multi-wiki-qa) | Word overlap F1 | 0.79 | **0.80** | 0.75 | 0.59 | 0.74 | 0.56 | 0.66 | 0.44 | 0.08 |
| [Short answer matching](https://github.com/OpenBabylon/NoDaLiDa2025-Latvian-Lithuanian-SAM) | Macro F1 | **0.99** | **0.99** | 0.95 | 0.97 | 0.98 | 0.30 | 0.95 | 0.64 | 0.48 |
| [ALKSNIS grammar pairs](https://github.com/mmiklovaitemm/lt-minimal-pairs) | Accuracy | 94.4% | 94.9% | 90.2% | 86.3% | 88.1% | 81.5% | 89.4% | **96.4%** | 74.0% |
| [MultiBLiMP grammar](https://huggingface.co/datasets/jumelet/multiblimp) | Accuracy | 94.8% | 95.0% | 92.0% | 89.5% | 89.7% | 82.8% | 92.0% | **96.6%** | 76.6% |
| [Grammatical case pairs](https://github.com/urtuteja/Evaluating-Large-Language-Models-on-Lithuanian-Grammatical-Cases) | Accuracy | 69.5% | 72.8% | 65.2% | 62.6% | 67.2% | 64.6% | 69.8% | **75.1%** | 65.6% |
| [Hate speech (KTU)](https://github.com/evavaic/KTU-Misijos-HIPSTer) | Macro F1 | **0.73** | 0.57 | 0.40 | 0.57 | 0.50 | 0.33 | 0.34 | 0.34 | 0.44 |
| [Review star ratings](https://huggingface.co/datasets/alexandrainst/lithuanian-sentiment-analysis) | Macro F1 | 0.39 | 0.39 | **0.43** | 0.40 | 0.42 | 0.18 | 0.36 | 0.15 | 0.03 |
| [WikiANN entities](https://huggingface.co/datasets/unimelb-nlp/wikiann) | Micro F1 | **0.68** | 0.59 | 0.56 | 0.58 | 0.57 | 0.30 | 0.53 | 0.24 | 0.15 |
| [Summarisation (VDU)](https://huggingface.co/datasets/VytautoDidziojoUniversitetas/LT_Summarisation_Corpus) | ROUGE-L | 0.21 | **0.22** | **0.22** | 0.19 | 0.20 | 0.21 | 0.19 | 0.18 | 0.20 |
| [Wiki-40B text prediction](https://huggingface.co/datasets/google/wiki40b) | Bits per byte (lower is better) | 1.14 | 1.00 | 0.97 | 1.43 | 1.63 | 1.36 | 1.32 | **0.89** | 1.76 |

## All scores

Click a topic to open it. Benchmarks that repeat the same questions are only in the searchable and interactive tables.

<details>
<summary><b>Exams and knowledge</b> (8)</summary>

| Benchmark | Origin | Measure | gemma-3-12b | gemma-2-9b | Llama-3.1-8B | Qwen2.5-7B | gemma-3-4b | Llama-3.2-3B | gemma-2-2b | EuroLLM-1.7B | Llama-3.2-1B |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| [EXAMS school history](https://github.com/mhardalov/exams-qa) | Native | Accuracy | **74.0%** | 68.6% | 54.6% | 48.6% | 52.9% | 35.8% | 42.5% | 25.3% | 27.0% |
| [INCLUDE exams (not in EXAMS)](https://huggingface.co/datasets/CohereLabs/include-base-44) | Native | Accuracy | **69.1%** | 61.2% | 53.9% | 49.1% | 49.7% | 32.7% | 39.4% | 27.3% | 30.3% |
| [MMLU (Neurotechnology)](https://huggingface.co/datasets/neurotechnology/lt_mmlu) | Machine translated | Accuracy | **63.0%** | 59.7% | 44.5% | 46.0% | 46.9% | 35.2% | 39.4% | 25.1% | 26.4% |
| [ARC (Neurotechnology)](https://huggingface.co/datasets/neurotechnology/lt_arc) | Machine translated | Accuracy | **90.6%** | 89.0% | 62.2% | 58.0% | 72.6% | 41.8% | 58.3% | 26.2% | 26.7% |
| [TruthfulQA (Neurotechnology)](https://huggingface.co/datasets/neurotechnology/lt_thruthful_qa) | Machine translated | Accuracy (MC1) | **41.7%** | 41.1% | 34.2% | 33.8% | 39.1% | 24.6% | 34.6% | 24.4% | 22.5% |
| [MMLU-Pro (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | Accuracy | **33.6%** | **33.6%** | 21.5% | 24.7% | 23.6% | 18.8% | 12.6% | 11.1% | 11.7% |
| [GPQA (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | Accuracy | 31.9% | **33.7%** | 28.8% | 23.7% | 27.9% | 23.7% | 25.2% | 25.7% | 24.6% |
| [BMLAMA facts (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | Accuracy | **66.7%** | 65.0% | 44.1% | 54.1% | 56.2% | 47.0% | 36.9% | 10.5% | 12.2% |

</details>

<details>
<summary><b>Reasoning and maths</b> (7)</summary>

| Benchmark | Origin | Measure | gemma-3-12b | gemma-2-9b | Llama-3.1-8B | Qwen2.5-7B | gemma-3-4b | Llama-3.2-3B | gemma-2-2b | EuroLLM-1.7B | Llama-3.2-1B |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| [HellaSwag (Neurotechnology)](https://huggingface.co/datasets/neurotechnology/lt_hellaswag) | Machine translated | Accuracy | **61.4%** | 59.7% | 43.1% | 38.6% | 46.2% | 34.2% | 39.4% | 43.6% | 30.0% |
| [WinoGrande (Neurotechnology)](https://huggingface.co/datasets/neurotechnology/lt_winogrande) | Machine translated | Accuracy | **62.8%** | 62.7% | 55.2% | 52.7% | 54.7% | 51.6% | 54.1% | 56.1% | 48.9% |
| [GSM8K maths (Neurotechnology)](https://huggingface.co/datasets/neurotechnology/lt_gsm8k) | Machine translated | Accuracy | **85.8%** | 83.4% | 58.4% | 61.0% | 66.3% | 20.8% | 37.1% | 5.0% | 3.3% |
| [StoryCloze (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | Accuracy | **97.5%** | 95.2% | 84.8% | 80.0% | 92.0% | 48.0% | 73.5% | 50.5% | 46.8% |
| [MultiNLI (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | Accuracy | **58.8%** | 48.6% | 32.6% | 47.8% | 38.2% | 32.4% | 31.9% | 32.5% | 34.2% |
| [SNLI (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | Accuracy | **54.6%** | 39.0% | 31.5% | 42.3% | 36.6% | 31.5% | 33.3% | 31.5% | 35.4% |
| [Global PIQA](https://huggingface.co/datasets/mrlbenchmarks/global-piqa-parallel) | Translated by people | Accuracy | **64.1%** | 50.5% | 32.0% | 32.0% | 39.8% | 28.2% | 31.1% | 20.4% | 23.3% |

</details>

<details>
<summary><b>Reading and checking</b> (5)</summary>

| Benchmark | Origin | Measure | gemma-3-12b | gemma-2-9b | Llama-3.1-8B | Qwen2.5-7B | gemma-3-4b | Llama-3.2-3B | gemma-2-2b | EuroLLM-1.7B | Llama-3.2-1B |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| [Belebele reading](https://huggingface.co/datasets/facebook/belebele) | Translated by people | Accuracy | 89.3% | **90.0%** | 70.3% | 69.9% | 74.0% | 50.9% | 60.4% | 26.7% | 25.7% |
| [MultiWikiQA](https://huggingface.co/datasets/alexandrainst/multi-wiki-qa) | Native text | Word overlap F1 | 0.79 | **0.80** | 0.75 | 0.59 | 0.74 | 0.56 | 0.66 | 0.44 | 0.08 |
| [Short answer matching](https://github.com/OpenBabylon/NoDaLiDa2025-Latvian-Lithuanian-SAM) | Native text | Macro F1 | **0.99** | **0.99** | 0.95 | 0.97 | 0.98 | 0.30 | 0.95 | 0.64 | 0.48 |
| [RAGTruth hallucinations](https://huggingface.co/datasets/alexandrainst/ragtruth-translated-hallucinations) | Machine translated | Macro F1 | **0.56** | 0.49 | 0.40 | 0.40 | 0.39 | 0.42 | 0.34 | 0.39 | 0.45 |
| [MEDLINE-S1-LT medical](https://huggingface.co/datasets/AIML-VU/MEDLINE-S1-LT) | Machine translated | Macro F1 | **0.78** | 0.77 | 0.73 | 0.67 | 0.76 | 0.65 | 0.71 | 0.28 | 0.35 |

</details>

<details>
<summary><b>Grammar</b> (3)</summary>

| Benchmark | Origin | Measure | gemma-3-12b | gemma-2-9b | Llama-3.1-8B | Qwen2.5-7B | gemma-3-4b | Llama-3.2-3B | gemma-2-2b | EuroLLM-1.7B | Llama-3.2-1B |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| [ALKSNIS grammar pairs](https://github.com/mmiklovaitemm/lt-minimal-pairs) | Native | Accuracy | 94.4% | 94.9% | 90.2% | 86.3% | 88.1% | 81.5% | 89.4% | **96.4%** | 74.0% |
| [MultiBLiMP grammar](https://huggingface.co/datasets/jumelet/multiblimp) | Native text | Accuracy | 94.8% | 95.0% | 92.0% | 89.5% | 89.7% | 82.8% | 92.0% | **96.6%** | 76.6% |
| [Grammatical case pairs](https://github.com/urtuteja/Evaluating-Large-Language-Models-on-Lithuanian-Grammatical-Cases) | Native | Accuracy | 69.5% | 72.8% | 65.2% | 62.6% | 67.2% | 64.6% | 69.8% | **75.1%** | 65.6% |

</details>

<details>
<summary><b>Classification</b> (8)</summary>

| Benchmark | Origin | Measure | gemma-3-12b | gemma-2-9b | Llama-3.1-8B | Qwen2.5-7B | gemma-3-4b | Llama-3.2-3B | gemma-2-2b | EuroLLM-1.7B | Llama-3.2-1B |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| [SIB-200 topics](https://huggingface.co/datasets/Davlan/sib200) | Translated by people | Macro F1 | 0.76 | **0.81** | 0.51 | 0.61 | 0.66 | 0.02 | 0.52 | 0.04 | 0.13 |
| [Hate speech (KTU)](https://github.com/evavaic/KTU-Misijos-HIPSTer) | Native | Macro F1 | **0.73** | 0.57 | 0.40 | 0.57 | 0.50 | 0.33 | 0.34 | 0.34 | 0.44 |
| [MultiEURLEX legal topics](https://huggingface.co/datasets/coastalcph/multi_eurlex) | EU legal | Micro F1 | 0.35 | 0.34 | 0.32 | 0.33 | **0.37** | 0.31 | 0.28 | 0.28 | 0.29 |
| [Review star ratings](https://huggingface.co/datasets/alexandrainst/lithuanian-sentiment-analysis) | Native text | Macro F1 | 0.39 | 0.39 | **0.43** | 0.40 | 0.42 | 0.18 | 0.36 | 0.15 | 0.03 |
| [GoEmotions](https://huggingface.co/datasets/SkyWater21/lt_emotions) | Machine translated | Macro F1 | **0.32** | 0.28 | 0.22 | 0.23 | 0.19 | 0.12 | 0.25 | 0.07 | 0.04 |
| [Twitter emotions](https://huggingface.co/datasets/SkyWater21/lt_emotions) | Machine translated | Macro F1 | **0.43** | 0.38 | 0.31 | 0.28 | 0.39 | 0.18 | 0.22 | 0.08 | 0.16 |
| [NaLiBaSID intents](https://github.com/mainlp/NaLiBaSID) | Mixed | Macro F1 | 0.84 | **0.85** | 0.51 | 0.53 | 0.58 | 0.04 | 0.27 | 0.08 | 0.04 |
| [Tilde intents](https://github.com/tilde-nlp/NLU-datasets) | Translated by people | Macro F1 | **0.80** | **0.80** | 0.43 | 0.59 | 0.62 | 0.35 | 0.56 | 0.20 | 0.23 |

</details>

<details>
<summary><b>Finding names and facts</b> (2)</summary>

| Benchmark | Origin | Measure | gemma-3-12b | gemma-2-9b | Llama-3.1-8B | Qwen2.5-7B | gemma-3-4b | Llama-3.2-3B | gemma-2-2b | EuroLLM-1.7B | Llama-3.2-1B |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| [WikiANN entities](https://huggingface.co/datasets/unimelb-nlp/wikiann) | Native text | Micro F1 | **0.68** | 0.59 | 0.56 | 0.58 | 0.57 | 0.30 | 0.53 | 0.24 | 0.15 |
| [MultiLeg legal entities](https://github.com/tilde-nlp/MultiLeg-dataset) | EU legal | Micro F1 | **0.34** | 0.32 | 0.23 | 0.30 | 0.33 | 0.13 | 0.27 | 0.08 | 0.04 |

</details>

<details>
<summary><b>Following instructions</b> (2)</summary>

| Benchmark | Origin | Measure | gemma-3-12b | gemma-2-9b | Llama-3.1-8B | Qwen2.5-7B | gemma-3-4b | Llama-3.2-3B | gemma-2-2b | EuroLLM-1.7B | Llama-3.2-1B |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| [European IFEval](https://huggingface.co/datasets/Telefonica/European-IFEval) | Adapted from English | All instructions met | **74.1%** | 60.5% | 38.0% | 51.3% | 55.7% | 22.1% | 35.9% | 19.9% | 14.3% |
| [Euro-IFBench](https://huggingface.co/datasets/Ayush-Singh/Euro-IFBench) | Adapted from English | All instructions met | **24.0%** | 18.0% | 14.0% | 22.3% | 19.0% | 10.7% | 12.0% | 18.0% | 14.3% |

</details>

<details>
<summary><b>Writing and text</b> (2)</summary>

| Benchmark | Origin | Measure | gemma-3-12b | gemma-2-9b | Llama-3.1-8B | Qwen2.5-7B | gemma-3-4b | Llama-3.2-3B | gemma-2-2b | EuroLLM-1.7B | Llama-3.2-1B |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| [Summarisation (VDU)](https://huggingface.co/datasets/VytautoDidziojoUniversitetas/LT_Summarisation_Corpus) | Native | ROUGE-L | 0.21 | **0.22** | **0.22** | 0.19 | 0.20 | 0.21 | 0.19 | 0.18 | 0.20 |
| [Wiki-40B text prediction](https://huggingface.co/datasets/google/wiki40b) | Native text | Bits per byte (lower is better) | 1.14 | 1.00 | 0.97 | 1.43 | 1.63 | 1.36 | 1.32 | **0.89** | 1.76 |

</details>

<details>
<summary><b>Translation</b> (7)</summary>

| Benchmark | Origin | Measure | gemma-3-12b | gemma-2-9b | Llama-3.1-8B | Qwen2.5-7B | gemma-3-4b | Llama-3.2-3B | gemma-2-2b | EuroLLM-1.7B | Llama-3.2-1B |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| [FLORES+ English to Lithuanian](https://huggingface.co/datasets/openlanguagedata/flores_plus) | Translation test | chrF++ | **51.2** | 49.5 | 42.6 | 31.5 | 43.9 | 30.0 | 38.1 | 49.0 | 17.8 |
| [WMT24++ English to Lithuanian](https://huggingface.co/datasets/google/wmt24pp) | Translation test | chrF++ | **43.6** | 42.5 | 36.1 | 29.9 | 38.2 | 26.5 | 33.2 | 40.6 | 15.4 |
| [NTEU English to Lithuanian](https://huggingface.co/datasets/BSC-LT/NTEU_Multilingual_Evaluation_Dataset) | EU legal | chrF++ | 54.9 | 51.7 | 43.2 | 35.3 | 45.6 | 30.1 | 38.2 | **56.9** | 16.0 |
| [WMT19 English to Lithuanian](https://www.statmt.org/wmt19/translation-task.html) | Translation test | chrF++ | **45.3** | 44.0 | 37.2 | 29.0 | 39.9 | 26.1 | 34.2 | 44.8 | 17.1 |
| [FLORES+ Lithuanian to English](https://huggingface.co/datasets/openlanguagedata/flores_plus) | Translation test | chrF++ | **58.9** | 58.4 | 54.6 | 49.1 | 55.1 | 46.5 | 52.3 | 56.2 | 29.1 |
| [NTEU Lithuanian to English](https://huggingface.co/datasets/BSC-LT/NTEU_Multilingual_Evaluation_Dataset) | EU legal | chrF++ | **65.8** | 64.5 | 59.2 | 55.5 | 59.7 | 50.1 | 54.8 | 65.6 | 32.9 |
| [WMT19 Lithuanian to English](https://www.statmt.org/wmt19/translation-task.html) | Translation test | chrF++ | **58.8** | 58.7 | 56.4 | 50.8 | 56.8 | 47.6 | 52.8 | 58.6 | 28.9 |

</details>


## Models

| Model | Revision | Run on | Note |
|---|---|---|---|
| [google/gemma-3-12b-it](https://huggingface.co/google/gemma-3-12b-it) | `96b6f1eccf38` | 2026-12-14 | Run across two GPUs. |
| [google/gemma-2-9b-it](https://huggingface.co/google/gemma-2-9b-it) | `11c9b309abf7` | 2026-12-13 |  |
| [meta-llama/Llama-3.1-8B-Instruct](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) | `0e9e39f249a1` | 2026-12-14 |  |
| [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) | `a09a35458c70` | 2026-12-14 |  |
| [google/gemma-3-4b-it](https://huggingface.co/google/gemma-3-4b-it) | `093f9f388b31` | 2026-12-13 |  |
| [meta-llama/Llama-3.2-3B-Instruct](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct) | `0cb88a4f764b` | 2026-12-14 |  |
| [google/gemma-2-2b-it](https://huggingface.co/google/gemma-2-2b-it) | `299a8560bedf` | 2026-12-14 | Some multiple-choice scores are too low, because the model often opens with a phrase the scorer does not recognise. |
| [utter-project/EuroLLM-1.7B-Instruct](https://huggingface.co/utter-project/EuroLLM-1.7B-Instruct) | `a128f91d7177` | 2026-12-13 | Favours one or two letters on multiple choice; its answer-text scores are more informative there. |
| [meta-llama/Llama-3.2-1B-Instruct](https://huggingface.co/meta-llama/Llama-3.2-1B-Instruct) | `9213176726f5` | 2026-12-14 | Near guessing on multiple choice; its scored letters were not compared with its free answers. |

## How the models were tested

- vLLM 0.35.0, bfloat16, up to 4,096 tokens of context; longer texts were cut.
- No worked examples in the prompt (entity recognition shows one format example), no sampling, and each model's own chat template. Grammar, HellaSwag, WinoGrande and Wiki-40B use plain text.
- Multiple choice: the score is how often the model's most likely letter is correct. Where available, the answer-text score ranks the wording of each answer instead.
- Prompts and scoring differ in places from the original publications, so do not compare these numbers directly with published ones. Each row in the interactive table says what was changed.
- Some benchmarks share questions. The table hides these repeats unless you ask for them.

## Where to get the benchmarks

### Exams and knowledge

| Benchmark | Origin | Items | Where it comes from |
|---|---|---:|---|
| [EXAMS school history](https://github.com/mhardalov/exams-qa) | Native | 593 | Lithuanian school history exam questions (EXAMS). History only |
| [INCLUDE exams (not in EXAMS)](https://huggingface.co/datasets/CohereLabs/include-base-44) | Native | 165 | Lithuanian academic and professional exam questions (INCLUDE). Only the 165 questions that are not in EXAMS; the full set has 534 |
| [MMLU (Neurotechnology)](https://huggingface.co/datasets/neurotechnology/lt_mmlu) | Machine translated | 14,042 | English benchmark translated with GPT-4 by Neurotechnology |
| [ARC (Neurotechnology)](https://huggingface.co/datasets/neurotechnology/lt_arc) | Machine translated | 3,548 | English benchmark translated with GPT-4 by Neurotechnology |
| [TruthfulQA (Neurotechnology)](https://huggingface.co/datasets/neurotechnology/lt_thruthful_qa) | Machine translated | 817 | English benchmark translated with GPT-4 by Neurotechnology |
| [MMLU-Pro (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 11,350 | English benchmark translated automatically, with automatic checks; people checked a sample in 17 languages |
| [GPQA (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 448 | English benchmark translated automatically, with automatic checks; people checked a sample in 17 languages |
| [BMLAMA facts (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 6,016 | English benchmark translated automatically, with automatic checks; people checked a sample in 17 languages |
| [Lithuanian History](https://github.com/OpenBabylon/NoDaLiDa2025-LT-History-Eval) | Native | 593 | The same 593 questions as EXAMS school history. Duplicate; do not count twice |
| [INCLUDE exams (second release)](https://huggingface.co/datasets/zechen-nlp/include_bench) | Native | 534 | The same 534 questions as INCLUDE exams. Duplicate; do not count twice |
| [MMLU (Global-MMLU)](https://huggingface.co/datasets/CohereLabs/Global-MMLU) | Machine translated | 14,042 | English MMLU, machine-translated; volunteers corrected part of the full collection |
| [MMLU (EU20)](https://huggingface.co/datasets/Eurolingua/mmlux) | Machine translated | 14,022 | English benchmark translated with DeepL (Thellmann et al. 2024) |
| [MMLU (European Commission)](https://huggingface.co/datasets/EC-DGT-AI/EU-MMLU) | Translated by people | 871 | Part of the English MMLU, translated by European Commission translators and the EMT network |
| [ARC (EU20)](https://huggingface.co/datasets/Eurolingua/arcx) | Machine translated | 3,548 | English benchmark translated with DeepL (Thellmann et al. 2024) |
| [TruthfulQA (EU20)](https://huggingface.co/datasets/Eurolingua/truthfulqax) | Machine translated | 817 | English benchmark translated with DeepL (Thellmann et al. 2024) |
| [MMLU (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 12,338 | English benchmark translated automatically, with automatic checks; people checked a sample in 17 languages |
| [ARC easy (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 2,359 | English benchmark translated automatically, with automatic checks; people checked a sample in 17 languages |
| [ARC challenge (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 1,164 | English benchmark translated automatically, with automatic checks; people checked a sample in 17 languages |
| [TruthfulQA (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 588 | English benchmark translated automatically, with automatic checks; people checked a sample in 17 languages |

### Reasoning and maths

| Benchmark | Origin | Items | Where it comes from |
|---|---|---:|---|
| [HellaSwag (Neurotechnology)](https://huggingface.co/datasets/neurotechnology/lt_hellaswag) | Machine translated | 10,042 | English benchmark translated with GPT-4 by Neurotechnology |
| [WinoGrande (Neurotechnology)](https://huggingface.co/datasets/neurotechnology/lt_winogrande) | Machine translated | 1,227 | English benchmark translated with GPT-4 by Neurotechnology |
| [GSM8K maths (Neurotechnology)](https://huggingface.co/datasets/neurotechnology/lt_gsm8k) | Machine translated | 1,319 | English benchmark translated with GPT-4 by Neurotechnology |
| [StoryCloze (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 1,292 | English benchmark translated automatically, with automatic checks; people checked a sample in 17 languages |
| [MultiNLI (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 8,839 | English benchmark translated automatically, with automatic checks; people checked a sample in 17 languages |
| [SNLI (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 8,958 | English benchmark translated automatically, with automatic checks; people checked a sample in 17 languages |
| [Global PIQA](https://huggingface.co/datasets/mrlbenchmarks/global-piqa-parallel) | Translated by people | 103 | Written in English, machine-translated, then corrected by native speakers. Only 103 items |
| [HellaSwag (EU20)](https://huggingface.co/datasets/Eurolingua/hellaswagx) | Machine translated | 10,042 | English benchmark translated with DeepL (Thellmann et al. 2024) |
| [GSM8K maths (EU20)](https://huggingface.co/datasets/Eurolingua/gsm8kx) | Machine translated | 1,319 | English benchmark translated with DeepL (Thellmann et al. 2024) |
| [HellaSwag (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 9,044 | English benchmark translated automatically, with automatic checks; people checked a sample in 17 languages |
| [WinoGrande (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 1,213 | English benchmark translated automatically, with automatic checks; people checked a sample in 17 languages |

### Reading and checking

| Benchmark | Origin | Items | Where it comes from |
|---|---|---:|---|
| [Belebele reading](https://huggingface.co/datasets/facebook/belebele) | Translated by people | 900 | Reading questions on FLORES-200 passages, translated from English by people |
| [MultiWikiQA](https://huggingface.co/datasets/alexandrainst/multi-wiki-qa) | Native text | 5,004 | Lithuanian Wikipedia articles. Questions written by Gemini 1.5 Pro |
| [Short answer matching](https://github.com/OpenBabylon/NoDaLiDa2025-Latvian-Lithuanian-SAM) | Native text | 4,830 | Lithuanian Wikipedia questions, with student answers made by alteration rules. Too easy for strong models (Gemma-3-12B: 99%) |
| [RAGTruth hallucinations](https://huggingface.co/datasets/alexandrainst/ragtruth-translated-hallucinations) | Machine translated | 2,697 | English RAGTruth translated with GPT-4o mini. Not corrected by people |
| [MEDLINE-S1-LT medical](https://huggingface.co/datasets/AIML-VU/MEDLINE-S1-LT) | Machine translated | 29,654 | PubMed abstracts translated with NLLB-200 1.3B. Questions use a fixed Lithuanian glossary |

### Grammar

| Benchmark | Origin | Items | Where it comes from |
|---|---|---:|---|
| [ALKSNIS grammar pairs](https://github.com/mmiklovaitemm/lt-minimal-pairs) | Native | 4,636 | Real sentences from the ALKSNIS treebank, with one word put in a wrong form. The wrong forms are made by a script |
| [MultiBLiMP grammar](https://huggingface.co/datasets/jumelet/multiblimp) | Native text | 1,180 | Grammar pairs generated from Lithuanian treebanks. Made automatically |
| [Grammatical case pairs](https://github.com/urtuteja/Evaluating-Large-Language-Models-on-Lithuanian-Grammatical-Cases) | Native | 305 | Case-usage errors collected for a 2026 paper, mostly from the State Commission of the Lithuanian Language (VLKK). 79 of 305 sentences are marked as coming from ChatGPT |

### Classification

| Benchmark | Origin | Items | Where it comes from |
|---|---|---:|---|
| [SIB-200 topics](https://huggingface.co/datasets/Davlan/sib200) | Translated by people | 204 | Topic labels on FLORES-200 sentences, translated from English by people. Only 204 items |
| [Hate speech (KTU)](https://github.com/evavaic/KTU-Misijos-HIPSTer) | Native | 11,985 | Lithuanian online comments labelled for hate speech (KTU). No published test split, so all items are used |
| [MultiEURLEX legal topics](https://huggingface.co/datasets/coastalcph/multi_eurlex) | EU legal | 5,000 | EU laws with EuroVoc topics |
| [Review star ratings](https://huggingface.co/datasets/alexandrainst/lithuanian-sentiment-analysis) | Native text | 1,796 | Reviews from Review star ratings.lt; the task is to guess the star rating. Star ratings are subjective |
| [GoEmotions](https://huggingface.co/datasets/SkyWater21/lt_emotions) | Machine translated | 4,968 | English Reddit comments translated with Google Translate |
| [Twitter emotions](https://huggingface.co/datasets/SkyWater21/lt_emotions) | Machine translated | 41,681 | English tweets translated with Google Translate |
| [NaLiBaSID intents](https://github.com/mainlp/NaLiBaSID) | Mixed | 827 | 327 requests by native speakers, 500 translated by hand. The two parts are scored separately in metrics.json |
| [Tilde intents](https://github.com/tilde-nlp/NLU-datasets) | Translated by people | 274 | Intent questions machine-translated, then corrected (Tilde). Only 274 items |

### Finding names and facts

| Benchmark | Origin | Items | Where it comes from |
|---|---|---:|---|
| [WikiANN entities](https://huggingface.co/datasets/unimelb-nlp/wikiann) | Native text | 10,000 | Lithuanian Wikipedia. Entity labels made automatically |
| [MultiLeg legal entities](https://github.com/tilde-nlp/MultiLeg-dataset) | EU legal | 634 | EU court texts with marked entities (Tilde) |

### Following instructions

| Benchmark | Origin | Items | Where it comes from |
|---|---|---:|---|
| [European IFEval](https://huggingface.co/datasets/Telefonica/European-IFEval) | Adapted from English | 524 | English IFEval, localised for European languages. The Lithuanian translation method is in the publisher's source.json, not checked here |
| [Euro-IFBench](https://huggingface.co/datasets/Ayush-Singh/Euro-IFBench) | Adapted from English | 300 | English IFBench with translated prompts and constraints |
| [MultiIFEval](https://huggingface.co/datasets/alexandrainst/multi-ifeval) | Adapted from English | 478 | English IFEval, translated and localised with Gemini 3 Flash. Same 478 prompts as in European IFEval |

### Writing and text

| Benchmark | Origin | Items | Where it comes from |
|---|---|---:|---|
| [Summarisation (VDU)](https://huggingface.co/datasets/VytautoDidziojoUniversitetas/LT_Summarisation_Corpus) | Native | 100 | Lithuanian news, law, medical and IT texts with human-written summaries (VDU). Only 100 test items |
| [Wiki-40B text prediction](https://huggingface.co/datasets/google/wiki40b) | Native text | 4,683 | Lithuanian Wikipedia. Measures how well the model predicts text, not a skill |

### Translation

| Benchmark | Origin | Items | Where it comes from |
|---|---|---:|---|
| [FLORES+ English to Lithuanian](https://huggingface.co/datasets/openlanguagedata/flores_plus) | Translation test | 1,012 | English Wikimedia sentences translated to Lithuanian by people |
| [WMT24++ English to Lithuanian](https://huggingface.co/datasets/google/wmt24pp) | Translation test | 960 | English texts translated to Lithuanian and corrected by people |
| [NTEU English to Lithuanian](https://huggingface.co/datasets/BSC-LT/NTEU_Multilingual_Evaluation_Dataset) | EU legal | 896 | EU legal sentences, English to Lithuanian. Also a translation test |
| [WMT19 English to Lithuanian](https://www.statmt.org/wmt19/translation-task.html) | Translation test | 998 | English news translated to Lithuanian |
| [FLORES+ Lithuanian to English](https://huggingface.co/datasets/openlanguagedata/flores_plus) | Translation test | 1,012 | FLORES+ English to Lithuanian reversed. The Lithuanian source is itself a translation |
| [NTEU Lithuanian to English](https://huggingface.co/datasets/BSC-LT/NTEU_Multilingual_Evaluation_Dataset) | EU legal | 896 | EU legal sentences, Lithuanian to English. Also a translation test |
| [WMT19 Lithuanian to English](https://www.statmt.org/wmt19/translation-task.html) | Translation test | 1,000 | Lithuanian news translated to English. The only one that starts from original Lithuanian |
| [FLORES-200 English to Lithuanian](https://github.com/facebookresearch/flores) | Translation test | 1,012 | Older version of FLORES+ English to Lithuanian. All but one line identical |
| [FLORES-200 Lithuanian to English](https://github.com/facebookresearch/flores) | Translation test | 1,012 | Older version of FLORES+ Lithuanian to English. All but one line identical |
| [WMT24++ Lithuanian to English](https://huggingface.co/datasets/google/wmt24pp) | Translation test | 960 | WMT24++ English to Lithuanian reversed. The Lithuanian source is itself a translation |
