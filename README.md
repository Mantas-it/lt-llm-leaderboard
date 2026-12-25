# Lithuanian LLM leaderboard

Scores of 17 open language models on 63 Lithuanian text benchmarks, all given the same questions and prompts.

**[Open the interactive leaderboard](https://mantas-it.github.io/lt-llm-leaderboard/)**

This repository holds scores only. The benchmarks belong to their authors. Use the links below to get them, and check each one's licence.

## How the models were tested

- vLLM 0.35.0, bfloat16, up to 4,096 tokens of context. Longer texts were cut.
- Qwen4-35B-A3B is the Unsloth Q4_K_M version, a smaller 4-bit file run with llama.cpp v1.2.0. Its scores can change by a point or so with technical settings.
- Models that can think were tested with thinking off and with thinking on, and each has its own row. Thinking could take up to 8,192 more tokens.
- Some models let you choose how much they think. Their rows say how much, for example thinking low.

## How the score works

- Every benchmark gives a result from 0 to 100. We average them within each topic, and then average the topics, so each topic counts equally.
- The number after ± is the margin of error. It comes from drawing the questions again at random 1,000 times. When two models are closer than their margins, treat them as equal.
- Duplicates and Wiki-40B text prediction are not counted. The native ranking uses only benchmarks written in Lithuanian.

## Where to get the benchmarks

### Exams and knowledge

| Benchmark | Origin | Items | Where it comes from |
|---|---|---:|---|
| [EXAMS school history](https://github.com/mhardalov/exams-qa) | Native | 593 | Lithuanian school history exam questions (EXAMS). History only |
| [INCLUDE exams](https://huggingface.co/datasets/zechen-nlp/include_bench) | Native | 165 | Lithuanian academic and professional exam questions (INCLUDE, second release). 369 of 534 are also in EXAMS school history. The leaderboard uses only the other 165 |
| [MMLU (Neurotechnology)](https://huggingface.co/datasets/neurotechnology/lt_mmlu) | Machine translated | 14,042 | English benchmark translated with GPT-4 by Neurotechnology |
| [ARC (Neurotechnology)](https://huggingface.co/datasets/neurotechnology/lt_arc) | Machine translated | 3,548 | English benchmark translated with GPT-4 by Neurotechnology |
| [TruthfulQA (Neurotechnology)](https://huggingface.co/datasets/neurotechnology/lt_thruthful_qa) | Machine translated | 817 | English benchmark translated with GPT-4 by Neurotechnology |
| [MMLU-Pro (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 11,350 | English benchmark translated automatically, with automatic checks. People checked a sample in 17 languages |
| [GPQA (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 448 | English benchmark translated automatically, with automatic checks. People checked a sample in 17 languages |
| [BMLAMA facts (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 6,016 | English benchmark translated automatically, with automatic checks. People checked a sample in 17 languages |
| [Lithuanian History](https://github.com/OpenBabylon/NoDaLiDa2025-LT-History-Eval) | Native | 593 | The same 593 questions as EXAMS school history. Duplicate. Do not count twice |
| [INCLUDE exams (first release)](https://huggingface.co/datasets/CohereLabs/include-base-44) | Native | 534 | First release of INCLUDE, with the same 534 questions as INCLUDE exams. Duplicate. Do not count twice |
| [MMLU (Global-MMLU)](https://huggingface.co/datasets/CohereLabs/Global-MMLU) | Machine translated | 14,042 | English MMLU, machine-translated. Volunteers corrected part of the full collection |
| [MMLU (EU20)](https://huggingface.co/datasets/Eurolingua/mmlux) | Machine translated | 14,022 | English benchmark translated with DeepL (Thellmann et al. 2024) |
| [MMLU (European Commission)](https://huggingface.co/datasets/EC-DGT-AI/EU-MMLU) | Translated by people | 871 | Part of the English MMLU, translated by European Commission translators and the EMT network |
| [ARC (EU20)](https://huggingface.co/datasets/Eurolingua/arcx) | Machine translated | 3,548 | English benchmark translated with DeepL (Thellmann et al. 2024) |
| [TruthfulQA (EU20)](https://huggingface.co/datasets/Eurolingua/truthfulqax) | Machine translated | 817 | English benchmark translated with DeepL (Thellmann et al. 2024) |
| [MMLU (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 12,338 | English benchmark translated automatically, with automatic checks. People checked a sample in 17 languages |
| [ARC easy (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 2,359 | English benchmark translated automatically, with automatic checks. People checked a sample in 17 languages |
| [ARC challenge (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 1,164 | English benchmark translated automatically, with automatic checks. People checked a sample in 17 languages |
| [TruthfulQA (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 588 | English benchmark translated automatically, with automatic checks. People checked a sample in 17 languages |

### Reasoning and maths

| Benchmark | Origin | Items | Where it comes from |
|---|---|---:|---|
| [HellaSwag (Neurotechnology)](https://huggingface.co/datasets/neurotechnology/lt_hellaswag) | Machine translated | 10,042 | English benchmark translated with GPT-4 by Neurotechnology |
| [WinoGrande (Neurotechnology)](https://huggingface.co/datasets/neurotechnology/lt_winogrande) | Machine translated | 1,227 | English benchmark translated with GPT-4 by Neurotechnology |
| [GSM8K maths (Neurotechnology)](https://huggingface.co/datasets/neurotechnology/lt_gsm8k) | Machine translated | 1,319 | English benchmark translated with GPT-4 by Neurotechnology |
| [StoryCloze (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 1,292 | English benchmark translated automatically, with automatic checks. People checked a sample in 17 languages |
| [MultiNLI (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 8,839 | English benchmark translated automatically, with automatic checks. People checked a sample in 17 languages |
| [SNLI (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 8,958 | English benchmark translated automatically, with automatic checks. People checked a sample in 17 languages |
| [Global PIQA](https://huggingface.co/datasets/mrlbenchmarks/global-piqa-parallel) | Translated by people | 103 | Written in English, machine-translated, then corrected by native speakers. Only 103 items |
| [HellaSwag (EU20)](https://huggingface.co/datasets/Eurolingua/hellaswagx) | Machine translated | 10,042 | English benchmark translated with DeepL (Thellmann et al. 2024) |
| [GSM8K maths (EU20)](https://huggingface.co/datasets/Eurolingua/gsm8kx) | Machine translated | 1,319 | English benchmark translated with DeepL (Thellmann et al. 2024) |
| [HellaSwag (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 9,044 | English benchmark translated automatically, with automatic checks. People checked a sample in 17 languages |
| [WinoGrande (MuBench)](https://huggingface.co/datasets/aialt/MuBench) | Machine translated | 1,213 | English benchmark translated automatically, with automatic checks. People checked a sample in 17 languages |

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
| [Review star ratings](https://huggingface.co/datasets/alexandrainst/lithuanian-sentiment-analysis) | Native text | 1,796 | Reviews from atsiliepimai.lt. The task is to guess the star rating. Star ratings are subjective |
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
| [FLORES+ English to Lithuanian](https://huggingface.co/datasets/openlanguagedata/flores_plus) | Translated by people | 1,012 | English Wikimedia sentences translated to Lithuanian by people |
| [WMT24++ English to Lithuanian](https://huggingface.co/datasets/google/wmt24pp) | Translated by people | 960 | English texts translated to Lithuanian and corrected by people |
| [NTEU English to Lithuanian](https://huggingface.co/datasets/BSC-LT/NTEU_Multilingual_Evaluation_Dataset) | EU legal | 896 | EU legal sentences, English to Lithuanian. Also a translation test |
| [WMT19 English to Lithuanian](https://www.statmt.org/wmt19/translation-task.html) | Translated by people | 998 | English news translated to Lithuanian |
| [FLORES+ Lithuanian to English](https://huggingface.co/datasets/openlanguagedata/flores_plus) | Translated by people | 1,012 | FLORES+ English to Lithuanian reversed. The Lithuanian source is itself a translation |
| [NTEU Lithuanian to English](https://huggingface.co/datasets/BSC-LT/NTEU_Multilingual_Evaluation_Dataset) | EU legal | 896 | EU legal sentences, Lithuanian to English. Also a translation test |
| [WMT19 Lithuanian to English](https://www.statmt.org/wmt19/translation-task.html) | Native | 1,000 | Lithuanian news translated to English. The only one that starts from original Lithuanian |
| [FLORES-200 English to Lithuanian](https://github.com/facebookresearch/flores) | Translated by people | 1,012 | Older version of FLORES+ English to Lithuanian. All but one line identical |
| [FLORES-200 Lithuanian to English](https://github.com/facebookresearch/flores) | Translated by people | 1,012 | Older version of FLORES+ Lithuanian to English. All but one line identical |
| [WMT24++ Lithuanian to English](https://huggingface.co/datasets/google/wmt24pp) | Translated by people | 960 | WMT24++ English to Lithuanian reversed. The Lithuanian source is itself a translation |
