**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 인공지능과 자연어 데이터 분석 — 연구실 해설

![박사, 조수(하루), 초파리 연구원, 주판봇이 흰 배경 연구실에서 단어 카드를 둘러싼 시리즈 표지](assets/og_series.jpg)

> 기계가 사람의 말을 "듣는" 데서 그치지 않고 "알아듣게" 하려면, 무엇을 어떤 순서로 해야 할까?

강의 「인공지능 자연어 처리 — 인공지능과 자연어 데이터 분석」 1~8회차를 **비전공 독자용 연구실 해설 페이지**로 다시 만든 시리즈입니다. 교안의 학습내용 24개(회차마다 3개)를 **한 쪽씩**, 쪽마다 부분 세 개로 펼쳐 교안 내용을 거의 다 담았고, 5회(중간)·10회(기말)에 요약정리와 퀴즈를 넣었습니다. 박사 · 조수(하루) · 초파리 연구원 · 주판봇이 진행하고, 대결에서는 인턴 시아·모아가 심판을 맡습니다.

- **바로 보기:** https://adminmrobo.github.io/ai-nlp-data-analysis/
- 쪽 번호 「n-k」 = n회차의 k번째 학습내용. 원 강의 5~8회차는 이 시리즈의 6~9회차입니다.

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## 구성 (24쪽 + 요약 2쪽 + 목차)

| 쪽 | 학습내용 | 부분 ①②③ | 더 있는 것 |
|---|---|---|---|
| [1-1](01-1_ai_models.html) | AI 모델과 자연어 분석 | 판단과 인식 · 규칙과 학습 · 딥러닝과 자연어 | 대시보드 · 대결 |
| [1-2](01-2_nl_data_features.html) | 자연어 데이터의 특징 | 정형 대 비정형 · 자연어 데이터 · 다양성과 변화 |  |
| [1-3](01-3_business_cases.html) | 비즈니스 활용 사례 | 뉴스와 여론 · 감성 분석 · ChatGPT와 일 |  |
| [2-1](02-1_analysis_process.html) | 분석 프로세스 | 수집 · 검증 · 검증·전처리 | 대결 |
| [2-2](02-2_tools_environment.html) | 개발환경과 도구 | 파이썬 라이브러리 · R과 패키지 · IDE와 시각화 |  |
| [2-3](02-3_models_methods.html) | 분석 모델과 방법론 | NLP의 발전 · 언어 모델 · 통계 대 딥러닝 | 대시보드 |
| [3-1](03-1_morpheme_overview.html) | 형태소 분석 개요 | 자연어 처리란 · 토큰화 · 불용어와 원형 |  |
| [3-2](03-2_english_nltk.html) | 영어 데이터 분석 | NLTK 소개 · 영어 전처리 실습 · 품사와 빈도 |  |
| [3-3](03-3_korean_konlpy.html) | 한국어 데이터 분석 | 한국어의 특수성 · 분석기 고르기 · 말뭉치와 사전 | 대시보드 · 대결 |
| [4-1](04-1_embedding_overview.html) | 워드 임베딩 개요 | 원핫과 벡터 · 희소 대 밀집 · 4단계와 고려사항 |  |
| [4-2](04-2_tf_idf.html) | 빈도 분석과 TF-IDF | 빈도 분석 · TF-IDF · 가중치 조정과 한계 | 대시보드 · 대결 |
| [4-3](04-3_topic_lda.html) | 토픽 기반 임베딩 | 임베딩의 발전 · 토픽 모델 · 결과 해석 |  |
| [5](05_midterm_review.html) | **중간 요약정리 및 퀴즈** · 교안 문항 · 업무 계산 4문제 | — | — |
| [6-1](06-1_word2vec_overview.html) | Word2Vec 개요 | 분포 가설 · 학습 원리 · 벡터 연산 |  |
| [6-2](06-2_vector_visualization.html) | 단어 벡터의 시각화 | 임베딩 공간 · PCA · t-SNE와 편향 |  |
| [6-3](06-3_similarity.html) | 단어의 유사도 측정 | 유사도가 필요한 곳 · 유사도 · 다른 자와 한계 | 대시보드 · 대결 |
| [7-1](07-1_nlp_ai_models.html) | 분류·회귀와 평가 | 분류 대 회귀 · 벡터화와 모델 · 분류와 평가 | 대시보드 |
| [7-2](07-2_rnn_lstm.html) | RNN과 LSTM | 신경망 기초 · RNN과 기울기 소실 · RNN과 LSTM | 대결 |
| [7-3](07-3_seq2seq.html) | Seq2Seq와 텍스트 생성 | Seq2Seq 구조 · Seq2Seq · 학습과 평가 |  |
| [8-1](08-1_seq2seq_limits.html) | Seq2Seq의 한계와 개선 | 모델의 진화 · 한계와 개선 · 개선책 짝 맞추기 |  |
| [8-2](08-2_attention.html) | 어텐션 메커니즘 | Q·K·V · 어텐션 · 평가와 해석 | 대시보드 |
| [8-3](08-3_transformer.html) | 트랜스포머 | 트랜스포머 구조 · 트랜스포머 · 포지셔널 인코딩 | 대결 |
| [9-1](09-1_modern_lm_overview.html) | 최신 언어모델 개요 | 언어모델의 성장 · GPT와 BERT · 그 밖의 모델과 쓰임 |  |
| [9-2](09-2_transfer_prompt.html) | 전이학습과 프롬프트 | 전이학습 · Hugging Face · 전이학습·프롬프트 | 대시보드 · 대결 |
| [9-3](09-3_llm_rag.html) | LLM과 RAG | LLM과 서비스 · 도메인 특화 · LLM과 RAG |  |
| [10](10_final_review.html) | **기말 요약정리 및 퀴즈** · 교안 문항 · 업무 계산 4문제 | — | — |

## 첫 화면 — 말귀 마을 (픽셀 표지)

모든 쪽의 첫 화면은 16비트 RPG 픽셀아트 표지입니다. 시리즈 전체가 하나의 RPG 마을 「말귀 마을」이고, 원 강의 한 회차가 한 구역, 학습내용 한 쪽이 건물 한 채입니다. 목차는 마을 입구, 5회는 중앙 광장, 10회는 언덕 위 전망대입니다. 표지 프롬프트: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## 쪽마다 들어 있는 것

- 처음 오신 분께 3줄 요약, 영어 약어 풀이
- 부분 세 개: 가져갈 한 가지 → 왜 이 방법을 쓰나 / 조수가 대신 묻는 수식(접기) → 일상으로 치면 → 단계 대화 → 실험 → 풀이·한계 → 확인 퀴즈(AI 판단 문항 포함)
- 회차마다 대시보드 1개·대결 1판(해당 쪽), 지식 색인과 온톨로지·서지 꾸러미(JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS)
- 모든 실험 데이터는 시드를 고정한 설명용 모형입니다. 원자료와 다르게 쓴 곳은 각 쪽 바닥글에 밝혔습니다.

## 빌드

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

자료: 안상선, 「인공지능 자연어 처리」 1~8회차 강의 스토리보드·원고(2025, v1.0). 검토 기록: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

글 · 안상선 (www.ahnboat.xyz) · (주)M-Robo 대표 — 캐릭터 이름·설정·그림의 저작권은 안상선(개인)에게 있습니다.

---

<a id="en"></a>

# Artificial Intelligence and Natural Language Data Analysis — Lab Commentary

![Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot surrounding word cards in a white-background lab, the series cover](assets/og_series.jpg)

> How do we make a machine not just "hear" human language but "understand" it, and in what order should we do that?

This series reworks the lecture "Artificial Intelligence Natural Language Processing — Artificial Intelligence and Natural Language Data Analysis" (sessions 1–8) into **lab explainer pages for non-specialist readers**. The 24 learning topics in the textbook (three per session) each get **one page**, with three sections per page, covering nearly all the textbook content. Sessions 5 (midterm) and 10 (final) include summaries and quizzes. The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot host the explanations; in the showdowns, interns Sia and Moa act as referees.

- **Open it:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html
- Page number "n-k" = the k-th learning topic of session n. Original sessions 5–8 are sessions 6–9 of this series.

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps that edition.
- Append `?lang=en`, for example, to the address to open it in that language directly.
- Translated files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (24 pages + 2 summary pages + contents)

| Page | Learning topic | Sections ①②③ | Extras |
|---|---|---|---|
| [1-1](01-1_ai_models.en.html) | AI Models and Natural Language Analysis | Judgment and recognition · rules and learning · deep learning and natural language | Dashboard · showdown |
| [1-2](01-2_nl_data_features.en.html) | Characteristics of natural language data | Structured vs. unstructured · natural language data · diversity and change |  |
| [1-3](01-3_business_cases.en.html) | Business use cases | News and public opinion · sentiment analysis · ChatGPT and work |  |
| [2-1](02-1_analysis_process.en.html) | Analysis process | Collection · verification · verification and preprocessing | Showdown |
| [2-2](02-2_tools_environment.en.html) | Development environment and tools | Python libraries · R and packages · IDEs and visualization |  |
| [2-3](02-3_models_methods.en.html) | Analysis models and methods | History of NLP · language models · statistics vs. deep learning | Dashboard |
| [3-1](03-1_morpheme_overview.en.html) | Morpheme analysis overview | What is NLP · tokenization · stopwords and base forms |  |
| [3-2](03-2_english_nltk.en.html) | English data analysis | Introduction to NLTK · English preprocessing practice · parts of speech and frequency |  |
| [3-3](03-3_korean_konlpy.en.html) | Korean Data Analysis | Features of Korean · choosing an analyzer · corpora and dictionaries | Dashboard · showdown |
| [4-1](04-1_embedding_overview.en.html) | Word embedding overview | One-hot and vectors · sparse vs. dense · four steps and considerations |  |
| [4-2](04-2_tf_idf.en.html) | Frequency analysis and TF-IDF | Frequency analysis · TF-IDF · weight tuning and limits | Dashboard · showdown |
| [4-3](04-3_topic_lda.en.html) | Topic-Based Embedding | Evolution of embeddings · topic models · interpreting results |  |
| [5](05_midterm_review.en.html) | **Mid-term summary and quiz** · Course questions · 4 applied calculation problems | — | — |
| [6-1](06-1_word2vec_overview.en.html) | Word2Vec overview | Distributional hypothesis · learning principle · vector arithmetic |  |
| [6-2](06-2_vector_visualization.en.html) | Visualizing word vectors | Embedding space · PCA · t-SNE and bias |  |
| [6-3](06-3_similarity.en.html) | Measuring word similarity | Where similarity is needed · similarity · comparison and limits | Dashboard · showdown |
| [7-1](07-1_nlp_ai_models.en.html) | Classification, regression, and evaluation | Classification vs. regression · vectorization and models · classification and evaluation | Dashboard |
| [7-2](07-2_rnn_lstm.en.html) | RNN and LSTM | Neural network basics · RNN and vanishing gradients · RNN and LSTM | Showdown |
| [7-3](07-3_seq2seq.en.html) | Seq2Seq and text generation | Seq2Seq structure · Seq2Seq · training and evaluation |  |
| [8-1](08-1_seq2seq_limits.en.html) | Limits of Seq2Seq and improvements | Evolution of models · limits and improvements · matching remedies |  |
| [8-2](08-2_attention.en.html) | Attention mechanism | Q, K, V · attention · evaluation and interpretation | Dashboard |
| [8-3](08-3_transformer.en.html) | Transformer | Transformer structure · Transformer · positional encoding | Showdown |
| [9-1](09-1_modern_lm_overview.en.html) | Overview of modern language models | Growth of language models · GPT and BERT · other models and uses |  |
| [9-2](09-2_transfer_prompt.en.html) | Transfer learning and prompting | Transfer learning · Hugging Face · transfer learning and prompting | Dashboard · showdown |
| [9-3](09-3_llm_rag.en.html) | LLM and RAG | LLMs and services · domain specialization · LLMs and RAG |  |
| [10](10_final_review.en.html) | **Final summary and quiz** · Course questions · 4 applied calculation problems | — | — |

## Front screen — Malgwi Village (pixel cover)

The front screen of every page is a 16-bit RPG pixel-art cover. The whole series is one RPG village, "Malgwi Village." One lecture session of the original course is one district, and one study page is one building. The table of contents is the village entrance, Session 5 is the central square, and Session 10 is the hilltop lookout. Cover prompt: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## What each page contains

- A 3-line summary for first-time readers, and an explanation of English abbreviations
- Three sections: one takeaway → why this method is used / formulas the assistant asks about (collapsed) → in everyday terms → step-by-step dialogue → experiment → solution and limits → check quiz (including AI-judged items)
- Each session has one dashboard and one showdown match (on that page), plus a knowledge index and an ontology & bibliography package (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS).
- All experimental data are explanatory models with fixed seeds. Where they differ from the original data, this is noted in the footer of each page.

## Build

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Source: Ahn Sangsun, "Artificial Intelligence Natural Language Processing," storyboards and scripts for lectures 1–8 (2025, v1.0). Review record: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc. — Copyright in the character names, settings, and illustrations belongs to Ahn Sangsun (individually).

---

<a id="zh"></a>

# 人工智能与自然语言数据分析——实验室讲解

![博士、助手（Haru）、果蝇研究员、算盘宝在白色背景实验室里围着单词卡的系列封面](assets/og_series.jpg)

> 机器不只是“听见”人的话，而是要“听懂”它，需要先做什么、按什么顺序来做？

本系列是把课程《人工智能自然语言处理 — 人工智能与自然语言数据分析》第1–8讲改写成**面向非专业读者的实验室解说页面**。教案的24个学习内容（每讲3个）各做成**一页**，每页用三个部分展开，几乎涵盖教案全部内容，并在第5讲（期中）与第10讲（期末）加入总结和测验。由博士、助手（Haru）、果蝇研究员和算盘宝主持，对决环节由实习生西娅、茉雅担任裁判。

- **直接查看：** https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html
- 页码「n-k」= 第n讲的第k个学习内容。原课程第5–8讲即本系列的第6–9讲。

## 语言

本系列提供韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## 结构（24页 + 总结2页 + 目录）

| 页 | 学习内容 | 部分 ①②③ | 其他内容 |
|---|---|---|---|
| [1-1](01-1_ai_models.zh.html) | AI 模型与自然语言分析 | 判断与识别 · 规则与学习 · 深度学习与自然语言 | 仪表盘 · 对决 |
| [1-2](01-2_nl_data_features.zh.html) | 自然语言数据的特点 | 结构化与非结构化 · 自然语言数据 · 多样性与变化 |  |
| [1-3](01-3_business_cases.zh.html) | 商业应用案例 | 新闻与舆情 · 情感分析 · ChatGPT 与工作 |  |
| [2-1](02-1_analysis_process.zh.html) | 分析流程 | 收集 · 验证 · 验证·预处理 | 对决 |
| [2-2](02-2_tools_environment.zh.html) | 开发环境与工具 | Python 库 · R 与包 · IDE 与可视化 |  |
| [2-3](02-3_models_methods.zh.html) | 分析模型与方法论 | NLP 的发展 · 语言模型 · 统计与深度学习 | 仪表盘 |
| [3-1](03-1_morpheme_overview.zh.html) | 词素分析概述 | 什么是自然语言处理 · 分词 · 停用词与词形还原 |  |
| [3-2](03-2_english_nltk.zh.html) | 英文数据分析 | NLTK 简介 · 英文预处理实践 · 词性与词频 |  |
| [3-3](03-3_korean_konlpy.zh.html) | 韩文数据分析 | 韩文的特殊性 · 选择分析器 · 语料库与词典 | 仪表盘 · 对决 |
| [4-1](04-1_embedding_overview.zh.html) | 词嵌入概述 | One-hot 与向量 · 稀疏与稠密 · 四步与注意事项 |  |
| [4-2](04-2_tf_idf.zh.html) | 词频分析与 TF-IDF | 词频分析 · TF-IDF · 权重调整与局限 | 仪表盘 · 对决 |
| [4-3](04-3_topic_lda.zh.html) | 基于主题的嵌入 | 嵌入的发展 · 主题模型 · 结果解读 |  |
| [5](05_midterm_review.zh.html) | **期中总结与测验** · 教案题目 · 业务计算 4 题 | — | — |
| [6-1](06-1_word2vec_overview.zh.html) | Word2Vec 概述 | 分布假设 · 学习原理 · 向量运算 |  |
| [6-2](06-2_vector_visualization.zh.html) | 词向量的可视化 | 嵌入空间 · PCA · t-SNE 与偏置 |  |
| [6-3](06-3_similarity.zh.html) | 词语相似度的测量 | 需要相似度的场合 · 相似度 · 其他方法与局限 | 仪表盘 · 对决 |
| [7-1](07-1_nlp_ai_models.zh.html) | 分类·回归与评估 | 分类与回归 · 向量化与模型 · 分类与评估 | 仪表盘 |
| [7-2](07-2_rnn_lstm.zh.html) | RNN 与 LSTM | 神经网络基础 · RNN 与梯度消失 · RNN 与 LSTM | 对决 |
| [7-3](07-3_seq2seq.zh.html) | Seq2Seq 与文本生成 | Seq2Seq 结构 · Seq2Seq · 训练与评估 |  |
| [8-1](08-1_seq2seq_limits.zh.html) | Seq2Seq 的局限与改进 | 模型的演进 · 局限与改进 · 改进措施配对 |  |
| [8-2](08-2_attention.zh.html) | 注意力机制 | Q·K·V · 注意力 · 评估与解释 | 仪表盘 |
| [8-3](08-3_transformer.zh.html) | Transformer | Transformer 结构 · Transformer · 位置编码 | 对决 |
| [9-1](09-1_modern_lm_overview.zh.html) | 最新语言模型概览 | 语言模型的发展 · GPT 与 BERT · 其他模型与用途 |  |
| [9-2](09-2_transfer_prompt.zh.html) | 迁移学习与提示词 | 迁移学习 · Hugging Face · 迁移学习·提示 | 仪表盘 · 对决 |
| [9-3](09-3_llm_rag.zh.html) | LLM 与 RAG | LLM 与服务 · 领域专用 · LLM 与 RAG |  |
| [10](10_final_review.zh.html) | **期末总结与测验** · 教案题目 · 业务计算 4 题 | — | — |

## 首页 — 话语村（像素封面）

每一页的首页都是 16 位 RPG 像素风封面。整个系列是同一个 RPG 村庄「话语村」，原课程的每一讲是一个街区，每一节学习内容是一座建筑。目录是村口，第 5 讲是中央广场，第 10 讲是山坡上的瞭望台。封面提示词：[docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## 每页包含的内容

- 给初次到访者的 3 句话摘要，英文缩写解释
- 三个部分：应带走的一点 → 为什么用这种方法 / 助手代为提问的公式（可折叠） → 用日常来比喻 → 分步对话 → 实验 → 解答与局限 → 确认测验（含 AI 判断题）
- 每讲 1 个仪表板、1 场对决（对应该页），知识索引与本体·文献包（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS）
- 所有实验数据均为固定随机种子的说明用模型。与原始数据不同之处已在各页页脚注明。

## 构建

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

资料：安商善（Ahn Sangsun），《人工智能自然语言处理》第 1–8 讲课程分镜稿与讲稿（2025，v1.0）。审阅记录：[docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

文 · Ahn Sangsun (www.ahnboat.xyz) · M-Robo 公司 CEO — 角色名称、设定与图像的著作权归 Ahn Sangsun（个人）所有。

---

<a id="ja"></a>

# 人工知能と自然言語データ分析 — 研究室解説

![博士、助手（ハル）、ショウジョウバエ研究員、アバボットが白い背景の研究室で単語カードを囲むシリーズ表紙](assets/og_series.jpg)

> 機械が人の言葉を「聞く」だけでなく「理解する」ようにするには、何を、どんな順番で行えばよいのか？

講義「人工知能 自然言語処理 — 人工知能と自然言語データ分析」第1〜8回を、**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。教材の学習内容24項目（回ごとに3つ）を**1ページずつ**、ページごとに3つのパートに展開し、教材の内容をほぼすべて収めました。第5回（中間）・第10回（期末）には要約整理とクイズを入れています。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を務めます。

- **すぐ見る：** https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html
- ページ番号「n-k」= n回目の k番目の学習内容。元の講義の第5〜8回はこのシリーズの第6〜9回です。

## 言語

このシリーズは韓国語の原本と外国語版6言語で読むことができます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選んでください。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（24ページ + 要約2ページ + 目次）

| ページ | 学習内容 | パート ①②③ | さらに充実 |
|---|---|---|---|
| [1-1](01-1_ai_models.ja.html) | AIモデルと自然言語分析 | 判断と認識 · ルールと学習 · 深層学習と自然言語 | ダッシュボード · 対決 |
| [1-2](01-2_nl_data_features.ja.html) | 自然言語データの特徴 | 構造化と非構造化 · 自然言語データ · 多様性と変化 |  |
| [1-3](01-3_business_cases.ja.html) | ビジネス活用事例 | ニュースと世論 · 感情分析 · ChatGPTと仕事 |  |
| [2-1](02-1_analysis_process.ja.html) | 分析プロセス | 収集 · 検証 · 検証・前処理 | 対決 |
| [2-2](02-2_tools_environment.ja.html) | 開発環境とツール | Pythonライブラリ · RとパッケージIDEと可視化 |  |
| [2-3](02-3_models_methods.ja.html) | 分析モデルと方法論 | NLPの発展 · 言語モデル · 統計と深層学習 | ダッシュボード |
| [3-1](03-1_morpheme_overview.ja.html) | 形態素分析の概要 | 自然言語処理とは · トークン化 · ストップワードと原形 |  |
| [3-2](03-2_english_nltk.ja.html) | 英語データ分析 | NLTKの紹介 · 英語の前処理実習 · 品詞と頻度 |  |
| [3-3](03-3_korean_konlpy.ja.html) | 韓国語データ分析 | 韓国語の特殊性 · 分析器の選び方 · コーパスと辞書 | ダッシュボード · 対決 |
| [4-1](04-1_embedding_overview.ja.html) | 単語埋め込みの概要 | ワンホットとベクトル · スパースと密 · 4段階と考慮事項 |  |
| [4-2](04-2_tf_idf.ja.html) | 頻度分析とTF-IDF | 頻度分析 · TF-IDF · 重み調整と限界 | ダッシュボード · 対決 |
| [4-3](04-3_topic_lda.ja.html) | トピックベースの埋め込み | 埋め込みの発展 · トピックモデル · 結果の解釈 |  |
| [5](05_midterm_review.ja.html) | **中間まとめとクイズ** · 教材問題 · 業務計算4問 | — | — |
| [6-1](06-1_word2vec_overview.ja.html) | Word2Vec 概要 | 分布仮説・学習原理・ベクトル演算 |  |
| [6-2](06-2_vector_visualization.ja.html) | 単語ベクトルの可視化 | 埋め込み空間・PCA・t-SNEとバイアス |  |
| [6-3](06-3_similarity.ja.html) | 単語の類似度測定 | 類似度が必要な場面・類似度・他の手法と限界 | ダッシュボード · 対決 |
| [7-1](07-1_nlp_ai_models.ja.html) | 分類・回帰と評価 | 分類対回帰・ベクトル化とモデル・分類と評価 | ダッシュボード |
| [7-2](07-2_rnn_lstm.ja.html) | RNNとLSTM | ニューラルネットワーク基礎・RNNと勾配消失・RNNとLSTM | 対決 |
| [7-3](07-3_seq2seq.ja.html) | Seq2Seqとテキスト生成 | Seq2Seq構造・Seq2Seq・学習と評価 |  |
| [8-1](08-1_seq2seq_limits.ja.html) | Seq2Seq の限界と改善 | モデルの進化・限界と改善・改善策の組み合わせ |  |
| [8-2](08-2_attention.ja.html) | アテンション機構 | Q・K・V・アテンション・評価と解釈 | ダッシュボード |
| [8-3](08-3_transformer.ja.html) | Transformer | Transformer構造・Transformer・ポジショナルエンコーディング | 対決 |
| [9-1](09-1_modern_lm_overview.ja.html) | 最新言語モデルの概要 | 言語モデルの成長・GPTとBERT・その他のモデルと用途 |  |
| [9-2](09-2_transfer_prompt.ja.html) | 転移学習とプロンプト | 転移学習・Hugging Face・転移学習とプロンプト | ダッシュボード · 対決 |
| [9-3](09-3_llm_rag.ja.html) | LLMとRAG | LLMとサービス・ドメイン特化・LLMとRAG |  |
| [10](10_final_review.ja.html) | **期末まとめとクイズ** · 教材問題 · 業務計算4問 | — | — |

## 最初の画面 — 言葉の村（ピクセル表紙）

どのページの最初の画面も16ビットRPGのピクセルアート表紙です。シリーズ全体が一つのRPGの村「言葉の村」で、元の講義の1回が1つのエリア、学習内容の1ページが1軒の建物です。目次は村の入口、5回目は中央広場、10回目は丘の上の展望台です。表紙のプロンプト：[docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## 各ページに含まれるもの

- 初めての方への3行要約、英語略語の説明
- セクション3つ：持ち帰る一つのこと → なぜこの方法を使うのか / 助手が代わりに尋ねる数式（折りたたみ） → 日常でいえば → 段階的な対話 → 実験 → 解説・限界 → 確認クイズ（AI判断問題を含む）
- 各回にダッシュボード1つ・対決1戦（該当ページ）、知識索引とオントロジー・書誌パッケージ（JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS）
- すべての実験データは乱数シードを固定した説明用モデルです。原データと異なる扱いをした箇所は各ページのフッターに明記しています。

## ビルド

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

出典：安相善（アン・サンソン）「人工知能の自然言語処理」第1〜8回講義ストーリーボード・原稿（2025、v1.0）。レビュー記録：[docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

文・安相善（www.ahnboat.xyz）・株式会社M-Robo 代表 — キャラクター名・設定・絵の著作権は安相善（個人）に帰属します。

---

<a id="uz"></a>

# Sun'iy intellekt va tabiiy til maʼlumotlarini tahlil qilish — tadqiqot markazi izohi

![Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot oq fonli laboratoriyada soʻz kartochkalarini oʻrab turgan seriya muqovasi](assets/og_series.jpg)

> Mashina insон gapini «eshitib» qolmay, uni «tushunishi» uchun nimani va qanday tartibda qilish kerak?

Ushbu seriya «Sun'iy intellekt tabiiy tilni qayta ishlash — Sun'iy intellekt va tabiiy til maʼlumotlarini tahlil qilish» dars materialining 1–8-darslari asosida **nospetsialist oʻquvchilar uchun tadqiqot markazi izohi** koʻrinishida qayta yaratilgan. Dars materialidagi 24 ta oʻquv mazmuni (har darsda 3 tadan) **har bir betga bittadan**, har bet 3 ta qismga ajratilgan holda, dars mazmunining deyarli hammasi qamrab olingan; 5-dars (oraliq) va 10-dars (yakuniy) da xulosa va test berilgan. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot rahbarlik qiladi, bellashuvda stajyor Sia va Moa hakam boʻladi.

- **To'g'ridan-to'g'ri ochish:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html
- Bet raqami «n-k» = n-darsning k-chi oʻquv mazmuni. Asl kursning 5–8-darslari bu seriyada 6–9-darslar.

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tilidagi tarjimada koʻriladi.

- Tanlash usuli: sahifaning yuqorisidagi 🌐 til tanlash ro'yxati yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik almashish: koreys tilidagi sahifaga birinchi marta kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, shu tilda darhol ochiladi.
- Tilning fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To'g'ridan-to'g'ri ochish |
|---|---|---|
| 한국어 | `index.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma (24 bet + 2 bet xulosa + mundarija)

| Bet | Oʻquv mazmuni | Qismlar ①②③ | Qo'shimcha |
|---|---|---|---|
| [1-1](01-1_ai_models.uz.html) | AI modellari va tabiiy til tahlili | Qaror va tanib olish · Qoida va oʻrganish · Deep learning va tabiiy til | Boshqaruv paneli · bellashuv |
| [1-2](01-2_nl_data_features.uz.html) | Tabiiy til maʼlumotining xususiyatlari | Strukturalangan va strukturalanmagan · Tabiiy til maʼlumoti · Xilma-xillik va oʻzgarish |  |
| [1-3](01-3_business_cases.uz.html) | Biznesda qoʻllash misollari | Yangiliklar va jamoatchilik fikri · Sentiment tahlili · ChatGPT va ish |  |
| [2-1](02-1_analysis_process.uz.html) | Tahlil jarayoni | Yigʻish · tekshirish · tekshirish va qayta ishlash | Bellashuv |
| [2-2](02-2_tools_environment.uz.html) | Ishlab chiqish muhiti va vositalar | Python kutubxonalari · R va paketlar · IDE va vizualizatsiya |  |
| [2-3](02-3_models_methods.uz.html) | Tahlil modellari va metodologiya | NLPning rivojlanishi · Til modellari · Statistika va deep learning | Boshqaruv paneli |
| [3-1](03-1_morpheme_overview.uz.html) | Morfema tahlili: umumiy koʻrinish | Tabiiy tilni qayta ishlash nima · Tokenizatsiya · Toʻxtash soʻzlari va asliga qaytarish |  |
| [3-2](03-2_english_nltk.uz.html) | Ingliz tili ma’lumotlarini tahlil qilish | NLTKga kirish · Ingliz tili qayta ishlash amaliyoti · Soʻz turkumi va chastota |  |
| [3-3](03-3_korean_konlpy.uz.html) | Koreys tili maʼlumotlarini tahlil qilish | Koreys tilining oʻziga xosligi · Tahlilchini tanlash · Korpus va lugʻat | Boshqaruv paneli · bellashuv |
| [4-1](04-1_embedding_overview.uz.html) | So'z embeddingi: umumiy koʻrinish | One-hot va vektor · Siyrak va zich · 4 bosqich va e'tibor |  |
| [4-2](04-2_tf_idf.uz.html) | Chastota tahlili va TF-IDF | Chastota tahlili · TF-IDF · Ogʻirlikni sozlash va cheklovlar | Boshqaruv paneli · bellashuv |
| [4-3](04-3_topic_lda.uz.html) | Mavzuga asoslangan embedding | Embeddingning rivojlanishi · Mavzu modeli · Natijani talqin qilish |  |
| [5](05_midterm_review.uz.html) | **Oraliq xulosa va test** · Dars savollari · Amaliy hisob-kitoblar, 4 ta masala | — | — |
| [6-1](06-1_word2vec_overview.uz.html) | Word2Vec haqida umumiy ma'lumot | Taqsimot gipotezasi · Oʻrganish printsipi · Vektor amallari |  |
| [6-2](06-2_vector_visualization.uz.html) | Soʻz vektorlarini vizualizatsiya qilish | Embedding fazosi · PCA · t-SNE va siljish (bias) |  |
| [6-3](06-3_similarity.uz.html) | Soʻzlar oʻxshashligini oʻlchash | O'xshashlik kerak bo'lgan joylar · O'xshashlik · Boshqa usullar va cheklovlar | Boshqaruv paneli · bellashuv |
| [7-1](07-1_nlp_ai_models.uz.html) | Tasniflash/regressiya va baholash | Tasniflash va regressiya · Vektorlash va model · Tasniflash va baholash | Boshqaruv paneli |
| [7-2](07-2_rnn_lstm.uz.html) | RNN va LSTM | Neyron tarmoq asoslari · RNN va gradiyent yoʻqolishi · RNN va LSTM | Bellashuv |
| [7-3](07-3_seq2seq.uz.html) | Seq2Seq va matn generatsiyasi | Seq2Seq tuzilishi · Seq2Seq · Oʻqitish va baholash |  |
| [8-1](08-1_seq2seq_limits.uz.html) | Seq2Seq cheklovlari va yaxshilash | Modellarning rivoji · Cheklovlar va yaxshilash · Yechimlarni juftlash |  |
| [8-2](08-2_attention.uz.html) | Attention mexanizmi | Q·K·V · Attention · Baholash va izohlash | Boshqaruv paneli |
| [8-3](08-3_transformer.uz.html) | Transformer | Transformer tuzilishi · Transformer · Pozitsion kodlash | Bellashuv |
| [9-1](09-1_modern_lm_overview.uz.html) | Zamonaviy til modellari haqida umumiy ma'lumot | Til modellarining rivoji · GPT va BERT · Boshqa modellar va qoʻllanilishi |  |
| [9-2](09-2_transfer_prompt.uz.html) | Uzatish o'rganish va prompt | Transfer learning · Hugging Face · Transfer learning va prompt | Boshqaruv paneli · bellashuv |
| [9-3](09-3_llm_rag.uz.html) | LLM va RAG | LLM va xizmatlar · Sohaga moslashtirish · LLM va RAG |  |
| [10](10_final_review.uz.html) | **Yakuniy xulosa va test** · Dars savollari · Amaliy hisob-kitoblar, 4 ta masala | — | — |

## Bosh sahifa — Soʻz qishlogʻi (piksel muqova)

Har bir sahifaning bosh qismi 16-bitli RPG piksel-art muqovasidan iborat. Butun seriya bitta RPG qishloq — «Soʻz qishlogʻi»dir: asl kursning har bir mashgʻuloti bitta hudud, har bir oʻquv sahifasi esa bitta bino. Mundarija qishloq kirish joyi, 5-mashgʻulot markaziy maydon, 10-mashgʻulot tepalikdagi kuzatuv minorasi. Muqova uchun prompt: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Har bir sahifada nimalar bor

- Birinchi marta kelganlar uchun 3 qatorli xulosa, ingliz qisqartmalari izohi
- Qism uchta: Olib ketadigan bitta narsa → Nega aynan shu usul ishlatiladi / Yordamchi o'rniga so'raydigan formula (yig'iladi) → Kundalik hayotda → Bosqichma-bosqich suhbat → Tajriba → Yechim va cheklovlar → Tekshiruv testi (AI baholaydigan savollar bilan)
- Har bir mashgʻulot uchun bitta dashbord va bitta bellashuv (tegishli sahifada), bilimlar indeksi hamda ontologiya va bibliografiya toʻplami (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS)
- Barcha tajriba ma'lumotlari tasodifiy urugʻi qat'iy belgilangan tushuntirish modellaridir. Asl ma'lumotlardan farq qilgan joylar har bir sahifa pastki qismida ko'rsatilgan.

## Yig'ish

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Manba: Ahn Sangsun, «Sun'iy intellekt va tabiiy tilni qayta ishlash», 1–8-mashgʻulotlar storyboard va matnlari (2025, v1.0). Tekshiruv yozuvi: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Matn · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari — qahramon nomlari, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli.

---

<a id="ru"></a>

# Искусственный интеллект и анализ данных на естественном языке — лабораторное пояснение

![Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот в лаборатории на белом фоне вокруг карточек со словами — обложка серии](assets/og_series.jpg)

> Как научить машину не просто «слышать» человеческую речь, а «понимать» её — и в какой последовательности это делать?

Серия страниц-пояснений для непрофессионалов, переработанная из курса «Обработка естественного языка с помощью ИИ — Искусственный интеллект и анализ данных на естественном языке», уроки 1–8. 24 учебных содержания из конспекта (по три на урок) разложены **по одной странице на каждое**, а на каждой странице три раздела — почти всё содержание конспекта сохранено. На уроках 5 (промежуточный) и 10 (итоговый) добавлены резюме и тест. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в поединках судьями выступают стажёры Сия и Моа.

- **Открыть:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html
- Номер страницы «n-k» = n-й урок, k-е учебное содержание. Занятия 5–8 исходного курса — это уроки 6–9 серии.

## Язык

Серию можно читать на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли переводную ссылку, она откроется как есть.
- Можно добавить `?lang=en` к адресу, чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Структура (24 страницы + 2 страницы итогов + оглавление)

| Страница | Учебное содержание | Разделы ①②③ | Дополнительно |
|---|---|---|---|
| [1-1](01-1_ai_models.ru.html) | Модели ИИ и анализ естественного языка | Суждение и распознавание · правила и обучение · глубокое обучение и язык | Панель · поединки |
| [1-2](01-2_nl_data_features.ru.html) | Особенности данных на естественном языке | Структурированные и неструктурированные данные · данные естественного языка · разнообразие и изменчивость |  |
| [1-3](01-3_business_cases.ru.html) | Бизнес-примеры | Новости и общественное мнение · анализ тональности · ChatGPT и работа |  |
| [2-1](02-1_analysis_process.ru.html) | Процесс анализа | Сбор · проверка · предобработка | Поединок |
| [2-2](02-2_tools_environment.ru.html) | Среда разработки и инструменты | Библиотеки Python · R и пакеты · IDE и визуализация |  |
| [2-3](02-3_models_methods.ru.html) | Модели и методы анализа | Развитие NLP · языковые модели · статистика и глубокое обучение | Панель |
| [3-1](03-1_morpheme_overview.ru.html) | Обзор морфемного анализа | Что такое обработка естественного языка · токенизация · стоп-слова и начальная форма |  |
| [3-2](03-2_english_nltk.ru.html) | Анализ английских данных | Введение в NLTK · практика предобработки английского · части речи и частотность |  |
| [3-3](03-3_korean_konlpy.ru.html) | Анализ корейских данных | Особенности корейского · выбор анализатора · корпуса и словари | Панель · поединки |
| [4-1](04-1_embedding_overview.ru.html) | Обзор векторных представлений слов | One-hot и векторы · разреженные и плотные · 4 этапа и соображения |  |
| [4-2](04-2_tf_idf.ru.html) | Анализ частот и TF-IDF | Частотный анализ · TF-IDF · настройка весов и ограничения | Панель · поединки |
| [4-3](04-3_topic_lda.ru.html) | Эмбеддинги на основе тем | Развитие эмбеддингов · тематические модели · интерпретация результатов |  |
| [5](05_midterm_review.ru.html) | **Итоговое резюме и тест** · вопросы к занятию · 4 расчётные задачи | — | — |
| [6-1](06-1_word2vec_overview.ru.html) | Word2Vec: обзор | Гипотеза распределения · принцип обучения · векторные операции |  |
| [6-2](06-2_vector_visualization.ru.html) | Визуализация векторов слов | Пространство эмбеддингов · PCA · t-SNE и смещение |  |
| [6-3](06-3_similarity.ru.html) | Измерение сходства слов | Где нужна мера сходства · сходство · сравнение и ограничения | Панель · поединки |
| [7-1](07-1_nlp_ai_models.ru.html) | Классификация, регрессия и оценка | Классификация против регрессии · векторизация и модель · классификация и оценка | Панель |
| [7-2](07-2_rnn_lstm.ru.html) | RNN и LSTM | Основы нейронных сетей · RNN и затухание градиента · RNN и LSTM | Поединок |
| [7-3](07-3_seq2seq.ru.html) | Seq2Seq и генерация текста | Структура Seq2Seq · Seq2Seq · обучение и оценка |  |
| [8-1](08-1_seq2seq_limits.ru.html) | Ограничения и улучшения Seq2Seq | Эволюция моделей · ограничения и улучшения · подбор пар решений |  |
| [8-2](08-2_attention.ru.html) | Механизм внимания | Q·K·V · внимание · оценка и интерпретация | Панель |
| [8-3](08-3_transformer.ru.html) | Трансформер | Структура трансформера · трансформер · позиционное кодирование | Поединок |
| [9-1](09-1_modern_lm_overview.ru.html) | Обзор современных языковых моделей | Рост языковых моделей · GPT и BERT · другие модели и применение |  |
| [9-2](09-2_transfer_prompt.ru.html) | Перенос обучения и промпты | Трансферное обучение · Hugging Face · трансферное обучение и промпты | Панель · поединки |
| [9-3](09-3_llm_rag.ru.html) | LLM и RAG | LLM и сервисы · предметная специализация · LLM и RAG |  |
| [10](10_final_review.ru.html) | **Итоговое резюме и тест за семестр** · вопросы к занятию · 4 расчётные задачи | — | — |

## Первый экран — Деревня Малгви (пиксельная обложка)

Первый экран каждой страницы — пиксель-арт обложка в стиле 16-битной RPG. Вся серия — это одна RPG-деревня «Деревня Малгви»: одно занятие исходного курса — один район, одна страница учебного материала — одно здание. Оглавление — вход в деревню, 5-е занятие — центральная площадь, 10-е — смотровая на холме. Промпты для обложки: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Что есть на каждой странице

- Для тех, кто впервые: краткое резюме в 3 строки и расшифровка английских аббревиатур
- Три части: одна вещь, которую стоит унести с собой → зачем нужен этот метод / формула, о которой спрашивает ассистент (свёрнута) → аналогия из быта → пошаговый диалог → эксперимент → разбор и ограничения → контрольный вопрос (включая вопросы с оценкой ИИ)
- К каждому занятию — одна панель и один поединок (на соответствующей странице), индекс знаний и пакет онтологии и библиографии (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS)
- Все экспериментальные данные — модели с фиксированным seed, созданные для объяснения. Где данные упрощены относительно оригинала, это указано в нижнем колонтитуле соответствующей страницы.

## Сборка

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Источник: Ahn Sangsun, «Обработка естественного языка с помощью ИИ», сценарии и конспекты занятий 1–8 (2025, v1.0). Журнал проверки: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Текст · Ahn Sangsun (www.ahnboat.xyz) · генеральный директор M-Robo — права на имена персонажей, их настройки и иллюстрации принадлежат Ahn Sangsun (лично).

---

<a id="vi"></a>

# Trí tuệ nhân tạo và phân tích dữ liệu ngôn ngữ tự nhiên — Giải thích phòng nghiên cứu

![Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot quanh các thẻ từ trong phòng thí nghiệm nền trắng — ảnh bìa chuỗi](assets/og_series.jpg)

> Muốn máy tính không chỉ “nghe” mà còn “hiểu” lời người, phải làm gì và theo thứ tự nào?

Đây là chuỗi **trang giải thích phòng nghiên cứu dành cho người không chuyên**, được làm lại từ bài giảng “Xử lý ngôn ngữ tự nhiên trong trí tuệ nhân tạo — Trí tuệ nhân tạo và phân tích dữ liệu ngôn ngữ tự nhiên” chương 1–8. Gồm 24 học liệu từ giáo trình (3 mục mỗi chương), **mỗi mục một trang** và chia thành ba phần để bao quát gần như toàn bộ nội dung; chương 5 (giữa kỳ) và chương 10 (cuối kỳ) có tóm tắt và trắc nghiệm. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; trong phần đối đầu, thực tập sinh Sia và Moa làm trọng tài.

- **Xem ngay:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html
- Số trang “n-k” = mục học thứ k của chương n. Chương 5–8 của bài giảng gốc là chương 6–9 của chuỗi này.

## Ngôn ngữ

Chuỗi này có thể xem bằng bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Chọn ngôn ngữ ở menu trên cùng, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tên tệp của bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (24 trang + 2 trang tóm tắt + mục lục)

| Trang | Mục học | Phần ①②③ | Còn có |
|---|---|---|---|
| [1-1](01-1_ai_models.vi.html) | Phân tích mô hình AI và ngôn ngữ tự nhiên | Phán đoán và nhận diện · Quy tắc và học máy · Học sâu và ngôn ngữ tự nhiên | Bảng điều khiển · Đối đầu |
| [1-2](01-2_nl_data_features.vi.html) | Đặc điểm của dữ liệu ngôn ngữ tự nhiên | Dữ liệu có cấu trúc và phi cấu trúc · Dữ liệu ngôn ngữ tự nhiên · Đa dạng và thay đổi |  |
| [1-3](01-3_business_cases.vi.html) | Các trường hợp ứng dụng trong kinh doanh | Tin tức và dư luận · Phân tích cảm xúc · ChatGPT và công việc |  |
| [2-1](02-1_analysis_process.vi.html) | Quy trình phân tích | Thu thập · kiểm chứng · kiểm chứng và tiền xử lý | Đối đầu |
| [2-2](02-2_tools_environment.vi.html) | Môi trường và công cụ phát triển | Thư viện Python · R và các gói · IDE và trực quan hóa |  |
| [2-3](02-3_models_methods.vi.html) | Mô hình và phương pháp phân tích | Sự phát triển của NLP · Mô hình ngôn ngữ · Thống kê và học sâu | Bảng điều khiển |
| [3-1](03-1_morpheme_overview.vi.html) | Tổng quan phân tích hình thái | Xử lý ngôn ngữ tự nhiên là gì · Tách từ · Từ dừng và dạng gốc |  |
| [3-2](03-2_english_nltk.vi.html) | Phân tích dữ liệu tiếng Anh | Giới thiệu NLTK · Thực hành tiền xử lý tiếng Anh · Từ loại và tần suất |  |
| [3-3](03-3_korean_konlpy.vi.html) | Phân tích dữ liệu tiếng Hàn | Đặc thù của tiếng Hàn · Chọn bộ phân tích · Kho ngữ liệu và từ điển | Bảng điều khiển · Đối đầu |
| [4-1](04-1_embedding_overview.vi.html) | Tổng quan embedding từ | One-hot và vector · Thưa và đặc · 4 bước và điểm cần lưu ý |  |
| [4-2](04-2_tf_idf.vi.html) | Phân tích tần suất và TF-IDF | Phân tích tần suất · TF-IDF · Điều chỉnh trọng số và giới hạn | Bảng điều khiển · Đối đầu |
| [4-3](04-3_topic_lda.vi.html) | Embedding dựa trên chủ đề | Sự phát triển của nhúng · Mô hình chủ đề · Diễn giải kết quả |  |
| [5](05_midterm_review.vi.html) | **Tóm tắt giữa kỳ và câu hỏi ôn tập** · 4 câu tính toán nghiệp vụ theo giáo trình | — | — |
| [6-1](06-1_word2vec_overview.vi.html) | Tổng quan Word2Vec | Giả thuyết phân bố · nguyên lý học · phép toán trên vector |  |
| [6-2](06-2_vector_visualization.vi.html) | Trực quan hóa vector từ | Không gian embedding · PCA · t-SNE và độ lệch |  |
| [6-3](06-3_similarity.vi.html) | Đo độ tương đồng giữa các từ | Nơi cần đến độ tương đồng · độ tương đồng · so sánh và giới hạn | Bảng điều khiển · Đối đầu |
| [7-1](07-1_nlp_ai_models.vi.html) | Phân loại·hồi quy và đánh giá | Phân loại và hồi quy · vector hóa và mô hình · phân loại và đánh giá | Bảng điều khiển |
| [7-2](07-2_rnn_lstm.vi.html) | RNN và LSTM | Nền tảng mạng nơ-ron · RNN và suy biến gradient · RNN và LSTM | Đối đầu |
| [7-3](07-3_seq2seq.vi.html) | Seq2Seq và sinh văn bản | Cấu trúc Seq2Seq · Seq2Seq · học và đánh giá |  |
| [8-1](08-1_seq2seq_limits.vi.html) | Giới hạn và cải tiến của Seq2Seq | Sự tiến hóa của mô hình · giới hạn và cải thiện · ghép cặp giải pháp |  |
| [8-2](08-2_attention.vi.html) | Cơ chế chú ý | Q·K·V · chú ý · đánh giá và diễn giải | Bảng điều khiển |
| [8-3](08-3_transformer.vi.html) | Transformer | Cấu trúc Transformer · Transformer · mã hóa vị trí | Đối đầu |
| [9-1](09-1_modern_lm_overview.vi.html) | Tổng quan mô hình ngôn ngữ mới nhất | Sự phát triển của mô hình ngôn ngữ · GPT và BERT · các mô hình khác và ứng dụng |  |
| [9-2](09-2_transfer_prompt.vi.html) | Học chuyển giao và prompt | Học chuyển giao · Hugging Face · học chuyển giao và prompt | Bảng điều khiển · Đối đầu |
| [9-3](09-3_llm_rag.vi.html) | LLM và RAG | LLM và dịch vụ · chuyên biệt hóa theo lĩnh vực · LLM và RAG |  |
| [10](10_final_review.vi.html) | **Tóm tắt cuối kỳ và câu hỏi ôn tập** · 4 câu tính toán nghiệp vụ theo giáo trình | — | — |

## Màn hình đầu — Làng Malgwi (bìa pixel)

Màn hình đầu của mỗi trang là bìa pixel art RPG 16-bit. Toàn bộ loạt bài là một ngôi làng RPG duy nhất, "Làng Malgwi": mỗi buổi học gốc là một khu, mỗi trang nội dung học là một ngôi nhà. Mục lục là cổng làng, buổi 5 là quảng trường trung tâm, buổi 10 là đài quan sát trên đồi. Prompt tạo bìa: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Những gì có trong mỗi trang

- Tóm tắt 3 dòng cho người mới, giải thích các từ viết tắt tiếng Anh
- Ba phần: một điều cần mang theo → vì sao dùng cách này / công thức trợ lý hỏi thay (thu gọn) → ví von đời thường → hội thoại theo bước → thí nghiệm → lời giải và giới hạn → câu hỏi kiểm tra (có câu hỏi đánh giá bằng AI)
- Mỗi buổi có 1 bảng điều khiển và 1 trận đối đầu (ở trang tương ứng), chỉ mục tri thức và gói bản thể học · thư mục (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS)
- Mọi dữ liệu thí nghiệm là mô hình minh họa với seed cố định. Những chỗ khác với dữ liệu gốc đã được ghi ở chân trang của từng trang.

## Bản dựng

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Nguồn: An Sangsun, "Xử lý ngôn ngữ tự nhiên bằng trí tuệ nhân tạo", kịch bản và bản thảo bài giảng buổi 1~8 (2025, v1.0). Hồ sơ rà soát: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Văn bản · An Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo — Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về An Sangsun (cá nhân).

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Artificial Intelligence and Natural Language Data Analysis — Lab Commentary

![Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot surrounding word cards in a white-background lab, the series cover](assets/og_series.jpg)

> How do we make a machine not just "hear" human language but "understand" it, and in what order should we do that?

This series reworks the lecture "Artificial Intelligence Natural Language Processing — Artificial Intelligence and Natural Language Data Analysis" (sessions 1–8) into **lab explainer pages for non-specialist readers**. The 24 learning topics in the textbook (three per session) each get **one page**, with three sections per page, covering nearly all the textbook content. Sessions 5 (midterm) and 10 (final) include summaries and quizzes. The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot host the explanations; in the showdowns, interns Sia and Moa act as referees.

- **Open it:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html
- Page number "n-k" = the k-th learning topic of session n. Original sessions 5–8 are sessions 6–9 of this series.

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps that edition.
- Append `?lang=en`, for example, to the address to open it in that language directly.
- Translated files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (24 pages + 2 summary pages + contents)

| Page | Learning topic | Sections ①②③ | Extras |
|---|---|---|---|
| [1-1](01-1_ai_models.en.html) | AI Models and Natural Language Analysis | Judgment and recognition · rules and learning · deep learning and natural language | Dashboard · showdown |
| [1-2](01-2_nl_data_features.en.html) | Characteristics of natural language data | Structured vs. unstructured · natural language data · diversity and change |  |
| [1-3](01-3_business_cases.en.html) | Business use cases | News and public opinion · sentiment analysis · ChatGPT and work |  |
| [2-1](02-1_analysis_process.en.html) | Analysis process | Collection · verification · verification and preprocessing | Showdown |
| [2-2](02-2_tools_environment.en.html) | Development environment and tools | Python libraries · R and packages · IDEs and visualization |  |
| [2-3](02-3_models_methods.en.html) | Analysis models and methods | History of NLP · language models · statistics vs. deep learning | Dashboard |
| [3-1](03-1_morpheme_overview.en.html) | Morpheme analysis overview | What is NLP · tokenization · stopwords and base forms |  |
| [3-2](03-2_english_nltk.en.html) | English data analysis | Introduction to NLTK · English preprocessing practice · parts of speech and frequency |  |
| [3-3](03-3_korean_konlpy.en.html) | Korean Data Analysis | Features of Korean · choosing an analyzer · corpora and dictionaries | Dashboard · showdown |
| [4-1](04-1_embedding_overview.en.html) | Word embedding overview | One-hot and vectors · sparse vs. dense · four steps and considerations |  |
| [4-2](04-2_tf_idf.en.html) | Frequency analysis and TF-IDF | Frequency analysis · TF-IDF · weight tuning and limits | Dashboard · showdown |
| [4-3](04-3_topic_lda.en.html) | Topic-Based Embedding | Evolution of embeddings · topic models · interpreting results |  |
| [5](05_midterm_review.en.html) | **Mid-term summary and quiz** · Course questions · 4 applied calculation problems | — | — |
| [6-1](06-1_word2vec_overview.en.html) | Word2Vec overview | Distributional hypothesis · learning principle · vector arithmetic |  |
| [6-2](06-2_vector_visualization.en.html) | Visualizing word vectors | Embedding space · PCA · t-SNE and bias |  |
| [6-3](06-3_similarity.en.html) | Measuring word similarity | Where similarity is needed · similarity · comparison and limits | Dashboard · showdown |
| [7-1](07-1_nlp_ai_models.en.html) | Classification, regression, and evaluation | Classification vs. regression · vectorization and models · classification and evaluation | Dashboard |
| [7-2](07-2_rnn_lstm.en.html) | RNN and LSTM | Neural network basics · RNN and vanishing gradients · RNN and LSTM | Showdown |
| [7-3](07-3_seq2seq.en.html) | Seq2Seq and text generation | Seq2Seq structure · Seq2Seq · training and evaluation |  |
| [8-1](08-1_seq2seq_limits.en.html) | Limits of Seq2Seq and improvements | Evolution of models · limits and improvements · matching remedies |  |
| [8-2](08-2_attention.en.html) | Attention mechanism | Q, K, V · attention · evaluation and interpretation | Dashboard |
| [8-3](08-3_transformer.en.html) | Transformer | Transformer structure · Transformer · positional encoding | Showdown |
| [9-1](09-1_modern_lm_overview.en.html) | Overview of modern language models | Growth of language models · GPT and BERT · other models and uses |  |
| [9-2](09-2_transfer_prompt.en.html) | Transfer learning and prompting | Transfer learning · Hugging Face · transfer learning and prompting | Dashboard · showdown |
| [9-3](09-3_llm_rag.en.html) | LLM and RAG | LLMs and services · domain specialization · LLMs and RAG |  |
| [10](10_final_review.en.html) | **Final summary and quiz** · Course questions · 4 applied calculation problems | — | — |

## Front screen — Malgwi Village (pixel cover)

The front screen of every page is a 16-bit RPG pixel-art cover. The whole series is one RPG village, "Malgwi Village." One lecture session of the original course is one district, and one study page is one building. The table of contents is the village entrance, Session 5 is the central square, and Session 10 is the hilltop lookout. Cover prompt: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## What each page contains

- A 3-line summary for first-time readers, and an explanation of English abbreviations
- Three sections: one takeaway → why this method is used / formulas the assistant asks about (collapsed) → in everyday terms → step-by-step dialogue → experiment → solution and limits → check quiz (including AI-judged items)
- Each session has one dashboard and one showdown match (on that page), plus a knowledge index and an ontology & bibliography package (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS).
- All experimental data are explanatory models with fixed seeds. Where they differ from the original data, this is noted in the footer of each page.

## Build

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Source: Ahn Sangsun, "Artificial Intelligence Natural Language Processing," storyboards and scripts for lectures 1–8 (2025, v1.0). Review record: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc. — Copyright in the character names, settings, and illustrations belongs to Ahn Sangsun (individually).

---

<a id="en"></a>

# Artificial Intelligence and Natural Language Data Analysis — Lab Commentary

![Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot surrounding word cards in a white-background lab, the series cover](assets/og_series.jpg)

> How do we make a machine not just "hear" human language but "understand" it, and in what order should we do that?

This series reworks the lecture "Artificial Intelligence Natural Language Processing — Artificial Intelligence and Natural Language Data Analysis" (sessions 1–8) into **lab explainer pages for non-specialist readers**. The 24 learning topics in the textbook (three per session) each get **one page**, with three sections per page, covering nearly all the textbook content. Sessions 5 (midterm) and 10 (final) include summaries and quizzes. The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot host the explanations; in the showdowns, interns Sia and Moa act as referees.

- **Open it:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html
- Page number "n-k" = the k-th learning topic of session n. Original sessions 5–8 are sessions 6–9 of this series.

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps that edition.
- Append `?lang=en`, for example, to the address to open it in that language directly.
- Translated files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (24 pages + 2 summary pages + contents)

| Page | Learning topic | Sections ①②③ | Extras |
|---|---|---|---|
| [1-1](01-1_ai_models.en.html) | AI Models and Natural Language Analysis | Judgment and recognition · rules and learning · deep learning and natural language | Dashboard · showdown |
| [1-2](01-2_nl_data_features.en.html) | Characteristics of natural language data | Structured vs. unstructured · natural language data · diversity and change |  |
| [1-3](01-3_business_cases.en.html) | Business use cases | News and public opinion · sentiment analysis · ChatGPT and work |  |
| [2-1](02-1_analysis_process.en.html) | Analysis process | Collection · verification · verification and preprocessing | Showdown |
| [2-2](02-2_tools_environment.en.html) | Development environment and tools | Python libraries · R and packages · IDEs and visualization |  |
| [2-3](02-3_models_methods.en.html) | Analysis models and methods | History of NLP · language models · statistics vs. deep learning | Dashboard |
| [3-1](03-1_morpheme_overview.en.html) | Morpheme analysis overview | What is NLP · tokenization · stopwords and base forms |  |
| [3-2](03-2_english_nltk.en.html) | English data analysis | Introduction to NLTK · English preprocessing practice · parts of speech and frequency |  |
| [3-3](03-3_korean_konlpy.en.html) | Korean Data Analysis | Features of Korean · choosing an analyzer · corpora and dictionaries | Dashboard · showdown |
| [4-1](04-1_embedding_overview.en.html) | Word embedding overview | One-hot and vectors · sparse vs. dense · four steps and considerations |  |
| [4-2](04-2_tf_idf.en.html) | Frequency analysis and TF-IDF | Frequency analysis · TF-IDF · weight tuning and limits | Dashboard · showdown |
| [4-3](04-3_topic_lda.en.html) | Topic-Based Embedding | Evolution of embeddings · topic models · interpreting results |  |
| [5](05_midterm_review.en.html) | **Mid-term summary and quiz** · Course questions · 4 applied calculation problems | — | — |
| [6-1](06-1_word2vec_overview.en.html) | Word2Vec overview | Distributional hypothesis · learning principle · vector arithmetic |  |
| [6-2](06-2_vector_visualization.en.html) | Visualizing word vectors | Embedding space · PCA · t-SNE and bias |  |
| [6-3](06-3_similarity.en.html) | Measuring word similarity | Where similarity is needed · similarity · comparison and limits | Dashboard · showdown |
| [7-1](07-1_nlp_ai_models.en.html) | Classification, regression, and evaluation | Classification vs. regression · vectorization and models · classification and evaluation | Dashboard |
| [7-2](07-2_rnn_lstm.en.html) | RNN and LSTM | Neural network basics · RNN and vanishing gradients · RNN and LSTM | Showdown |
| [7-3](07-3_seq2seq.en.html) | Seq2Seq and text generation | Seq2Seq structure · Seq2Seq · training and evaluation |  |
| [8-1](08-1_seq2seq_limits.en.html) | Limits of Seq2Seq and improvements | Evolution of models · limits and improvements · matching remedies |  |
| [8-2](08-2_attention.en.html) | Attention mechanism | Q, K, V · attention · evaluation and interpretation | Dashboard |
| [8-3](08-3_transformer.en.html) | Transformer | Transformer structure · Transformer · positional encoding | Showdown |
| [9-1](09-1_modern_lm_overview.en.html) | Overview of modern language models | Growth of language models · GPT and BERT · other models and uses |  |
| [9-2](09-2_transfer_prompt.en.html) | Transfer learning and prompting | Transfer learning · Hugging Face · transfer learning and prompting | Dashboard · showdown |
| [9-3](09-3_llm_rag.en.html) | LLM and RAG | LLMs and services · domain specialization · LLMs and RAG |  |
| [10](10_final_review.en.html) | **Final summary and quiz** · Course questions · 4 applied calculation problems | — | — |

## Front screen — Malgwi Village (pixel cover)

The front screen of every page is a 16-bit RPG pixel-art cover. The whole series is one RPG village, "Malgwi Village." One lecture session of the original course is one district, and one study page is one building. The table of contents is the village entrance, Session 5 is the central square, and Session 10 is the hilltop lookout. Cover prompt: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## What each page contains

- A 3-line summary for first-time readers, and an explanation of English abbreviations
- Three sections: one takeaway → why this method is used / formulas the assistant asks about (collapsed) → in everyday terms → step-by-step dialogue → experiment → solution and limits → check quiz (including AI-judged items)
- Each session has one dashboard and one showdown match (on that page), plus a knowledge index and an ontology & bibliography package (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS).
- All experimental data are explanatory models with fixed seeds. Where they differ from the original data, this is noted in the footer of each page.

## Build

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Source: Ahn Sangsun, "Artificial Intelligence Natural Language Processing," storyboards and scripts for lectures 1–8 (2025, v1.0). Review record: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc. — Copyright in the character names, settings, and illustrations belongs to Ahn Sangsun (individually).

---

<a id="zh"></a>

# 人工智能与自然语言数据分析——实验室讲解

![博士、助手（Haru）、果蝇研究员、算盘宝在白色背景实验室里围着单词卡的系列封面](assets/og_series.jpg)

> 机器不只是“听见”人的话，而是要“听懂”它，需要先做什么、按什么顺序来做？

本系列是把课程《人工智能自然语言处理 — 人工智能与自然语言数据分析》第1–8讲改写成**面向非专业读者的实验室解说页面**。教案的24个学习内容（每讲3个）各做成**一页**，每页用三个部分展开，几乎涵盖教案全部内容，并在第5讲（期中）与第10讲（期末）加入总结和测验。由博士、助手（Haru）、果蝇研究员和算盘宝主持，对决环节由实习生西娅、茉雅担任裁判。

- **直接查看：** https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html
- 页码「n-k」= 第n讲的第k个学习内容。原课程第5–8讲即本系列的第6–9讲。

## 语言

本系列提供韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## 结构（24页 + 总结2页 + 目录）

| 页 | 学习内容 | 部分 ①②③ | 其他内容 |
|---|---|---|---|
| [1-1](01-1_ai_models.zh.html) | AI 模型与自然语言分析 | 判断与识别 · 规则与学习 · 深度学习与自然语言 | 仪表盘 · 对决 |
| [1-2](01-2_nl_data_features.zh.html) | 自然语言数据的特点 | 结构化与非结构化 · 自然语言数据 · 多样性与变化 |  |
| [1-3](01-3_business_cases.zh.html) | 商业应用案例 | 新闻与舆情 · 情感分析 · ChatGPT 与工作 |  |
| [2-1](02-1_analysis_process.zh.html) | 分析流程 | 收集 · 验证 · 验证·预处理 | 对决 |
| [2-2](02-2_tools_environment.zh.html) | 开发环境与工具 | Python 库 · R 与包 · IDE 与可视化 |  |
| [2-3](02-3_models_methods.zh.html) | 分析模型与方法论 | NLP 的发展 · 语言模型 · 统计与深度学习 | 仪表盘 |
| [3-1](03-1_morpheme_overview.zh.html) | 词素分析概述 | 什么是自然语言处理 · 分词 · 停用词与词形还原 |  |
| [3-2](03-2_english_nltk.zh.html) | 英文数据分析 | NLTK 简介 · 英文预处理实践 · 词性与词频 |  |
| [3-3](03-3_korean_konlpy.zh.html) | 韩文数据分析 | 韩文的特殊性 · 选择分析器 · 语料库与词典 | 仪表盘 · 对决 |
| [4-1](04-1_embedding_overview.zh.html) | 词嵌入概述 | One-hot 与向量 · 稀疏与稠密 · 四步与注意事项 |  |
| [4-2](04-2_tf_idf.zh.html) | 词频分析与 TF-IDF | 词频分析 · TF-IDF · 权重调整与局限 | 仪表盘 · 对决 |
| [4-3](04-3_topic_lda.zh.html) | 基于主题的嵌入 | 嵌入的发展 · 主题模型 · 结果解读 |  |
| [5](05_midterm_review.zh.html) | **期中总结与测验** · 教案题目 · 业务计算 4 题 | — | — |
| [6-1](06-1_word2vec_overview.zh.html) | Word2Vec 概述 | 分布假设 · 学习原理 · 向量运算 |  |
| [6-2](06-2_vector_visualization.zh.html) | 词向量的可视化 | 嵌入空间 · PCA · t-SNE 与偏置 |  |
| [6-3](06-3_similarity.zh.html) | 词语相似度的测量 | 需要相似度的场合 · 相似度 · 其他方法与局限 | 仪表盘 · 对决 |
| [7-1](07-1_nlp_ai_models.zh.html) | 分类·回归与评估 | 分类与回归 · 向量化与模型 · 分类与评估 | 仪表盘 |
| [7-2](07-2_rnn_lstm.zh.html) | RNN 与 LSTM | 神经网络基础 · RNN 与梯度消失 · RNN 与 LSTM | 对决 |
| [7-3](07-3_seq2seq.zh.html) | Seq2Seq 与文本生成 | Seq2Seq 结构 · Seq2Seq · 训练与评估 |  |
| [8-1](08-1_seq2seq_limits.zh.html) | Seq2Seq 的局限与改进 | 模型的演进 · 局限与改进 · 改进措施配对 |  |
| [8-2](08-2_attention.zh.html) | 注意力机制 | Q·K·V · 注意力 · 评估与解释 | 仪表盘 |
| [8-3](08-3_transformer.zh.html) | Transformer | Transformer 结构 · Transformer · 位置编码 | 对决 |
| [9-1](09-1_modern_lm_overview.zh.html) | 最新语言模型概览 | 语言模型的发展 · GPT 与 BERT · 其他模型与用途 |  |
| [9-2](09-2_transfer_prompt.zh.html) | 迁移学习与提示词 | 迁移学习 · Hugging Face · 迁移学习·提示 | 仪表盘 · 对决 |
| [9-3](09-3_llm_rag.zh.html) | LLM 与 RAG | LLM 与服务 · 领域专用 · LLM 与 RAG |  |
| [10](10_final_review.zh.html) | **期末总结与测验** · 教案题目 · 业务计算 4 题 | — | — |

## 首页 — 话语村（像素封面）

每一页的首页都是 16 位 RPG 像素风封面。整个系列是同一个 RPG 村庄「话语村」，原课程的每一讲是一个街区，每一节学习内容是一座建筑。目录是村口，第 5 讲是中央广场，第 10 讲是山坡上的瞭望台。封面提示词：[docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## 每页包含的内容

- 给初次到访者的 3 句话摘要，英文缩写解释
- 三个部分：应带走的一点 → 为什么用这种方法 / 助手代为提问的公式（可折叠） → 用日常来比喻 → 分步对话 → 实验 → 解答与局限 → 确认测验（含 AI 判断题）
- 每讲 1 个仪表板、1 场对决（对应该页），知识索引与本体·文献包（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS）
- 所有实验数据均为固定随机种子的说明用模型。与原始数据不同之处已在各页页脚注明。

## 构建

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

资料：安商善（Ahn Sangsun），《人工智能自然语言处理》第 1–8 讲课程分镜稿与讲稿（2025，v1.0）。审阅记录：[docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

文 · Ahn Sangsun (www.ahnboat.xyz) · M-Robo 公司 CEO — 角色名称、设定与图像的著作权归 Ahn Sangsun（个人）所有。

---

<a id="ja"></a>

# 人工知能と自然言語データ分析 — 研究室解説

![博士、助手（ハル）、ショウジョウバエ研究員、アバボットが白い背景の研究室で単語カードを囲むシリーズ表紙](assets/og_series.jpg)

> 機械が人の言葉を「聞く」だけでなく「理解する」ようにするには、何を、どんな順番で行えばよいのか？

講義「人工知能 自然言語処理 — 人工知能と自然言語データ分析」第1〜8回を、**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。教材の学習内容24項目（回ごとに3つ）を**1ページずつ**、ページごとに3つのパートに展開し、教材の内容をほぼすべて収めました。第5回（中間）・第10回（期末）には要約整理とクイズを入れています。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を務めます。

- **すぐ見る：** https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html
- ページ番号「n-k」= n回目の k番目の学習内容。元の講義の第5〜8回はこのシリーズの第6〜9回です。

## 言語

このシリーズは韓国語の原本と外国語版6言語で読むことができます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選んでください。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（24ページ + 要約2ページ + 目次）

| ページ | 学習内容 | パート ①②③ | さらに充実 |
|---|---|---|---|
| [1-1](01-1_ai_models.ja.html) | AIモデルと自然言語分析 | 判断と認識 · ルールと学習 · 深層学習と自然言語 | ダッシュボード · 対決 |
| [1-2](01-2_nl_data_features.ja.html) | 自然言語データの特徴 | 構造化と非構造化 · 自然言語データ · 多様性と変化 |  |
| [1-3](01-3_business_cases.ja.html) | ビジネス活用事例 | ニュースと世論 · 感情分析 · ChatGPTと仕事 |  |
| [2-1](02-1_analysis_process.ja.html) | 分析プロセス | 収集 · 検証 · 検証・前処理 | 対決 |
| [2-2](02-2_tools_environment.ja.html) | 開発環境とツール | Pythonライブラリ · RとパッケージIDEと可視化 |  |
| [2-3](02-3_models_methods.ja.html) | 分析モデルと方法論 | NLPの発展 · 言語モデル · 統計と深層学習 | ダッシュボード |
| [3-1](03-1_morpheme_overview.ja.html) | 形態素分析の概要 | 自然言語処理とは · トークン化 · ストップワードと原形 |  |
| [3-2](03-2_english_nltk.ja.html) | 英語データ分析 | NLTKの紹介 · 英語の前処理実習 · 品詞と頻度 |  |
| [3-3](03-3_korean_konlpy.ja.html) | 韓国語データ分析 | 韓国語の特殊性 · 分析器の選び方 · コーパスと辞書 | ダッシュボード · 対決 |
| [4-1](04-1_embedding_overview.ja.html) | 単語埋め込みの概要 | ワンホットとベクトル · スパースと密 · 4段階と考慮事項 |  |
| [4-2](04-2_tf_idf.ja.html) | 頻度分析とTF-IDF | 頻度分析 · TF-IDF · 重み調整と限界 | ダッシュボード · 対決 |
| [4-3](04-3_topic_lda.ja.html) | トピックベースの埋め込み | 埋め込みの発展 · トピックモデル · 結果の解釈 |  |
| [5](05_midterm_review.ja.html) | **中間まとめとクイズ** · 教材問題 · 業務計算4問 | — | — |
| [6-1](06-1_word2vec_overview.ja.html) | Word2Vec 概要 | 分布仮説・学習原理・ベクトル演算 |  |
| [6-2](06-2_vector_visualization.ja.html) | 単語ベクトルの可視化 | 埋め込み空間・PCA・t-SNEとバイアス |  |
| [6-3](06-3_similarity.ja.html) | 単語の類似度測定 | 類似度が必要な場面・類似度・他の手法と限界 | ダッシュボード · 対決 |
| [7-1](07-1_nlp_ai_models.ja.html) | 分類・回帰と評価 | 分類対回帰・ベクトル化とモデル・分類と評価 | ダッシュボード |
| [7-2](07-2_rnn_lstm.ja.html) | RNNとLSTM | ニューラルネットワーク基礎・RNNと勾配消失・RNNとLSTM | 対決 |
| [7-3](07-3_seq2seq.ja.html) | Seq2Seqとテキスト生成 | Seq2Seq構造・Seq2Seq・学習と評価 |  |
| [8-1](08-1_seq2seq_limits.ja.html) | Seq2Seq の限界と改善 | モデルの進化・限界と改善・改善策の組み合わせ |  |
| [8-2](08-2_attention.ja.html) | アテンション機構 | Q・K・V・アテンション・評価と解釈 | ダッシュボード |
| [8-3](08-3_transformer.ja.html) | Transformer | Transformer構造・Transformer・ポジショナルエンコーディング | 対決 |
| [9-1](09-1_modern_lm_overview.ja.html) | 最新言語モデルの概要 | 言語モデルの成長・GPTとBERT・その他のモデルと用途 |  |
| [9-2](09-2_transfer_prompt.ja.html) | 転移学習とプロンプト | 転移学習・Hugging Face・転移学習とプロンプト | ダッシュボード · 対決 |
| [9-3](09-3_llm_rag.ja.html) | LLMとRAG | LLMとサービス・ドメイン特化・LLMとRAG |  |
| [10](10_final_review.ja.html) | **期末まとめとクイズ** · 教材問題 · 業務計算4問 | — | — |

## 最初の画面 — 言葉の村（ピクセル表紙）

どのページの最初の画面も16ビットRPGのピクセルアート表紙です。シリーズ全体が一つのRPGの村「言葉の村」で、元の講義の1回が1つのエリア、学習内容の1ページが1軒の建物です。目次は村の入口、5回目は中央広場、10回目は丘の上の展望台です。表紙のプロンプト：[docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## 各ページに含まれるもの

- 初めての方への3行要約、英語略語の説明
- セクション3つ：持ち帰る一つのこと → なぜこの方法を使うのか / 助手が代わりに尋ねる数式（折りたたみ） → 日常でいえば → 段階的な対話 → 実験 → 解説・限界 → 確認クイズ（AI判断問題を含む）
- 各回にダッシュボード1つ・対決1戦（該当ページ）、知識索引とオントロジー・書誌パッケージ（JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS）
- すべての実験データは乱数シードを固定した説明用モデルです。原データと異なる扱いをした箇所は各ページのフッターに明記しています。

## ビルド

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

出典：安相善（アン・サンソン）「人工知能の自然言語処理」第1〜8回講義ストーリーボード・原稿（2025、v1.0）。レビュー記録：[docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

文・安相善（www.ahnboat.xyz）・株式会社M-Robo 代表 — キャラクター名・設定・絵の著作権は安相善（個人）に帰属します。

---

<a id="uz"></a>

# Sun'iy intellekt va tabiiy til maʼlumotlarini tahlil qilish — tadqiqot markazi izohi

![Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot oq fonli laboratoriyada soʻz kartochkalarini oʻrab turgan seriya muqovasi](assets/og_series.jpg)

> Mashina insон gapini «eshitib» qolmay, uni «tushunishi» uchun nimani va qanday tartibda qilish kerak?

Ushbu seriya «Sun'iy intellekt tabiiy tilni qayta ishlash — Sun'iy intellekt va tabiiy til maʼlumotlarini tahlil qilish» dars materialining 1–8-darslari asosida **nospetsialist oʻquvchilar uchun tadqiqot markazi izohi** koʻrinishida qayta yaratilgan. Dars materialidagi 24 ta oʻquv mazmuni (har darsda 3 tadan) **har bir betga bittadan**, har bet 3 ta qismga ajratilgan holda, dars mazmunining deyarli hammasi qamrab olingan; 5-dars (oraliq) va 10-dars (yakuniy) da xulosa va test berilgan. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot rahbarlik qiladi, bellashuvda stajyor Sia va Moa hakam boʻladi.

- **To'g'ridan-to'g'ri ochish:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html
- Bet raqami «n-k» = n-darsning k-chi oʻquv mazmuni. Asl kursning 5–8-darslari bu seriyada 6–9-darslar.

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tilidagi tarjimada koʻriladi.

- Tanlash usuli: sahifaning yuqorisidagi 🌐 til tanlash ro'yxati yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik almashish: koreys tilidagi sahifaga birinchi marta kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, shu tilda darhol ochiladi.
- Tilning fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To'g'ridan-to'g'ri ochish |
|---|---|---|
| 한국어 | `index.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma (24 bet + 2 bet xulosa + mundarija)

| Bet | Oʻquv mazmuni | Qismlar ①②③ | Qo'shimcha |
|---|---|---|---|
| [1-1](01-1_ai_models.uz.html) | AI modellari va tabiiy til tahlili | Qaror va tanib olish · Qoida va oʻrganish · Deep learning va tabiiy til | Boshqaruv paneli · bellashuv |
| [1-2](01-2_nl_data_features.uz.html) | Tabiiy til maʼlumotining xususiyatlari | Strukturalangan va strukturalanmagan · Tabiiy til maʼlumoti · Xilma-xillik va oʻzgarish |  |
| [1-3](01-3_business_cases.uz.html) | Biznesda qoʻllash misollari | Yangiliklar va jamoatchilik fikri · Sentiment tahlili · ChatGPT va ish |  |
| [2-1](02-1_analysis_process.uz.html) | Tahlil jarayoni | Yigʻish · tekshirish · tekshirish va qayta ishlash | Bellashuv |
| [2-2](02-2_tools_environment.uz.html) | Ishlab chiqish muhiti va vositalar | Python kutubxonalari · R va paketlar · IDE va vizualizatsiya |  |
| [2-3](02-3_models_methods.uz.html) | Tahlil modellari va metodologiya | NLPning rivojlanishi · Til modellari · Statistika va deep learning | Boshqaruv paneli |
| [3-1](03-1_morpheme_overview.uz.html) | Morfema tahlili: umumiy koʻrinish | Tabiiy tilni qayta ishlash nima · Tokenizatsiya · Toʻxtash soʻzlari va asliga qaytarish |  |
| [3-2](03-2_english_nltk.uz.html) | Ingliz tili ma’lumotlarini tahlil qilish | NLTKga kirish · Ingliz tili qayta ishlash amaliyoti · Soʻz turkumi va chastota |  |
| [3-3](03-3_korean_konlpy.uz.html) | Koreys tili maʼlumotlarini tahlil qilish | Koreys tilining oʻziga xosligi · Tahlilchini tanlash · Korpus va lugʻat | Boshqaruv paneli · bellashuv |
| [4-1](04-1_embedding_overview.uz.html) | So'z embeddingi: umumiy koʻrinish | One-hot va vektor · Siyrak va zich · 4 bosqich va e'tibor |  |
| [4-2](04-2_tf_idf.uz.html) | Chastota tahlili va TF-IDF | Chastota tahlili · TF-IDF · Ogʻirlikni sozlash va cheklovlar | Boshqaruv paneli · bellashuv |
| [4-3](04-3_topic_lda.uz.html) | Mavzuga asoslangan embedding | Embeddingning rivojlanishi · Mavzu modeli · Natijani talqin qilish |  |
| [5](05_midterm_review.uz.html) | **Oraliq xulosa va test** · Dars savollari · Amaliy hisob-kitoblar, 4 ta masala | — | — |
| [6-1](06-1_word2vec_overview.uz.html) | Word2Vec haqida umumiy ma'lumot | Taqsimot gipotezasi · Oʻrganish printsipi · Vektor amallari |  |
| [6-2](06-2_vector_visualization.uz.html) | Soʻz vektorlarini vizualizatsiya qilish | Embedding fazosi · PCA · t-SNE va siljish (bias) |  |
| [6-3](06-3_similarity.uz.html) | Soʻzlar oʻxshashligini oʻlchash | O'xshashlik kerak bo'lgan joylar · O'xshashlik · Boshqa usullar va cheklovlar | Boshqaruv paneli · bellashuv |
| [7-1](07-1_nlp_ai_models.uz.html) | Tasniflash/regressiya va baholash | Tasniflash va regressiya · Vektorlash va model · Tasniflash va baholash | Boshqaruv paneli |
| [7-2](07-2_rnn_lstm.uz.html) | RNN va LSTM | Neyron tarmoq asoslari · RNN va gradiyent yoʻqolishi · RNN va LSTM | Bellashuv |
| [7-3](07-3_seq2seq.uz.html) | Seq2Seq va matn generatsiyasi | Seq2Seq tuzilishi · Seq2Seq · Oʻqitish va baholash |  |
| [8-1](08-1_seq2seq_limits.uz.html) | Seq2Seq cheklovlari va yaxshilash | Modellarning rivoji · Cheklovlar va yaxshilash · Yechimlarni juftlash |  |
| [8-2](08-2_attention.uz.html) | Attention mexanizmi | Q·K·V · Attention · Baholash va izohlash | Boshqaruv paneli |
| [8-3](08-3_transformer.uz.html) | Transformer | Transformer tuzilishi · Transformer · Pozitsion kodlash | Bellashuv |
| [9-1](09-1_modern_lm_overview.uz.html) | Zamonaviy til modellari haqida umumiy ma'lumot | Til modellarining rivoji · GPT va BERT · Boshqa modellar va qoʻllanilishi |  |
| [9-2](09-2_transfer_prompt.uz.html) | Uzatish o'rganish va prompt | Transfer learning · Hugging Face · Transfer learning va prompt | Boshqaruv paneli · bellashuv |
| [9-3](09-3_llm_rag.uz.html) | LLM va RAG | LLM va xizmatlar · Sohaga moslashtirish · LLM va RAG |  |
| [10](10_final_review.uz.html) | **Yakuniy xulosa va test** · Dars savollari · Amaliy hisob-kitoblar, 4 ta masala | — | — |

## Bosh sahifa — Soʻz qishlogʻi (piksel muqova)

Har bir sahifaning bosh qismi 16-bitli RPG piksel-art muqovasidan iborat. Butun seriya bitta RPG qishloq — «Soʻz qishlogʻi»dir: asl kursning har bir mashgʻuloti bitta hudud, har bir oʻquv sahifasi esa bitta bino. Mundarija qishloq kirish joyi, 5-mashgʻulot markaziy maydon, 10-mashgʻulot tepalikdagi kuzatuv minorasi. Muqova uchun prompt: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Har bir sahifada nimalar bor

- Birinchi marta kelganlar uchun 3 qatorli xulosa, ingliz qisqartmalari izohi
- Qism uchta: Olib ketadigan bitta narsa → Nega aynan shu usul ishlatiladi / Yordamchi o'rniga so'raydigan formula (yig'iladi) → Kundalik hayotda → Bosqichma-bosqich suhbat → Tajriba → Yechim va cheklovlar → Tekshiruv testi (AI baholaydigan savollar bilan)
- Har bir mashgʻulot uchun bitta dashbord va bitta bellashuv (tegishli sahifada), bilimlar indeksi hamda ontologiya va bibliografiya toʻplami (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS)
- Barcha tajriba ma'lumotlari tasodifiy urugʻi qat'iy belgilangan tushuntirish modellaridir. Asl ma'lumotlardan farq qilgan joylar har bir sahifa pastki qismida ko'rsatilgan.

## Yig'ish

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Manba: Ahn Sangsun, «Sun'iy intellekt va tabiiy tilni qayta ishlash», 1–8-mashgʻulotlar storyboard va matnlari (2025, v1.0). Tekshiruv yozuvi: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Matn · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari — qahramon nomlari, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli.

---

<a id="ru"></a>

# Искусственный интеллект и анализ данных на естественном языке — лабораторное пояснение

![Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот в лаборатории на белом фоне вокруг карточек со словами — обложка серии](assets/og_series.jpg)

> Как научить машину не просто «слышать» человеческую речь, а «понимать» её — и в какой последовательности это делать?

Серия страниц-пояснений для непрофессионалов, переработанная из курса «Обработка естественного языка с помощью ИИ — Искусственный интеллект и анализ данных на естественном языке», уроки 1–8. 24 учебных содержания из конспекта (по три на урок) разложены **по одной странице на каждое**, а на каждой странице три раздела — почти всё содержание конспекта сохранено. На уроках 5 (промежуточный) и 10 (итоговый) добавлены резюме и тест. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в поединках судьями выступают стажёры Сия и Моа.

- **Открыть:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html
- Номер страницы «n-k» = n-й урок, k-е учебное содержание. Занятия 5–8 исходного курса — это уроки 6–9 серии.

## Язык

Серию можно читать на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли переводную ссылку, она откроется как есть.
- Можно добавить `?lang=en` к адресу, чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Структура (24 страницы + 2 страницы итогов + оглавление)

| Страница | Учебное содержание | Разделы ①②③ | Дополнительно |
|---|---|---|---|
| [1-1](01-1_ai_models.ru.html) | Модели ИИ и анализ естественного языка | Суждение и распознавание · правила и обучение · глубокое обучение и язык | Панель · поединки |
| [1-2](01-2_nl_data_features.ru.html) | Особенности данных на естественном языке | Структурированные и неструктурированные данные · данные естественного языка · разнообразие и изменчивость |  |
| [1-3](01-3_business_cases.ru.html) | Бизнес-примеры | Новости и общественное мнение · анализ тональности · ChatGPT и работа |  |
| [2-1](02-1_analysis_process.ru.html) | Процесс анализа | Сбор · проверка · предобработка | Поединок |
| [2-2](02-2_tools_environment.ru.html) | Среда разработки и инструменты | Библиотеки Python · R и пакеты · IDE и визуализация |  |
| [2-3](02-3_models_methods.ru.html) | Модели и методы анализа | Развитие NLP · языковые модели · статистика и глубокое обучение | Панель |
| [3-1](03-1_morpheme_overview.ru.html) | Обзор морфемного анализа | Что такое обработка естественного языка · токенизация · стоп-слова и начальная форма |  |
| [3-2](03-2_english_nltk.ru.html) | Анализ английских данных | Введение в NLTK · практика предобработки английского · части речи и частотность |  |
| [3-3](03-3_korean_konlpy.ru.html) | Анализ корейских данных | Особенности корейского · выбор анализатора · корпуса и словари | Панель · поединки |
| [4-1](04-1_embedding_overview.ru.html) | Обзор векторных представлений слов | One-hot и векторы · разреженные и плотные · 4 этапа и соображения |  |
| [4-2](04-2_tf_idf.ru.html) | Анализ частот и TF-IDF | Частотный анализ · TF-IDF · настройка весов и ограничения | Панель · поединки |
| [4-3](04-3_topic_lda.ru.html) | Эмбеддинги на основе тем | Развитие эмбеддингов · тематические модели · интерпретация результатов |  |
| [5](05_midterm_review.ru.html) | **Итоговое резюме и тест** · вопросы к занятию · 4 расчётные задачи | — | — |
| [6-1](06-1_word2vec_overview.ru.html) | Word2Vec: обзор | Гипотеза распределения · принцип обучения · векторные операции |  |
| [6-2](06-2_vector_visualization.ru.html) | Визуализация векторов слов | Пространство эмбеддингов · PCA · t-SNE и смещение |  |
| [6-3](06-3_similarity.ru.html) | Измерение сходства слов | Где нужна мера сходства · сходство · сравнение и ограничения | Панель · поединки |
| [7-1](07-1_nlp_ai_models.ru.html) | Классификация, регрессия и оценка | Классификация против регрессии · векторизация и модель · классификация и оценка | Панель |
| [7-2](07-2_rnn_lstm.ru.html) | RNN и LSTM | Основы нейронных сетей · RNN и затухание градиента · RNN и LSTM | Поединок |
| [7-3](07-3_seq2seq.ru.html) | Seq2Seq и генерация текста | Структура Seq2Seq · Seq2Seq · обучение и оценка |  |
| [8-1](08-1_seq2seq_limits.ru.html) | Ограничения и улучшения Seq2Seq | Эволюция моделей · ограничения и улучшения · подбор пар решений |  |
| [8-2](08-2_attention.ru.html) | Механизм внимания | Q·K·V · внимание · оценка и интерпретация | Панель |
| [8-3](08-3_transformer.ru.html) | Трансформер | Структура трансформера · трансформер · позиционное кодирование | Поединок |
| [9-1](09-1_modern_lm_overview.ru.html) | Обзор современных языковых моделей | Рост языковых моделей · GPT и BERT · другие модели и применение |  |
| [9-2](09-2_transfer_prompt.ru.html) | Перенос обучения и промпты | Трансферное обучение · Hugging Face · трансферное обучение и промпты | Панель · поединки |
| [9-3](09-3_llm_rag.ru.html) | LLM и RAG | LLM и сервисы · предметная специализация · LLM и RAG |  |
| [10](10_final_review.ru.html) | **Итоговое резюме и тест за семестр** · вопросы к занятию · 4 расчётные задачи | — | — |

## Первый экран — Деревня Малгви (пиксельная обложка)

Первый экран каждой страницы — пиксель-арт обложка в стиле 16-битной RPG. Вся серия — это одна RPG-деревня «Деревня Малгви»: одно занятие исходного курса — один район, одна страница учебного материала — одно здание. Оглавление — вход в деревню, 5-е занятие — центральная площадь, 10-е — смотровая на холме. Промпты для обложки: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Что есть на каждой странице

- Для тех, кто впервые: краткое резюме в 3 строки и расшифровка английских аббревиатур
- Три части: одна вещь, которую стоит унести с собой → зачем нужен этот метод / формула, о которой спрашивает ассистент (свёрнута) → аналогия из быта → пошаговый диалог → эксперимент → разбор и ограничения → контрольный вопрос (включая вопросы с оценкой ИИ)
- К каждому занятию — одна панель и один поединок (на соответствующей странице), индекс знаний и пакет онтологии и библиографии (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS)
- Все экспериментальные данные — модели с фиксированным seed, созданные для объяснения. Где данные упрощены относительно оригинала, это указано в нижнем колонтитуле соответствующей страницы.

## Сборка

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Источник: Ahn Sangsun, «Обработка естественного языка с помощью ИИ», сценарии и конспекты занятий 1–8 (2025, v1.0). Журнал проверки: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Текст · Ahn Sangsun (www.ahnboat.xyz) · генеральный директор M-Robo — права на имена персонажей, их настройки и иллюстрации принадлежат Ahn Sangsun (лично).

---

<a id="vi"></a>

# Trí tuệ nhân tạo và phân tích dữ liệu ngôn ngữ tự nhiên — Giải thích phòng nghiên cứu

![Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot quanh các thẻ từ trong phòng thí nghiệm nền trắng — ảnh bìa chuỗi](assets/og_series.jpg)

> Muốn máy tính không chỉ “nghe” mà còn “hiểu” lời người, phải làm gì và theo thứ tự nào?

Đây là chuỗi **trang giải thích phòng nghiên cứu dành cho người không chuyên**, được làm lại từ bài giảng “Xử lý ngôn ngữ tự nhiên trong trí tuệ nhân tạo — Trí tuệ nhân tạo và phân tích dữ liệu ngôn ngữ tự nhiên” chương 1–8. Gồm 24 học liệu từ giáo trình (3 mục mỗi chương), **mỗi mục một trang** và chia thành ba phần để bao quát gần như toàn bộ nội dung; chương 5 (giữa kỳ) và chương 10 (cuối kỳ) có tóm tắt và trắc nghiệm. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; trong phần đối đầu, thực tập sinh Sia và Moa làm trọng tài.

- **Xem ngay:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html
- Số trang “n-k” = mục học thứ k của chương n. Chương 5–8 của bài giảng gốc là chương 6–9 của chuỗi này.

## Ngôn ngữ

Chuỗi này có thể xem bằng bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Chọn ngôn ngữ ở menu trên cùng, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tên tệp của bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (24 trang + 2 trang tóm tắt + mục lục)

| Trang | Mục học | Phần ①②③ | Còn có |
|---|---|---|---|
| [1-1](01-1_ai_models.vi.html) | Phân tích mô hình AI và ngôn ngữ tự nhiên | Phán đoán và nhận diện · Quy tắc và học máy · Học sâu và ngôn ngữ tự nhiên | Bảng điều khiển · Đối đầu |
| [1-2](01-2_nl_data_features.vi.html) | Đặc điểm của dữ liệu ngôn ngữ tự nhiên | Dữ liệu có cấu trúc và phi cấu trúc · Dữ liệu ngôn ngữ tự nhiên · Đa dạng và thay đổi |  |
| [1-3](01-3_business_cases.vi.html) | Các trường hợp ứng dụng trong kinh doanh | Tin tức và dư luận · Phân tích cảm xúc · ChatGPT và công việc |  |
| [2-1](02-1_analysis_process.vi.html) | Quy trình phân tích | Thu thập · kiểm chứng · kiểm chứng và tiền xử lý | Đối đầu |
| [2-2](02-2_tools_environment.vi.html) | Môi trường và công cụ phát triển | Thư viện Python · R và các gói · IDE và trực quan hóa |  |
| [2-3](02-3_models_methods.vi.html) | Mô hình và phương pháp phân tích | Sự phát triển của NLP · Mô hình ngôn ngữ · Thống kê và học sâu | Bảng điều khiển |
| [3-1](03-1_morpheme_overview.vi.html) | Tổng quan phân tích hình thái | Xử lý ngôn ngữ tự nhiên là gì · Tách từ · Từ dừng và dạng gốc |  |
| [3-2](03-2_english_nltk.vi.html) | Phân tích dữ liệu tiếng Anh | Giới thiệu NLTK · Thực hành tiền xử lý tiếng Anh · Từ loại và tần suất |  |
| [3-3](03-3_korean_konlpy.vi.html) | Phân tích dữ liệu tiếng Hàn | Đặc thù của tiếng Hàn · Chọn bộ phân tích · Kho ngữ liệu và từ điển | Bảng điều khiển · Đối đầu |
| [4-1](04-1_embedding_overview.vi.html) | Tổng quan embedding từ | One-hot và vector · Thưa và đặc · 4 bước và điểm cần lưu ý |  |
| [4-2](04-2_tf_idf.vi.html) | Phân tích tần suất và TF-IDF | Phân tích tần suất · TF-IDF · Điều chỉnh trọng số và giới hạn | Bảng điều khiển · Đối đầu |
| [4-3](04-3_topic_lda.vi.html) | Embedding dựa trên chủ đề | Sự phát triển của nhúng · Mô hình chủ đề · Diễn giải kết quả |  |
| [5](05_midterm_review.vi.html) | **Tóm tắt giữa kỳ và câu hỏi ôn tập** · 4 câu tính toán nghiệp vụ theo giáo trình | — | — |
| [6-1](06-1_word2vec_overview.vi.html) | Tổng quan Word2Vec | Giả thuyết phân bố · nguyên lý học · phép toán trên vector |  |
| [6-2](06-2_vector_visualization.vi.html) | Trực quan hóa vector từ | Không gian embedding · PCA · t-SNE và độ lệch |  |
| [6-3](06-3_similarity.vi.html) | Đo độ tương đồng giữa các từ | Nơi cần đến độ tương đồng · độ tương đồng · so sánh và giới hạn | Bảng điều khiển · Đối đầu |
| [7-1](07-1_nlp_ai_models.vi.html) | Phân loại·hồi quy và đánh giá | Phân loại và hồi quy · vector hóa và mô hình · phân loại và đánh giá | Bảng điều khiển |
| [7-2](07-2_rnn_lstm.vi.html) | RNN và LSTM | Nền tảng mạng nơ-ron · RNN và suy biến gradient · RNN và LSTM | Đối đầu |
| [7-3](07-3_seq2seq.vi.html) | Seq2Seq và sinh văn bản | Cấu trúc Seq2Seq · Seq2Seq · học và đánh giá |  |
| [8-1](08-1_seq2seq_limits.vi.html) | Giới hạn và cải tiến của Seq2Seq | Sự tiến hóa của mô hình · giới hạn và cải thiện · ghép cặp giải pháp |  |
| [8-2](08-2_attention.vi.html) | Cơ chế chú ý | Q·K·V · chú ý · đánh giá và diễn giải | Bảng điều khiển |
| [8-3](08-3_transformer.vi.html) | Transformer | Cấu trúc Transformer · Transformer · mã hóa vị trí | Đối đầu |
| [9-1](09-1_modern_lm_overview.vi.html) | Tổng quan mô hình ngôn ngữ mới nhất | Sự phát triển của mô hình ngôn ngữ · GPT và BERT · các mô hình khác và ứng dụng |  |
| [9-2](09-2_transfer_prompt.vi.html) | Học chuyển giao và prompt | Học chuyển giao · Hugging Face · học chuyển giao và prompt | Bảng điều khiển · Đối đầu |
| [9-3](09-3_llm_rag.vi.html) | LLM và RAG | LLM và dịch vụ · chuyên biệt hóa theo lĩnh vực · LLM và RAG |  |
| [10](10_final_review.vi.html) | **Tóm tắt cuối kỳ và câu hỏi ôn tập** · 4 câu tính toán nghiệp vụ theo giáo trình | — | — |

## Màn hình đầu — Làng Malgwi (bìa pixel)

Màn hình đầu của mỗi trang là bìa pixel art RPG 16-bit. Toàn bộ loạt bài là một ngôi làng RPG duy nhất, "Làng Malgwi": mỗi buổi học gốc là một khu, mỗi trang nội dung học là một ngôi nhà. Mục lục là cổng làng, buổi 5 là quảng trường trung tâm, buổi 10 là đài quan sát trên đồi. Prompt tạo bìa: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Những gì có trong mỗi trang

- Tóm tắt 3 dòng cho người mới, giải thích các từ viết tắt tiếng Anh
- Ba phần: một điều cần mang theo → vì sao dùng cách này / công thức trợ lý hỏi thay (thu gọn) → ví von đời thường → hội thoại theo bước → thí nghiệm → lời giải và giới hạn → câu hỏi kiểm tra (có câu hỏi đánh giá bằng AI)
- Mỗi buổi có 1 bảng điều khiển và 1 trận đối đầu (ở trang tương ứng), chỉ mục tri thức và gói bản thể học · thư mục (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS)
- Mọi dữ liệu thí nghiệm là mô hình minh họa với seed cố định. Những chỗ khác với dữ liệu gốc đã được ghi ở chân trang của từng trang.

## Bản dựng

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Nguồn: An Sangsun, "Xử lý ngôn ngữ tự nhiên bằng trí tuệ nhân tạo", kịch bản và bản thảo bài giảng buổi 1~8 (2025, v1.0). Hồ sơ rà soát: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Văn bản · An Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo — Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về An Sangsun (cá nhân).

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 人工智能与自然语言数据分析——实验室讲解

![博士、助手（Haru）、果蝇研究员、算盘宝在白色背景实验室里围着单词卡的系列封面](assets/og_series.jpg)

> 机器不只是“听见”人的话，而是要“听懂”它，需要先做什么、按什么顺序来做？

本系列是把课程《人工智能自然语言处理 — 人工智能与自然语言数据分析》第1–8讲改写成**面向非专业读者的实验室解说页面**。教案的24个学习内容（每讲3个）各做成**一页**，每页用三个部分展开，几乎涵盖教案全部内容，并在第5讲（期中）与第10讲（期末）加入总结和测验。由博士、助手（Haru）、果蝇研究员和算盘宝主持，对决环节由实习生西娅、茉雅担任裁判。

- **直接查看：** https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html
- 页码「n-k」= 第n讲的第k个学习内容。原课程第5–8讲即本系列的第6–9讲。

## 语言

本系列提供韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## 结构（24页 + 总结2页 + 目录）

| 页 | 学习内容 | 部分 ①②③ | 其他内容 |
|---|---|---|---|
| [1-1](01-1_ai_models.zh.html) | AI 模型与自然语言分析 | 判断与识别 · 规则与学习 · 深度学习与自然语言 | 仪表盘 · 对决 |
| [1-2](01-2_nl_data_features.zh.html) | 自然语言数据的特点 | 结构化与非结构化 · 自然语言数据 · 多样性与变化 |  |
| [1-3](01-3_business_cases.zh.html) | 商业应用案例 | 新闻与舆情 · 情感分析 · ChatGPT 与工作 |  |
| [2-1](02-1_analysis_process.zh.html) | 分析流程 | 收集 · 验证 · 验证·预处理 | 对决 |
| [2-2](02-2_tools_environment.zh.html) | 开发环境与工具 | Python 库 · R 与包 · IDE 与可视化 |  |
| [2-3](02-3_models_methods.zh.html) | 分析模型与方法论 | NLP 的发展 · 语言模型 · 统计与深度学习 | 仪表盘 |
| [3-1](03-1_morpheme_overview.zh.html) | 词素分析概述 | 什么是自然语言处理 · 分词 · 停用词与词形还原 |  |
| [3-2](03-2_english_nltk.zh.html) | 英文数据分析 | NLTK 简介 · 英文预处理实践 · 词性与词频 |  |
| [3-3](03-3_korean_konlpy.zh.html) | 韩文数据分析 | 韩文的特殊性 · 选择分析器 · 语料库与词典 | 仪表盘 · 对决 |
| [4-1](04-1_embedding_overview.zh.html) | 词嵌入概述 | One-hot 与向量 · 稀疏与稠密 · 四步与注意事项 |  |
| [4-2](04-2_tf_idf.zh.html) | 词频分析与 TF-IDF | 词频分析 · TF-IDF · 权重调整与局限 | 仪表盘 · 对决 |
| [4-3](04-3_topic_lda.zh.html) | 基于主题的嵌入 | 嵌入的发展 · 主题模型 · 结果解读 |  |
| [5](05_midterm_review.zh.html) | **期中总结与测验** · 教案题目 · 业务计算 4 题 | — | — |
| [6-1](06-1_word2vec_overview.zh.html) | Word2Vec 概述 | 分布假设 · 学习原理 · 向量运算 |  |
| [6-2](06-2_vector_visualization.zh.html) | 词向量的可视化 | 嵌入空间 · PCA · t-SNE 与偏置 |  |
| [6-3](06-3_similarity.zh.html) | 词语相似度的测量 | 需要相似度的场合 · 相似度 · 其他方法与局限 | 仪表盘 · 对决 |
| [7-1](07-1_nlp_ai_models.zh.html) | 分类·回归与评估 | 分类与回归 · 向量化与模型 · 分类与评估 | 仪表盘 |
| [7-2](07-2_rnn_lstm.zh.html) | RNN 与 LSTM | 神经网络基础 · RNN 与梯度消失 · RNN 与 LSTM | 对决 |
| [7-3](07-3_seq2seq.zh.html) | Seq2Seq 与文本生成 | Seq2Seq 结构 · Seq2Seq · 训练与评估 |  |
| [8-1](08-1_seq2seq_limits.zh.html) | Seq2Seq 的局限与改进 | 模型的演进 · 局限与改进 · 改进措施配对 |  |
| [8-2](08-2_attention.zh.html) | 注意力机制 | Q·K·V · 注意力 · 评估与解释 | 仪表盘 |
| [8-3](08-3_transformer.zh.html) | Transformer | Transformer 结构 · Transformer · 位置编码 | 对决 |
| [9-1](09-1_modern_lm_overview.zh.html) | 最新语言模型概览 | 语言模型的发展 · GPT 与 BERT · 其他模型与用途 |  |
| [9-2](09-2_transfer_prompt.zh.html) | 迁移学习与提示词 | 迁移学习 · Hugging Face · 迁移学习·提示 | 仪表盘 · 对决 |
| [9-3](09-3_llm_rag.zh.html) | LLM 与 RAG | LLM 与服务 · 领域专用 · LLM 与 RAG |  |
| [10](10_final_review.zh.html) | **期末总结与测验** · 教案题目 · 业务计算 4 题 | — | — |

## 首页 — 话语村（像素封面）

每一页的首页都是 16 位 RPG 像素风封面。整个系列是同一个 RPG 村庄「话语村」，原课程的每一讲是一个街区，每一节学习内容是一座建筑。目录是村口，第 5 讲是中央广场，第 10 讲是山坡上的瞭望台。封面提示词：[docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## 每页包含的内容

- 给初次到访者的 3 句话摘要，英文缩写解释
- 三个部分：应带走的一点 → 为什么用这种方法 / 助手代为提问的公式（可折叠） → 用日常来比喻 → 分步对话 → 实验 → 解答与局限 → 确认测验（含 AI 判断题）
- 每讲 1 个仪表板、1 场对决（对应该页），知识索引与本体·文献包（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS）
- 所有实验数据均为固定随机种子的说明用模型。与原始数据不同之处已在各页页脚注明。

## 构建

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

资料：安商善（Ahn Sangsun），《人工智能自然语言处理》第 1–8 讲课程分镜稿与讲稿（2025，v1.0）。审阅记录：[docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

文 · Ahn Sangsun (www.ahnboat.xyz) · M-Robo 公司 CEO — 角色名称、设定与图像的著作权归 Ahn Sangsun（个人）所有。

---

<a id="en"></a>

# Artificial Intelligence and Natural Language Data Analysis — Lab Commentary

![Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot surrounding word cards in a white-background lab, the series cover](assets/og_series.jpg)

> How do we make a machine not just "hear" human language but "understand" it, and in what order should we do that?

This series reworks the lecture "Artificial Intelligence Natural Language Processing — Artificial Intelligence and Natural Language Data Analysis" (sessions 1–8) into **lab explainer pages for non-specialist readers**. The 24 learning topics in the textbook (three per session) each get **one page**, with three sections per page, covering nearly all the textbook content. Sessions 5 (midterm) and 10 (final) include summaries and quizzes. The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot host the explanations; in the showdowns, interns Sia and Moa act as referees.

- **Open it:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html
- Page number "n-k" = the k-th learning topic of session n. Original sessions 5–8 are sessions 6–9 of this series.

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps that edition.
- Append `?lang=en`, for example, to the address to open it in that language directly.
- Translated files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (24 pages + 2 summary pages + contents)

| Page | Learning topic | Sections ①②③ | Extras |
|---|---|---|---|
| [1-1](01-1_ai_models.en.html) | AI Models and Natural Language Analysis | Judgment and recognition · rules and learning · deep learning and natural language | Dashboard · showdown |
| [1-2](01-2_nl_data_features.en.html) | Characteristics of natural language data | Structured vs. unstructured · natural language data · diversity and change |  |
| [1-3](01-3_business_cases.en.html) | Business use cases | News and public opinion · sentiment analysis · ChatGPT and work |  |
| [2-1](02-1_analysis_process.en.html) | Analysis process | Collection · verification · verification and preprocessing | Showdown |
| [2-2](02-2_tools_environment.en.html) | Development environment and tools | Python libraries · R and packages · IDEs and visualization |  |
| [2-3](02-3_models_methods.en.html) | Analysis models and methods | History of NLP · language models · statistics vs. deep learning | Dashboard |
| [3-1](03-1_morpheme_overview.en.html) | Morpheme analysis overview | What is NLP · tokenization · stopwords and base forms |  |
| [3-2](03-2_english_nltk.en.html) | English data analysis | Introduction to NLTK · English preprocessing practice · parts of speech and frequency |  |
| [3-3](03-3_korean_konlpy.en.html) | Korean Data Analysis | Features of Korean · choosing an analyzer · corpora and dictionaries | Dashboard · showdown |
| [4-1](04-1_embedding_overview.en.html) | Word embedding overview | One-hot and vectors · sparse vs. dense · four steps and considerations |  |
| [4-2](04-2_tf_idf.en.html) | Frequency analysis and TF-IDF | Frequency analysis · TF-IDF · weight tuning and limits | Dashboard · showdown |
| [4-3](04-3_topic_lda.en.html) | Topic-Based Embedding | Evolution of embeddings · topic models · interpreting results |  |
| [5](05_midterm_review.en.html) | **Mid-term summary and quiz** · Course questions · 4 applied calculation problems | — | — |
| [6-1](06-1_word2vec_overview.en.html) | Word2Vec overview | Distributional hypothesis · learning principle · vector arithmetic |  |
| [6-2](06-2_vector_visualization.en.html) | Visualizing word vectors | Embedding space · PCA · t-SNE and bias |  |
| [6-3](06-3_similarity.en.html) | Measuring word similarity | Where similarity is needed · similarity · comparison and limits | Dashboard · showdown |
| [7-1](07-1_nlp_ai_models.en.html) | Classification, regression, and evaluation | Classification vs. regression · vectorization and models · classification and evaluation | Dashboard |
| [7-2](07-2_rnn_lstm.en.html) | RNN and LSTM | Neural network basics · RNN and vanishing gradients · RNN and LSTM | Showdown |
| [7-3](07-3_seq2seq.en.html) | Seq2Seq and text generation | Seq2Seq structure · Seq2Seq · training and evaluation |  |
| [8-1](08-1_seq2seq_limits.en.html) | Limits of Seq2Seq and improvements | Evolution of models · limits and improvements · matching remedies |  |
| [8-2](08-2_attention.en.html) | Attention mechanism | Q, K, V · attention · evaluation and interpretation | Dashboard |
| [8-3](08-3_transformer.en.html) | Transformer | Transformer structure · Transformer · positional encoding | Showdown |
| [9-1](09-1_modern_lm_overview.en.html) | Overview of modern language models | Growth of language models · GPT and BERT · other models and uses |  |
| [9-2](09-2_transfer_prompt.en.html) | Transfer learning and prompting | Transfer learning · Hugging Face · transfer learning and prompting | Dashboard · showdown |
| [9-3](09-3_llm_rag.en.html) | LLM and RAG | LLMs and services · domain specialization · LLMs and RAG |  |
| [10](10_final_review.en.html) | **Final summary and quiz** · Course questions · 4 applied calculation problems | — | — |

## Front screen — Malgwi Village (pixel cover)

The front screen of every page is a 16-bit RPG pixel-art cover. The whole series is one RPG village, "Malgwi Village." One lecture session of the original course is one district, and one study page is one building. The table of contents is the village entrance, Session 5 is the central square, and Session 10 is the hilltop lookout. Cover prompt: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## What each page contains

- A 3-line summary for first-time readers, and an explanation of English abbreviations
- Three sections: one takeaway → why this method is used / formulas the assistant asks about (collapsed) → in everyday terms → step-by-step dialogue → experiment → solution and limits → check quiz (including AI-judged items)
- Each session has one dashboard and one showdown match (on that page), plus a knowledge index and an ontology & bibliography package (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS).
- All experimental data are explanatory models with fixed seeds. Where they differ from the original data, this is noted in the footer of each page.

## Build

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Source: Ahn Sangsun, "Artificial Intelligence Natural Language Processing," storyboards and scripts for lectures 1–8 (2025, v1.0). Review record: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc. — Copyright in the character names, settings, and illustrations belongs to Ahn Sangsun (individually).

---

<a id="zh"></a>

# 人工智能与自然语言数据分析——实验室讲解

![博士、助手（Haru）、果蝇研究员、算盘宝在白色背景实验室里围着单词卡的系列封面](assets/og_series.jpg)

> 机器不只是“听见”人的话，而是要“听懂”它，需要先做什么、按什么顺序来做？

本系列是把课程《人工智能自然语言处理 — 人工智能与自然语言数据分析》第1–8讲改写成**面向非专业读者的实验室解说页面**。教案的24个学习内容（每讲3个）各做成**一页**，每页用三个部分展开，几乎涵盖教案全部内容，并在第5讲（期中）与第10讲（期末）加入总结和测验。由博士、助手（Haru）、果蝇研究员和算盘宝主持，对决环节由实习生西娅、茉雅担任裁判。

- **直接查看：** https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html
- 页码「n-k」= 第n讲的第k个学习内容。原课程第5–8讲即本系列的第6–9讲。

## 语言

本系列提供韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## 结构（24页 + 总结2页 + 目录）

| 页 | 学习内容 | 部分 ①②③ | 其他内容 |
|---|---|---|---|
| [1-1](01-1_ai_models.zh.html) | AI 模型与自然语言分析 | 判断与识别 · 规则与学习 · 深度学习与自然语言 | 仪表盘 · 对决 |
| [1-2](01-2_nl_data_features.zh.html) | 自然语言数据的特点 | 结构化与非结构化 · 自然语言数据 · 多样性与变化 |  |
| [1-3](01-3_business_cases.zh.html) | 商业应用案例 | 新闻与舆情 · 情感分析 · ChatGPT 与工作 |  |
| [2-1](02-1_analysis_process.zh.html) | 分析流程 | 收集 · 验证 · 验证·预处理 | 对决 |
| [2-2](02-2_tools_environment.zh.html) | 开发环境与工具 | Python 库 · R 与包 · IDE 与可视化 |  |
| [2-3](02-3_models_methods.zh.html) | 分析模型与方法论 | NLP 的发展 · 语言模型 · 统计与深度学习 | 仪表盘 |
| [3-1](03-1_morpheme_overview.zh.html) | 词素分析概述 | 什么是自然语言处理 · 分词 · 停用词与词形还原 |  |
| [3-2](03-2_english_nltk.zh.html) | 英文数据分析 | NLTK 简介 · 英文预处理实践 · 词性与词频 |  |
| [3-3](03-3_korean_konlpy.zh.html) | 韩文数据分析 | 韩文的特殊性 · 选择分析器 · 语料库与词典 | 仪表盘 · 对决 |
| [4-1](04-1_embedding_overview.zh.html) | 词嵌入概述 | One-hot 与向量 · 稀疏与稠密 · 四步与注意事项 |  |
| [4-2](04-2_tf_idf.zh.html) | 词频分析与 TF-IDF | 词频分析 · TF-IDF · 权重调整与局限 | 仪表盘 · 对决 |
| [4-3](04-3_topic_lda.zh.html) | 基于主题的嵌入 | 嵌入的发展 · 主题模型 · 结果解读 |  |
| [5](05_midterm_review.zh.html) | **期中总结与测验** · 教案题目 · 业务计算 4 题 | — | — |
| [6-1](06-1_word2vec_overview.zh.html) | Word2Vec 概述 | 分布假设 · 学习原理 · 向量运算 |  |
| [6-2](06-2_vector_visualization.zh.html) | 词向量的可视化 | 嵌入空间 · PCA · t-SNE 与偏置 |  |
| [6-3](06-3_similarity.zh.html) | 词语相似度的测量 | 需要相似度的场合 · 相似度 · 其他方法与局限 | 仪表盘 · 对决 |
| [7-1](07-1_nlp_ai_models.zh.html) | 分类·回归与评估 | 分类与回归 · 向量化与模型 · 分类与评估 | 仪表盘 |
| [7-2](07-2_rnn_lstm.zh.html) | RNN 与 LSTM | 神经网络基础 · RNN 与梯度消失 · RNN 与 LSTM | 对决 |
| [7-3](07-3_seq2seq.zh.html) | Seq2Seq 与文本生成 | Seq2Seq 结构 · Seq2Seq · 训练与评估 |  |
| [8-1](08-1_seq2seq_limits.zh.html) | Seq2Seq 的局限与改进 | 模型的演进 · 局限与改进 · 改进措施配对 |  |
| [8-2](08-2_attention.zh.html) | 注意力机制 | Q·K·V · 注意力 · 评估与解释 | 仪表盘 |
| [8-3](08-3_transformer.zh.html) | Transformer | Transformer 结构 · Transformer · 位置编码 | 对决 |
| [9-1](09-1_modern_lm_overview.zh.html) | 最新语言模型概览 | 语言模型的发展 · GPT 与 BERT · 其他模型与用途 |  |
| [9-2](09-2_transfer_prompt.zh.html) | 迁移学习与提示词 | 迁移学习 · Hugging Face · 迁移学习·提示 | 仪表盘 · 对决 |
| [9-3](09-3_llm_rag.zh.html) | LLM 与 RAG | LLM 与服务 · 领域专用 · LLM 与 RAG |  |
| [10](10_final_review.zh.html) | **期末总结与测验** · 教案题目 · 业务计算 4 题 | — | — |

## 首页 — 话语村（像素封面）

每一页的首页都是 16 位 RPG 像素风封面。整个系列是同一个 RPG 村庄「话语村」，原课程的每一讲是一个街区，每一节学习内容是一座建筑。目录是村口，第 5 讲是中央广场，第 10 讲是山坡上的瞭望台。封面提示词：[docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## 每页包含的内容

- 给初次到访者的 3 句话摘要，英文缩写解释
- 三个部分：应带走的一点 → 为什么用这种方法 / 助手代为提问的公式（可折叠） → 用日常来比喻 → 分步对话 → 实验 → 解答与局限 → 确认测验（含 AI 判断题）
- 每讲 1 个仪表板、1 场对决（对应该页），知识索引与本体·文献包（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS）
- 所有实验数据均为固定随机种子的说明用模型。与原始数据不同之处已在各页页脚注明。

## 构建

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

资料：安商善（Ahn Sangsun），《人工智能自然语言处理》第 1–8 讲课程分镜稿与讲稿（2025，v1.0）。审阅记录：[docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

文 · Ahn Sangsun (www.ahnboat.xyz) · M-Robo 公司 CEO — 角色名称、设定与图像的著作权归 Ahn Sangsun（个人）所有。

---

<a id="ja"></a>

# 人工知能と自然言語データ分析 — 研究室解説

![博士、助手（ハル）、ショウジョウバエ研究員、アバボットが白い背景の研究室で単語カードを囲むシリーズ表紙](assets/og_series.jpg)

> 機械が人の言葉を「聞く」だけでなく「理解する」ようにするには、何を、どんな順番で行えばよいのか？

講義「人工知能 自然言語処理 — 人工知能と自然言語データ分析」第1〜8回を、**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。教材の学習内容24項目（回ごとに3つ）を**1ページずつ**、ページごとに3つのパートに展開し、教材の内容をほぼすべて収めました。第5回（中間）・第10回（期末）には要約整理とクイズを入れています。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を務めます。

- **すぐ見る：** https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html
- ページ番号「n-k」= n回目の k番目の学習内容。元の講義の第5〜8回はこのシリーズの第6〜9回です。

## 言語

このシリーズは韓国語の原本と外国語版6言語で読むことができます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選んでください。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（24ページ + 要約2ページ + 目次）

| ページ | 学習内容 | パート ①②③ | さらに充実 |
|---|---|---|---|
| [1-1](01-1_ai_models.ja.html) | AIモデルと自然言語分析 | 判断と認識 · ルールと学習 · 深層学習と自然言語 | ダッシュボード · 対決 |
| [1-2](01-2_nl_data_features.ja.html) | 自然言語データの特徴 | 構造化と非構造化 · 自然言語データ · 多様性と変化 |  |
| [1-3](01-3_business_cases.ja.html) | ビジネス活用事例 | ニュースと世論 · 感情分析 · ChatGPTと仕事 |  |
| [2-1](02-1_analysis_process.ja.html) | 分析プロセス | 収集 · 検証 · 検証・前処理 | 対決 |
| [2-2](02-2_tools_environment.ja.html) | 開発環境とツール | Pythonライブラリ · RとパッケージIDEと可視化 |  |
| [2-3](02-3_models_methods.ja.html) | 分析モデルと方法論 | NLPの発展 · 言語モデル · 統計と深層学習 | ダッシュボード |
| [3-1](03-1_morpheme_overview.ja.html) | 形態素分析の概要 | 自然言語処理とは · トークン化 · ストップワードと原形 |  |
| [3-2](03-2_english_nltk.ja.html) | 英語データ分析 | NLTKの紹介 · 英語の前処理実習 · 品詞と頻度 |  |
| [3-3](03-3_korean_konlpy.ja.html) | 韓国語データ分析 | 韓国語の特殊性 · 分析器の選び方 · コーパスと辞書 | ダッシュボード · 対決 |
| [4-1](04-1_embedding_overview.ja.html) | 単語埋め込みの概要 | ワンホットとベクトル · スパースと密 · 4段階と考慮事項 |  |
| [4-2](04-2_tf_idf.ja.html) | 頻度分析とTF-IDF | 頻度分析 · TF-IDF · 重み調整と限界 | ダッシュボード · 対決 |
| [4-3](04-3_topic_lda.ja.html) | トピックベースの埋め込み | 埋め込みの発展 · トピックモデル · 結果の解釈 |  |
| [5](05_midterm_review.ja.html) | **中間まとめとクイズ** · 教材問題 · 業務計算4問 | — | — |
| [6-1](06-1_word2vec_overview.ja.html) | Word2Vec 概要 | 分布仮説・学習原理・ベクトル演算 |  |
| [6-2](06-2_vector_visualization.ja.html) | 単語ベクトルの可視化 | 埋め込み空間・PCA・t-SNEとバイアス |  |
| [6-3](06-3_similarity.ja.html) | 単語の類似度測定 | 類似度が必要な場面・類似度・他の手法と限界 | ダッシュボード · 対決 |
| [7-1](07-1_nlp_ai_models.ja.html) | 分類・回帰と評価 | 分類対回帰・ベクトル化とモデル・分類と評価 | ダッシュボード |
| [7-2](07-2_rnn_lstm.ja.html) | RNNとLSTM | ニューラルネットワーク基礎・RNNと勾配消失・RNNとLSTM | 対決 |
| [7-3](07-3_seq2seq.ja.html) | Seq2Seqとテキスト生成 | Seq2Seq構造・Seq2Seq・学習と評価 |  |
| [8-1](08-1_seq2seq_limits.ja.html) | Seq2Seq の限界と改善 | モデルの進化・限界と改善・改善策の組み合わせ |  |
| [8-2](08-2_attention.ja.html) | アテンション機構 | Q・K・V・アテンション・評価と解釈 | ダッシュボード |
| [8-3](08-3_transformer.ja.html) | Transformer | Transformer構造・Transformer・ポジショナルエンコーディング | 対決 |
| [9-1](09-1_modern_lm_overview.ja.html) | 最新言語モデルの概要 | 言語モデルの成長・GPTとBERT・その他のモデルと用途 |  |
| [9-2](09-2_transfer_prompt.ja.html) | 転移学習とプロンプト | 転移学習・Hugging Face・転移学習とプロンプト | ダッシュボード · 対決 |
| [9-3](09-3_llm_rag.ja.html) | LLMとRAG | LLMとサービス・ドメイン特化・LLMとRAG |  |
| [10](10_final_review.ja.html) | **期末まとめとクイズ** · 教材問題 · 業務計算4問 | — | — |

## 最初の画面 — 言葉の村（ピクセル表紙）

どのページの最初の画面も16ビットRPGのピクセルアート表紙です。シリーズ全体が一つのRPGの村「言葉の村」で、元の講義の1回が1つのエリア、学習内容の1ページが1軒の建物です。目次は村の入口、5回目は中央広場、10回目は丘の上の展望台です。表紙のプロンプト：[docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## 各ページに含まれるもの

- 初めての方への3行要約、英語略語の説明
- セクション3つ：持ち帰る一つのこと → なぜこの方法を使うのか / 助手が代わりに尋ねる数式（折りたたみ） → 日常でいえば → 段階的な対話 → 実験 → 解説・限界 → 確認クイズ（AI判断問題を含む）
- 各回にダッシュボード1つ・対決1戦（該当ページ）、知識索引とオントロジー・書誌パッケージ（JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS）
- すべての実験データは乱数シードを固定した説明用モデルです。原データと異なる扱いをした箇所は各ページのフッターに明記しています。

## ビルド

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

出典：安相善（アン・サンソン）「人工知能の自然言語処理」第1〜8回講義ストーリーボード・原稿（2025、v1.0）。レビュー記録：[docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

文・安相善（www.ahnboat.xyz）・株式会社M-Robo 代表 — キャラクター名・設定・絵の著作権は安相善（個人）に帰属します。

---

<a id="uz"></a>

# Sun'iy intellekt va tabiiy til maʼlumotlarini tahlil qilish — tadqiqot markazi izohi

![Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot oq fonli laboratoriyada soʻz kartochkalarini oʻrab turgan seriya muqovasi](assets/og_series.jpg)

> Mashina insон gapini «eshitib» qolmay, uni «tushunishi» uchun nimani va qanday tartibda qilish kerak?

Ushbu seriya «Sun'iy intellekt tabiiy tilni qayta ishlash — Sun'iy intellekt va tabiiy til maʼlumotlarini tahlil qilish» dars materialining 1–8-darslari asosida **nospetsialist oʻquvchilar uchun tadqiqot markazi izohi** koʻrinishida qayta yaratilgan. Dars materialidagi 24 ta oʻquv mazmuni (har darsda 3 tadan) **har bir betga bittadan**, har bet 3 ta qismga ajratilgan holda, dars mazmunining deyarli hammasi qamrab olingan; 5-dars (oraliq) va 10-dars (yakuniy) da xulosa va test berilgan. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot rahbarlik qiladi, bellashuvda stajyor Sia va Moa hakam boʻladi.

- **To'g'ridan-to'g'ri ochish:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html
- Bet raqami «n-k» = n-darsning k-chi oʻquv mazmuni. Asl kursning 5–8-darslari bu seriyada 6–9-darslar.

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tilidagi tarjimada koʻriladi.

- Tanlash usuli: sahifaning yuqorisidagi 🌐 til tanlash ro'yxati yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik almashish: koreys tilidagi sahifaga birinchi marta kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, shu tilda darhol ochiladi.
- Tilning fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To'g'ridan-to'g'ri ochish |
|---|---|---|
| 한국어 | `index.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma (24 bet + 2 bet xulosa + mundarija)

| Bet | Oʻquv mazmuni | Qismlar ①②③ | Qo'shimcha |
|---|---|---|---|
| [1-1](01-1_ai_models.uz.html) | AI modellari va tabiiy til tahlili | Qaror va tanib olish · Qoida va oʻrganish · Deep learning va tabiiy til | Boshqaruv paneli · bellashuv |
| [1-2](01-2_nl_data_features.uz.html) | Tabiiy til maʼlumotining xususiyatlari | Strukturalangan va strukturalanmagan · Tabiiy til maʼlumoti · Xilma-xillik va oʻzgarish |  |
| [1-3](01-3_business_cases.uz.html) | Biznesda qoʻllash misollari | Yangiliklar va jamoatchilik fikri · Sentiment tahlili · ChatGPT va ish |  |
| [2-1](02-1_analysis_process.uz.html) | Tahlil jarayoni | Yigʻish · tekshirish · tekshirish va qayta ishlash | Bellashuv |
| [2-2](02-2_tools_environment.uz.html) | Ishlab chiqish muhiti va vositalar | Python kutubxonalari · R va paketlar · IDE va vizualizatsiya |  |
| [2-3](02-3_models_methods.uz.html) | Tahlil modellari va metodologiya | NLPning rivojlanishi · Til modellari · Statistika va deep learning | Boshqaruv paneli |
| [3-1](03-1_morpheme_overview.uz.html) | Morfema tahlili: umumiy koʻrinish | Tabiiy tilni qayta ishlash nima · Tokenizatsiya · Toʻxtash soʻzlari va asliga qaytarish |  |
| [3-2](03-2_english_nltk.uz.html) | Ingliz tili ma’lumotlarini tahlil qilish | NLTKga kirish · Ingliz tili qayta ishlash amaliyoti · Soʻz turkumi va chastota |  |
| [3-3](03-3_korean_konlpy.uz.html) | Koreys tili maʼlumotlarini tahlil qilish | Koreys tilining oʻziga xosligi · Tahlilchini tanlash · Korpus va lugʻat | Boshqaruv paneli · bellashuv |
| [4-1](04-1_embedding_overview.uz.html) | So'z embeddingi: umumiy koʻrinish | One-hot va vektor · Siyrak va zich · 4 bosqich va e'tibor |  |
| [4-2](04-2_tf_idf.uz.html) | Chastota tahlili va TF-IDF | Chastota tahlili · TF-IDF · Ogʻirlikni sozlash va cheklovlar | Boshqaruv paneli · bellashuv |
| [4-3](04-3_topic_lda.uz.html) | Mavzuga asoslangan embedding | Embeddingning rivojlanishi · Mavzu modeli · Natijani talqin qilish |  |
| [5](05_midterm_review.uz.html) | **Oraliq xulosa va test** · Dars savollari · Amaliy hisob-kitoblar, 4 ta masala | — | — |
| [6-1](06-1_word2vec_overview.uz.html) | Word2Vec haqida umumiy ma'lumot | Taqsimot gipotezasi · Oʻrganish printsipi · Vektor amallari |  |
| [6-2](06-2_vector_visualization.uz.html) | Soʻz vektorlarini vizualizatsiya qilish | Embedding fazosi · PCA · t-SNE va siljish (bias) |  |
| [6-3](06-3_similarity.uz.html) | Soʻzlar oʻxshashligini oʻlchash | O'xshashlik kerak bo'lgan joylar · O'xshashlik · Boshqa usullar va cheklovlar | Boshqaruv paneli · bellashuv |
| [7-1](07-1_nlp_ai_models.uz.html) | Tasniflash/regressiya va baholash | Tasniflash va regressiya · Vektorlash va model · Tasniflash va baholash | Boshqaruv paneli |
| [7-2](07-2_rnn_lstm.uz.html) | RNN va LSTM | Neyron tarmoq asoslari · RNN va gradiyent yoʻqolishi · RNN va LSTM | Bellashuv |
| [7-3](07-3_seq2seq.uz.html) | Seq2Seq va matn generatsiyasi | Seq2Seq tuzilishi · Seq2Seq · Oʻqitish va baholash |  |
| [8-1](08-1_seq2seq_limits.uz.html) | Seq2Seq cheklovlari va yaxshilash | Modellarning rivoji · Cheklovlar va yaxshilash · Yechimlarni juftlash |  |
| [8-2](08-2_attention.uz.html) | Attention mexanizmi | Q·K·V · Attention · Baholash va izohlash | Boshqaruv paneli |
| [8-3](08-3_transformer.uz.html) | Transformer | Transformer tuzilishi · Transformer · Pozitsion kodlash | Bellashuv |
| [9-1](09-1_modern_lm_overview.uz.html) | Zamonaviy til modellari haqida umumiy ma'lumot | Til modellarining rivoji · GPT va BERT · Boshqa modellar va qoʻllanilishi |  |
| [9-2](09-2_transfer_prompt.uz.html) | Uzatish o'rganish va prompt | Transfer learning · Hugging Face · Transfer learning va prompt | Boshqaruv paneli · bellashuv |
| [9-3](09-3_llm_rag.uz.html) | LLM va RAG | LLM va xizmatlar · Sohaga moslashtirish · LLM va RAG |  |
| [10](10_final_review.uz.html) | **Yakuniy xulosa va test** · Dars savollari · Amaliy hisob-kitoblar, 4 ta masala | — | — |

## Bosh sahifa — Soʻz qishlogʻi (piksel muqova)

Har bir sahifaning bosh qismi 16-bitli RPG piksel-art muqovasidan iborat. Butun seriya bitta RPG qishloq — «Soʻz qishlogʻi»dir: asl kursning har bir mashgʻuloti bitta hudud, har bir oʻquv sahifasi esa bitta bino. Mundarija qishloq kirish joyi, 5-mashgʻulot markaziy maydon, 10-mashgʻulot tepalikdagi kuzatuv minorasi. Muqova uchun prompt: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Har bir sahifada nimalar bor

- Birinchi marta kelganlar uchun 3 qatorli xulosa, ingliz qisqartmalari izohi
- Qism uchta: Olib ketadigan bitta narsa → Nega aynan shu usul ishlatiladi / Yordamchi o'rniga so'raydigan formula (yig'iladi) → Kundalik hayotda → Bosqichma-bosqich suhbat → Tajriba → Yechim va cheklovlar → Tekshiruv testi (AI baholaydigan savollar bilan)
- Har bir mashgʻulot uchun bitta dashbord va bitta bellashuv (tegishli sahifada), bilimlar indeksi hamda ontologiya va bibliografiya toʻplami (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS)
- Barcha tajriba ma'lumotlari tasodifiy urugʻi qat'iy belgilangan tushuntirish modellaridir. Asl ma'lumotlardan farq qilgan joylar har bir sahifa pastki qismida ko'rsatilgan.

## Yig'ish

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Manba: Ahn Sangsun, «Sun'iy intellekt va tabiiy tilni qayta ishlash», 1–8-mashgʻulotlar storyboard va matnlari (2025, v1.0). Tekshiruv yozuvi: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Matn · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari — qahramon nomlari, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli.

---

<a id="ru"></a>

# Искусственный интеллект и анализ данных на естественном языке — лабораторное пояснение

![Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот в лаборатории на белом фоне вокруг карточек со словами — обложка серии](assets/og_series.jpg)

> Как научить машину не просто «слышать» человеческую речь, а «понимать» её — и в какой последовательности это делать?

Серия страниц-пояснений для непрофессионалов, переработанная из курса «Обработка естественного языка с помощью ИИ — Искусственный интеллект и анализ данных на естественном языке», уроки 1–8. 24 учебных содержания из конспекта (по три на урок) разложены **по одной странице на каждое**, а на каждой странице три раздела — почти всё содержание конспекта сохранено. На уроках 5 (промежуточный) и 10 (итоговый) добавлены резюме и тест. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в поединках судьями выступают стажёры Сия и Моа.

- **Открыть:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html
- Номер страницы «n-k» = n-й урок, k-е учебное содержание. Занятия 5–8 исходного курса — это уроки 6–9 серии.

## Язык

Серию можно читать на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли переводную ссылку, она откроется как есть.
- Можно добавить `?lang=en` к адресу, чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Структура (24 страницы + 2 страницы итогов + оглавление)

| Страница | Учебное содержание | Разделы ①②③ | Дополнительно |
|---|---|---|---|
| [1-1](01-1_ai_models.ru.html) | Модели ИИ и анализ естественного языка | Суждение и распознавание · правила и обучение · глубокое обучение и язык | Панель · поединки |
| [1-2](01-2_nl_data_features.ru.html) | Особенности данных на естественном языке | Структурированные и неструктурированные данные · данные естественного языка · разнообразие и изменчивость |  |
| [1-3](01-3_business_cases.ru.html) | Бизнес-примеры | Новости и общественное мнение · анализ тональности · ChatGPT и работа |  |
| [2-1](02-1_analysis_process.ru.html) | Процесс анализа | Сбор · проверка · предобработка | Поединок |
| [2-2](02-2_tools_environment.ru.html) | Среда разработки и инструменты | Библиотеки Python · R и пакеты · IDE и визуализация |  |
| [2-3](02-3_models_methods.ru.html) | Модели и методы анализа | Развитие NLP · языковые модели · статистика и глубокое обучение | Панель |
| [3-1](03-1_morpheme_overview.ru.html) | Обзор морфемного анализа | Что такое обработка естественного языка · токенизация · стоп-слова и начальная форма |  |
| [3-2](03-2_english_nltk.ru.html) | Анализ английских данных | Введение в NLTK · практика предобработки английского · части речи и частотность |  |
| [3-3](03-3_korean_konlpy.ru.html) | Анализ корейских данных | Особенности корейского · выбор анализатора · корпуса и словари | Панель · поединки |
| [4-1](04-1_embedding_overview.ru.html) | Обзор векторных представлений слов | One-hot и векторы · разреженные и плотные · 4 этапа и соображения |  |
| [4-2](04-2_tf_idf.ru.html) | Анализ частот и TF-IDF | Частотный анализ · TF-IDF · настройка весов и ограничения | Панель · поединки |
| [4-3](04-3_topic_lda.ru.html) | Эмбеддинги на основе тем | Развитие эмбеддингов · тематические модели · интерпретация результатов |  |
| [5](05_midterm_review.ru.html) | **Итоговое резюме и тест** · вопросы к занятию · 4 расчётные задачи | — | — |
| [6-1](06-1_word2vec_overview.ru.html) | Word2Vec: обзор | Гипотеза распределения · принцип обучения · векторные операции |  |
| [6-2](06-2_vector_visualization.ru.html) | Визуализация векторов слов | Пространство эмбеддингов · PCA · t-SNE и смещение |  |
| [6-3](06-3_similarity.ru.html) | Измерение сходства слов | Где нужна мера сходства · сходство · сравнение и ограничения | Панель · поединки |
| [7-1](07-1_nlp_ai_models.ru.html) | Классификация, регрессия и оценка | Классификация против регрессии · векторизация и модель · классификация и оценка | Панель |
| [7-2](07-2_rnn_lstm.ru.html) | RNN и LSTM | Основы нейронных сетей · RNN и затухание градиента · RNN и LSTM | Поединок |
| [7-3](07-3_seq2seq.ru.html) | Seq2Seq и генерация текста | Структура Seq2Seq · Seq2Seq · обучение и оценка |  |
| [8-1](08-1_seq2seq_limits.ru.html) | Ограничения и улучшения Seq2Seq | Эволюция моделей · ограничения и улучшения · подбор пар решений |  |
| [8-2](08-2_attention.ru.html) | Механизм внимания | Q·K·V · внимание · оценка и интерпретация | Панель |
| [8-3](08-3_transformer.ru.html) | Трансформер | Структура трансформера · трансформер · позиционное кодирование | Поединок |
| [9-1](09-1_modern_lm_overview.ru.html) | Обзор современных языковых моделей | Рост языковых моделей · GPT и BERT · другие модели и применение |  |
| [9-2](09-2_transfer_prompt.ru.html) | Перенос обучения и промпты | Трансферное обучение · Hugging Face · трансферное обучение и промпты | Панель · поединки |
| [9-3](09-3_llm_rag.ru.html) | LLM и RAG | LLM и сервисы · предметная специализация · LLM и RAG |  |
| [10](10_final_review.ru.html) | **Итоговое резюме и тест за семестр** · вопросы к занятию · 4 расчётные задачи | — | — |

## Первый экран — Деревня Малгви (пиксельная обложка)

Первый экран каждой страницы — пиксель-арт обложка в стиле 16-битной RPG. Вся серия — это одна RPG-деревня «Деревня Малгви»: одно занятие исходного курса — один район, одна страница учебного материала — одно здание. Оглавление — вход в деревню, 5-е занятие — центральная площадь, 10-е — смотровая на холме. Промпты для обложки: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Что есть на каждой странице

- Для тех, кто впервые: краткое резюме в 3 строки и расшифровка английских аббревиатур
- Три части: одна вещь, которую стоит унести с собой → зачем нужен этот метод / формула, о которой спрашивает ассистент (свёрнута) → аналогия из быта → пошаговый диалог → эксперимент → разбор и ограничения → контрольный вопрос (включая вопросы с оценкой ИИ)
- К каждому занятию — одна панель и один поединок (на соответствующей странице), индекс знаний и пакет онтологии и библиографии (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS)
- Все экспериментальные данные — модели с фиксированным seed, созданные для объяснения. Где данные упрощены относительно оригинала, это указано в нижнем колонтитуле соответствующей страницы.

## Сборка

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Источник: Ahn Sangsun, «Обработка естественного языка с помощью ИИ», сценарии и конспекты занятий 1–8 (2025, v1.0). Журнал проверки: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Текст · Ahn Sangsun (www.ahnboat.xyz) · генеральный директор M-Robo — права на имена персонажей, их настройки и иллюстрации принадлежат Ahn Sangsun (лично).

---

<a id="vi"></a>

# Trí tuệ nhân tạo và phân tích dữ liệu ngôn ngữ tự nhiên — Giải thích phòng nghiên cứu

![Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot quanh các thẻ từ trong phòng thí nghiệm nền trắng — ảnh bìa chuỗi](assets/og_series.jpg)

> Muốn máy tính không chỉ “nghe” mà còn “hiểu” lời người, phải làm gì và theo thứ tự nào?

Đây là chuỗi **trang giải thích phòng nghiên cứu dành cho người không chuyên**, được làm lại từ bài giảng “Xử lý ngôn ngữ tự nhiên trong trí tuệ nhân tạo — Trí tuệ nhân tạo và phân tích dữ liệu ngôn ngữ tự nhiên” chương 1–8. Gồm 24 học liệu từ giáo trình (3 mục mỗi chương), **mỗi mục một trang** và chia thành ba phần để bao quát gần như toàn bộ nội dung; chương 5 (giữa kỳ) và chương 10 (cuối kỳ) có tóm tắt và trắc nghiệm. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; trong phần đối đầu, thực tập sinh Sia và Moa làm trọng tài.

- **Xem ngay:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html
- Số trang “n-k” = mục học thứ k của chương n. Chương 5–8 của bài giảng gốc là chương 6–9 của chuỗi này.

## Ngôn ngữ

Chuỗi này có thể xem bằng bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Chọn ngôn ngữ ở menu trên cùng, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tên tệp của bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (24 trang + 2 trang tóm tắt + mục lục)

| Trang | Mục học | Phần ①②③ | Còn có |
|---|---|---|---|
| [1-1](01-1_ai_models.vi.html) | Phân tích mô hình AI và ngôn ngữ tự nhiên | Phán đoán và nhận diện · Quy tắc và học máy · Học sâu và ngôn ngữ tự nhiên | Bảng điều khiển · Đối đầu |
| [1-2](01-2_nl_data_features.vi.html) | Đặc điểm của dữ liệu ngôn ngữ tự nhiên | Dữ liệu có cấu trúc và phi cấu trúc · Dữ liệu ngôn ngữ tự nhiên · Đa dạng và thay đổi |  |
| [1-3](01-3_business_cases.vi.html) | Các trường hợp ứng dụng trong kinh doanh | Tin tức và dư luận · Phân tích cảm xúc · ChatGPT và công việc |  |
| [2-1](02-1_analysis_process.vi.html) | Quy trình phân tích | Thu thập · kiểm chứng · kiểm chứng và tiền xử lý | Đối đầu |
| [2-2](02-2_tools_environment.vi.html) | Môi trường và công cụ phát triển | Thư viện Python · R và các gói · IDE và trực quan hóa |  |
| [2-3](02-3_models_methods.vi.html) | Mô hình và phương pháp phân tích | Sự phát triển của NLP · Mô hình ngôn ngữ · Thống kê và học sâu | Bảng điều khiển |
| [3-1](03-1_morpheme_overview.vi.html) | Tổng quan phân tích hình thái | Xử lý ngôn ngữ tự nhiên là gì · Tách từ · Từ dừng và dạng gốc |  |
| [3-2](03-2_english_nltk.vi.html) | Phân tích dữ liệu tiếng Anh | Giới thiệu NLTK · Thực hành tiền xử lý tiếng Anh · Từ loại và tần suất |  |
| [3-3](03-3_korean_konlpy.vi.html) | Phân tích dữ liệu tiếng Hàn | Đặc thù của tiếng Hàn · Chọn bộ phân tích · Kho ngữ liệu và từ điển | Bảng điều khiển · Đối đầu |
| [4-1](04-1_embedding_overview.vi.html) | Tổng quan embedding từ | One-hot và vector · Thưa và đặc · 4 bước và điểm cần lưu ý |  |
| [4-2](04-2_tf_idf.vi.html) | Phân tích tần suất và TF-IDF | Phân tích tần suất · TF-IDF · Điều chỉnh trọng số và giới hạn | Bảng điều khiển · Đối đầu |
| [4-3](04-3_topic_lda.vi.html) | Embedding dựa trên chủ đề | Sự phát triển của nhúng · Mô hình chủ đề · Diễn giải kết quả |  |
| [5](05_midterm_review.vi.html) | **Tóm tắt giữa kỳ và câu hỏi ôn tập** · 4 câu tính toán nghiệp vụ theo giáo trình | — | — |
| [6-1](06-1_word2vec_overview.vi.html) | Tổng quan Word2Vec | Giả thuyết phân bố · nguyên lý học · phép toán trên vector |  |
| [6-2](06-2_vector_visualization.vi.html) | Trực quan hóa vector từ | Không gian embedding · PCA · t-SNE và độ lệch |  |
| [6-3](06-3_similarity.vi.html) | Đo độ tương đồng giữa các từ | Nơi cần đến độ tương đồng · độ tương đồng · so sánh và giới hạn | Bảng điều khiển · Đối đầu |
| [7-1](07-1_nlp_ai_models.vi.html) | Phân loại·hồi quy và đánh giá | Phân loại và hồi quy · vector hóa và mô hình · phân loại và đánh giá | Bảng điều khiển |
| [7-2](07-2_rnn_lstm.vi.html) | RNN và LSTM | Nền tảng mạng nơ-ron · RNN và suy biến gradient · RNN và LSTM | Đối đầu |
| [7-3](07-3_seq2seq.vi.html) | Seq2Seq và sinh văn bản | Cấu trúc Seq2Seq · Seq2Seq · học và đánh giá |  |
| [8-1](08-1_seq2seq_limits.vi.html) | Giới hạn và cải tiến của Seq2Seq | Sự tiến hóa của mô hình · giới hạn và cải thiện · ghép cặp giải pháp |  |
| [8-2](08-2_attention.vi.html) | Cơ chế chú ý | Q·K·V · chú ý · đánh giá và diễn giải | Bảng điều khiển |
| [8-3](08-3_transformer.vi.html) | Transformer | Cấu trúc Transformer · Transformer · mã hóa vị trí | Đối đầu |
| [9-1](09-1_modern_lm_overview.vi.html) | Tổng quan mô hình ngôn ngữ mới nhất | Sự phát triển của mô hình ngôn ngữ · GPT và BERT · các mô hình khác và ứng dụng |  |
| [9-2](09-2_transfer_prompt.vi.html) | Học chuyển giao và prompt | Học chuyển giao · Hugging Face · học chuyển giao và prompt | Bảng điều khiển · Đối đầu |
| [9-3](09-3_llm_rag.vi.html) | LLM và RAG | LLM và dịch vụ · chuyên biệt hóa theo lĩnh vực · LLM và RAG |  |
| [10](10_final_review.vi.html) | **Tóm tắt cuối kỳ và câu hỏi ôn tập** · 4 câu tính toán nghiệp vụ theo giáo trình | — | — |

## Màn hình đầu — Làng Malgwi (bìa pixel)

Màn hình đầu của mỗi trang là bìa pixel art RPG 16-bit. Toàn bộ loạt bài là một ngôi làng RPG duy nhất, "Làng Malgwi": mỗi buổi học gốc là một khu, mỗi trang nội dung học là một ngôi nhà. Mục lục là cổng làng, buổi 5 là quảng trường trung tâm, buổi 10 là đài quan sát trên đồi. Prompt tạo bìa: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Những gì có trong mỗi trang

- Tóm tắt 3 dòng cho người mới, giải thích các từ viết tắt tiếng Anh
- Ba phần: một điều cần mang theo → vì sao dùng cách này / công thức trợ lý hỏi thay (thu gọn) → ví von đời thường → hội thoại theo bước → thí nghiệm → lời giải và giới hạn → câu hỏi kiểm tra (có câu hỏi đánh giá bằng AI)
- Mỗi buổi có 1 bảng điều khiển và 1 trận đối đầu (ở trang tương ứng), chỉ mục tri thức và gói bản thể học · thư mục (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS)
- Mọi dữ liệu thí nghiệm là mô hình minh họa với seed cố định. Những chỗ khác với dữ liệu gốc đã được ghi ở chân trang của từng trang.

## Bản dựng

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Nguồn: An Sangsun, "Xử lý ngôn ngữ tự nhiên bằng trí tuệ nhân tạo", kịch bản và bản thảo bài giảng buổi 1~8 (2025, v1.0). Hồ sơ rà soát: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Văn bản · An Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo — Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về An Sangsun (cá nhân).

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 人工知能と自然言語データ分析 — 研究室解説

![博士、助手（ハル）、ショウジョウバエ研究員、アバボットが白い背景の研究室で単語カードを囲むシリーズ表紙](assets/og_series.jpg)

> 機械が人の言葉を「聞く」だけでなく「理解する」ようにするには、何を、どんな順番で行えばよいのか？

講義「人工知能 自然言語処理 — 人工知能と自然言語データ分析」第1〜8回を、**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。教材の学習内容24項目（回ごとに3つ）を**1ページずつ**、ページごとに3つのパートに展開し、教材の内容をほぼすべて収めました。第5回（中間）・第10回（期末）には要約整理とクイズを入れています。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を務めます。

- **すぐ見る：** https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html
- ページ番号「n-k」= n回目の k番目の学習内容。元の講義の第5〜8回はこのシリーズの第6〜9回です。

## 言語

このシリーズは韓国語の原本と外国語版6言語で読むことができます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選んでください。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（24ページ + 要約2ページ + 目次）

| ページ | 学習内容 | パート ①②③ | さらに充実 |
|---|---|---|---|
| [1-1](01-1_ai_models.ja.html) | AIモデルと自然言語分析 | 判断と認識 · ルールと学習 · 深層学習と自然言語 | ダッシュボード · 対決 |
| [1-2](01-2_nl_data_features.ja.html) | 自然言語データの特徴 | 構造化と非構造化 · 自然言語データ · 多様性と変化 |  |
| [1-3](01-3_business_cases.ja.html) | ビジネス活用事例 | ニュースと世論 · 感情分析 · ChatGPTと仕事 |  |
| [2-1](02-1_analysis_process.ja.html) | 分析プロセス | 収集 · 検証 · 検証・前処理 | 対決 |
| [2-2](02-2_tools_environment.ja.html) | 開発環境とツール | Pythonライブラリ · RとパッケージIDEと可視化 |  |
| [2-3](02-3_models_methods.ja.html) | 分析モデルと方法論 | NLPの発展 · 言語モデル · 統計と深層学習 | ダッシュボード |
| [3-1](03-1_morpheme_overview.ja.html) | 形態素分析の概要 | 自然言語処理とは · トークン化 · ストップワードと原形 |  |
| [3-2](03-2_english_nltk.ja.html) | 英語データ分析 | NLTKの紹介 · 英語の前処理実習 · 品詞と頻度 |  |
| [3-3](03-3_korean_konlpy.ja.html) | 韓国語データ分析 | 韓国語の特殊性 · 分析器の選び方 · コーパスと辞書 | ダッシュボード · 対決 |
| [4-1](04-1_embedding_overview.ja.html) | 単語埋め込みの概要 | ワンホットとベクトル · スパースと密 · 4段階と考慮事項 |  |
| [4-2](04-2_tf_idf.ja.html) | 頻度分析とTF-IDF | 頻度分析 · TF-IDF · 重み調整と限界 | ダッシュボード · 対決 |
| [4-3](04-3_topic_lda.ja.html) | トピックベースの埋め込み | 埋め込みの発展 · トピックモデル · 結果の解釈 |  |
| [5](05_midterm_review.ja.html) | **中間まとめとクイズ** · 教材問題 · 業務計算4問 | — | — |
| [6-1](06-1_word2vec_overview.ja.html) | Word2Vec 概要 | 分布仮説・学習原理・ベクトル演算 |  |
| [6-2](06-2_vector_visualization.ja.html) | 単語ベクトルの可視化 | 埋め込み空間・PCA・t-SNEとバイアス |  |
| [6-3](06-3_similarity.ja.html) | 単語の類似度測定 | 類似度が必要な場面・類似度・他の手法と限界 | ダッシュボード · 対決 |
| [7-1](07-1_nlp_ai_models.ja.html) | 分類・回帰と評価 | 分類対回帰・ベクトル化とモデル・分類と評価 | ダッシュボード |
| [7-2](07-2_rnn_lstm.ja.html) | RNNとLSTM | ニューラルネットワーク基礎・RNNと勾配消失・RNNとLSTM | 対決 |
| [7-3](07-3_seq2seq.ja.html) | Seq2Seqとテキスト生成 | Seq2Seq構造・Seq2Seq・学習と評価 |  |
| [8-1](08-1_seq2seq_limits.ja.html) | Seq2Seq の限界と改善 | モデルの進化・限界と改善・改善策の組み合わせ |  |
| [8-2](08-2_attention.ja.html) | アテンション機構 | Q・K・V・アテンション・評価と解釈 | ダッシュボード |
| [8-3](08-3_transformer.ja.html) | Transformer | Transformer構造・Transformer・ポジショナルエンコーディング | 対決 |
| [9-1](09-1_modern_lm_overview.ja.html) | 最新言語モデルの概要 | 言語モデルの成長・GPTとBERT・その他のモデルと用途 |  |
| [9-2](09-2_transfer_prompt.ja.html) | 転移学習とプロンプト | 転移学習・Hugging Face・転移学習とプロンプト | ダッシュボード · 対決 |
| [9-3](09-3_llm_rag.ja.html) | LLMとRAG | LLMとサービス・ドメイン特化・LLMとRAG |  |
| [10](10_final_review.ja.html) | **期末まとめとクイズ** · 教材問題 · 業務計算4問 | — | — |

## 最初の画面 — 言葉の村（ピクセル表紙）

どのページの最初の画面も16ビットRPGのピクセルアート表紙です。シリーズ全体が一つのRPGの村「言葉の村」で、元の講義の1回が1つのエリア、学習内容の1ページが1軒の建物です。目次は村の入口、5回目は中央広場、10回目は丘の上の展望台です。表紙のプロンプト：[docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## 各ページに含まれるもの

- 初めての方への3行要約、英語略語の説明
- セクション3つ：持ち帰る一つのこと → なぜこの方法を使うのか / 助手が代わりに尋ねる数式（折りたたみ） → 日常でいえば → 段階的な対話 → 実験 → 解説・限界 → 確認クイズ（AI判断問題を含む）
- 各回にダッシュボード1つ・対決1戦（該当ページ）、知識索引とオントロジー・書誌パッケージ（JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS）
- すべての実験データは乱数シードを固定した説明用モデルです。原データと異なる扱いをした箇所は各ページのフッターに明記しています。

## ビルド

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

出典：安相善（アン・サンソン）「人工知能の自然言語処理」第1〜8回講義ストーリーボード・原稿（2025、v1.0）。レビュー記録：[docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

文・安相善（www.ahnboat.xyz）・株式会社M-Robo 代表 — キャラクター名・設定・絵の著作権は安相善（個人）に帰属します。

---

<a id="en"></a>

# Artificial Intelligence and Natural Language Data Analysis — Lab Commentary

![Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot surrounding word cards in a white-background lab, the series cover](assets/og_series.jpg)

> How do we make a machine not just "hear" human language but "understand" it, and in what order should we do that?

This series reworks the lecture "Artificial Intelligence Natural Language Processing — Artificial Intelligence and Natural Language Data Analysis" (sessions 1–8) into **lab explainer pages for non-specialist readers**. The 24 learning topics in the textbook (three per session) each get **one page**, with three sections per page, covering nearly all the textbook content. Sessions 5 (midterm) and 10 (final) include summaries and quizzes. The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot host the explanations; in the showdowns, interns Sia and Moa act as referees.

- **Open it:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html
- Page number "n-k" = the k-th learning topic of session n. Original sessions 5–8 are sessions 6–9 of this series.

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps that edition.
- Append `?lang=en`, for example, to the address to open it in that language directly.
- Translated files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (24 pages + 2 summary pages + contents)

| Page | Learning topic | Sections ①②③ | Extras |
|---|---|---|---|
| [1-1](01-1_ai_models.en.html) | AI Models and Natural Language Analysis | Judgment and recognition · rules and learning · deep learning and natural language | Dashboard · showdown |
| [1-2](01-2_nl_data_features.en.html) | Characteristics of natural language data | Structured vs. unstructured · natural language data · diversity and change |  |
| [1-3](01-3_business_cases.en.html) | Business use cases | News and public opinion · sentiment analysis · ChatGPT and work |  |
| [2-1](02-1_analysis_process.en.html) | Analysis process | Collection · verification · verification and preprocessing | Showdown |
| [2-2](02-2_tools_environment.en.html) | Development environment and tools | Python libraries · R and packages · IDEs and visualization |  |
| [2-3](02-3_models_methods.en.html) | Analysis models and methods | History of NLP · language models · statistics vs. deep learning | Dashboard |
| [3-1](03-1_morpheme_overview.en.html) | Morpheme analysis overview | What is NLP · tokenization · stopwords and base forms |  |
| [3-2](03-2_english_nltk.en.html) | English data analysis | Introduction to NLTK · English preprocessing practice · parts of speech and frequency |  |
| [3-3](03-3_korean_konlpy.en.html) | Korean Data Analysis | Features of Korean · choosing an analyzer · corpora and dictionaries | Dashboard · showdown |
| [4-1](04-1_embedding_overview.en.html) | Word embedding overview | One-hot and vectors · sparse vs. dense · four steps and considerations |  |
| [4-2](04-2_tf_idf.en.html) | Frequency analysis and TF-IDF | Frequency analysis · TF-IDF · weight tuning and limits | Dashboard · showdown |
| [4-3](04-3_topic_lda.en.html) | Topic-Based Embedding | Evolution of embeddings · topic models · interpreting results |  |
| [5](05_midterm_review.en.html) | **Mid-term summary and quiz** · Course questions · 4 applied calculation problems | — | — |
| [6-1](06-1_word2vec_overview.en.html) | Word2Vec overview | Distributional hypothesis · learning principle · vector arithmetic |  |
| [6-2](06-2_vector_visualization.en.html) | Visualizing word vectors | Embedding space · PCA · t-SNE and bias |  |
| [6-3](06-3_similarity.en.html) | Measuring word similarity | Where similarity is needed · similarity · comparison and limits | Dashboard · showdown |
| [7-1](07-1_nlp_ai_models.en.html) | Classification, regression, and evaluation | Classification vs. regression · vectorization and models · classification and evaluation | Dashboard |
| [7-2](07-2_rnn_lstm.en.html) | RNN and LSTM | Neural network basics · RNN and vanishing gradients · RNN and LSTM | Showdown |
| [7-3](07-3_seq2seq.en.html) | Seq2Seq and text generation | Seq2Seq structure · Seq2Seq · training and evaluation |  |
| [8-1](08-1_seq2seq_limits.en.html) | Limits of Seq2Seq and improvements | Evolution of models · limits and improvements · matching remedies |  |
| [8-2](08-2_attention.en.html) | Attention mechanism | Q, K, V · attention · evaluation and interpretation | Dashboard |
| [8-3](08-3_transformer.en.html) | Transformer | Transformer structure · Transformer · positional encoding | Showdown |
| [9-1](09-1_modern_lm_overview.en.html) | Overview of modern language models | Growth of language models · GPT and BERT · other models and uses |  |
| [9-2](09-2_transfer_prompt.en.html) | Transfer learning and prompting | Transfer learning · Hugging Face · transfer learning and prompting | Dashboard · showdown |
| [9-3](09-3_llm_rag.en.html) | LLM and RAG | LLMs and services · domain specialization · LLMs and RAG |  |
| [10](10_final_review.en.html) | **Final summary and quiz** · Course questions · 4 applied calculation problems | — | — |

## Front screen — Malgwi Village (pixel cover)

The front screen of every page is a 16-bit RPG pixel-art cover. The whole series is one RPG village, "Malgwi Village." One lecture session of the original course is one district, and one study page is one building. The table of contents is the village entrance, Session 5 is the central square, and Session 10 is the hilltop lookout. Cover prompt: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## What each page contains

- A 3-line summary for first-time readers, and an explanation of English abbreviations
- Three sections: one takeaway → why this method is used / formulas the assistant asks about (collapsed) → in everyday terms → step-by-step dialogue → experiment → solution and limits → check quiz (including AI-judged items)
- Each session has one dashboard and one showdown match (on that page), plus a knowledge index and an ontology & bibliography package (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS).
- All experimental data are explanatory models with fixed seeds. Where they differ from the original data, this is noted in the footer of each page.

## Build

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Source: Ahn Sangsun, "Artificial Intelligence Natural Language Processing," storyboards and scripts for lectures 1–8 (2025, v1.0). Review record: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc. — Copyright in the character names, settings, and illustrations belongs to Ahn Sangsun (individually).

---

<a id="zh"></a>

# 人工智能与自然语言数据分析——实验室讲解

![博士、助手（Haru）、果蝇研究员、算盘宝在白色背景实验室里围着单词卡的系列封面](assets/og_series.jpg)

> 机器不只是“听见”人的话，而是要“听懂”它，需要先做什么、按什么顺序来做？

本系列是把课程《人工智能自然语言处理 — 人工智能与自然语言数据分析》第1–8讲改写成**面向非专业读者的实验室解说页面**。教案的24个学习内容（每讲3个）各做成**一页**，每页用三个部分展开，几乎涵盖教案全部内容，并在第5讲（期中）与第10讲（期末）加入总结和测验。由博士、助手（Haru）、果蝇研究员和算盘宝主持，对决环节由实习生西娅、茉雅担任裁判。

- **直接查看：** https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html
- 页码「n-k」= 第n讲的第k个学习内容。原课程第5–8讲即本系列的第6–9讲。

## 语言

本系列提供韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## 结构（24页 + 总结2页 + 目录）

| 页 | 学习内容 | 部分 ①②③ | 其他内容 |
|---|---|---|---|
| [1-1](01-1_ai_models.zh.html) | AI 模型与自然语言分析 | 判断与识别 · 规则与学习 · 深度学习与自然语言 | 仪表盘 · 对决 |
| [1-2](01-2_nl_data_features.zh.html) | 自然语言数据的特点 | 结构化与非结构化 · 自然语言数据 · 多样性与变化 |  |
| [1-3](01-3_business_cases.zh.html) | 商业应用案例 | 新闻与舆情 · 情感分析 · ChatGPT 与工作 |  |
| [2-1](02-1_analysis_process.zh.html) | 分析流程 | 收集 · 验证 · 验证·预处理 | 对决 |
| [2-2](02-2_tools_environment.zh.html) | 开发环境与工具 | Python 库 · R 与包 · IDE 与可视化 |  |
| [2-3](02-3_models_methods.zh.html) | 分析模型与方法论 | NLP 的发展 · 语言模型 · 统计与深度学习 | 仪表盘 |
| [3-1](03-1_morpheme_overview.zh.html) | 词素分析概述 | 什么是自然语言处理 · 分词 · 停用词与词形还原 |  |
| [3-2](03-2_english_nltk.zh.html) | 英文数据分析 | NLTK 简介 · 英文预处理实践 · 词性与词频 |  |
| [3-3](03-3_korean_konlpy.zh.html) | 韩文数据分析 | 韩文的特殊性 · 选择分析器 · 语料库与词典 | 仪表盘 · 对决 |
| [4-1](04-1_embedding_overview.zh.html) | 词嵌入概述 | One-hot 与向量 · 稀疏与稠密 · 四步与注意事项 |  |
| [4-2](04-2_tf_idf.zh.html) | 词频分析与 TF-IDF | 词频分析 · TF-IDF · 权重调整与局限 | 仪表盘 · 对决 |
| [4-3](04-3_topic_lda.zh.html) | 基于主题的嵌入 | 嵌入的发展 · 主题模型 · 结果解读 |  |
| [5](05_midterm_review.zh.html) | **期中总结与测验** · 教案题目 · 业务计算 4 题 | — | — |
| [6-1](06-1_word2vec_overview.zh.html) | Word2Vec 概述 | 分布假设 · 学习原理 · 向量运算 |  |
| [6-2](06-2_vector_visualization.zh.html) | 词向量的可视化 | 嵌入空间 · PCA · t-SNE 与偏置 |  |
| [6-3](06-3_similarity.zh.html) | 词语相似度的测量 | 需要相似度的场合 · 相似度 · 其他方法与局限 | 仪表盘 · 对决 |
| [7-1](07-1_nlp_ai_models.zh.html) | 分类·回归与评估 | 分类与回归 · 向量化与模型 · 分类与评估 | 仪表盘 |
| [7-2](07-2_rnn_lstm.zh.html) | RNN 与 LSTM | 神经网络基础 · RNN 与梯度消失 · RNN 与 LSTM | 对决 |
| [7-3](07-3_seq2seq.zh.html) | Seq2Seq 与文本生成 | Seq2Seq 结构 · Seq2Seq · 训练与评估 |  |
| [8-1](08-1_seq2seq_limits.zh.html) | Seq2Seq 的局限与改进 | 模型的演进 · 局限与改进 · 改进措施配对 |  |
| [8-2](08-2_attention.zh.html) | 注意力机制 | Q·K·V · 注意力 · 评估与解释 | 仪表盘 |
| [8-3](08-3_transformer.zh.html) | Transformer | Transformer 结构 · Transformer · 位置编码 | 对决 |
| [9-1](09-1_modern_lm_overview.zh.html) | 最新语言模型概览 | 语言模型的发展 · GPT 与 BERT · 其他模型与用途 |  |
| [9-2](09-2_transfer_prompt.zh.html) | 迁移学习与提示词 | 迁移学习 · Hugging Face · 迁移学习·提示 | 仪表盘 · 对决 |
| [9-3](09-3_llm_rag.zh.html) | LLM 与 RAG | LLM 与服务 · 领域专用 · LLM 与 RAG |  |
| [10](10_final_review.zh.html) | **期末总结与测验** · 教案题目 · 业务计算 4 题 | — | — |

## 首页 — 话语村（像素封面）

每一页的首页都是 16 位 RPG 像素风封面。整个系列是同一个 RPG 村庄「话语村」，原课程的每一讲是一个街区，每一节学习内容是一座建筑。目录是村口，第 5 讲是中央广场，第 10 讲是山坡上的瞭望台。封面提示词：[docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## 每页包含的内容

- 给初次到访者的 3 句话摘要，英文缩写解释
- 三个部分：应带走的一点 → 为什么用这种方法 / 助手代为提问的公式（可折叠） → 用日常来比喻 → 分步对话 → 实验 → 解答与局限 → 确认测验（含 AI 判断题）
- 每讲 1 个仪表板、1 场对决（对应该页），知识索引与本体·文献包（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS）
- 所有实验数据均为固定随机种子的说明用模型。与原始数据不同之处已在各页页脚注明。

## 构建

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

资料：安商善（Ahn Sangsun），《人工智能自然语言处理》第 1–8 讲课程分镜稿与讲稿（2025，v1.0）。审阅记录：[docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

文 · Ahn Sangsun (www.ahnboat.xyz) · M-Robo 公司 CEO — 角色名称、设定与图像的著作权归 Ahn Sangsun（个人）所有。

---

<a id="ja"></a>

# 人工知能と自然言語データ分析 — 研究室解説

![博士、助手（ハル）、ショウジョウバエ研究員、アバボットが白い背景の研究室で単語カードを囲むシリーズ表紙](assets/og_series.jpg)

> 機械が人の言葉を「聞く」だけでなく「理解する」ようにするには、何を、どんな順番で行えばよいのか？

講義「人工知能 自然言語処理 — 人工知能と自然言語データ分析」第1〜8回を、**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。教材の学習内容24項目（回ごとに3つ）を**1ページずつ**、ページごとに3つのパートに展開し、教材の内容をほぼすべて収めました。第5回（中間）・第10回（期末）には要約整理とクイズを入れています。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を務めます。

- **すぐ見る：** https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html
- ページ番号「n-k」= n回目の k番目の学習内容。元の講義の第5〜8回はこのシリーズの第6〜9回です。

## 言語

このシリーズは韓国語の原本と外国語版6言語で読むことができます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選んでください。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（24ページ + 要約2ページ + 目次）

| ページ | 学習内容 | パート ①②③ | さらに充実 |
|---|---|---|---|
| [1-1](01-1_ai_models.ja.html) | AIモデルと自然言語分析 | 判断と認識 · ルールと学習 · 深層学習と自然言語 | ダッシュボード · 対決 |
| [1-2](01-2_nl_data_features.ja.html) | 自然言語データの特徴 | 構造化と非構造化 · 自然言語データ · 多様性と変化 |  |
| [1-3](01-3_business_cases.ja.html) | ビジネス活用事例 | ニュースと世論 · 感情分析 · ChatGPTと仕事 |  |
| [2-1](02-1_analysis_process.ja.html) | 分析プロセス | 収集 · 検証 · 検証・前処理 | 対決 |
| [2-2](02-2_tools_environment.ja.html) | 開発環境とツール | Pythonライブラリ · RとパッケージIDEと可視化 |  |
| [2-3](02-3_models_methods.ja.html) | 分析モデルと方法論 | NLPの発展 · 言語モデル · 統計と深層学習 | ダッシュボード |
| [3-1](03-1_morpheme_overview.ja.html) | 形態素分析の概要 | 自然言語処理とは · トークン化 · ストップワードと原形 |  |
| [3-2](03-2_english_nltk.ja.html) | 英語データ分析 | NLTKの紹介 · 英語の前処理実習 · 品詞と頻度 |  |
| [3-3](03-3_korean_konlpy.ja.html) | 韓国語データ分析 | 韓国語の特殊性 · 分析器の選び方 · コーパスと辞書 | ダッシュボード · 対決 |
| [4-1](04-1_embedding_overview.ja.html) | 単語埋め込みの概要 | ワンホットとベクトル · スパースと密 · 4段階と考慮事項 |  |
| [4-2](04-2_tf_idf.ja.html) | 頻度分析とTF-IDF | 頻度分析 · TF-IDF · 重み調整と限界 | ダッシュボード · 対決 |
| [4-3](04-3_topic_lda.ja.html) | トピックベースの埋め込み | 埋め込みの発展 · トピックモデル · 結果の解釈 |  |
| [5](05_midterm_review.ja.html) | **中間まとめとクイズ** · 教材問題 · 業務計算4問 | — | — |
| [6-1](06-1_word2vec_overview.ja.html) | Word2Vec 概要 | 分布仮説・学習原理・ベクトル演算 |  |
| [6-2](06-2_vector_visualization.ja.html) | 単語ベクトルの可視化 | 埋め込み空間・PCA・t-SNEとバイアス |  |
| [6-3](06-3_similarity.ja.html) | 単語の類似度測定 | 類似度が必要な場面・類似度・他の手法と限界 | ダッシュボード · 対決 |
| [7-1](07-1_nlp_ai_models.ja.html) | 分類・回帰と評価 | 分類対回帰・ベクトル化とモデル・分類と評価 | ダッシュボード |
| [7-2](07-2_rnn_lstm.ja.html) | RNNとLSTM | ニューラルネットワーク基礎・RNNと勾配消失・RNNとLSTM | 対決 |
| [7-3](07-3_seq2seq.ja.html) | Seq2Seqとテキスト生成 | Seq2Seq構造・Seq2Seq・学習と評価 |  |
| [8-1](08-1_seq2seq_limits.ja.html) | Seq2Seq の限界と改善 | モデルの進化・限界と改善・改善策の組み合わせ |  |
| [8-2](08-2_attention.ja.html) | アテンション機構 | Q・K・V・アテンション・評価と解釈 | ダッシュボード |
| [8-3](08-3_transformer.ja.html) | Transformer | Transformer構造・Transformer・ポジショナルエンコーディング | 対決 |
| [9-1](09-1_modern_lm_overview.ja.html) | 最新言語モデルの概要 | 言語モデルの成長・GPTとBERT・その他のモデルと用途 |  |
| [9-2](09-2_transfer_prompt.ja.html) | 転移学習とプロンプト | 転移学習・Hugging Face・転移学習とプロンプト | ダッシュボード · 対決 |
| [9-3](09-3_llm_rag.ja.html) | LLMとRAG | LLMとサービス・ドメイン特化・LLMとRAG |  |
| [10](10_final_review.ja.html) | **期末まとめとクイズ** · 教材問題 · 業務計算4問 | — | — |

## 最初の画面 — 言葉の村（ピクセル表紙）

どのページの最初の画面も16ビットRPGのピクセルアート表紙です。シリーズ全体が一つのRPGの村「言葉の村」で、元の講義の1回が1つのエリア、学習内容の1ページが1軒の建物です。目次は村の入口、5回目は中央広場、10回目は丘の上の展望台です。表紙のプロンプト：[docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## 各ページに含まれるもの

- 初めての方への3行要約、英語略語の説明
- セクション3つ：持ち帰る一つのこと → なぜこの方法を使うのか / 助手が代わりに尋ねる数式（折りたたみ） → 日常でいえば → 段階的な対話 → 実験 → 解説・限界 → 確認クイズ（AI判断問題を含む）
- 各回にダッシュボード1つ・対決1戦（該当ページ）、知識索引とオントロジー・書誌パッケージ（JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS）
- すべての実験データは乱数シードを固定した説明用モデルです。原データと異なる扱いをした箇所は各ページのフッターに明記しています。

## ビルド

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

出典：安相善（アン・サンソン）「人工知能の自然言語処理」第1〜8回講義ストーリーボード・原稿（2025、v1.0）。レビュー記録：[docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

文・安相善（www.ahnboat.xyz）・株式会社M-Robo 代表 — キャラクター名・設定・絵の著作権は安相善（個人）に帰属します。

---

<a id="uz"></a>

# Sun'iy intellekt va tabiiy til maʼlumotlarini tahlil qilish — tadqiqot markazi izohi

![Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot oq fonli laboratoriyada soʻz kartochkalarini oʻrab turgan seriya muqovasi](assets/og_series.jpg)

> Mashina insон gapini «eshitib» qolmay, uni «tushunishi» uchun nimani va qanday tartibda qilish kerak?

Ushbu seriya «Sun'iy intellekt tabiiy tilni qayta ishlash — Sun'iy intellekt va tabiiy til maʼlumotlarini tahlil qilish» dars materialining 1–8-darslari asosida **nospetsialist oʻquvchilar uchun tadqiqot markazi izohi** koʻrinishida qayta yaratilgan. Dars materialidagi 24 ta oʻquv mazmuni (har darsda 3 tadan) **har bir betga bittadan**, har bet 3 ta qismga ajratilgan holda, dars mazmunining deyarli hammasi qamrab olingan; 5-dars (oraliq) va 10-dars (yakuniy) da xulosa va test berilgan. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot rahbarlik qiladi, bellashuvda stajyor Sia va Moa hakam boʻladi.

- **To'g'ridan-to'g'ri ochish:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html
- Bet raqami «n-k» = n-darsning k-chi oʻquv mazmuni. Asl kursning 5–8-darslari bu seriyada 6–9-darslar.

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tilidagi tarjimada koʻriladi.

- Tanlash usuli: sahifaning yuqorisidagi 🌐 til tanlash ro'yxati yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik almashish: koreys tilidagi sahifaga birinchi marta kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, shu tilda darhol ochiladi.
- Tilning fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To'g'ridan-to'g'ri ochish |
|---|---|---|
| 한국어 | `index.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma (24 bet + 2 bet xulosa + mundarija)

| Bet | Oʻquv mazmuni | Qismlar ①②③ | Qo'shimcha |
|---|---|---|---|
| [1-1](01-1_ai_models.uz.html) | AI modellari va tabiiy til tahlili | Qaror va tanib olish · Qoida va oʻrganish · Deep learning va tabiiy til | Boshqaruv paneli · bellashuv |
| [1-2](01-2_nl_data_features.uz.html) | Tabiiy til maʼlumotining xususiyatlari | Strukturalangan va strukturalanmagan · Tabiiy til maʼlumoti · Xilma-xillik va oʻzgarish |  |
| [1-3](01-3_business_cases.uz.html) | Biznesda qoʻllash misollari | Yangiliklar va jamoatchilik fikri · Sentiment tahlili · ChatGPT va ish |  |
| [2-1](02-1_analysis_process.uz.html) | Tahlil jarayoni | Yigʻish · tekshirish · tekshirish va qayta ishlash | Bellashuv |
| [2-2](02-2_tools_environment.uz.html) | Ishlab chiqish muhiti va vositalar | Python kutubxonalari · R va paketlar · IDE va vizualizatsiya |  |
| [2-3](02-3_models_methods.uz.html) | Tahlil modellari va metodologiya | NLPning rivojlanishi · Til modellari · Statistika va deep learning | Boshqaruv paneli |
| [3-1](03-1_morpheme_overview.uz.html) | Morfema tahlili: umumiy koʻrinish | Tabiiy tilni qayta ishlash nima · Tokenizatsiya · Toʻxtash soʻzlari va asliga qaytarish |  |
| [3-2](03-2_english_nltk.uz.html) | Ingliz tili ma’lumotlarini tahlil qilish | NLTKga kirish · Ingliz tili qayta ishlash amaliyoti · Soʻz turkumi va chastota |  |
| [3-3](03-3_korean_konlpy.uz.html) | Koreys tili maʼlumotlarini tahlil qilish | Koreys tilining oʻziga xosligi · Tahlilchini tanlash · Korpus va lugʻat | Boshqaruv paneli · bellashuv |
| [4-1](04-1_embedding_overview.uz.html) | So'z embeddingi: umumiy koʻrinish | One-hot va vektor · Siyrak va zich · 4 bosqich va e'tibor |  |
| [4-2](04-2_tf_idf.uz.html) | Chastota tahlili va TF-IDF | Chastota tahlili · TF-IDF · Ogʻirlikni sozlash va cheklovlar | Boshqaruv paneli · bellashuv |
| [4-3](04-3_topic_lda.uz.html) | Mavzuga asoslangan embedding | Embeddingning rivojlanishi · Mavzu modeli · Natijani talqin qilish |  |
| [5](05_midterm_review.uz.html) | **Oraliq xulosa va test** · Dars savollari · Amaliy hisob-kitoblar, 4 ta masala | — | — |
| [6-1](06-1_word2vec_overview.uz.html) | Word2Vec haqida umumiy ma'lumot | Taqsimot gipotezasi · Oʻrganish printsipi · Vektor amallari |  |
| [6-2](06-2_vector_visualization.uz.html) | Soʻz vektorlarini vizualizatsiya qilish | Embedding fazosi · PCA · t-SNE va siljish (bias) |  |
| [6-3](06-3_similarity.uz.html) | Soʻzlar oʻxshashligini oʻlchash | O'xshashlik kerak bo'lgan joylar · O'xshashlik · Boshqa usullar va cheklovlar | Boshqaruv paneli · bellashuv |
| [7-1](07-1_nlp_ai_models.uz.html) | Tasniflash/regressiya va baholash | Tasniflash va regressiya · Vektorlash va model · Tasniflash va baholash | Boshqaruv paneli |
| [7-2](07-2_rnn_lstm.uz.html) | RNN va LSTM | Neyron tarmoq asoslari · RNN va gradiyent yoʻqolishi · RNN va LSTM | Bellashuv |
| [7-3](07-3_seq2seq.uz.html) | Seq2Seq va matn generatsiyasi | Seq2Seq tuzilishi · Seq2Seq · Oʻqitish va baholash |  |
| [8-1](08-1_seq2seq_limits.uz.html) | Seq2Seq cheklovlari va yaxshilash | Modellarning rivoji · Cheklovlar va yaxshilash · Yechimlarni juftlash |  |
| [8-2](08-2_attention.uz.html) | Attention mexanizmi | Q·K·V · Attention · Baholash va izohlash | Boshqaruv paneli |
| [8-3](08-3_transformer.uz.html) | Transformer | Transformer tuzilishi · Transformer · Pozitsion kodlash | Bellashuv |
| [9-1](09-1_modern_lm_overview.uz.html) | Zamonaviy til modellari haqida umumiy ma'lumot | Til modellarining rivoji · GPT va BERT · Boshqa modellar va qoʻllanilishi |  |
| [9-2](09-2_transfer_prompt.uz.html) | Uzatish o'rganish va prompt | Transfer learning · Hugging Face · Transfer learning va prompt | Boshqaruv paneli · bellashuv |
| [9-3](09-3_llm_rag.uz.html) | LLM va RAG | LLM va xizmatlar · Sohaga moslashtirish · LLM va RAG |  |
| [10](10_final_review.uz.html) | **Yakuniy xulosa va test** · Dars savollari · Amaliy hisob-kitoblar, 4 ta masala | — | — |

## Bosh sahifa — Soʻz qishlogʻi (piksel muqova)

Har bir sahifaning bosh qismi 16-bitli RPG piksel-art muqovasidan iborat. Butun seriya bitta RPG qishloq — «Soʻz qishlogʻi»dir: asl kursning har bir mashgʻuloti bitta hudud, har bir oʻquv sahifasi esa bitta bino. Mundarija qishloq kirish joyi, 5-mashgʻulot markaziy maydon, 10-mashgʻulot tepalikdagi kuzatuv minorasi. Muqova uchun prompt: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Har bir sahifada nimalar bor

- Birinchi marta kelganlar uchun 3 qatorli xulosa, ingliz qisqartmalari izohi
- Qism uchta: Olib ketadigan bitta narsa → Nega aynan shu usul ishlatiladi / Yordamchi o'rniga so'raydigan formula (yig'iladi) → Kundalik hayotda → Bosqichma-bosqich suhbat → Tajriba → Yechim va cheklovlar → Tekshiruv testi (AI baholaydigan savollar bilan)
- Har bir mashgʻulot uchun bitta dashbord va bitta bellashuv (tegishli sahifada), bilimlar indeksi hamda ontologiya va bibliografiya toʻplami (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS)
- Barcha tajriba ma'lumotlari tasodifiy urugʻi qat'iy belgilangan tushuntirish modellaridir. Asl ma'lumotlardan farq qilgan joylar har bir sahifa pastki qismida ko'rsatilgan.

## Yig'ish

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Manba: Ahn Sangsun, «Sun'iy intellekt va tabiiy tilni qayta ishlash», 1–8-mashgʻulotlar storyboard va matnlari (2025, v1.0). Tekshiruv yozuvi: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Matn · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari — qahramon nomlari, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli.

---

<a id="ru"></a>

# Искусственный интеллект и анализ данных на естественном языке — лабораторное пояснение

![Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот в лаборатории на белом фоне вокруг карточек со словами — обложка серии](assets/og_series.jpg)

> Как научить машину не просто «слышать» человеческую речь, а «понимать» её — и в какой последовательности это делать?

Серия страниц-пояснений для непрофессионалов, переработанная из курса «Обработка естественного языка с помощью ИИ — Искусственный интеллект и анализ данных на естественном языке», уроки 1–8. 24 учебных содержания из конспекта (по три на урок) разложены **по одной странице на каждое**, а на каждой странице три раздела — почти всё содержание конспекта сохранено. На уроках 5 (промежуточный) и 10 (итоговый) добавлены резюме и тест. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в поединках судьями выступают стажёры Сия и Моа.

- **Открыть:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html
- Номер страницы «n-k» = n-й урок, k-е учебное содержание. Занятия 5–8 исходного курса — это уроки 6–9 серии.

## Язык

Серию можно читать на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли переводную ссылку, она откроется как есть.
- Можно добавить `?lang=en` к адресу, чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Структура (24 страницы + 2 страницы итогов + оглавление)

| Страница | Учебное содержание | Разделы ①②③ | Дополнительно |
|---|---|---|---|
| [1-1](01-1_ai_models.ru.html) | Модели ИИ и анализ естественного языка | Суждение и распознавание · правила и обучение · глубокое обучение и язык | Панель · поединки |
| [1-2](01-2_nl_data_features.ru.html) | Особенности данных на естественном языке | Структурированные и неструктурированные данные · данные естественного языка · разнообразие и изменчивость |  |
| [1-3](01-3_business_cases.ru.html) | Бизнес-примеры | Новости и общественное мнение · анализ тональности · ChatGPT и работа |  |
| [2-1](02-1_analysis_process.ru.html) | Процесс анализа | Сбор · проверка · предобработка | Поединок |
| [2-2](02-2_tools_environment.ru.html) | Среда разработки и инструменты | Библиотеки Python · R и пакеты · IDE и визуализация |  |
| [2-3](02-3_models_methods.ru.html) | Модели и методы анализа | Развитие NLP · языковые модели · статистика и глубокое обучение | Панель |
| [3-1](03-1_morpheme_overview.ru.html) | Обзор морфемного анализа | Что такое обработка естественного языка · токенизация · стоп-слова и начальная форма |  |
| [3-2](03-2_english_nltk.ru.html) | Анализ английских данных | Введение в NLTK · практика предобработки английского · части речи и частотность |  |
| [3-3](03-3_korean_konlpy.ru.html) | Анализ корейских данных | Особенности корейского · выбор анализатора · корпуса и словари | Панель · поединки |
| [4-1](04-1_embedding_overview.ru.html) | Обзор векторных представлений слов | One-hot и векторы · разреженные и плотные · 4 этапа и соображения |  |
| [4-2](04-2_tf_idf.ru.html) | Анализ частот и TF-IDF | Частотный анализ · TF-IDF · настройка весов и ограничения | Панель · поединки |
| [4-3](04-3_topic_lda.ru.html) | Эмбеддинги на основе тем | Развитие эмбеддингов · тематические модели · интерпретация результатов |  |
| [5](05_midterm_review.ru.html) | **Итоговое резюме и тест** · вопросы к занятию · 4 расчётные задачи | — | — |
| [6-1](06-1_word2vec_overview.ru.html) | Word2Vec: обзор | Гипотеза распределения · принцип обучения · векторные операции |  |
| [6-2](06-2_vector_visualization.ru.html) | Визуализация векторов слов | Пространство эмбеддингов · PCA · t-SNE и смещение |  |
| [6-3](06-3_similarity.ru.html) | Измерение сходства слов | Где нужна мера сходства · сходство · сравнение и ограничения | Панель · поединки |
| [7-1](07-1_nlp_ai_models.ru.html) | Классификация, регрессия и оценка | Классификация против регрессии · векторизация и модель · классификация и оценка | Панель |
| [7-2](07-2_rnn_lstm.ru.html) | RNN и LSTM | Основы нейронных сетей · RNN и затухание градиента · RNN и LSTM | Поединок |
| [7-3](07-3_seq2seq.ru.html) | Seq2Seq и генерация текста | Структура Seq2Seq · Seq2Seq · обучение и оценка |  |
| [8-1](08-1_seq2seq_limits.ru.html) | Ограничения и улучшения Seq2Seq | Эволюция моделей · ограничения и улучшения · подбор пар решений |  |
| [8-2](08-2_attention.ru.html) | Механизм внимания | Q·K·V · внимание · оценка и интерпретация | Панель |
| [8-3](08-3_transformer.ru.html) | Трансформер | Структура трансформера · трансформер · позиционное кодирование | Поединок |
| [9-1](09-1_modern_lm_overview.ru.html) | Обзор современных языковых моделей | Рост языковых моделей · GPT и BERT · другие модели и применение |  |
| [9-2](09-2_transfer_prompt.ru.html) | Перенос обучения и промпты | Трансферное обучение · Hugging Face · трансферное обучение и промпты | Панель · поединки |
| [9-3](09-3_llm_rag.ru.html) | LLM и RAG | LLM и сервисы · предметная специализация · LLM и RAG |  |
| [10](10_final_review.ru.html) | **Итоговое резюме и тест за семестр** · вопросы к занятию · 4 расчётные задачи | — | — |

## Первый экран — Деревня Малгви (пиксельная обложка)

Первый экран каждой страницы — пиксель-арт обложка в стиле 16-битной RPG. Вся серия — это одна RPG-деревня «Деревня Малгви»: одно занятие исходного курса — один район, одна страница учебного материала — одно здание. Оглавление — вход в деревню, 5-е занятие — центральная площадь, 10-е — смотровая на холме. Промпты для обложки: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Что есть на каждой странице

- Для тех, кто впервые: краткое резюме в 3 строки и расшифровка английских аббревиатур
- Три части: одна вещь, которую стоит унести с собой → зачем нужен этот метод / формула, о которой спрашивает ассистент (свёрнута) → аналогия из быта → пошаговый диалог → эксперимент → разбор и ограничения → контрольный вопрос (включая вопросы с оценкой ИИ)
- К каждому занятию — одна панель и один поединок (на соответствующей странице), индекс знаний и пакет онтологии и библиографии (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS)
- Все экспериментальные данные — модели с фиксированным seed, созданные для объяснения. Где данные упрощены относительно оригинала, это указано в нижнем колонтитуле соответствующей страницы.

## Сборка

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Источник: Ahn Sangsun, «Обработка естественного языка с помощью ИИ», сценарии и конспекты занятий 1–8 (2025, v1.0). Журнал проверки: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Текст · Ahn Sangsun (www.ahnboat.xyz) · генеральный директор M-Robo — права на имена персонажей, их настройки и иллюстрации принадлежат Ahn Sangsun (лично).

---

<a id="vi"></a>

# Trí tuệ nhân tạo và phân tích dữ liệu ngôn ngữ tự nhiên — Giải thích phòng nghiên cứu

![Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot quanh các thẻ từ trong phòng thí nghiệm nền trắng — ảnh bìa chuỗi](assets/og_series.jpg)

> Muốn máy tính không chỉ “nghe” mà còn “hiểu” lời người, phải làm gì và theo thứ tự nào?

Đây là chuỗi **trang giải thích phòng nghiên cứu dành cho người không chuyên**, được làm lại từ bài giảng “Xử lý ngôn ngữ tự nhiên trong trí tuệ nhân tạo — Trí tuệ nhân tạo và phân tích dữ liệu ngôn ngữ tự nhiên” chương 1–8. Gồm 24 học liệu từ giáo trình (3 mục mỗi chương), **mỗi mục một trang** và chia thành ba phần để bao quát gần như toàn bộ nội dung; chương 5 (giữa kỳ) và chương 10 (cuối kỳ) có tóm tắt và trắc nghiệm. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; trong phần đối đầu, thực tập sinh Sia và Moa làm trọng tài.

- **Xem ngay:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html
- Số trang “n-k” = mục học thứ k của chương n. Chương 5–8 của bài giảng gốc là chương 6–9 của chuỗi này.

## Ngôn ngữ

Chuỗi này có thể xem bằng bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Chọn ngôn ngữ ở menu trên cùng, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tên tệp của bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (24 trang + 2 trang tóm tắt + mục lục)

| Trang | Mục học | Phần ①②③ | Còn có |
|---|---|---|---|
| [1-1](01-1_ai_models.vi.html) | Phân tích mô hình AI và ngôn ngữ tự nhiên | Phán đoán và nhận diện · Quy tắc và học máy · Học sâu và ngôn ngữ tự nhiên | Bảng điều khiển · Đối đầu |
| [1-2](01-2_nl_data_features.vi.html) | Đặc điểm của dữ liệu ngôn ngữ tự nhiên | Dữ liệu có cấu trúc và phi cấu trúc · Dữ liệu ngôn ngữ tự nhiên · Đa dạng và thay đổi |  |
| [1-3](01-3_business_cases.vi.html) | Các trường hợp ứng dụng trong kinh doanh | Tin tức và dư luận · Phân tích cảm xúc · ChatGPT và công việc |  |
| [2-1](02-1_analysis_process.vi.html) | Quy trình phân tích | Thu thập · kiểm chứng · kiểm chứng và tiền xử lý | Đối đầu |
| [2-2](02-2_tools_environment.vi.html) | Môi trường và công cụ phát triển | Thư viện Python · R và các gói · IDE và trực quan hóa |  |
| [2-3](02-3_models_methods.vi.html) | Mô hình và phương pháp phân tích | Sự phát triển của NLP · Mô hình ngôn ngữ · Thống kê và học sâu | Bảng điều khiển |
| [3-1](03-1_morpheme_overview.vi.html) | Tổng quan phân tích hình thái | Xử lý ngôn ngữ tự nhiên là gì · Tách từ · Từ dừng và dạng gốc |  |
| [3-2](03-2_english_nltk.vi.html) | Phân tích dữ liệu tiếng Anh | Giới thiệu NLTK · Thực hành tiền xử lý tiếng Anh · Từ loại và tần suất |  |
| [3-3](03-3_korean_konlpy.vi.html) | Phân tích dữ liệu tiếng Hàn | Đặc thù của tiếng Hàn · Chọn bộ phân tích · Kho ngữ liệu và từ điển | Bảng điều khiển · Đối đầu |
| [4-1](04-1_embedding_overview.vi.html) | Tổng quan embedding từ | One-hot và vector · Thưa và đặc · 4 bước và điểm cần lưu ý |  |
| [4-2](04-2_tf_idf.vi.html) | Phân tích tần suất và TF-IDF | Phân tích tần suất · TF-IDF · Điều chỉnh trọng số và giới hạn | Bảng điều khiển · Đối đầu |
| [4-3](04-3_topic_lda.vi.html) | Embedding dựa trên chủ đề | Sự phát triển của nhúng · Mô hình chủ đề · Diễn giải kết quả |  |
| [5](05_midterm_review.vi.html) | **Tóm tắt giữa kỳ và câu hỏi ôn tập** · 4 câu tính toán nghiệp vụ theo giáo trình | — | — |
| [6-1](06-1_word2vec_overview.vi.html) | Tổng quan Word2Vec | Giả thuyết phân bố · nguyên lý học · phép toán trên vector |  |
| [6-2](06-2_vector_visualization.vi.html) | Trực quan hóa vector từ | Không gian embedding · PCA · t-SNE và độ lệch |  |
| [6-3](06-3_similarity.vi.html) | Đo độ tương đồng giữa các từ | Nơi cần đến độ tương đồng · độ tương đồng · so sánh và giới hạn | Bảng điều khiển · Đối đầu |
| [7-1](07-1_nlp_ai_models.vi.html) | Phân loại·hồi quy và đánh giá | Phân loại và hồi quy · vector hóa và mô hình · phân loại và đánh giá | Bảng điều khiển |
| [7-2](07-2_rnn_lstm.vi.html) | RNN và LSTM | Nền tảng mạng nơ-ron · RNN và suy biến gradient · RNN và LSTM | Đối đầu |
| [7-3](07-3_seq2seq.vi.html) | Seq2Seq và sinh văn bản | Cấu trúc Seq2Seq · Seq2Seq · học và đánh giá |  |
| [8-1](08-1_seq2seq_limits.vi.html) | Giới hạn và cải tiến của Seq2Seq | Sự tiến hóa của mô hình · giới hạn và cải thiện · ghép cặp giải pháp |  |
| [8-2](08-2_attention.vi.html) | Cơ chế chú ý | Q·K·V · chú ý · đánh giá và diễn giải | Bảng điều khiển |
| [8-3](08-3_transformer.vi.html) | Transformer | Cấu trúc Transformer · Transformer · mã hóa vị trí | Đối đầu |
| [9-1](09-1_modern_lm_overview.vi.html) | Tổng quan mô hình ngôn ngữ mới nhất | Sự phát triển của mô hình ngôn ngữ · GPT và BERT · các mô hình khác và ứng dụng |  |
| [9-2](09-2_transfer_prompt.vi.html) | Học chuyển giao và prompt | Học chuyển giao · Hugging Face · học chuyển giao và prompt | Bảng điều khiển · Đối đầu |
| [9-3](09-3_llm_rag.vi.html) | LLM và RAG | LLM và dịch vụ · chuyên biệt hóa theo lĩnh vực · LLM và RAG |  |
| [10](10_final_review.vi.html) | **Tóm tắt cuối kỳ và câu hỏi ôn tập** · 4 câu tính toán nghiệp vụ theo giáo trình | — | — |

## Màn hình đầu — Làng Malgwi (bìa pixel)

Màn hình đầu của mỗi trang là bìa pixel art RPG 16-bit. Toàn bộ loạt bài là một ngôi làng RPG duy nhất, "Làng Malgwi": mỗi buổi học gốc là một khu, mỗi trang nội dung học là một ngôi nhà. Mục lục là cổng làng, buổi 5 là quảng trường trung tâm, buổi 10 là đài quan sát trên đồi. Prompt tạo bìa: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Những gì có trong mỗi trang

- Tóm tắt 3 dòng cho người mới, giải thích các từ viết tắt tiếng Anh
- Ba phần: một điều cần mang theo → vì sao dùng cách này / công thức trợ lý hỏi thay (thu gọn) → ví von đời thường → hội thoại theo bước → thí nghiệm → lời giải và giới hạn → câu hỏi kiểm tra (có câu hỏi đánh giá bằng AI)
- Mỗi buổi có 1 bảng điều khiển và 1 trận đối đầu (ở trang tương ứng), chỉ mục tri thức và gói bản thể học · thư mục (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS)
- Mọi dữ liệu thí nghiệm là mô hình minh họa với seed cố định. Những chỗ khác với dữ liệu gốc đã được ghi ở chân trang của từng trang.

## Bản dựng

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Nguồn: An Sangsun, "Xử lý ngôn ngữ tự nhiên bằng trí tuệ nhân tạo", kịch bản và bản thảo bài giảng buổi 1~8 (2025, v1.0). Hồ sơ rà soát: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Văn bản · An Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo — Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về An Sangsun (cá nhân).

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Sun'iy intellekt va tabiiy til maʼlumotlarini tahlil qilish — tadqiqot markazi izohi

![Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot oq fonli laboratoriyada soʻz kartochkalarini oʻrab turgan seriya muqovasi](assets/og_series.jpg)

> Mashina insон gapini «eshitib» qolmay, uni «tushunishi» uchun nimani va qanday tartibda qilish kerak?

Ushbu seriya «Sun'iy intellekt tabiiy tilni qayta ishlash — Sun'iy intellekt va tabiiy til maʼlumotlarini tahlil qilish» dars materialining 1–8-darslari asosida **nospetsialist oʻquvchilar uchun tadqiqot markazi izohi** koʻrinishida qayta yaratilgan. Dars materialidagi 24 ta oʻquv mazmuni (har darsda 3 tadan) **har bir betga bittadan**, har bet 3 ta qismga ajratilgan holda, dars mazmunining deyarli hammasi qamrab olingan; 5-dars (oraliq) va 10-dars (yakuniy) da xulosa va test berilgan. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot rahbarlik qiladi, bellashuvda stajyor Sia va Moa hakam boʻladi.

- **To'g'ridan-to'g'ri ochish:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html
- Bet raqami «n-k» = n-darsning k-chi oʻquv mazmuni. Asl kursning 5–8-darslari bu seriyada 6–9-darslar.

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tilidagi tarjimada koʻriladi.

- Tanlash usuli: sahifaning yuqorisidagi 🌐 til tanlash ro'yxati yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik almashish: koreys tilidagi sahifaga birinchi marta kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, shu tilda darhol ochiladi.
- Tilning fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To'g'ridan-to'g'ri ochish |
|---|---|---|
| 한국어 | `index.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma (24 bet + 2 bet xulosa + mundarija)

| Bet | Oʻquv mazmuni | Qismlar ①②③ | Qo'shimcha |
|---|---|---|---|
| [1-1](01-1_ai_models.uz.html) | AI modellari va tabiiy til tahlili | Qaror va tanib olish · Qoida va oʻrganish · Deep learning va tabiiy til | Boshqaruv paneli · bellashuv |
| [1-2](01-2_nl_data_features.uz.html) | Tabiiy til maʼlumotining xususiyatlari | Strukturalangan va strukturalanmagan · Tabiiy til maʼlumoti · Xilma-xillik va oʻzgarish |  |
| [1-3](01-3_business_cases.uz.html) | Biznesda qoʻllash misollari | Yangiliklar va jamoatchilik fikri · Sentiment tahlili · ChatGPT va ish |  |
| [2-1](02-1_analysis_process.uz.html) | Tahlil jarayoni | Yigʻish · tekshirish · tekshirish va qayta ishlash | Bellashuv |
| [2-2](02-2_tools_environment.uz.html) | Ishlab chiqish muhiti va vositalar | Python kutubxonalari · R va paketlar · IDE va vizualizatsiya |  |
| [2-3](02-3_models_methods.uz.html) | Tahlil modellari va metodologiya | NLPning rivojlanishi · Til modellari · Statistika va deep learning | Boshqaruv paneli |
| [3-1](03-1_morpheme_overview.uz.html) | Morfema tahlili: umumiy koʻrinish | Tabiiy tilni qayta ishlash nima · Tokenizatsiya · Toʻxtash soʻzlari va asliga qaytarish |  |
| [3-2](03-2_english_nltk.uz.html) | Ingliz tili ma’lumotlarini tahlil qilish | NLTKga kirish · Ingliz tili qayta ishlash amaliyoti · Soʻz turkumi va chastota |  |
| [3-3](03-3_korean_konlpy.uz.html) | Koreys tili maʼlumotlarini tahlil qilish | Koreys tilining oʻziga xosligi · Tahlilchini tanlash · Korpus va lugʻat | Boshqaruv paneli · bellashuv |
| [4-1](04-1_embedding_overview.uz.html) | So'z embeddingi: umumiy koʻrinish | One-hot va vektor · Siyrak va zich · 4 bosqich va e'tibor |  |
| [4-2](04-2_tf_idf.uz.html) | Chastota tahlili va TF-IDF | Chastota tahlili · TF-IDF · Ogʻirlikni sozlash va cheklovlar | Boshqaruv paneli · bellashuv |
| [4-3](04-3_topic_lda.uz.html) | Mavzuga asoslangan embedding | Embeddingning rivojlanishi · Mavzu modeli · Natijani talqin qilish |  |
| [5](05_midterm_review.uz.html) | **Oraliq xulosa va test** · Dars savollari · Amaliy hisob-kitoblar, 4 ta masala | — | — |
| [6-1](06-1_word2vec_overview.uz.html) | Word2Vec haqida umumiy ma'lumot | Taqsimot gipotezasi · Oʻrganish printsipi · Vektor amallari |  |
| [6-2](06-2_vector_visualization.uz.html) | Soʻz vektorlarini vizualizatsiya qilish | Embedding fazosi · PCA · t-SNE va siljish (bias) |  |
| [6-3](06-3_similarity.uz.html) | Soʻzlar oʻxshashligini oʻlchash | O'xshashlik kerak bo'lgan joylar · O'xshashlik · Boshqa usullar va cheklovlar | Boshqaruv paneli · bellashuv |
| [7-1](07-1_nlp_ai_models.uz.html) | Tasniflash/regressiya va baholash | Tasniflash va regressiya · Vektorlash va model · Tasniflash va baholash | Boshqaruv paneli |
| [7-2](07-2_rnn_lstm.uz.html) | RNN va LSTM | Neyron tarmoq asoslari · RNN va gradiyent yoʻqolishi · RNN va LSTM | Bellashuv |
| [7-3](07-3_seq2seq.uz.html) | Seq2Seq va matn generatsiyasi | Seq2Seq tuzilishi · Seq2Seq · Oʻqitish va baholash |  |
| [8-1](08-1_seq2seq_limits.uz.html) | Seq2Seq cheklovlari va yaxshilash | Modellarning rivoji · Cheklovlar va yaxshilash · Yechimlarni juftlash |  |
| [8-2](08-2_attention.uz.html) | Attention mexanizmi | Q·K·V · Attention · Baholash va izohlash | Boshqaruv paneli |
| [8-3](08-3_transformer.uz.html) | Transformer | Transformer tuzilishi · Transformer · Pozitsion kodlash | Bellashuv |
| [9-1](09-1_modern_lm_overview.uz.html) | Zamonaviy til modellari haqida umumiy ma'lumot | Til modellarining rivoji · GPT va BERT · Boshqa modellar va qoʻllanilishi |  |
| [9-2](09-2_transfer_prompt.uz.html) | Uzatish o'rganish va prompt | Transfer learning · Hugging Face · Transfer learning va prompt | Boshqaruv paneli · bellashuv |
| [9-3](09-3_llm_rag.uz.html) | LLM va RAG | LLM va xizmatlar · Sohaga moslashtirish · LLM va RAG |  |
| [10](10_final_review.uz.html) | **Yakuniy xulosa va test** · Dars savollari · Amaliy hisob-kitoblar, 4 ta masala | — | — |

## Bosh sahifa — Soʻz qishlogʻi (piksel muqova)

Har bir sahifaning bosh qismi 16-bitli RPG piksel-art muqovasidan iborat. Butun seriya bitta RPG qishloq — «Soʻz qishlogʻi»dir: asl kursning har bir mashgʻuloti bitta hudud, har bir oʻquv sahifasi esa bitta bino. Mundarija qishloq kirish joyi, 5-mashgʻulot markaziy maydon, 10-mashgʻulot tepalikdagi kuzatuv minorasi. Muqova uchun prompt: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Har bir sahifada nimalar bor

- Birinchi marta kelganlar uchun 3 qatorli xulosa, ingliz qisqartmalari izohi
- Qism uchta: Olib ketadigan bitta narsa → Nega aynan shu usul ishlatiladi / Yordamchi o'rniga so'raydigan formula (yig'iladi) → Kundalik hayotda → Bosqichma-bosqich suhbat → Tajriba → Yechim va cheklovlar → Tekshiruv testi (AI baholaydigan savollar bilan)
- Har bir mashgʻulot uchun bitta dashbord va bitta bellashuv (tegishli sahifada), bilimlar indeksi hamda ontologiya va bibliografiya toʻplami (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS)
- Barcha tajriba ma'lumotlari tasodifiy urugʻi qat'iy belgilangan tushuntirish modellaridir. Asl ma'lumotlardan farq qilgan joylar har bir sahifa pastki qismida ko'rsatilgan.

## Yig'ish

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Manba: Ahn Sangsun, «Sun'iy intellekt va tabiiy tilni qayta ishlash», 1–8-mashgʻulotlar storyboard va matnlari (2025, v1.0). Tekshiruv yozuvi: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Matn · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari — qahramon nomlari, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli.

---

<a id="en"></a>

# Artificial Intelligence and Natural Language Data Analysis — Lab Commentary

![Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot surrounding word cards in a white-background lab, the series cover](assets/og_series.jpg)

> How do we make a machine not just "hear" human language but "understand" it, and in what order should we do that?

This series reworks the lecture "Artificial Intelligence Natural Language Processing — Artificial Intelligence and Natural Language Data Analysis" (sessions 1–8) into **lab explainer pages for non-specialist readers**. The 24 learning topics in the textbook (three per session) each get **one page**, with three sections per page, covering nearly all the textbook content. Sessions 5 (midterm) and 10 (final) include summaries and quizzes. The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot host the explanations; in the showdowns, interns Sia and Moa act as referees.

- **Open it:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html
- Page number "n-k" = the k-th learning topic of session n. Original sessions 5–8 are sessions 6–9 of this series.

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps that edition.
- Append `?lang=en`, for example, to the address to open it in that language directly.
- Translated files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (24 pages + 2 summary pages + contents)

| Page | Learning topic | Sections ①②③ | Extras |
|---|---|---|---|
| [1-1](01-1_ai_models.en.html) | AI Models and Natural Language Analysis | Judgment and recognition · rules and learning · deep learning and natural language | Dashboard · showdown |
| [1-2](01-2_nl_data_features.en.html) | Characteristics of natural language data | Structured vs. unstructured · natural language data · diversity and change |  |
| [1-3](01-3_business_cases.en.html) | Business use cases | News and public opinion · sentiment analysis · ChatGPT and work |  |
| [2-1](02-1_analysis_process.en.html) | Analysis process | Collection · verification · verification and preprocessing | Showdown |
| [2-2](02-2_tools_environment.en.html) | Development environment and tools | Python libraries · R and packages · IDEs and visualization |  |
| [2-3](02-3_models_methods.en.html) | Analysis models and methods | History of NLP · language models · statistics vs. deep learning | Dashboard |
| [3-1](03-1_morpheme_overview.en.html) | Morpheme analysis overview | What is NLP · tokenization · stopwords and base forms |  |
| [3-2](03-2_english_nltk.en.html) | English data analysis | Introduction to NLTK · English preprocessing practice · parts of speech and frequency |  |
| [3-3](03-3_korean_konlpy.en.html) | Korean Data Analysis | Features of Korean · choosing an analyzer · corpora and dictionaries | Dashboard · showdown |
| [4-1](04-1_embedding_overview.en.html) | Word embedding overview | One-hot and vectors · sparse vs. dense · four steps and considerations |  |
| [4-2](04-2_tf_idf.en.html) | Frequency analysis and TF-IDF | Frequency analysis · TF-IDF · weight tuning and limits | Dashboard · showdown |
| [4-3](04-3_topic_lda.en.html) | Topic-Based Embedding | Evolution of embeddings · topic models · interpreting results |  |
| [5](05_midterm_review.en.html) | **Mid-term summary and quiz** · Course questions · 4 applied calculation problems | — | — |
| [6-1](06-1_word2vec_overview.en.html) | Word2Vec overview | Distributional hypothesis · learning principle · vector arithmetic |  |
| [6-2](06-2_vector_visualization.en.html) | Visualizing word vectors | Embedding space · PCA · t-SNE and bias |  |
| [6-3](06-3_similarity.en.html) | Measuring word similarity | Where similarity is needed · similarity · comparison and limits | Dashboard · showdown |
| [7-1](07-1_nlp_ai_models.en.html) | Classification, regression, and evaluation | Classification vs. regression · vectorization and models · classification and evaluation | Dashboard |
| [7-2](07-2_rnn_lstm.en.html) | RNN and LSTM | Neural network basics · RNN and vanishing gradients · RNN and LSTM | Showdown |
| [7-3](07-3_seq2seq.en.html) | Seq2Seq and text generation | Seq2Seq structure · Seq2Seq · training and evaluation |  |
| [8-1](08-1_seq2seq_limits.en.html) | Limits of Seq2Seq and improvements | Evolution of models · limits and improvements · matching remedies |  |
| [8-2](08-2_attention.en.html) | Attention mechanism | Q, K, V · attention · evaluation and interpretation | Dashboard |
| [8-3](08-3_transformer.en.html) | Transformer | Transformer structure · Transformer · positional encoding | Showdown |
| [9-1](09-1_modern_lm_overview.en.html) | Overview of modern language models | Growth of language models · GPT and BERT · other models and uses |  |
| [9-2](09-2_transfer_prompt.en.html) | Transfer learning and prompting | Transfer learning · Hugging Face · transfer learning and prompting | Dashboard · showdown |
| [9-3](09-3_llm_rag.en.html) | LLM and RAG | LLMs and services · domain specialization · LLMs and RAG |  |
| [10](10_final_review.en.html) | **Final summary and quiz** · Course questions · 4 applied calculation problems | — | — |

## Front screen — Malgwi Village (pixel cover)

The front screen of every page is a 16-bit RPG pixel-art cover. The whole series is one RPG village, "Malgwi Village." One lecture session of the original course is one district, and one study page is one building. The table of contents is the village entrance, Session 5 is the central square, and Session 10 is the hilltop lookout. Cover prompt: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## What each page contains

- A 3-line summary for first-time readers, and an explanation of English abbreviations
- Three sections: one takeaway → why this method is used / formulas the assistant asks about (collapsed) → in everyday terms → step-by-step dialogue → experiment → solution and limits → check quiz (including AI-judged items)
- Each session has one dashboard and one showdown match (on that page), plus a knowledge index and an ontology & bibliography package (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS).
- All experimental data are explanatory models with fixed seeds. Where they differ from the original data, this is noted in the footer of each page.

## Build

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Source: Ahn Sangsun, "Artificial Intelligence Natural Language Processing," storyboards and scripts for lectures 1–8 (2025, v1.0). Review record: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc. — Copyright in the character names, settings, and illustrations belongs to Ahn Sangsun (individually).

---

<a id="zh"></a>

# 人工智能与自然语言数据分析——实验室讲解

![博士、助手（Haru）、果蝇研究员、算盘宝在白色背景实验室里围着单词卡的系列封面](assets/og_series.jpg)

> 机器不只是“听见”人的话，而是要“听懂”它，需要先做什么、按什么顺序来做？

本系列是把课程《人工智能自然语言处理 — 人工智能与自然语言数据分析》第1–8讲改写成**面向非专业读者的实验室解说页面**。教案的24个学习内容（每讲3个）各做成**一页**，每页用三个部分展开，几乎涵盖教案全部内容，并在第5讲（期中）与第10讲（期末）加入总结和测验。由博士、助手（Haru）、果蝇研究员和算盘宝主持，对决环节由实习生西娅、茉雅担任裁判。

- **直接查看：** https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html
- 页码「n-k」= 第n讲的第k个学习内容。原课程第5–8讲即本系列的第6–9讲。

## 语言

本系列提供韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## 结构（24页 + 总结2页 + 目录）

| 页 | 学习内容 | 部分 ①②③ | 其他内容 |
|---|---|---|---|
| [1-1](01-1_ai_models.zh.html) | AI 模型与自然语言分析 | 判断与识别 · 规则与学习 · 深度学习与自然语言 | 仪表盘 · 对决 |
| [1-2](01-2_nl_data_features.zh.html) | 自然语言数据的特点 | 结构化与非结构化 · 自然语言数据 · 多样性与变化 |  |
| [1-3](01-3_business_cases.zh.html) | 商业应用案例 | 新闻与舆情 · 情感分析 · ChatGPT 与工作 |  |
| [2-1](02-1_analysis_process.zh.html) | 分析流程 | 收集 · 验证 · 验证·预处理 | 对决 |
| [2-2](02-2_tools_environment.zh.html) | 开发环境与工具 | Python 库 · R 与包 · IDE 与可视化 |  |
| [2-3](02-3_models_methods.zh.html) | 分析模型与方法论 | NLP 的发展 · 语言模型 · 统计与深度学习 | 仪表盘 |
| [3-1](03-1_morpheme_overview.zh.html) | 词素分析概述 | 什么是自然语言处理 · 分词 · 停用词与词形还原 |  |
| [3-2](03-2_english_nltk.zh.html) | 英文数据分析 | NLTK 简介 · 英文预处理实践 · 词性与词频 |  |
| [3-3](03-3_korean_konlpy.zh.html) | 韩文数据分析 | 韩文的特殊性 · 选择分析器 · 语料库与词典 | 仪表盘 · 对决 |
| [4-1](04-1_embedding_overview.zh.html) | 词嵌入概述 | One-hot 与向量 · 稀疏与稠密 · 四步与注意事项 |  |
| [4-2](04-2_tf_idf.zh.html) | 词频分析与 TF-IDF | 词频分析 · TF-IDF · 权重调整与局限 | 仪表盘 · 对决 |
| [4-3](04-3_topic_lda.zh.html) | 基于主题的嵌入 | 嵌入的发展 · 主题模型 · 结果解读 |  |
| [5](05_midterm_review.zh.html) | **期中总结与测验** · 教案题目 · 业务计算 4 题 | — | — |
| [6-1](06-1_word2vec_overview.zh.html) | Word2Vec 概述 | 分布假设 · 学习原理 · 向量运算 |  |
| [6-2](06-2_vector_visualization.zh.html) | 词向量的可视化 | 嵌入空间 · PCA · t-SNE 与偏置 |  |
| [6-3](06-3_similarity.zh.html) | 词语相似度的测量 | 需要相似度的场合 · 相似度 · 其他方法与局限 | 仪表盘 · 对决 |
| [7-1](07-1_nlp_ai_models.zh.html) | 分类·回归与评估 | 分类与回归 · 向量化与模型 · 分类与评估 | 仪表盘 |
| [7-2](07-2_rnn_lstm.zh.html) | RNN 与 LSTM | 神经网络基础 · RNN 与梯度消失 · RNN 与 LSTM | 对决 |
| [7-3](07-3_seq2seq.zh.html) | Seq2Seq 与文本生成 | Seq2Seq 结构 · Seq2Seq · 训练与评估 |  |
| [8-1](08-1_seq2seq_limits.zh.html) | Seq2Seq 的局限与改进 | 模型的演进 · 局限与改进 · 改进措施配对 |  |
| [8-2](08-2_attention.zh.html) | 注意力机制 | Q·K·V · 注意力 · 评估与解释 | 仪表盘 |
| [8-3](08-3_transformer.zh.html) | Transformer | Transformer 结构 · Transformer · 位置编码 | 对决 |
| [9-1](09-1_modern_lm_overview.zh.html) | 最新语言模型概览 | 语言模型的发展 · GPT 与 BERT · 其他模型与用途 |  |
| [9-2](09-2_transfer_prompt.zh.html) | 迁移学习与提示词 | 迁移学习 · Hugging Face · 迁移学习·提示 | 仪表盘 · 对决 |
| [9-3](09-3_llm_rag.zh.html) | LLM 与 RAG | LLM 与服务 · 领域专用 · LLM 与 RAG |  |
| [10](10_final_review.zh.html) | **期末总结与测验** · 教案题目 · 业务计算 4 题 | — | — |

## 首页 — 话语村（像素封面）

每一页的首页都是 16 位 RPG 像素风封面。整个系列是同一个 RPG 村庄「话语村」，原课程的每一讲是一个街区，每一节学习内容是一座建筑。目录是村口，第 5 讲是中央广场，第 10 讲是山坡上的瞭望台。封面提示词：[docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## 每页包含的内容

- 给初次到访者的 3 句话摘要，英文缩写解释
- 三个部分：应带走的一点 → 为什么用这种方法 / 助手代为提问的公式（可折叠） → 用日常来比喻 → 分步对话 → 实验 → 解答与局限 → 确认测验（含 AI 判断题）
- 每讲 1 个仪表板、1 场对决（对应该页），知识索引与本体·文献包（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS）
- 所有实验数据均为固定随机种子的说明用模型。与原始数据不同之处已在各页页脚注明。

## 构建

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

资料：安商善（Ahn Sangsun），《人工智能自然语言处理》第 1–8 讲课程分镜稿与讲稿（2025，v1.0）。审阅记录：[docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

文 · Ahn Sangsun (www.ahnboat.xyz) · M-Robo 公司 CEO — 角色名称、设定与图像的著作权归 Ahn Sangsun（个人）所有。

---

<a id="ja"></a>

# 人工知能と自然言語データ分析 — 研究室解説

![博士、助手（ハル）、ショウジョウバエ研究員、アバボットが白い背景の研究室で単語カードを囲むシリーズ表紙](assets/og_series.jpg)

> 機械が人の言葉を「聞く」だけでなく「理解する」ようにするには、何を、どんな順番で行えばよいのか？

講義「人工知能 自然言語処理 — 人工知能と自然言語データ分析」第1〜8回を、**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。教材の学習内容24項目（回ごとに3つ）を**1ページずつ**、ページごとに3つのパートに展開し、教材の内容をほぼすべて収めました。第5回（中間）・第10回（期末）には要約整理とクイズを入れています。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を務めます。

- **すぐ見る：** https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html
- ページ番号「n-k」= n回目の k番目の学習内容。元の講義の第5〜8回はこのシリーズの第6〜9回です。

## 言語

このシリーズは韓国語の原本と外国語版6言語で読むことができます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選んでください。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（24ページ + 要約2ページ + 目次）

| ページ | 学習内容 | パート ①②③ | さらに充実 |
|---|---|---|---|
| [1-1](01-1_ai_models.ja.html) | AIモデルと自然言語分析 | 判断と認識 · ルールと学習 · 深層学習と自然言語 | ダッシュボード · 対決 |
| [1-2](01-2_nl_data_features.ja.html) | 自然言語データの特徴 | 構造化と非構造化 · 自然言語データ · 多様性と変化 |  |
| [1-3](01-3_business_cases.ja.html) | ビジネス活用事例 | ニュースと世論 · 感情分析 · ChatGPTと仕事 |  |
| [2-1](02-1_analysis_process.ja.html) | 分析プロセス | 収集 · 検証 · 検証・前処理 | 対決 |
| [2-2](02-2_tools_environment.ja.html) | 開発環境とツール | Pythonライブラリ · RとパッケージIDEと可視化 |  |
| [2-3](02-3_models_methods.ja.html) | 分析モデルと方法論 | NLPの発展 · 言語モデル · 統計と深層学習 | ダッシュボード |
| [3-1](03-1_morpheme_overview.ja.html) | 形態素分析の概要 | 自然言語処理とは · トークン化 · ストップワードと原形 |  |
| [3-2](03-2_english_nltk.ja.html) | 英語データ分析 | NLTKの紹介 · 英語の前処理実習 · 品詞と頻度 |  |
| [3-3](03-3_korean_konlpy.ja.html) | 韓国語データ分析 | 韓国語の特殊性 · 分析器の選び方 · コーパスと辞書 | ダッシュボード · 対決 |
| [4-1](04-1_embedding_overview.ja.html) | 単語埋め込みの概要 | ワンホットとベクトル · スパースと密 · 4段階と考慮事項 |  |
| [4-2](04-2_tf_idf.ja.html) | 頻度分析とTF-IDF | 頻度分析 · TF-IDF · 重み調整と限界 | ダッシュボード · 対決 |
| [4-3](04-3_topic_lda.ja.html) | トピックベースの埋め込み | 埋め込みの発展 · トピックモデル · 結果の解釈 |  |
| [5](05_midterm_review.ja.html) | **中間まとめとクイズ** · 教材問題 · 業務計算4問 | — | — |
| [6-1](06-1_word2vec_overview.ja.html) | Word2Vec 概要 | 分布仮説・学習原理・ベクトル演算 |  |
| [6-2](06-2_vector_visualization.ja.html) | 単語ベクトルの可視化 | 埋め込み空間・PCA・t-SNEとバイアス |  |
| [6-3](06-3_similarity.ja.html) | 単語の類似度測定 | 類似度が必要な場面・類似度・他の手法と限界 | ダッシュボード · 対決 |
| [7-1](07-1_nlp_ai_models.ja.html) | 分類・回帰と評価 | 分類対回帰・ベクトル化とモデル・分類と評価 | ダッシュボード |
| [7-2](07-2_rnn_lstm.ja.html) | RNNとLSTM | ニューラルネットワーク基礎・RNNと勾配消失・RNNとLSTM | 対決 |
| [7-3](07-3_seq2seq.ja.html) | Seq2Seqとテキスト生成 | Seq2Seq構造・Seq2Seq・学習と評価 |  |
| [8-1](08-1_seq2seq_limits.ja.html) | Seq2Seq の限界と改善 | モデルの進化・限界と改善・改善策の組み合わせ |  |
| [8-2](08-2_attention.ja.html) | アテンション機構 | Q・K・V・アテンション・評価と解釈 | ダッシュボード |
| [8-3](08-3_transformer.ja.html) | Transformer | Transformer構造・Transformer・ポジショナルエンコーディング | 対決 |
| [9-1](09-1_modern_lm_overview.ja.html) | 最新言語モデルの概要 | 言語モデルの成長・GPTとBERT・その他のモデルと用途 |  |
| [9-2](09-2_transfer_prompt.ja.html) | 転移学習とプロンプト | 転移学習・Hugging Face・転移学習とプロンプト | ダッシュボード · 対決 |
| [9-3](09-3_llm_rag.ja.html) | LLMとRAG | LLMとサービス・ドメイン特化・LLMとRAG |  |
| [10](10_final_review.ja.html) | **期末まとめとクイズ** · 教材問題 · 業務計算4問 | — | — |

## 最初の画面 — 言葉の村（ピクセル表紙）

どのページの最初の画面も16ビットRPGのピクセルアート表紙です。シリーズ全体が一つのRPGの村「言葉の村」で、元の講義の1回が1つのエリア、学習内容の1ページが1軒の建物です。目次は村の入口、5回目は中央広場、10回目は丘の上の展望台です。表紙のプロンプト：[docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## 各ページに含まれるもの

- 初めての方への3行要約、英語略語の説明
- セクション3つ：持ち帰る一つのこと → なぜこの方法を使うのか / 助手が代わりに尋ねる数式（折りたたみ） → 日常でいえば → 段階的な対話 → 実験 → 解説・限界 → 確認クイズ（AI判断問題を含む）
- 各回にダッシュボード1つ・対決1戦（該当ページ）、知識索引とオントロジー・書誌パッケージ（JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS）
- すべての実験データは乱数シードを固定した説明用モデルです。原データと異なる扱いをした箇所は各ページのフッターに明記しています。

## ビルド

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

出典：安相善（アン・サンソン）「人工知能の自然言語処理」第1〜8回講義ストーリーボード・原稿（2025、v1.0）。レビュー記録：[docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

文・安相善（www.ahnboat.xyz）・株式会社M-Robo 代表 — キャラクター名・設定・絵の著作権は安相善（個人）に帰属します。

---

<a id="uz"></a>

# Sun'iy intellekt va tabiiy til maʼlumotlarini tahlil qilish — tadqiqot markazi izohi

![Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot oq fonli laboratoriyada soʻz kartochkalarini oʻrab turgan seriya muqovasi](assets/og_series.jpg)

> Mashina insон gapini «eshitib» qolmay, uni «tushunishi» uchun nimani va qanday tartibda qilish kerak?

Ushbu seriya «Sun'iy intellekt tabiiy tilni qayta ishlash — Sun'iy intellekt va tabiiy til maʼlumotlarini tahlil qilish» dars materialining 1–8-darslari asosida **nospetsialist oʻquvchilar uchun tadqiqot markazi izohi** koʻrinishida qayta yaratilgan. Dars materialidagi 24 ta oʻquv mazmuni (har darsda 3 tadan) **har bir betga bittadan**, har bet 3 ta qismga ajratilgan holda, dars mazmunining deyarli hammasi qamrab olingan; 5-dars (oraliq) va 10-dars (yakuniy) da xulosa va test berilgan. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot rahbarlik qiladi, bellashuvda stajyor Sia va Moa hakam boʻladi.

- **To'g'ridan-to'g'ri ochish:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html
- Bet raqami «n-k» = n-darsning k-chi oʻquv mazmuni. Asl kursning 5–8-darslari bu seriyada 6–9-darslar.

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tilidagi tarjimada koʻriladi.

- Tanlash usuli: sahifaning yuqorisidagi 🌐 til tanlash ro'yxati yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik almashish: koreys tilidagi sahifaga birinchi marta kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, shu tilda darhol ochiladi.
- Tilning fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To'g'ridan-to'g'ri ochish |
|---|---|---|
| 한국어 | `index.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma (24 bet + 2 bet xulosa + mundarija)

| Bet | Oʻquv mazmuni | Qismlar ①②③ | Qo'shimcha |
|---|---|---|---|
| [1-1](01-1_ai_models.uz.html) | AI modellari va tabiiy til tahlili | Qaror va tanib olish · Qoida va oʻrganish · Deep learning va tabiiy til | Boshqaruv paneli · bellashuv |
| [1-2](01-2_nl_data_features.uz.html) | Tabiiy til maʼlumotining xususiyatlari | Strukturalangan va strukturalanmagan · Tabiiy til maʼlumoti · Xilma-xillik va oʻzgarish |  |
| [1-3](01-3_business_cases.uz.html) | Biznesda qoʻllash misollari | Yangiliklar va jamoatchilik fikri · Sentiment tahlili · ChatGPT va ish |  |
| [2-1](02-1_analysis_process.uz.html) | Tahlil jarayoni | Yigʻish · tekshirish · tekshirish va qayta ishlash | Bellashuv |
| [2-2](02-2_tools_environment.uz.html) | Ishlab chiqish muhiti va vositalar | Python kutubxonalari · R va paketlar · IDE va vizualizatsiya |  |
| [2-3](02-3_models_methods.uz.html) | Tahlil modellari va metodologiya | NLPning rivojlanishi · Til modellari · Statistika va deep learning | Boshqaruv paneli |
| [3-1](03-1_morpheme_overview.uz.html) | Morfema tahlili: umumiy koʻrinish | Tabiiy tilni qayta ishlash nima · Tokenizatsiya · Toʻxtash soʻzlari va asliga qaytarish |  |
| [3-2](03-2_english_nltk.uz.html) | Ingliz tili ma’lumotlarini tahlil qilish | NLTKga kirish · Ingliz tili qayta ishlash amaliyoti · Soʻz turkumi va chastota |  |
| [3-3](03-3_korean_konlpy.uz.html) | Koreys tili maʼlumotlarini tahlil qilish | Koreys tilining oʻziga xosligi · Tahlilchini tanlash · Korpus va lugʻat | Boshqaruv paneli · bellashuv |
| [4-1](04-1_embedding_overview.uz.html) | So'z embeddingi: umumiy koʻrinish | One-hot va vektor · Siyrak va zich · 4 bosqich va e'tibor |  |
| [4-2](04-2_tf_idf.uz.html) | Chastota tahlili va TF-IDF | Chastota tahlili · TF-IDF · Ogʻirlikni sozlash va cheklovlar | Boshqaruv paneli · bellashuv |
| [4-3](04-3_topic_lda.uz.html) | Mavzuga asoslangan embedding | Embeddingning rivojlanishi · Mavzu modeli · Natijani talqin qilish |  |
| [5](05_midterm_review.uz.html) | **Oraliq xulosa va test** · Dars savollari · Amaliy hisob-kitoblar, 4 ta masala | — | — |
| [6-1](06-1_word2vec_overview.uz.html) | Word2Vec haqida umumiy ma'lumot | Taqsimot gipotezasi · Oʻrganish printsipi · Vektor amallari |  |
| [6-2](06-2_vector_visualization.uz.html) | Soʻz vektorlarini vizualizatsiya qilish | Embedding fazosi · PCA · t-SNE va siljish (bias) |  |
| [6-3](06-3_similarity.uz.html) | Soʻzlar oʻxshashligini oʻlchash | O'xshashlik kerak bo'lgan joylar · O'xshashlik · Boshqa usullar va cheklovlar | Boshqaruv paneli · bellashuv |
| [7-1](07-1_nlp_ai_models.uz.html) | Tasniflash/regressiya va baholash | Tasniflash va regressiya · Vektorlash va model · Tasniflash va baholash | Boshqaruv paneli |
| [7-2](07-2_rnn_lstm.uz.html) | RNN va LSTM | Neyron tarmoq asoslari · RNN va gradiyent yoʻqolishi · RNN va LSTM | Bellashuv |
| [7-3](07-3_seq2seq.uz.html) | Seq2Seq va matn generatsiyasi | Seq2Seq tuzilishi · Seq2Seq · Oʻqitish va baholash |  |
| [8-1](08-1_seq2seq_limits.uz.html) | Seq2Seq cheklovlari va yaxshilash | Modellarning rivoji · Cheklovlar va yaxshilash · Yechimlarni juftlash |  |
| [8-2](08-2_attention.uz.html) | Attention mexanizmi | Q·K·V · Attention · Baholash va izohlash | Boshqaruv paneli |
| [8-3](08-3_transformer.uz.html) | Transformer | Transformer tuzilishi · Transformer · Pozitsion kodlash | Bellashuv |
| [9-1](09-1_modern_lm_overview.uz.html) | Zamonaviy til modellari haqida umumiy ma'lumot | Til modellarining rivoji · GPT va BERT · Boshqa modellar va qoʻllanilishi |  |
| [9-2](09-2_transfer_prompt.uz.html) | Uzatish o'rganish va prompt | Transfer learning · Hugging Face · Transfer learning va prompt | Boshqaruv paneli · bellashuv |
| [9-3](09-3_llm_rag.uz.html) | LLM va RAG | LLM va xizmatlar · Sohaga moslashtirish · LLM va RAG |  |
| [10](10_final_review.uz.html) | **Yakuniy xulosa va test** · Dars savollari · Amaliy hisob-kitoblar, 4 ta masala | — | — |

## Bosh sahifa — Soʻz qishlogʻi (piksel muqova)

Har bir sahifaning bosh qismi 16-bitli RPG piksel-art muqovasidan iborat. Butun seriya bitta RPG qishloq — «Soʻz qishlogʻi»dir: asl kursning har bir mashgʻuloti bitta hudud, har bir oʻquv sahifasi esa bitta bino. Mundarija qishloq kirish joyi, 5-mashgʻulot markaziy maydon, 10-mashgʻulot tepalikdagi kuzatuv minorasi. Muqova uchun prompt: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Har bir sahifada nimalar bor

- Birinchi marta kelganlar uchun 3 qatorli xulosa, ingliz qisqartmalari izohi
- Qism uchta: Olib ketadigan bitta narsa → Nega aynan shu usul ishlatiladi / Yordamchi o'rniga so'raydigan formula (yig'iladi) → Kundalik hayotda → Bosqichma-bosqich suhbat → Tajriba → Yechim va cheklovlar → Tekshiruv testi (AI baholaydigan savollar bilan)
- Har bir mashgʻulot uchun bitta dashbord va bitta bellashuv (tegishli sahifada), bilimlar indeksi hamda ontologiya va bibliografiya toʻplami (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS)
- Barcha tajriba ma'lumotlari tasodifiy urugʻi qat'iy belgilangan tushuntirish modellaridir. Asl ma'lumotlardan farq qilgan joylar har bir sahifa pastki qismida ko'rsatilgan.

## Yig'ish

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Manba: Ahn Sangsun, «Sun'iy intellekt va tabiiy tilni qayta ishlash», 1–8-mashgʻulotlar storyboard va matnlari (2025, v1.0). Tekshiruv yozuvi: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Matn · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari — qahramon nomlari, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli.

---

<a id="ru"></a>

# Искусственный интеллект и анализ данных на естественном языке — лабораторное пояснение

![Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот в лаборатории на белом фоне вокруг карточек со словами — обложка серии](assets/og_series.jpg)

> Как научить машину не просто «слышать» человеческую речь, а «понимать» её — и в какой последовательности это делать?

Серия страниц-пояснений для непрофессионалов, переработанная из курса «Обработка естественного языка с помощью ИИ — Искусственный интеллект и анализ данных на естественном языке», уроки 1–8. 24 учебных содержания из конспекта (по три на урок) разложены **по одной странице на каждое**, а на каждой странице три раздела — почти всё содержание конспекта сохранено. На уроках 5 (промежуточный) и 10 (итоговый) добавлены резюме и тест. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в поединках судьями выступают стажёры Сия и Моа.

- **Открыть:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html
- Номер страницы «n-k» = n-й урок, k-е учебное содержание. Занятия 5–8 исходного курса — это уроки 6–9 серии.

## Язык

Серию можно читать на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли переводную ссылку, она откроется как есть.
- Можно добавить `?lang=en` к адресу, чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Структура (24 страницы + 2 страницы итогов + оглавление)

| Страница | Учебное содержание | Разделы ①②③ | Дополнительно |
|---|---|---|---|
| [1-1](01-1_ai_models.ru.html) | Модели ИИ и анализ естественного языка | Суждение и распознавание · правила и обучение · глубокое обучение и язык | Панель · поединки |
| [1-2](01-2_nl_data_features.ru.html) | Особенности данных на естественном языке | Структурированные и неструктурированные данные · данные естественного языка · разнообразие и изменчивость |  |
| [1-3](01-3_business_cases.ru.html) | Бизнес-примеры | Новости и общественное мнение · анализ тональности · ChatGPT и работа |  |
| [2-1](02-1_analysis_process.ru.html) | Процесс анализа | Сбор · проверка · предобработка | Поединок |
| [2-2](02-2_tools_environment.ru.html) | Среда разработки и инструменты | Библиотеки Python · R и пакеты · IDE и визуализация |  |
| [2-3](02-3_models_methods.ru.html) | Модели и методы анализа | Развитие NLP · языковые модели · статистика и глубокое обучение | Панель |
| [3-1](03-1_morpheme_overview.ru.html) | Обзор морфемного анализа | Что такое обработка естественного языка · токенизация · стоп-слова и начальная форма |  |
| [3-2](03-2_english_nltk.ru.html) | Анализ английских данных | Введение в NLTK · практика предобработки английского · части речи и частотность |  |
| [3-3](03-3_korean_konlpy.ru.html) | Анализ корейских данных | Особенности корейского · выбор анализатора · корпуса и словари | Панель · поединки |
| [4-1](04-1_embedding_overview.ru.html) | Обзор векторных представлений слов | One-hot и векторы · разреженные и плотные · 4 этапа и соображения |  |
| [4-2](04-2_tf_idf.ru.html) | Анализ частот и TF-IDF | Частотный анализ · TF-IDF · настройка весов и ограничения | Панель · поединки |
| [4-3](04-3_topic_lda.ru.html) | Эмбеддинги на основе тем | Развитие эмбеддингов · тематические модели · интерпретация результатов |  |
| [5](05_midterm_review.ru.html) | **Итоговое резюме и тест** · вопросы к занятию · 4 расчётные задачи | — | — |
| [6-1](06-1_word2vec_overview.ru.html) | Word2Vec: обзор | Гипотеза распределения · принцип обучения · векторные операции |  |
| [6-2](06-2_vector_visualization.ru.html) | Визуализация векторов слов | Пространство эмбеддингов · PCA · t-SNE и смещение |  |
| [6-3](06-3_similarity.ru.html) | Измерение сходства слов | Где нужна мера сходства · сходство · сравнение и ограничения | Панель · поединки |
| [7-1](07-1_nlp_ai_models.ru.html) | Классификация, регрессия и оценка | Классификация против регрессии · векторизация и модель · классификация и оценка | Панель |
| [7-2](07-2_rnn_lstm.ru.html) | RNN и LSTM | Основы нейронных сетей · RNN и затухание градиента · RNN и LSTM | Поединок |
| [7-3](07-3_seq2seq.ru.html) | Seq2Seq и генерация текста | Структура Seq2Seq · Seq2Seq · обучение и оценка |  |
| [8-1](08-1_seq2seq_limits.ru.html) | Ограничения и улучшения Seq2Seq | Эволюция моделей · ограничения и улучшения · подбор пар решений |  |
| [8-2](08-2_attention.ru.html) | Механизм внимания | Q·K·V · внимание · оценка и интерпретация | Панель |
| [8-3](08-3_transformer.ru.html) | Трансформер | Структура трансформера · трансформер · позиционное кодирование | Поединок |
| [9-1](09-1_modern_lm_overview.ru.html) | Обзор современных языковых моделей | Рост языковых моделей · GPT и BERT · другие модели и применение |  |
| [9-2](09-2_transfer_prompt.ru.html) | Перенос обучения и промпты | Трансферное обучение · Hugging Face · трансферное обучение и промпты | Панель · поединки |
| [9-3](09-3_llm_rag.ru.html) | LLM и RAG | LLM и сервисы · предметная специализация · LLM и RAG |  |
| [10](10_final_review.ru.html) | **Итоговое резюме и тест за семестр** · вопросы к занятию · 4 расчётные задачи | — | — |

## Первый экран — Деревня Малгви (пиксельная обложка)

Первый экран каждой страницы — пиксель-арт обложка в стиле 16-битной RPG. Вся серия — это одна RPG-деревня «Деревня Малгви»: одно занятие исходного курса — один район, одна страница учебного материала — одно здание. Оглавление — вход в деревню, 5-е занятие — центральная площадь, 10-е — смотровая на холме. Промпты для обложки: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Что есть на каждой странице

- Для тех, кто впервые: краткое резюме в 3 строки и расшифровка английских аббревиатур
- Три части: одна вещь, которую стоит унести с собой → зачем нужен этот метод / формула, о которой спрашивает ассистент (свёрнута) → аналогия из быта → пошаговый диалог → эксперимент → разбор и ограничения → контрольный вопрос (включая вопросы с оценкой ИИ)
- К каждому занятию — одна панель и один поединок (на соответствующей странице), индекс знаний и пакет онтологии и библиографии (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS)
- Все экспериментальные данные — модели с фиксированным seed, созданные для объяснения. Где данные упрощены относительно оригинала, это указано в нижнем колонтитуле соответствующей страницы.

## Сборка

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Источник: Ahn Sangsun, «Обработка естественного языка с помощью ИИ», сценарии и конспекты занятий 1–8 (2025, v1.0). Журнал проверки: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Текст · Ahn Sangsun (www.ahnboat.xyz) · генеральный директор M-Robo — права на имена персонажей, их настройки и иллюстрации принадлежат Ahn Sangsun (лично).

---

<a id="vi"></a>

# Trí tuệ nhân tạo và phân tích dữ liệu ngôn ngữ tự nhiên — Giải thích phòng nghiên cứu

![Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot quanh các thẻ từ trong phòng thí nghiệm nền trắng — ảnh bìa chuỗi](assets/og_series.jpg)

> Muốn máy tính không chỉ “nghe” mà còn “hiểu” lời người, phải làm gì và theo thứ tự nào?

Đây là chuỗi **trang giải thích phòng nghiên cứu dành cho người không chuyên**, được làm lại từ bài giảng “Xử lý ngôn ngữ tự nhiên trong trí tuệ nhân tạo — Trí tuệ nhân tạo và phân tích dữ liệu ngôn ngữ tự nhiên” chương 1–8. Gồm 24 học liệu từ giáo trình (3 mục mỗi chương), **mỗi mục một trang** và chia thành ba phần để bao quát gần như toàn bộ nội dung; chương 5 (giữa kỳ) và chương 10 (cuối kỳ) có tóm tắt và trắc nghiệm. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; trong phần đối đầu, thực tập sinh Sia và Moa làm trọng tài.

- **Xem ngay:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html
- Số trang “n-k” = mục học thứ k của chương n. Chương 5–8 của bài giảng gốc là chương 6–9 của chuỗi này.

## Ngôn ngữ

Chuỗi này có thể xem bằng bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Chọn ngôn ngữ ở menu trên cùng, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tên tệp của bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (24 trang + 2 trang tóm tắt + mục lục)

| Trang | Mục học | Phần ①②③ | Còn có |
|---|---|---|---|
| [1-1](01-1_ai_models.vi.html) | Phân tích mô hình AI và ngôn ngữ tự nhiên | Phán đoán và nhận diện · Quy tắc và học máy · Học sâu và ngôn ngữ tự nhiên | Bảng điều khiển · Đối đầu |
| [1-2](01-2_nl_data_features.vi.html) | Đặc điểm của dữ liệu ngôn ngữ tự nhiên | Dữ liệu có cấu trúc và phi cấu trúc · Dữ liệu ngôn ngữ tự nhiên · Đa dạng và thay đổi |  |
| [1-3](01-3_business_cases.vi.html) | Các trường hợp ứng dụng trong kinh doanh | Tin tức và dư luận · Phân tích cảm xúc · ChatGPT và công việc |  |
| [2-1](02-1_analysis_process.vi.html) | Quy trình phân tích | Thu thập · kiểm chứng · kiểm chứng và tiền xử lý | Đối đầu |
| [2-2](02-2_tools_environment.vi.html) | Môi trường và công cụ phát triển | Thư viện Python · R và các gói · IDE và trực quan hóa |  |
| [2-3](02-3_models_methods.vi.html) | Mô hình và phương pháp phân tích | Sự phát triển của NLP · Mô hình ngôn ngữ · Thống kê và học sâu | Bảng điều khiển |
| [3-1](03-1_morpheme_overview.vi.html) | Tổng quan phân tích hình thái | Xử lý ngôn ngữ tự nhiên là gì · Tách từ · Từ dừng và dạng gốc |  |
| [3-2](03-2_english_nltk.vi.html) | Phân tích dữ liệu tiếng Anh | Giới thiệu NLTK · Thực hành tiền xử lý tiếng Anh · Từ loại và tần suất |  |
| [3-3](03-3_korean_konlpy.vi.html) | Phân tích dữ liệu tiếng Hàn | Đặc thù của tiếng Hàn · Chọn bộ phân tích · Kho ngữ liệu và từ điển | Bảng điều khiển · Đối đầu |
| [4-1](04-1_embedding_overview.vi.html) | Tổng quan embedding từ | One-hot và vector · Thưa và đặc · 4 bước và điểm cần lưu ý |  |
| [4-2](04-2_tf_idf.vi.html) | Phân tích tần suất và TF-IDF | Phân tích tần suất · TF-IDF · Điều chỉnh trọng số và giới hạn | Bảng điều khiển · Đối đầu |
| [4-3](04-3_topic_lda.vi.html) | Embedding dựa trên chủ đề | Sự phát triển của nhúng · Mô hình chủ đề · Diễn giải kết quả |  |
| [5](05_midterm_review.vi.html) | **Tóm tắt giữa kỳ và câu hỏi ôn tập** · 4 câu tính toán nghiệp vụ theo giáo trình | — | — |
| [6-1](06-1_word2vec_overview.vi.html) | Tổng quan Word2Vec | Giả thuyết phân bố · nguyên lý học · phép toán trên vector |  |
| [6-2](06-2_vector_visualization.vi.html) | Trực quan hóa vector từ | Không gian embedding · PCA · t-SNE và độ lệch |  |
| [6-3](06-3_similarity.vi.html) | Đo độ tương đồng giữa các từ | Nơi cần đến độ tương đồng · độ tương đồng · so sánh và giới hạn | Bảng điều khiển · Đối đầu |
| [7-1](07-1_nlp_ai_models.vi.html) | Phân loại·hồi quy và đánh giá | Phân loại và hồi quy · vector hóa và mô hình · phân loại và đánh giá | Bảng điều khiển |
| [7-2](07-2_rnn_lstm.vi.html) | RNN và LSTM | Nền tảng mạng nơ-ron · RNN và suy biến gradient · RNN và LSTM | Đối đầu |
| [7-3](07-3_seq2seq.vi.html) | Seq2Seq và sinh văn bản | Cấu trúc Seq2Seq · Seq2Seq · học và đánh giá |  |
| [8-1](08-1_seq2seq_limits.vi.html) | Giới hạn và cải tiến của Seq2Seq | Sự tiến hóa của mô hình · giới hạn và cải thiện · ghép cặp giải pháp |  |
| [8-2](08-2_attention.vi.html) | Cơ chế chú ý | Q·K·V · chú ý · đánh giá và diễn giải | Bảng điều khiển |
| [8-3](08-3_transformer.vi.html) | Transformer | Cấu trúc Transformer · Transformer · mã hóa vị trí | Đối đầu |
| [9-1](09-1_modern_lm_overview.vi.html) | Tổng quan mô hình ngôn ngữ mới nhất | Sự phát triển của mô hình ngôn ngữ · GPT và BERT · các mô hình khác và ứng dụng |  |
| [9-2](09-2_transfer_prompt.vi.html) | Học chuyển giao và prompt | Học chuyển giao · Hugging Face · học chuyển giao và prompt | Bảng điều khiển · Đối đầu |
| [9-3](09-3_llm_rag.vi.html) | LLM và RAG | LLM và dịch vụ · chuyên biệt hóa theo lĩnh vực · LLM và RAG |  |
| [10](10_final_review.vi.html) | **Tóm tắt cuối kỳ và câu hỏi ôn tập** · 4 câu tính toán nghiệp vụ theo giáo trình | — | — |

## Màn hình đầu — Làng Malgwi (bìa pixel)

Màn hình đầu của mỗi trang là bìa pixel art RPG 16-bit. Toàn bộ loạt bài là một ngôi làng RPG duy nhất, "Làng Malgwi": mỗi buổi học gốc là một khu, mỗi trang nội dung học là một ngôi nhà. Mục lục là cổng làng, buổi 5 là quảng trường trung tâm, buổi 10 là đài quan sát trên đồi. Prompt tạo bìa: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Những gì có trong mỗi trang

- Tóm tắt 3 dòng cho người mới, giải thích các từ viết tắt tiếng Anh
- Ba phần: một điều cần mang theo → vì sao dùng cách này / công thức trợ lý hỏi thay (thu gọn) → ví von đời thường → hội thoại theo bước → thí nghiệm → lời giải và giới hạn → câu hỏi kiểm tra (có câu hỏi đánh giá bằng AI)
- Mỗi buổi có 1 bảng điều khiển và 1 trận đối đầu (ở trang tương ứng), chỉ mục tri thức và gói bản thể học · thư mục (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS)
- Mọi dữ liệu thí nghiệm là mô hình minh họa với seed cố định. Những chỗ khác với dữ liệu gốc đã được ghi ở chân trang của từng trang.

## Bản dựng

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Nguồn: An Sangsun, "Xử lý ngôn ngữ tự nhiên bằng trí tuệ nhân tạo", kịch bản và bản thảo bài giảng buổi 1~8 (2025, v1.0). Hồ sơ rà soát: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Văn bản · An Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo — Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về An Sangsun (cá nhân).

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Искусственный интеллект и анализ данных на естественном языке — лабораторное пояснение

![Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот в лаборатории на белом фоне вокруг карточек со словами — обложка серии](assets/og_series.jpg)

> Как научить машину не просто «слышать» человеческую речь, а «понимать» её — и в какой последовательности это делать?

Серия страниц-пояснений для непрофессионалов, переработанная из курса «Обработка естественного языка с помощью ИИ — Искусственный интеллект и анализ данных на естественном языке», уроки 1–8. 24 учебных содержания из конспекта (по три на урок) разложены **по одной странице на каждое**, а на каждой странице три раздела — почти всё содержание конспекта сохранено. На уроках 5 (промежуточный) и 10 (итоговый) добавлены резюме и тест. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в поединках судьями выступают стажёры Сия и Моа.

- **Открыть:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html
- Номер страницы «n-k» = n-й урок, k-е учебное содержание. Занятия 5–8 исходного курса — это уроки 6–9 серии.

## Язык

Серию можно читать на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли переводную ссылку, она откроется как есть.
- Можно добавить `?lang=en` к адресу, чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Структура (24 страницы + 2 страницы итогов + оглавление)

| Страница | Учебное содержание | Разделы ①②③ | Дополнительно |
|---|---|---|---|
| [1-1](01-1_ai_models.ru.html) | Модели ИИ и анализ естественного языка | Суждение и распознавание · правила и обучение · глубокое обучение и язык | Панель · поединки |
| [1-2](01-2_nl_data_features.ru.html) | Особенности данных на естественном языке | Структурированные и неструктурированные данные · данные естественного языка · разнообразие и изменчивость |  |
| [1-3](01-3_business_cases.ru.html) | Бизнес-примеры | Новости и общественное мнение · анализ тональности · ChatGPT и работа |  |
| [2-1](02-1_analysis_process.ru.html) | Процесс анализа | Сбор · проверка · предобработка | Поединок |
| [2-2](02-2_tools_environment.ru.html) | Среда разработки и инструменты | Библиотеки Python · R и пакеты · IDE и визуализация |  |
| [2-3](02-3_models_methods.ru.html) | Модели и методы анализа | Развитие NLP · языковые модели · статистика и глубокое обучение | Панель |
| [3-1](03-1_morpheme_overview.ru.html) | Обзор морфемного анализа | Что такое обработка естественного языка · токенизация · стоп-слова и начальная форма |  |
| [3-2](03-2_english_nltk.ru.html) | Анализ английских данных | Введение в NLTK · практика предобработки английского · части речи и частотность |  |
| [3-3](03-3_korean_konlpy.ru.html) | Анализ корейских данных | Особенности корейского · выбор анализатора · корпуса и словари | Панель · поединки |
| [4-1](04-1_embedding_overview.ru.html) | Обзор векторных представлений слов | One-hot и векторы · разреженные и плотные · 4 этапа и соображения |  |
| [4-2](04-2_tf_idf.ru.html) | Анализ частот и TF-IDF | Частотный анализ · TF-IDF · настройка весов и ограничения | Панель · поединки |
| [4-3](04-3_topic_lda.ru.html) | Эмбеддинги на основе тем | Развитие эмбеддингов · тематические модели · интерпретация результатов |  |
| [5](05_midterm_review.ru.html) | **Итоговое резюме и тест** · вопросы к занятию · 4 расчётные задачи | — | — |
| [6-1](06-1_word2vec_overview.ru.html) | Word2Vec: обзор | Гипотеза распределения · принцип обучения · векторные операции |  |
| [6-2](06-2_vector_visualization.ru.html) | Визуализация векторов слов | Пространство эмбеддингов · PCA · t-SNE и смещение |  |
| [6-3](06-3_similarity.ru.html) | Измерение сходства слов | Где нужна мера сходства · сходство · сравнение и ограничения | Панель · поединки |
| [7-1](07-1_nlp_ai_models.ru.html) | Классификация, регрессия и оценка | Классификация против регрессии · векторизация и модель · классификация и оценка | Панель |
| [7-2](07-2_rnn_lstm.ru.html) | RNN и LSTM | Основы нейронных сетей · RNN и затухание градиента · RNN и LSTM | Поединок |
| [7-3](07-3_seq2seq.ru.html) | Seq2Seq и генерация текста | Структура Seq2Seq · Seq2Seq · обучение и оценка |  |
| [8-1](08-1_seq2seq_limits.ru.html) | Ограничения и улучшения Seq2Seq | Эволюция моделей · ограничения и улучшения · подбор пар решений |  |
| [8-2](08-2_attention.ru.html) | Механизм внимания | Q·K·V · внимание · оценка и интерпретация | Панель |
| [8-3](08-3_transformer.ru.html) | Трансформер | Структура трансформера · трансформер · позиционное кодирование | Поединок |
| [9-1](09-1_modern_lm_overview.ru.html) | Обзор современных языковых моделей | Рост языковых моделей · GPT и BERT · другие модели и применение |  |
| [9-2](09-2_transfer_prompt.ru.html) | Перенос обучения и промпты | Трансферное обучение · Hugging Face · трансферное обучение и промпты | Панель · поединки |
| [9-3](09-3_llm_rag.ru.html) | LLM и RAG | LLM и сервисы · предметная специализация · LLM и RAG |  |
| [10](10_final_review.ru.html) | **Итоговое резюме и тест за семестр** · вопросы к занятию · 4 расчётные задачи | — | — |

## Первый экран — Деревня Малгви (пиксельная обложка)

Первый экран каждой страницы — пиксель-арт обложка в стиле 16-битной RPG. Вся серия — это одна RPG-деревня «Деревня Малгви»: одно занятие исходного курса — один район, одна страница учебного материала — одно здание. Оглавление — вход в деревню, 5-е занятие — центральная площадь, 10-е — смотровая на холме. Промпты для обложки: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Что есть на каждой странице

- Для тех, кто впервые: краткое резюме в 3 строки и расшифровка английских аббревиатур
- Три части: одна вещь, которую стоит унести с собой → зачем нужен этот метод / формула, о которой спрашивает ассистент (свёрнута) → аналогия из быта → пошаговый диалог → эксперимент → разбор и ограничения → контрольный вопрос (включая вопросы с оценкой ИИ)
- К каждому занятию — одна панель и один поединок (на соответствующей странице), индекс знаний и пакет онтологии и библиографии (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS)
- Все экспериментальные данные — модели с фиксированным seed, созданные для объяснения. Где данные упрощены относительно оригинала, это указано в нижнем колонтитуле соответствующей страницы.

## Сборка

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Источник: Ahn Sangsun, «Обработка естественного языка с помощью ИИ», сценарии и конспекты занятий 1–8 (2025, v1.0). Журнал проверки: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Текст · Ahn Sangsun (www.ahnboat.xyz) · генеральный директор M-Robo — права на имена персонажей, их настройки и иллюстрации принадлежат Ahn Sangsun (лично).

---

<a id="en"></a>

# Artificial Intelligence and Natural Language Data Analysis — Lab Commentary

![Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot surrounding word cards in a white-background lab, the series cover](assets/og_series.jpg)

> How do we make a machine not just "hear" human language but "understand" it, and in what order should we do that?

This series reworks the lecture "Artificial Intelligence Natural Language Processing — Artificial Intelligence and Natural Language Data Analysis" (sessions 1–8) into **lab explainer pages for non-specialist readers**. The 24 learning topics in the textbook (three per session) each get **one page**, with three sections per page, covering nearly all the textbook content. Sessions 5 (midterm) and 10 (final) include summaries and quizzes. The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot host the explanations; in the showdowns, interns Sia and Moa act as referees.

- **Open it:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html
- Page number "n-k" = the k-th learning topic of session n. Original sessions 5–8 are sessions 6–9 of this series.

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps that edition.
- Append `?lang=en`, for example, to the address to open it in that language directly.
- Translated files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (24 pages + 2 summary pages + contents)

| Page | Learning topic | Sections ①②③ | Extras |
|---|---|---|---|
| [1-1](01-1_ai_models.en.html) | AI Models and Natural Language Analysis | Judgment and recognition · rules and learning · deep learning and natural language | Dashboard · showdown |
| [1-2](01-2_nl_data_features.en.html) | Characteristics of natural language data | Structured vs. unstructured · natural language data · diversity and change |  |
| [1-3](01-3_business_cases.en.html) | Business use cases | News and public opinion · sentiment analysis · ChatGPT and work |  |
| [2-1](02-1_analysis_process.en.html) | Analysis process | Collection · verification · verification and preprocessing | Showdown |
| [2-2](02-2_tools_environment.en.html) | Development environment and tools | Python libraries · R and packages · IDEs and visualization |  |
| [2-3](02-3_models_methods.en.html) | Analysis models and methods | History of NLP · language models · statistics vs. deep learning | Dashboard |
| [3-1](03-1_morpheme_overview.en.html) | Morpheme analysis overview | What is NLP · tokenization · stopwords and base forms |  |
| [3-2](03-2_english_nltk.en.html) | English data analysis | Introduction to NLTK · English preprocessing practice · parts of speech and frequency |  |
| [3-3](03-3_korean_konlpy.en.html) | Korean Data Analysis | Features of Korean · choosing an analyzer · corpora and dictionaries | Dashboard · showdown |
| [4-1](04-1_embedding_overview.en.html) | Word embedding overview | One-hot and vectors · sparse vs. dense · four steps and considerations |  |
| [4-2](04-2_tf_idf.en.html) | Frequency analysis and TF-IDF | Frequency analysis · TF-IDF · weight tuning and limits | Dashboard · showdown |
| [4-3](04-3_topic_lda.en.html) | Topic-Based Embedding | Evolution of embeddings · topic models · interpreting results |  |
| [5](05_midterm_review.en.html) | **Mid-term summary and quiz** · Course questions · 4 applied calculation problems | — | — |
| [6-1](06-1_word2vec_overview.en.html) | Word2Vec overview | Distributional hypothesis · learning principle · vector arithmetic |  |
| [6-2](06-2_vector_visualization.en.html) | Visualizing word vectors | Embedding space · PCA · t-SNE and bias |  |
| [6-3](06-3_similarity.en.html) | Measuring word similarity | Where similarity is needed · similarity · comparison and limits | Dashboard · showdown |
| [7-1](07-1_nlp_ai_models.en.html) | Classification, regression, and evaluation | Classification vs. regression · vectorization and models · classification and evaluation | Dashboard |
| [7-2](07-2_rnn_lstm.en.html) | RNN and LSTM | Neural network basics · RNN and vanishing gradients · RNN and LSTM | Showdown |
| [7-3](07-3_seq2seq.en.html) | Seq2Seq and text generation | Seq2Seq structure · Seq2Seq · training and evaluation |  |
| [8-1](08-1_seq2seq_limits.en.html) | Limits of Seq2Seq and improvements | Evolution of models · limits and improvements · matching remedies |  |
| [8-2](08-2_attention.en.html) | Attention mechanism | Q, K, V · attention · evaluation and interpretation | Dashboard |
| [8-3](08-3_transformer.en.html) | Transformer | Transformer structure · Transformer · positional encoding | Showdown |
| [9-1](09-1_modern_lm_overview.en.html) | Overview of modern language models | Growth of language models · GPT and BERT · other models and uses |  |
| [9-2](09-2_transfer_prompt.en.html) | Transfer learning and prompting | Transfer learning · Hugging Face · transfer learning and prompting | Dashboard · showdown |
| [9-3](09-3_llm_rag.en.html) | LLM and RAG | LLMs and services · domain specialization · LLMs and RAG |  |
| [10](10_final_review.en.html) | **Final summary and quiz** · Course questions · 4 applied calculation problems | — | — |

## Front screen — Malgwi Village (pixel cover)

The front screen of every page is a 16-bit RPG pixel-art cover. The whole series is one RPG village, "Malgwi Village." One lecture session of the original course is one district, and one study page is one building. The table of contents is the village entrance, Session 5 is the central square, and Session 10 is the hilltop lookout. Cover prompt: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## What each page contains

- A 3-line summary for first-time readers, and an explanation of English abbreviations
- Three sections: one takeaway → why this method is used / formulas the assistant asks about (collapsed) → in everyday terms → step-by-step dialogue → experiment → solution and limits → check quiz (including AI-judged items)
- Each session has one dashboard and one showdown match (on that page), plus a knowledge index and an ontology & bibliography package (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS).
- All experimental data are explanatory models with fixed seeds. Where they differ from the original data, this is noted in the footer of each page.

## Build

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Source: Ahn Sangsun, "Artificial Intelligence Natural Language Processing," storyboards and scripts for lectures 1–8 (2025, v1.0). Review record: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc. — Copyright in the character names, settings, and illustrations belongs to Ahn Sangsun (individually).

---

<a id="zh"></a>

# 人工智能与自然语言数据分析——实验室讲解

![博士、助手（Haru）、果蝇研究员、算盘宝在白色背景实验室里围着单词卡的系列封面](assets/og_series.jpg)

> 机器不只是“听见”人的话，而是要“听懂”它，需要先做什么、按什么顺序来做？

本系列是把课程《人工智能自然语言处理 — 人工智能与自然语言数据分析》第1–8讲改写成**面向非专业读者的实验室解说页面**。教案的24个学习内容（每讲3个）各做成**一页**，每页用三个部分展开，几乎涵盖教案全部内容，并在第5讲（期中）与第10讲（期末）加入总结和测验。由博士、助手（Haru）、果蝇研究员和算盘宝主持，对决环节由实习生西娅、茉雅担任裁判。

- **直接查看：** https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html
- 页码「n-k」= 第n讲的第k个学习内容。原课程第5–8讲即本系列的第6–9讲。

## 语言

本系列提供韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## 结构（24页 + 总结2页 + 目录）

| 页 | 学习内容 | 部分 ①②③ | 其他内容 |
|---|---|---|---|
| [1-1](01-1_ai_models.zh.html) | AI 模型与自然语言分析 | 判断与识别 · 规则与学习 · 深度学习与自然语言 | 仪表盘 · 对决 |
| [1-2](01-2_nl_data_features.zh.html) | 自然语言数据的特点 | 结构化与非结构化 · 自然语言数据 · 多样性与变化 |  |
| [1-3](01-3_business_cases.zh.html) | 商业应用案例 | 新闻与舆情 · 情感分析 · ChatGPT 与工作 |  |
| [2-1](02-1_analysis_process.zh.html) | 分析流程 | 收集 · 验证 · 验证·预处理 | 对决 |
| [2-2](02-2_tools_environment.zh.html) | 开发环境与工具 | Python 库 · R 与包 · IDE 与可视化 |  |
| [2-3](02-3_models_methods.zh.html) | 分析模型与方法论 | NLP 的发展 · 语言模型 · 统计与深度学习 | 仪表盘 |
| [3-1](03-1_morpheme_overview.zh.html) | 词素分析概述 | 什么是自然语言处理 · 分词 · 停用词与词形还原 |  |
| [3-2](03-2_english_nltk.zh.html) | 英文数据分析 | NLTK 简介 · 英文预处理实践 · 词性与词频 |  |
| [3-3](03-3_korean_konlpy.zh.html) | 韩文数据分析 | 韩文的特殊性 · 选择分析器 · 语料库与词典 | 仪表盘 · 对决 |
| [4-1](04-1_embedding_overview.zh.html) | 词嵌入概述 | One-hot 与向量 · 稀疏与稠密 · 四步与注意事项 |  |
| [4-2](04-2_tf_idf.zh.html) | 词频分析与 TF-IDF | 词频分析 · TF-IDF · 权重调整与局限 | 仪表盘 · 对决 |
| [4-3](04-3_topic_lda.zh.html) | 基于主题的嵌入 | 嵌入的发展 · 主题模型 · 结果解读 |  |
| [5](05_midterm_review.zh.html) | **期中总结与测验** · 教案题目 · 业务计算 4 题 | — | — |
| [6-1](06-1_word2vec_overview.zh.html) | Word2Vec 概述 | 分布假设 · 学习原理 · 向量运算 |  |
| [6-2](06-2_vector_visualization.zh.html) | 词向量的可视化 | 嵌入空间 · PCA · t-SNE 与偏置 |  |
| [6-3](06-3_similarity.zh.html) | 词语相似度的测量 | 需要相似度的场合 · 相似度 · 其他方法与局限 | 仪表盘 · 对决 |
| [7-1](07-1_nlp_ai_models.zh.html) | 分类·回归与评估 | 分类与回归 · 向量化与模型 · 分类与评估 | 仪表盘 |
| [7-2](07-2_rnn_lstm.zh.html) | RNN 与 LSTM | 神经网络基础 · RNN 与梯度消失 · RNN 与 LSTM | 对决 |
| [7-3](07-3_seq2seq.zh.html) | Seq2Seq 与文本生成 | Seq2Seq 结构 · Seq2Seq · 训练与评估 |  |
| [8-1](08-1_seq2seq_limits.zh.html) | Seq2Seq 的局限与改进 | 模型的演进 · 局限与改进 · 改进措施配对 |  |
| [8-2](08-2_attention.zh.html) | 注意力机制 | Q·K·V · 注意力 · 评估与解释 | 仪表盘 |
| [8-3](08-3_transformer.zh.html) | Transformer | Transformer 结构 · Transformer · 位置编码 | 对决 |
| [9-1](09-1_modern_lm_overview.zh.html) | 最新语言模型概览 | 语言模型的发展 · GPT 与 BERT · 其他模型与用途 |  |
| [9-2](09-2_transfer_prompt.zh.html) | 迁移学习与提示词 | 迁移学习 · Hugging Face · 迁移学习·提示 | 仪表盘 · 对决 |
| [9-3](09-3_llm_rag.zh.html) | LLM 与 RAG | LLM 与服务 · 领域专用 · LLM 与 RAG |  |
| [10](10_final_review.zh.html) | **期末总结与测验** · 教案题目 · 业务计算 4 题 | — | — |

## 首页 — 话语村（像素封面）

每一页的首页都是 16 位 RPG 像素风封面。整个系列是同一个 RPG 村庄「话语村」，原课程的每一讲是一个街区，每一节学习内容是一座建筑。目录是村口，第 5 讲是中央广场，第 10 讲是山坡上的瞭望台。封面提示词：[docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## 每页包含的内容

- 给初次到访者的 3 句话摘要，英文缩写解释
- 三个部分：应带走的一点 → 为什么用这种方法 / 助手代为提问的公式（可折叠） → 用日常来比喻 → 分步对话 → 实验 → 解答与局限 → 确认测验（含 AI 判断题）
- 每讲 1 个仪表板、1 场对决（对应该页），知识索引与本体·文献包（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS）
- 所有实验数据均为固定随机种子的说明用模型。与原始数据不同之处已在各页页脚注明。

## 构建

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

资料：安商善（Ahn Sangsun），《人工智能自然语言处理》第 1–8 讲课程分镜稿与讲稿（2025，v1.0）。审阅记录：[docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

文 · Ahn Sangsun (www.ahnboat.xyz) · M-Robo 公司 CEO — 角色名称、设定与图像的著作权归 Ahn Sangsun（个人）所有。

---

<a id="ja"></a>

# 人工知能と自然言語データ分析 — 研究室解説

![博士、助手（ハル）、ショウジョウバエ研究員、アバボットが白い背景の研究室で単語カードを囲むシリーズ表紙](assets/og_series.jpg)

> 機械が人の言葉を「聞く」だけでなく「理解する」ようにするには、何を、どんな順番で行えばよいのか？

講義「人工知能 自然言語処理 — 人工知能と自然言語データ分析」第1〜8回を、**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。教材の学習内容24項目（回ごとに3つ）を**1ページずつ**、ページごとに3つのパートに展開し、教材の内容をほぼすべて収めました。第5回（中間）・第10回（期末）には要約整理とクイズを入れています。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を務めます。

- **すぐ見る：** https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html
- ページ番号「n-k」= n回目の k番目の学習内容。元の講義の第5〜8回はこのシリーズの第6〜9回です。

## 言語

このシリーズは韓国語の原本と外国語版6言語で読むことができます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選んでください。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（24ページ + 要約2ページ + 目次）

| ページ | 学習内容 | パート ①②③ | さらに充実 |
|---|---|---|---|
| [1-1](01-1_ai_models.ja.html) | AIモデルと自然言語分析 | 判断と認識 · ルールと学習 · 深層学習と自然言語 | ダッシュボード · 対決 |
| [1-2](01-2_nl_data_features.ja.html) | 自然言語データの特徴 | 構造化と非構造化 · 自然言語データ · 多様性と変化 |  |
| [1-3](01-3_business_cases.ja.html) | ビジネス活用事例 | ニュースと世論 · 感情分析 · ChatGPTと仕事 |  |
| [2-1](02-1_analysis_process.ja.html) | 分析プロセス | 収集 · 検証 · 検証・前処理 | 対決 |
| [2-2](02-2_tools_environment.ja.html) | 開発環境とツール | Pythonライブラリ · RとパッケージIDEと可視化 |  |
| [2-3](02-3_models_methods.ja.html) | 分析モデルと方法論 | NLPの発展 · 言語モデル · 統計と深層学習 | ダッシュボード |
| [3-1](03-1_morpheme_overview.ja.html) | 形態素分析の概要 | 自然言語処理とは · トークン化 · ストップワードと原形 |  |
| [3-2](03-2_english_nltk.ja.html) | 英語データ分析 | NLTKの紹介 · 英語の前処理実習 · 品詞と頻度 |  |
| [3-3](03-3_korean_konlpy.ja.html) | 韓国語データ分析 | 韓国語の特殊性 · 分析器の選び方 · コーパスと辞書 | ダッシュボード · 対決 |
| [4-1](04-1_embedding_overview.ja.html) | 単語埋め込みの概要 | ワンホットとベクトル · スパースと密 · 4段階と考慮事項 |  |
| [4-2](04-2_tf_idf.ja.html) | 頻度分析とTF-IDF | 頻度分析 · TF-IDF · 重み調整と限界 | ダッシュボード · 対決 |
| [4-3](04-3_topic_lda.ja.html) | トピックベースの埋め込み | 埋め込みの発展 · トピックモデル · 結果の解釈 |  |
| [5](05_midterm_review.ja.html) | **中間まとめとクイズ** · 教材問題 · 業務計算4問 | — | — |
| [6-1](06-1_word2vec_overview.ja.html) | Word2Vec 概要 | 分布仮説・学習原理・ベクトル演算 |  |
| [6-2](06-2_vector_visualization.ja.html) | 単語ベクトルの可視化 | 埋め込み空間・PCA・t-SNEとバイアス |  |
| [6-3](06-3_similarity.ja.html) | 単語の類似度測定 | 類似度が必要な場面・類似度・他の手法と限界 | ダッシュボード · 対決 |
| [7-1](07-1_nlp_ai_models.ja.html) | 分類・回帰と評価 | 分類対回帰・ベクトル化とモデル・分類と評価 | ダッシュボード |
| [7-2](07-2_rnn_lstm.ja.html) | RNNとLSTM | ニューラルネットワーク基礎・RNNと勾配消失・RNNとLSTM | 対決 |
| [7-3](07-3_seq2seq.ja.html) | Seq2Seqとテキスト生成 | Seq2Seq構造・Seq2Seq・学習と評価 |  |
| [8-1](08-1_seq2seq_limits.ja.html) | Seq2Seq の限界と改善 | モデルの進化・限界と改善・改善策の組み合わせ |  |
| [8-2](08-2_attention.ja.html) | アテンション機構 | Q・K・V・アテンション・評価と解釈 | ダッシュボード |
| [8-3](08-3_transformer.ja.html) | Transformer | Transformer構造・Transformer・ポジショナルエンコーディング | 対決 |
| [9-1](09-1_modern_lm_overview.ja.html) | 最新言語モデルの概要 | 言語モデルの成長・GPTとBERT・その他のモデルと用途 |  |
| [9-2](09-2_transfer_prompt.ja.html) | 転移学習とプロンプト | 転移学習・Hugging Face・転移学習とプロンプト | ダッシュボード · 対決 |
| [9-3](09-3_llm_rag.ja.html) | LLMとRAG | LLMとサービス・ドメイン特化・LLMとRAG |  |
| [10](10_final_review.ja.html) | **期末まとめとクイズ** · 教材問題 · 業務計算4問 | — | — |

## 最初の画面 — 言葉の村（ピクセル表紙）

どのページの最初の画面も16ビットRPGのピクセルアート表紙です。シリーズ全体が一つのRPGの村「言葉の村」で、元の講義の1回が1つのエリア、学習内容の1ページが1軒の建物です。目次は村の入口、5回目は中央広場、10回目は丘の上の展望台です。表紙のプロンプト：[docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## 各ページに含まれるもの

- 初めての方への3行要約、英語略語の説明
- セクション3つ：持ち帰る一つのこと → なぜこの方法を使うのか / 助手が代わりに尋ねる数式（折りたたみ） → 日常でいえば → 段階的な対話 → 実験 → 解説・限界 → 確認クイズ（AI判断問題を含む）
- 各回にダッシュボード1つ・対決1戦（該当ページ）、知識索引とオントロジー・書誌パッケージ（JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS）
- すべての実験データは乱数シードを固定した説明用モデルです。原データと異なる扱いをした箇所は各ページのフッターに明記しています。

## ビルド

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

出典：安相善（アン・サンソン）「人工知能の自然言語処理」第1〜8回講義ストーリーボード・原稿（2025、v1.0）。レビュー記録：[docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

文・安相善（www.ahnboat.xyz）・株式会社M-Robo 代表 — キャラクター名・設定・絵の著作権は安相善（個人）に帰属します。

---

<a id="uz"></a>

# Sun'iy intellekt va tabiiy til maʼlumotlarini tahlil qilish — tadqiqot markazi izohi

![Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot oq fonli laboratoriyada soʻz kartochkalarini oʻrab turgan seriya muqovasi](assets/og_series.jpg)

> Mashina insон gapini «eshitib» qolmay, uni «tushunishi» uchun nimani va qanday tartibda qilish kerak?

Ushbu seriya «Sun'iy intellekt tabiiy tilni qayta ishlash — Sun'iy intellekt va tabiiy til maʼlumotlarini tahlil qilish» dars materialining 1–8-darslari asosida **nospetsialist oʻquvchilar uchun tadqiqot markazi izohi** koʻrinishida qayta yaratilgan. Dars materialidagi 24 ta oʻquv mazmuni (har darsda 3 tadan) **har bir betga bittadan**, har bet 3 ta qismga ajratilgan holda, dars mazmunining deyarli hammasi qamrab olingan; 5-dars (oraliq) va 10-dars (yakuniy) da xulosa va test berilgan. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot rahbarlik qiladi, bellashuvda stajyor Sia va Moa hakam boʻladi.

- **To'g'ridan-to'g'ri ochish:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html
- Bet raqami «n-k» = n-darsning k-chi oʻquv mazmuni. Asl kursning 5–8-darslari bu seriyada 6–9-darslar.

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tilidagi tarjimada koʻriladi.

- Tanlash usuli: sahifaning yuqorisidagi 🌐 til tanlash ro'yxati yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik almashish: koreys tilidagi sahifaga birinchi marta kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, shu tilda darhol ochiladi.
- Tilning fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To'g'ridan-to'g'ri ochish |
|---|---|---|
| 한국어 | `index.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma (24 bet + 2 bet xulosa + mundarija)

| Bet | Oʻquv mazmuni | Qismlar ①②③ | Qo'shimcha |
|---|---|---|---|
| [1-1](01-1_ai_models.uz.html) | AI modellari va tabiiy til tahlili | Qaror va tanib olish · Qoida va oʻrganish · Deep learning va tabiiy til | Boshqaruv paneli · bellashuv |
| [1-2](01-2_nl_data_features.uz.html) | Tabiiy til maʼlumotining xususiyatlari | Strukturalangan va strukturalanmagan · Tabiiy til maʼlumoti · Xilma-xillik va oʻzgarish |  |
| [1-3](01-3_business_cases.uz.html) | Biznesda qoʻllash misollari | Yangiliklar va jamoatchilik fikri · Sentiment tahlili · ChatGPT va ish |  |
| [2-1](02-1_analysis_process.uz.html) | Tahlil jarayoni | Yigʻish · tekshirish · tekshirish va qayta ishlash | Bellashuv |
| [2-2](02-2_tools_environment.uz.html) | Ishlab chiqish muhiti va vositalar | Python kutubxonalari · R va paketlar · IDE va vizualizatsiya |  |
| [2-3](02-3_models_methods.uz.html) | Tahlil modellari va metodologiya | NLPning rivojlanishi · Til modellari · Statistika va deep learning | Boshqaruv paneli |
| [3-1](03-1_morpheme_overview.uz.html) | Morfema tahlili: umumiy koʻrinish | Tabiiy tilni qayta ishlash nima · Tokenizatsiya · Toʻxtash soʻzlari va asliga qaytarish |  |
| [3-2](03-2_english_nltk.uz.html) | Ingliz tili ma’lumotlarini tahlil qilish | NLTKga kirish · Ingliz tili qayta ishlash amaliyoti · Soʻz turkumi va chastota |  |
| [3-3](03-3_korean_konlpy.uz.html) | Koreys tili maʼlumotlarini tahlil qilish | Koreys tilining oʻziga xosligi · Tahlilchini tanlash · Korpus va lugʻat | Boshqaruv paneli · bellashuv |
| [4-1](04-1_embedding_overview.uz.html) | So'z embeddingi: umumiy koʻrinish | One-hot va vektor · Siyrak va zich · 4 bosqich va e'tibor |  |
| [4-2](04-2_tf_idf.uz.html) | Chastota tahlili va TF-IDF | Chastota tahlili · TF-IDF · Ogʻirlikni sozlash va cheklovlar | Boshqaruv paneli · bellashuv |
| [4-3](04-3_topic_lda.uz.html) | Mavzuga asoslangan embedding | Embeddingning rivojlanishi · Mavzu modeli · Natijani talqin qilish |  |
| [5](05_midterm_review.uz.html) | **Oraliq xulosa va test** · Dars savollari · Amaliy hisob-kitoblar, 4 ta masala | — | — |
| [6-1](06-1_word2vec_overview.uz.html) | Word2Vec haqida umumiy ma'lumot | Taqsimot gipotezasi · Oʻrganish printsipi · Vektor amallari |  |
| [6-2](06-2_vector_visualization.uz.html) | Soʻz vektorlarini vizualizatsiya qilish | Embedding fazosi · PCA · t-SNE va siljish (bias) |  |
| [6-3](06-3_similarity.uz.html) | Soʻzlar oʻxshashligini oʻlchash | O'xshashlik kerak bo'lgan joylar · O'xshashlik · Boshqa usullar va cheklovlar | Boshqaruv paneli · bellashuv |
| [7-1](07-1_nlp_ai_models.uz.html) | Tasniflash/regressiya va baholash | Tasniflash va regressiya · Vektorlash va model · Tasniflash va baholash | Boshqaruv paneli |
| [7-2](07-2_rnn_lstm.uz.html) | RNN va LSTM | Neyron tarmoq asoslari · RNN va gradiyent yoʻqolishi · RNN va LSTM | Bellashuv |
| [7-3](07-3_seq2seq.uz.html) | Seq2Seq va matn generatsiyasi | Seq2Seq tuzilishi · Seq2Seq · Oʻqitish va baholash |  |
| [8-1](08-1_seq2seq_limits.uz.html) | Seq2Seq cheklovlari va yaxshilash | Modellarning rivoji · Cheklovlar va yaxshilash · Yechimlarni juftlash |  |
| [8-2](08-2_attention.uz.html) | Attention mexanizmi | Q·K·V · Attention · Baholash va izohlash | Boshqaruv paneli |
| [8-3](08-3_transformer.uz.html) | Transformer | Transformer tuzilishi · Transformer · Pozitsion kodlash | Bellashuv |
| [9-1](09-1_modern_lm_overview.uz.html) | Zamonaviy til modellari haqida umumiy ma'lumot | Til modellarining rivoji · GPT va BERT · Boshqa modellar va qoʻllanilishi |  |
| [9-2](09-2_transfer_prompt.uz.html) | Uzatish o'rganish va prompt | Transfer learning · Hugging Face · Transfer learning va prompt | Boshqaruv paneli · bellashuv |
| [9-3](09-3_llm_rag.uz.html) | LLM va RAG | LLM va xizmatlar · Sohaga moslashtirish · LLM va RAG |  |
| [10](10_final_review.uz.html) | **Yakuniy xulosa va test** · Dars savollari · Amaliy hisob-kitoblar, 4 ta masala | — | — |

## Bosh sahifa — Soʻz qishlogʻi (piksel muqova)

Har bir sahifaning bosh qismi 16-bitli RPG piksel-art muqovasidan iborat. Butun seriya bitta RPG qishloq — «Soʻz qishlogʻi»dir: asl kursning har bir mashgʻuloti bitta hudud, har bir oʻquv sahifasi esa bitta bino. Mundarija qishloq kirish joyi, 5-mashgʻulot markaziy maydon, 10-mashgʻulot tepalikdagi kuzatuv minorasi. Muqova uchun prompt: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Har bir sahifada nimalar bor

- Birinchi marta kelganlar uchun 3 qatorli xulosa, ingliz qisqartmalari izohi
- Qism uchta: Olib ketadigan bitta narsa → Nega aynan shu usul ishlatiladi / Yordamchi o'rniga so'raydigan formula (yig'iladi) → Kundalik hayotda → Bosqichma-bosqich suhbat → Tajriba → Yechim va cheklovlar → Tekshiruv testi (AI baholaydigan savollar bilan)
- Har bir mashgʻulot uchun bitta dashbord va bitta bellashuv (tegishli sahifada), bilimlar indeksi hamda ontologiya va bibliografiya toʻplami (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS)
- Barcha tajriba ma'lumotlari tasodifiy urugʻi qat'iy belgilangan tushuntirish modellaridir. Asl ma'lumotlardan farq qilgan joylar har bir sahifa pastki qismida ko'rsatilgan.

## Yig'ish

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Manba: Ahn Sangsun, «Sun'iy intellekt va tabiiy tilni qayta ishlash», 1–8-mashgʻulotlar storyboard va matnlari (2025, v1.0). Tekshiruv yozuvi: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Matn · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari — qahramon nomlari, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli.

---

<a id="ru"></a>

# Искусственный интеллект и анализ данных на естественном языке — лабораторное пояснение

![Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот в лаборатории на белом фоне вокруг карточек со словами — обложка серии](assets/og_series.jpg)

> Как научить машину не просто «слышать» человеческую речь, а «понимать» её — и в какой последовательности это делать?

Серия страниц-пояснений для непрофессионалов, переработанная из курса «Обработка естественного языка с помощью ИИ — Искусственный интеллект и анализ данных на естественном языке», уроки 1–8. 24 учебных содержания из конспекта (по три на урок) разложены **по одной странице на каждое**, а на каждой странице три раздела — почти всё содержание конспекта сохранено. На уроках 5 (промежуточный) и 10 (итоговый) добавлены резюме и тест. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в поединках судьями выступают стажёры Сия и Моа.

- **Открыть:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html
- Номер страницы «n-k» = n-й урок, k-е учебное содержание. Занятия 5–8 исходного курса — это уроки 6–9 серии.

## Язык

Серию можно читать на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли переводную ссылку, она откроется как есть.
- Можно добавить `?lang=en` к адресу, чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Структура (24 страницы + 2 страницы итогов + оглавление)

| Страница | Учебное содержание | Разделы ①②③ | Дополнительно |
|---|---|---|---|
| [1-1](01-1_ai_models.ru.html) | Модели ИИ и анализ естественного языка | Суждение и распознавание · правила и обучение · глубокое обучение и язык | Панель · поединки |
| [1-2](01-2_nl_data_features.ru.html) | Особенности данных на естественном языке | Структурированные и неструктурированные данные · данные естественного языка · разнообразие и изменчивость |  |
| [1-3](01-3_business_cases.ru.html) | Бизнес-примеры | Новости и общественное мнение · анализ тональности · ChatGPT и работа |  |
| [2-1](02-1_analysis_process.ru.html) | Процесс анализа | Сбор · проверка · предобработка | Поединок |
| [2-2](02-2_tools_environment.ru.html) | Среда разработки и инструменты | Библиотеки Python · R и пакеты · IDE и визуализация |  |
| [2-3](02-3_models_methods.ru.html) | Модели и методы анализа | Развитие NLP · языковые модели · статистика и глубокое обучение | Панель |
| [3-1](03-1_morpheme_overview.ru.html) | Обзор морфемного анализа | Что такое обработка естественного языка · токенизация · стоп-слова и начальная форма |  |
| [3-2](03-2_english_nltk.ru.html) | Анализ английских данных | Введение в NLTK · практика предобработки английского · части речи и частотность |  |
| [3-3](03-3_korean_konlpy.ru.html) | Анализ корейских данных | Особенности корейского · выбор анализатора · корпуса и словари | Панель · поединки |
| [4-1](04-1_embedding_overview.ru.html) | Обзор векторных представлений слов | One-hot и векторы · разреженные и плотные · 4 этапа и соображения |  |
| [4-2](04-2_tf_idf.ru.html) | Анализ частот и TF-IDF | Частотный анализ · TF-IDF · настройка весов и ограничения | Панель · поединки |
| [4-3](04-3_topic_lda.ru.html) | Эмбеддинги на основе тем | Развитие эмбеддингов · тематические модели · интерпретация результатов |  |
| [5](05_midterm_review.ru.html) | **Итоговое резюме и тест** · вопросы к занятию · 4 расчётные задачи | — | — |
| [6-1](06-1_word2vec_overview.ru.html) | Word2Vec: обзор | Гипотеза распределения · принцип обучения · векторные операции |  |
| [6-2](06-2_vector_visualization.ru.html) | Визуализация векторов слов | Пространство эмбеддингов · PCA · t-SNE и смещение |  |
| [6-3](06-3_similarity.ru.html) | Измерение сходства слов | Где нужна мера сходства · сходство · сравнение и ограничения | Панель · поединки |
| [7-1](07-1_nlp_ai_models.ru.html) | Классификация, регрессия и оценка | Классификация против регрессии · векторизация и модель · классификация и оценка | Панель |
| [7-2](07-2_rnn_lstm.ru.html) | RNN и LSTM | Основы нейронных сетей · RNN и затухание градиента · RNN и LSTM | Поединок |
| [7-3](07-3_seq2seq.ru.html) | Seq2Seq и генерация текста | Структура Seq2Seq · Seq2Seq · обучение и оценка |  |
| [8-1](08-1_seq2seq_limits.ru.html) | Ограничения и улучшения Seq2Seq | Эволюция моделей · ограничения и улучшения · подбор пар решений |  |
| [8-2](08-2_attention.ru.html) | Механизм внимания | Q·K·V · внимание · оценка и интерпретация | Панель |
| [8-3](08-3_transformer.ru.html) | Трансформер | Структура трансформера · трансформер · позиционное кодирование | Поединок |
| [9-1](09-1_modern_lm_overview.ru.html) | Обзор современных языковых моделей | Рост языковых моделей · GPT и BERT · другие модели и применение |  |
| [9-2](09-2_transfer_prompt.ru.html) | Перенос обучения и промпты | Трансферное обучение · Hugging Face · трансферное обучение и промпты | Панель · поединки |
| [9-3](09-3_llm_rag.ru.html) | LLM и RAG | LLM и сервисы · предметная специализация · LLM и RAG |  |
| [10](10_final_review.ru.html) | **Итоговое резюме и тест за семестр** · вопросы к занятию · 4 расчётные задачи | — | — |

## Первый экран — Деревня Малгви (пиксельная обложка)

Первый экран каждой страницы — пиксель-арт обложка в стиле 16-битной RPG. Вся серия — это одна RPG-деревня «Деревня Малгви»: одно занятие исходного курса — один район, одна страница учебного материала — одно здание. Оглавление — вход в деревню, 5-е занятие — центральная площадь, 10-е — смотровая на холме. Промпты для обложки: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Что есть на каждой странице

- Для тех, кто впервые: краткое резюме в 3 строки и расшифровка английских аббревиатур
- Три части: одна вещь, которую стоит унести с собой → зачем нужен этот метод / формула, о которой спрашивает ассистент (свёрнута) → аналогия из быта → пошаговый диалог → эксперимент → разбор и ограничения → контрольный вопрос (включая вопросы с оценкой ИИ)
- К каждому занятию — одна панель и один поединок (на соответствующей странице), индекс знаний и пакет онтологии и библиографии (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS)
- Все экспериментальные данные — модели с фиксированным seed, созданные для объяснения. Где данные упрощены относительно оригинала, это указано в нижнем колонтитуле соответствующей страницы.

## Сборка

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Источник: Ahn Sangsun, «Обработка естественного языка с помощью ИИ», сценарии и конспекты занятий 1–8 (2025, v1.0). Журнал проверки: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Текст · Ahn Sangsun (www.ahnboat.xyz) · генеральный директор M-Robo — права на имена персонажей, их настройки и иллюстрации принадлежат Ahn Sangsun (лично).

---

<a id="vi"></a>

# Trí tuệ nhân tạo và phân tích dữ liệu ngôn ngữ tự nhiên — Giải thích phòng nghiên cứu

![Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot quanh các thẻ từ trong phòng thí nghiệm nền trắng — ảnh bìa chuỗi](assets/og_series.jpg)

> Muốn máy tính không chỉ “nghe” mà còn “hiểu” lời người, phải làm gì và theo thứ tự nào?

Đây là chuỗi **trang giải thích phòng nghiên cứu dành cho người không chuyên**, được làm lại từ bài giảng “Xử lý ngôn ngữ tự nhiên trong trí tuệ nhân tạo — Trí tuệ nhân tạo và phân tích dữ liệu ngôn ngữ tự nhiên” chương 1–8. Gồm 24 học liệu từ giáo trình (3 mục mỗi chương), **mỗi mục một trang** và chia thành ba phần để bao quát gần như toàn bộ nội dung; chương 5 (giữa kỳ) và chương 10 (cuối kỳ) có tóm tắt và trắc nghiệm. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; trong phần đối đầu, thực tập sinh Sia và Moa làm trọng tài.

- **Xem ngay:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html
- Số trang “n-k” = mục học thứ k của chương n. Chương 5–8 của bài giảng gốc là chương 6–9 của chuỗi này.

## Ngôn ngữ

Chuỗi này có thể xem bằng bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Chọn ngôn ngữ ở menu trên cùng, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tên tệp của bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (24 trang + 2 trang tóm tắt + mục lục)

| Trang | Mục học | Phần ①②③ | Còn có |
|---|---|---|---|
| [1-1](01-1_ai_models.vi.html) | Phân tích mô hình AI và ngôn ngữ tự nhiên | Phán đoán và nhận diện · Quy tắc và học máy · Học sâu và ngôn ngữ tự nhiên | Bảng điều khiển · Đối đầu |
| [1-2](01-2_nl_data_features.vi.html) | Đặc điểm của dữ liệu ngôn ngữ tự nhiên | Dữ liệu có cấu trúc và phi cấu trúc · Dữ liệu ngôn ngữ tự nhiên · Đa dạng và thay đổi |  |
| [1-3](01-3_business_cases.vi.html) | Các trường hợp ứng dụng trong kinh doanh | Tin tức và dư luận · Phân tích cảm xúc · ChatGPT và công việc |  |
| [2-1](02-1_analysis_process.vi.html) | Quy trình phân tích | Thu thập · kiểm chứng · kiểm chứng và tiền xử lý | Đối đầu |
| [2-2](02-2_tools_environment.vi.html) | Môi trường và công cụ phát triển | Thư viện Python · R và các gói · IDE và trực quan hóa |  |
| [2-3](02-3_models_methods.vi.html) | Mô hình và phương pháp phân tích | Sự phát triển của NLP · Mô hình ngôn ngữ · Thống kê và học sâu | Bảng điều khiển |
| [3-1](03-1_morpheme_overview.vi.html) | Tổng quan phân tích hình thái | Xử lý ngôn ngữ tự nhiên là gì · Tách từ · Từ dừng và dạng gốc |  |
| [3-2](03-2_english_nltk.vi.html) | Phân tích dữ liệu tiếng Anh | Giới thiệu NLTK · Thực hành tiền xử lý tiếng Anh · Từ loại và tần suất |  |
| [3-3](03-3_korean_konlpy.vi.html) | Phân tích dữ liệu tiếng Hàn | Đặc thù của tiếng Hàn · Chọn bộ phân tích · Kho ngữ liệu và từ điển | Bảng điều khiển · Đối đầu |
| [4-1](04-1_embedding_overview.vi.html) | Tổng quan embedding từ | One-hot và vector · Thưa và đặc · 4 bước và điểm cần lưu ý |  |
| [4-2](04-2_tf_idf.vi.html) | Phân tích tần suất và TF-IDF | Phân tích tần suất · TF-IDF · Điều chỉnh trọng số và giới hạn | Bảng điều khiển · Đối đầu |
| [4-3](04-3_topic_lda.vi.html) | Embedding dựa trên chủ đề | Sự phát triển của nhúng · Mô hình chủ đề · Diễn giải kết quả |  |
| [5](05_midterm_review.vi.html) | **Tóm tắt giữa kỳ và câu hỏi ôn tập** · 4 câu tính toán nghiệp vụ theo giáo trình | — | — |
| [6-1](06-1_word2vec_overview.vi.html) | Tổng quan Word2Vec | Giả thuyết phân bố · nguyên lý học · phép toán trên vector |  |
| [6-2](06-2_vector_visualization.vi.html) | Trực quan hóa vector từ | Không gian embedding · PCA · t-SNE và độ lệch |  |
| [6-3](06-3_similarity.vi.html) | Đo độ tương đồng giữa các từ | Nơi cần đến độ tương đồng · độ tương đồng · so sánh và giới hạn | Bảng điều khiển · Đối đầu |
| [7-1](07-1_nlp_ai_models.vi.html) | Phân loại·hồi quy và đánh giá | Phân loại và hồi quy · vector hóa và mô hình · phân loại và đánh giá | Bảng điều khiển |
| [7-2](07-2_rnn_lstm.vi.html) | RNN và LSTM | Nền tảng mạng nơ-ron · RNN và suy biến gradient · RNN và LSTM | Đối đầu |
| [7-3](07-3_seq2seq.vi.html) | Seq2Seq và sinh văn bản | Cấu trúc Seq2Seq · Seq2Seq · học và đánh giá |  |
| [8-1](08-1_seq2seq_limits.vi.html) | Giới hạn và cải tiến của Seq2Seq | Sự tiến hóa của mô hình · giới hạn và cải thiện · ghép cặp giải pháp |  |
| [8-2](08-2_attention.vi.html) | Cơ chế chú ý | Q·K·V · chú ý · đánh giá và diễn giải | Bảng điều khiển |
| [8-3](08-3_transformer.vi.html) | Transformer | Cấu trúc Transformer · Transformer · mã hóa vị trí | Đối đầu |
| [9-1](09-1_modern_lm_overview.vi.html) | Tổng quan mô hình ngôn ngữ mới nhất | Sự phát triển của mô hình ngôn ngữ · GPT và BERT · các mô hình khác và ứng dụng |  |
| [9-2](09-2_transfer_prompt.vi.html) | Học chuyển giao và prompt | Học chuyển giao · Hugging Face · học chuyển giao và prompt | Bảng điều khiển · Đối đầu |
| [9-3](09-3_llm_rag.vi.html) | LLM và RAG | LLM và dịch vụ · chuyên biệt hóa theo lĩnh vực · LLM và RAG |  |
| [10](10_final_review.vi.html) | **Tóm tắt cuối kỳ và câu hỏi ôn tập** · 4 câu tính toán nghiệp vụ theo giáo trình | — | — |

## Màn hình đầu — Làng Malgwi (bìa pixel)

Màn hình đầu của mỗi trang là bìa pixel art RPG 16-bit. Toàn bộ loạt bài là một ngôi làng RPG duy nhất, "Làng Malgwi": mỗi buổi học gốc là một khu, mỗi trang nội dung học là một ngôi nhà. Mục lục là cổng làng, buổi 5 là quảng trường trung tâm, buổi 10 là đài quan sát trên đồi. Prompt tạo bìa: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Những gì có trong mỗi trang

- Tóm tắt 3 dòng cho người mới, giải thích các từ viết tắt tiếng Anh
- Ba phần: một điều cần mang theo → vì sao dùng cách này / công thức trợ lý hỏi thay (thu gọn) → ví von đời thường → hội thoại theo bước → thí nghiệm → lời giải và giới hạn → câu hỏi kiểm tra (có câu hỏi đánh giá bằng AI)
- Mỗi buổi có 1 bảng điều khiển và 1 trận đối đầu (ở trang tương ứng), chỉ mục tri thức và gói bản thể học · thư mục (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS)
- Mọi dữ liệu thí nghiệm là mô hình minh họa với seed cố định. Những chỗ khác với dữ liệu gốc đã được ghi ở chân trang của từng trang.

## Bản dựng

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Nguồn: An Sangsun, "Xử lý ngôn ngữ tự nhiên bằng trí tuệ nhân tạo", kịch bản và bản thảo bài giảng buổi 1~8 (2025, v1.0). Hồ sơ rà soát: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Văn bản · An Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo — Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về An Sangsun (cá nhân).

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Trí tuệ nhân tạo và phân tích dữ liệu ngôn ngữ tự nhiên — Giải thích phòng nghiên cứu

![Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot quanh các thẻ từ trong phòng thí nghiệm nền trắng — ảnh bìa chuỗi](assets/og_series.jpg)

> Muốn máy tính không chỉ “nghe” mà còn “hiểu” lời người, phải làm gì và theo thứ tự nào?

Đây là chuỗi **trang giải thích phòng nghiên cứu dành cho người không chuyên**, được làm lại từ bài giảng “Xử lý ngôn ngữ tự nhiên trong trí tuệ nhân tạo — Trí tuệ nhân tạo và phân tích dữ liệu ngôn ngữ tự nhiên” chương 1–8. Gồm 24 học liệu từ giáo trình (3 mục mỗi chương), **mỗi mục một trang** và chia thành ba phần để bao quát gần như toàn bộ nội dung; chương 5 (giữa kỳ) và chương 10 (cuối kỳ) có tóm tắt và trắc nghiệm. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; trong phần đối đầu, thực tập sinh Sia và Moa làm trọng tài.

- **Xem ngay:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html
- Số trang “n-k” = mục học thứ k của chương n. Chương 5–8 của bài giảng gốc là chương 6–9 của chuỗi này.

## Ngôn ngữ

Chuỗi này có thể xem bằng bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Chọn ngôn ngữ ở menu trên cùng, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tên tệp của bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (24 trang + 2 trang tóm tắt + mục lục)

| Trang | Mục học | Phần ①②③ | Còn có |
|---|---|---|---|
| [1-1](01-1_ai_models.vi.html) | Phân tích mô hình AI và ngôn ngữ tự nhiên | Phán đoán và nhận diện · Quy tắc và học máy · Học sâu và ngôn ngữ tự nhiên | Bảng điều khiển · Đối đầu |
| [1-2](01-2_nl_data_features.vi.html) | Đặc điểm của dữ liệu ngôn ngữ tự nhiên | Dữ liệu có cấu trúc và phi cấu trúc · Dữ liệu ngôn ngữ tự nhiên · Đa dạng và thay đổi |  |
| [1-3](01-3_business_cases.vi.html) | Các trường hợp ứng dụng trong kinh doanh | Tin tức và dư luận · Phân tích cảm xúc · ChatGPT và công việc |  |
| [2-1](02-1_analysis_process.vi.html) | Quy trình phân tích | Thu thập · kiểm chứng · kiểm chứng và tiền xử lý | Đối đầu |
| [2-2](02-2_tools_environment.vi.html) | Môi trường và công cụ phát triển | Thư viện Python · R và các gói · IDE và trực quan hóa |  |
| [2-3](02-3_models_methods.vi.html) | Mô hình và phương pháp phân tích | Sự phát triển của NLP · Mô hình ngôn ngữ · Thống kê và học sâu | Bảng điều khiển |
| [3-1](03-1_morpheme_overview.vi.html) | Tổng quan phân tích hình thái | Xử lý ngôn ngữ tự nhiên là gì · Tách từ · Từ dừng và dạng gốc |  |
| [3-2](03-2_english_nltk.vi.html) | Phân tích dữ liệu tiếng Anh | Giới thiệu NLTK · Thực hành tiền xử lý tiếng Anh · Từ loại và tần suất |  |
| [3-3](03-3_korean_konlpy.vi.html) | Phân tích dữ liệu tiếng Hàn | Đặc thù của tiếng Hàn · Chọn bộ phân tích · Kho ngữ liệu và từ điển | Bảng điều khiển · Đối đầu |
| [4-1](04-1_embedding_overview.vi.html) | Tổng quan embedding từ | One-hot và vector · Thưa và đặc · 4 bước và điểm cần lưu ý |  |
| [4-2](04-2_tf_idf.vi.html) | Phân tích tần suất và TF-IDF | Phân tích tần suất · TF-IDF · Điều chỉnh trọng số và giới hạn | Bảng điều khiển · Đối đầu |
| [4-3](04-3_topic_lda.vi.html) | Embedding dựa trên chủ đề | Sự phát triển của nhúng · Mô hình chủ đề · Diễn giải kết quả |  |
| [5](05_midterm_review.vi.html) | **Tóm tắt giữa kỳ và câu hỏi ôn tập** · 4 câu tính toán nghiệp vụ theo giáo trình | — | — |
| [6-1](06-1_word2vec_overview.vi.html) | Tổng quan Word2Vec | Giả thuyết phân bố · nguyên lý học · phép toán trên vector |  |
| [6-2](06-2_vector_visualization.vi.html) | Trực quan hóa vector từ | Không gian embedding · PCA · t-SNE và độ lệch |  |
| [6-3](06-3_similarity.vi.html) | Đo độ tương đồng giữa các từ | Nơi cần đến độ tương đồng · độ tương đồng · so sánh và giới hạn | Bảng điều khiển · Đối đầu |
| [7-1](07-1_nlp_ai_models.vi.html) | Phân loại·hồi quy và đánh giá | Phân loại và hồi quy · vector hóa và mô hình · phân loại và đánh giá | Bảng điều khiển |
| [7-2](07-2_rnn_lstm.vi.html) | RNN và LSTM | Nền tảng mạng nơ-ron · RNN và suy biến gradient · RNN và LSTM | Đối đầu |
| [7-3](07-3_seq2seq.vi.html) | Seq2Seq và sinh văn bản | Cấu trúc Seq2Seq · Seq2Seq · học và đánh giá |  |
| [8-1](08-1_seq2seq_limits.vi.html) | Giới hạn và cải tiến của Seq2Seq | Sự tiến hóa của mô hình · giới hạn và cải thiện · ghép cặp giải pháp |  |
| [8-2](08-2_attention.vi.html) | Cơ chế chú ý | Q·K·V · chú ý · đánh giá và diễn giải | Bảng điều khiển |
| [8-3](08-3_transformer.vi.html) | Transformer | Cấu trúc Transformer · Transformer · mã hóa vị trí | Đối đầu |
| [9-1](09-1_modern_lm_overview.vi.html) | Tổng quan mô hình ngôn ngữ mới nhất | Sự phát triển của mô hình ngôn ngữ · GPT và BERT · các mô hình khác và ứng dụng |  |
| [9-2](09-2_transfer_prompt.vi.html) | Học chuyển giao và prompt | Học chuyển giao · Hugging Face · học chuyển giao và prompt | Bảng điều khiển · Đối đầu |
| [9-3](09-3_llm_rag.vi.html) | LLM và RAG | LLM và dịch vụ · chuyên biệt hóa theo lĩnh vực · LLM và RAG |  |
| [10](10_final_review.vi.html) | **Tóm tắt cuối kỳ và câu hỏi ôn tập** · 4 câu tính toán nghiệp vụ theo giáo trình | — | — |

## Màn hình đầu — Làng Malgwi (bìa pixel)

Màn hình đầu của mỗi trang là bìa pixel art RPG 16-bit. Toàn bộ loạt bài là một ngôi làng RPG duy nhất, "Làng Malgwi": mỗi buổi học gốc là một khu, mỗi trang nội dung học là một ngôi nhà. Mục lục là cổng làng, buổi 5 là quảng trường trung tâm, buổi 10 là đài quan sát trên đồi. Prompt tạo bìa: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Những gì có trong mỗi trang

- Tóm tắt 3 dòng cho người mới, giải thích các từ viết tắt tiếng Anh
- Ba phần: một điều cần mang theo → vì sao dùng cách này / công thức trợ lý hỏi thay (thu gọn) → ví von đời thường → hội thoại theo bước → thí nghiệm → lời giải và giới hạn → câu hỏi kiểm tra (có câu hỏi đánh giá bằng AI)
- Mỗi buổi có 1 bảng điều khiển và 1 trận đối đầu (ở trang tương ứng), chỉ mục tri thức và gói bản thể học · thư mục (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS)
- Mọi dữ liệu thí nghiệm là mô hình minh họa với seed cố định. Những chỗ khác với dữ liệu gốc đã được ghi ở chân trang của từng trang.

## Bản dựng

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Nguồn: An Sangsun, "Xử lý ngôn ngữ tự nhiên bằng trí tuệ nhân tạo", kịch bản và bản thảo bài giảng buổi 1~8 (2025, v1.0). Hồ sơ rà soát: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Văn bản · An Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo — Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về An Sangsun (cá nhân).

---

<a id="en"></a>

# Artificial Intelligence and Natural Language Data Analysis — Lab Commentary

![Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot surrounding word cards in a white-background lab, the series cover](assets/og_series.jpg)

> How do we make a machine not just "hear" human language but "understand" it, and in what order should we do that?

This series reworks the lecture "Artificial Intelligence Natural Language Processing — Artificial Intelligence and Natural Language Data Analysis" (sessions 1–8) into **lab explainer pages for non-specialist readers**. The 24 learning topics in the textbook (three per session) each get **one page**, with three sections per page, covering nearly all the textbook content. Sessions 5 (midterm) and 10 (final) include summaries and quizzes. The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot host the explanations; in the showdowns, interns Sia and Moa act as referees.

- **Open it:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html
- Page number "n-k" = the k-th learning topic of session n. Original sessions 5–8 are sessions 6–9 of this series.

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps that edition.
- Append `?lang=en`, for example, to the address to open it in that language directly.
- Translated files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (24 pages + 2 summary pages + contents)

| Page | Learning topic | Sections ①②③ | Extras |
|---|---|---|---|
| [1-1](01-1_ai_models.en.html) | AI Models and Natural Language Analysis | Judgment and recognition · rules and learning · deep learning and natural language | Dashboard · showdown |
| [1-2](01-2_nl_data_features.en.html) | Characteristics of natural language data | Structured vs. unstructured · natural language data · diversity and change |  |
| [1-3](01-3_business_cases.en.html) | Business use cases | News and public opinion · sentiment analysis · ChatGPT and work |  |
| [2-1](02-1_analysis_process.en.html) | Analysis process | Collection · verification · verification and preprocessing | Showdown |
| [2-2](02-2_tools_environment.en.html) | Development environment and tools | Python libraries · R and packages · IDEs and visualization |  |
| [2-3](02-3_models_methods.en.html) | Analysis models and methods | History of NLP · language models · statistics vs. deep learning | Dashboard |
| [3-1](03-1_morpheme_overview.en.html) | Morpheme analysis overview | What is NLP · tokenization · stopwords and base forms |  |
| [3-2](03-2_english_nltk.en.html) | English data analysis | Introduction to NLTK · English preprocessing practice · parts of speech and frequency |  |
| [3-3](03-3_korean_konlpy.en.html) | Korean Data Analysis | Features of Korean · choosing an analyzer · corpora and dictionaries | Dashboard · showdown |
| [4-1](04-1_embedding_overview.en.html) | Word embedding overview | One-hot and vectors · sparse vs. dense · four steps and considerations |  |
| [4-2](04-2_tf_idf.en.html) | Frequency analysis and TF-IDF | Frequency analysis · TF-IDF · weight tuning and limits | Dashboard · showdown |
| [4-3](04-3_topic_lda.en.html) | Topic-Based Embedding | Evolution of embeddings · topic models · interpreting results |  |
| [5](05_midterm_review.en.html) | **Mid-term summary and quiz** · Course questions · 4 applied calculation problems | — | — |
| [6-1](06-1_word2vec_overview.en.html) | Word2Vec overview | Distributional hypothesis · learning principle · vector arithmetic |  |
| [6-2](06-2_vector_visualization.en.html) | Visualizing word vectors | Embedding space · PCA · t-SNE and bias |  |
| [6-3](06-3_similarity.en.html) | Measuring word similarity | Where similarity is needed · similarity · comparison and limits | Dashboard · showdown |
| [7-1](07-1_nlp_ai_models.en.html) | Classification, regression, and evaluation | Classification vs. regression · vectorization and models · classification and evaluation | Dashboard |
| [7-2](07-2_rnn_lstm.en.html) | RNN and LSTM | Neural network basics · RNN and vanishing gradients · RNN and LSTM | Showdown |
| [7-3](07-3_seq2seq.en.html) | Seq2Seq and text generation | Seq2Seq structure · Seq2Seq · training and evaluation |  |
| [8-1](08-1_seq2seq_limits.en.html) | Limits of Seq2Seq and improvements | Evolution of models · limits and improvements · matching remedies |  |
| [8-2](08-2_attention.en.html) | Attention mechanism | Q, K, V · attention · evaluation and interpretation | Dashboard |
| [8-3](08-3_transformer.en.html) | Transformer | Transformer structure · Transformer · positional encoding | Showdown |
| [9-1](09-1_modern_lm_overview.en.html) | Overview of modern language models | Growth of language models · GPT and BERT · other models and uses |  |
| [9-2](09-2_transfer_prompt.en.html) | Transfer learning and prompting | Transfer learning · Hugging Face · transfer learning and prompting | Dashboard · showdown |
| [9-3](09-3_llm_rag.en.html) | LLM and RAG | LLMs and services · domain specialization · LLMs and RAG |  |
| [10](10_final_review.en.html) | **Final summary and quiz** · Course questions · 4 applied calculation problems | — | — |

## Front screen — Malgwi Village (pixel cover)

The front screen of every page is a 16-bit RPG pixel-art cover. The whole series is one RPG village, "Malgwi Village." One lecture session of the original course is one district, and one study page is one building. The table of contents is the village entrance, Session 5 is the central square, and Session 10 is the hilltop lookout. Cover prompt: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## What each page contains

- A 3-line summary for first-time readers, and an explanation of English abbreviations
- Three sections: one takeaway → why this method is used / formulas the assistant asks about (collapsed) → in everyday terms → step-by-step dialogue → experiment → solution and limits → check quiz (including AI-judged items)
- Each session has one dashboard and one showdown match (on that page), plus a knowledge index and an ontology & bibliography package (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS).
- All experimental data are explanatory models with fixed seeds. Where they differ from the original data, this is noted in the footer of each page.

## Build

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Source: Ahn Sangsun, "Artificial Intelligence Natural Language Processing," storyboards and scripts for lectures 1–8 (2025, v1.0). Review record: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc. — Copyright in the character names, settings, and illustrations belongs to Ahn Sangsun (individually).

---

<a id="zh"></a>

# 人工智能与自然语言数据分析——实验室讲解

![博士、助手（Haru）、果蝇研究员、算盘宝在白色背景实验室里围着单词卡的系列封面](assets/og_series.jpg)

> 机器不只是“听见”人的话，而是要“听懂”它，需要先做什么、按什么顺序来做？

本系列是把课程《人工智能自然语言处理 — 人工智能与自然语言数据分析》第1–8讲改写成**面向非专业读者的实验室解说页面**。教案的24个学习内容（每讲3个）各做成**一页**，每页用三个部分展开，几乎涵盖教案全部内容，并在第5讲（期中）与第10讲（期末）加入总结和测验。由博士、助手（Haru）、果蝇研究员和算盘宝主持，对决环节由实习生西娅、茉雅担任裁判。

- **直接查看：** https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html
- 页码「n-k」= 第n讲的第k个学习内容。原课程第5–8讲即本系列的第6–9讲。

## 语言

本系列提供韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## 结构（24页 + 总结2页 + 目录）

| 页 | 学习内容 | 部分 ①②③ | 其他内容 |
|---|---|---|---|
| [1-1](01-1_ai_models.zh.html) | AI 模型与自然语言分析 | 判断与识别 · 规则与学习 · 深度学习与自然语言 | 仪表盘 · 对决 |
| [1-2](01-2_nl_data_features.zh.html) | 自然语言数据的特点 | 结构化与非结构化 · 自然语言数据 · 多样性与变化 |  |
| [1-3](01-3_business_cases.zh.html) | 商业应用案例 | 新闻与舆情 · 情感分析 · ChatGPT 与工作 |  |
| [2-1](02-1_analysis_process.zh.html) | 分析流程 | 收集 · 验证 · 验证·预处理 | 对决 |
| [2-2](02-2_tools_environment.zh.html) | 开发环境与工具 | Python 库 · R 与包 · IDE 与可视化 |  |
| [2-3](02-3_models_methods.zh.html) | 分析模型与方法论 | NLP 的发展 · 语言模型 · 统计与深度学习 | 仪表盘 |
| [3-1](03-1_morpheme_overview.zh.html) | 词素分析概述 | 什么是自然语言处理 · 分词 · 停用词与词形还原 |  |
| [3-2](03-2_english_nltk.zh.html) | 英文数据分析 | NLTK 简介 · 英文预处理实践 · 词性与词频 |  |
| [3-3](03-3_korean_konlpy.zh.html) | 韩文数据分析 | 韩文的特殊性 · 选择分析器 · 语料库与词典 | 仪表盘 · 对决 |
| [4-1](04-1_embedding_overview.zh.html) | 词嵌入概述 | One-hot 与向量 · 稀疏与稠密 · 四步与注意事项 |  |
| [4-2](04-2_tf_idf.zh.html) | 词频分析与 TF-IDF | 词频分析 · TF-IDF · 权重调整与局限 | 仪表盘 · 对决 |
| [4-3](04-3_topic_lda.zh.html) | 基于主题的嵌入 | 嵌入的发展 · 主题模型 · 结果解读 |  |
| [5](05_midterm_review.zh.html) | **期中总结与测验** · 教案题目 · 业务计算 4 题 | — | — |
| [6-1](06-1_word2vec_overview.zh.html) | Word2Vec 概述 | 分布假设 · 学习原理 · 向量运算 |  |
| [6-2](06-2_vector_visualization.zh.html) | 词向量的可视化 | 嵌入空间 · PCA · t-SNE 与偏置 |  |
| [6-3](06-3_similarity.zh.html) | 词语相似度的测量 | 需要相似度的场合 · 相似度 · 其他方法与局限 | 仪表盘 · 对决 |
| [7-1](07-1_nlp_ai_models.zh.html) | 分类·回归与评估 | 分类与回归 · 向量化与模型 · 分类与评估 | 仪表盘 |
| [7-2](07-2_rnn_lstm.zh.html) | RNN 与 LSTM | 神经网络基础 · RNN 与梯度消失 · RNN 与 LSTM | 对决 |
| [7-3](07-3_seq2seq.zh.html) | Seq2Seq 与文本生成 | Seq2Seq 结构 · Seq2Seq · 训练与评估 |  |
| [8-1](08-1_seq2seq_limits.zh.html) | Seq2Seq 的局限与改进 | 模型的演进 · 局限与改进 · 改进措施配对 |  |
| [8-2](08-2_attention.zh.html) | 注意力机制 | Q·K·V · 注意力 · 评估与解释 | 仪表盘 |
| [8-3](08-3_transformer.zh.html) | Transformer | Transformer 结构 · Transformer · 位置编码 | 对决 |
| [9-1](09-1_modern_lm_overview.zh.html) | 最新语言模型概览 | 语言模型的发展 · GPT 与 BERT · 其他模型与用途 |  |
| [9-2](09-2_transfer_prompt.zh.html) | 迁移学习与提示词 | 迁移学习 · Hugging Face · 迁移学习·提示 | 仪表盘 · 对决 |
| [9-3](09-3_llm_rag.zh.html) | LLM 与 RAG | LLM 与服务 · 领域专用 · LLM 与 RAG |  |
| [10](10_final_review.zh.html) | **期末总结与测验** · 教案题目 · 业务计算 4 题 | — | — |

## 首页 — 话语村（像素封面）

每一页的首页都是 16 位 RPG 像素风封面。整个系列是同一个 RPG 村庄「话语村」，原课程的每一讲是一个街区，每一节学习内容是一座建筑。目录是村口，第 5 讲是中央广场，第 10 讲是山坡上的瞭望台。封面提示词：[docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## 每页包含的内容

- 给初次到访者的 3 句话摘要，英文缩写解释
- 三个部分：应带走的一点 → 为什么用这种方法 / 助手代为提问的公式（可折叠） → 用日常来比喻 → 分步对话 → 实验 → 解答与局限 → 确认测验（含 AI 判断题）
- 每讲 1 个仪表板、1 场对决（对应该页），知识索引与本体·文献包（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS）
- 所有实验数据均为固定随机种子的说明用模型。与原始数据不同之处已在各页页脚注明。

## 构建

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

资料：安商善（Ahn Sangsun），《人工智能自然语言处理》第 1–8 讲课程分镜稿与讲稿（2025，v1.0）。审阅记录：[docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

文 · Ahn Sangsun (www.ahnboat.xyz) · M-Robo 公司 CEO — 角色名称、设定与图像的著作权归 Ahn Sangsun（个人）所有。

---

<a id="ja"></a>

# 人工知能と自然言語データ分析 — 研究室解説

![博士、助手（ハル）、ショウジョウバエ研究員、アバボットが白い背景の研究室で単語カードを囲むシリーズ表紙](assets/og_series.jpg)

> 機械が人の言葉を「聞く」だけでなく「理解する」ようにするには、何を、どんな順番で行えばよいのか？

講義「人工知能 自然言語処理 — 人工知能と自然言語データ分析」第1〜8回を、**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。教材の学習内容24項目（回ごとに3つ）を**1ページずつ**、ページごとに3つのパートに展開し、教材の内容をほぼすべて収めました。第5回（中間）・第10回（期末）には要約整理とクイズを入れています。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を務めます。

- **すぐ見る：** https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html
- ページ番号「n-k」= n回目の k番目の学習内容。元の講義の第5〜8回はこのシリーズの第6〜9回です。

## 言語

このシリーズは韓国語の原本と外国語版6言語で読むことができます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選んでください。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（24ページ + 要約2ページ + 目次）

| ページ | 学習内容 | パート ①②③ | さらに充実 |
|---|---|---|---|
| [1-1](01-1_ai_models.ja.html) | AIモデルと自然言語分析 | 判断と認識 · ルールと学習 · 深層学習と自然言語 | ダッシュボード · 対決 |
| [1-2](01-2_nl_data_features.ja.html) | 自然言語データの特徴 | 構造化と非構造化 · 自然言語データ · 多様性と変化 |  |
| [1-3](01-3_business_cases.ja.html) | ビジネス活用事例 | ニュースと世論 · 感情分析 · ChatGPTと仕事 |  |
| [2-1](02-1_analysis_process.ja.html) | 分析プロセス | 収集 · 検証 · 検証・前処理 | 対決 |
| [2-2](02-2_tools_environment.ja.html) | 開発環境とツール | Pythonライブラリ · RとパッケージIDEと可視化 |  |
| [2-3](02-3_models_methods.ja.html) | 分析モデルと方法論 | NLPの発展 · 言語モデル · 統計と深層学習 | ダッシュボード |
| [3-1](03-1_morpheme_overview.ja.html) | 形態素分析の概要 | 自然言語処理とは · トークン化 · ストップワードと原形 |  |
| [3-2](03-2_english_nltk.ja.html) | 英語データ分析 | NLTKの紹介 · 英語の前処理実習 · 品詞と頻度 |  |
| [3-3](03-3_korean_konlpy.ja.html) | 韓国語データ分析 | 韓国語の特殊性 · 分析器の選び方 · コーパスと辞書 | ダッシュボード · 対決 |
| [4-1](04-1_embedding_overview.ja.html) | 単語埋め込みの概要 | ワンホットとベクトル · スパースと密 · 4段階と考慮事項 |  |
| [4-2](04-2_tf_idf.ja.html) | 頻度分析とTF-IDF | 頻度分析 · TF-IDF · 重み調整と限界 | ダッシュボード · 対決 |
| [4-3](04-3_topic_lda.ja.html) | トピックベースの埋め込み | 埋め込みの発展 · トピックモデル · 結果の解釈 |  |
| [5](05_midterm_review.ja.html) | **中間まとめとクイズ** · 教材問題 · 業務計算4問 | — | — |
| [6-1](06-1_word2vec_overview.ja.html) | Word2Vec 概要 | 分布仮説・学習原理・ベクトル演算 |  |
| [6-2](06-2_vector_visualization.ja.html) | 単語ベクトルの可視化 | 埋め込み空間・PCA・t-SNEとバイアス |  |
| [6-3](06-3_similarity.ja.html) | 単語の類似度測定 | 類似度が必要な場面・類似度・他の手法と限界 | ダッシュボード · 対決 |
| [7-1](07-1_nlp_ai_models.ja.html) | 分類・回帰と評価 | 分類対回帰・ベクトル化とモデル・分類と評価 | ダッシュボード |
| [7-2](07-2_rnn_lstm.ja.html) | RNNとLSTM | ニューラルネットワーク基礎・RNNと勾配消失・RNNとLSTM | 対決 |
| [7-3](07-3_seq2seq.ja.html) | Seq2Seqとテキスト生成 | Seq2Seq構造・Seq2Seq・学習と評価 |  |
| [8-1](08-1_seq2seq_limits.ja.html) | Seq2Seq の限界と改善 | モデルの進化・限界と改善・改善策の組み合わせ |  |
| [8-2](08-2_attention.ja.html) | アテンション機構 | Q・K・V・アテンション・評価と解釈 | ダッシュボード |
| [8-3](08-3_transformer.ja.html) | Transformer | Transformer構造・Transformer・ポジショナルエンコーディング | 対決 |
| [9-1](09-1_modern_lm_overview.ja.html) | 最新言語モデルの概要 | 言語モデルの成長・GPTとBERT・その他のモデルと用途 |  |
| [9-2](09-2_transfer_prompt.ja.html) | 転移学習とプロンプト | 転移学習・Hugging Face・転移学習とプロンプト | ダッシュボード · 対決 |
| [9-3](09-3_llm_rag.ja.html) | LLMとRAG | LLMとサービス・ドメイン特化・LLMとRAG |  |
| [10](10_final_review.ja.html) | **期末まとめとクイズ** · 教材問題 · 業務計算4問 | — | — |

## 最初の画面 — 言葉の村（ピクセル表紙）

どのページの最初の画面も16ビットRPGのピクセルアート表紙です。シリーズ全体が一つのRPGの村「言葉の村」で、元の講義の1回が1つのエリア、学習内容の1ページが1軒の建物です。目次は村の入口、5回目は中央広場、10回目は丘の上の展望台です。表紙のプロンプト：[docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## 各ページに含まれるもの

- 初めての方への3行要約、英語略語の説明
- セクション3つ：持ち帰る一つのこと → なぜこの方法を使うのか / 助手が代わりに尋ねる数式（折りたたみ） → 日常でいえば → 段階的な対話 → 実験 → 解説・限界 → 確認クイズ（AI判断問題を含む）
- 各回にダッシュボード1つ・対決1戦（該当ページ）、知識索引とオントロジー・書誌パッケージ（JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS）
- すべての実験データは乱数シードを固定した説明用モデルです。原データと異なる扱いをした箇所は各ページのフッターに明記しています。

## ビルド

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

出典：安相善（アン・サンソン）「人工知能の自然言語処理」第1〜8回講義ストーリーボード・原稿（2025、v1.0）。レビュー記録：[docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

文・安相善（www.ahnboat.xyz）・株式会社M-Robo 代表 — キャラクター名・設定・絵の著作権は安相善（個人）に帰属します。

---

<a id="uz"></a>

# Sun'iy intellekt va tabiiy til maʼlumotlarini tahlil qilish — tadqiqot markazi izohi

![Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot oq fonli laboratoriyada soʻz kartochkalarini oʻrab turgan seriya muqovasi](assets/og_series.jpg)

> Mashina insон gapini «eshitib» qolmay, uni «tushunishi» uchun nimani va qanday tartibda qilish kerak?

Ushbu seriya «Sun'iy intellekt tabiiy tilni qayta ishlash — Sun'iy intellekt va tabiiy til maʼlumotlarini tahlil qilish» dars materialining 1–8-darslari asosida **nospetsialist oʻquvchilar uchun tadqiqot markazi izohi** koʻrinishida qayta yaratilgan. Dars materialidagi 24 ta oʻquv mazmuni (har darsda 3 tadan) **har bir betga bittadan**, har bet 3 ta qismga ajratilgan holda, dars mazmunining deyarli hammasi qamrab olingan; 5-dars (oraliq) va 10-dars (yakuniy) da xulosa va test berilgan. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot rahbarlik qiladi, bellashuvda stajyor Sia va Moa hakam boʻladi.

- **To'g'ridan-to'g'ri ochish:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html
- Bet raqami «n-k» = n-darsning k-chi oʻquv mazmuni. Asl kursning 5–8-darslari bu seriyada 6–9-darslar.

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tilidagi tarjimada koʻriladi.

- Tanlash usuli: sahifaning yuqorisidagi 🌐 til tanlash ro'yxati yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik almashish: koreys tilidagi sahifaga birinchi marta kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, shu tilda darhol ochiladi.
- Tilning fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To'g'ridan-to'g'ri ochish |
|---|---|---|
| 한국어 | `index.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To'g'ridan-to'g'ri ochish](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma (24 bet + 2 bet xulosa + mundarija)

| Bet | Oʻquv mazmuni | Qismlar ①②③ | Qo'shimcha |
|---|---|---|---|
| [1-1](01-1_ai_models.uz.html) | AI modellari va tabiiy til tahlili | Qaror va tanib olish · Qoida va oʻrganish · Deep learning va tabiiy til | Boshqaruv paneli · bellashuv |
| [1-2](01-2_nl_data_features.uz.html) | Tabiiy til maʼlumotining xususiyatlari | Strukturalangan va strukturalanmagan · Tabiiy til maʼlumoti · Xilma-xillik va oʻzgarish |  |
| [1-3](01-3_business_cases.uz.html) | Biznesda qoʻllash misollari | Yangiliklar va jamoatchilik fikri · Sentiment tahlili · ChatGPT va ish |  |
| [2-1](02-1_analysis_process.uz.html) | Tahlil jarayoni | Yigʻish · tekshirish · tekshirish va qayta ishlash | Bellashuv |
| [2-2](02-2_tools_environment.uz.html) | Ishlab chiqish muhiti va vositalar | Python kutubxonalari · R va paketlar · IDE va vizualizatsiya |  |
| [2-3](02-3_models_methods.uz.html) | Tahlil modellari va metodologiya | NLPning rivojlanishi · Til modellari · Statistika va deep learning | Boshqaruv paneli |
| [3-1](03-1_morpheme_overview.uz.html) | Morfema tahlili: umumiy koʻrinish | Tabiiy tilni qayta ishlash nima · Tokenizatsiya · Toʻxtash soʻzlari va asliga qaytarish |  |
| [3-2](03-2_english_nltk.uz.html) | Ingliz tili ma’lumotlarini tahlil qilish | NLTKga kirish · Ingliz tili qayta ishlash amaliyoti · Soʻz turkumi va chastota |  |
| [3-3](03-3_korean_konlpy.uz.html) | Koreys tili maʼlumotlarini tahlil qilish | Koreys tilining oʻziga xosligi · Tahlilchini tanlash · Korpus va lugʻat | Boshqaruv paneli · bellashuv |
| [4-1](04-1_embedding_overview.uz.html) | So'z embeddingi: umumiy koʻrinish | One-hot va vektor · Siyrak va zich · 4 bosqich va e'tibor |  |
| [4-2](04-2_tf_idf.uz.html) | Chastota tahlili va TF-IDF | Chastota tahlili · TF-IDF · Ogʻirlikni sozlash va cheklovlar | Boshqaruv paneli · bellashuv |
| [4-3](04-3_topic_lda.uz.html) | Mavzuga asoslangan embedding | Embeddingning rivojlanishi · Mavzu modeli · Natijani talqin qilish |  |
| [5](05_midterm_review.uz.html) | **Oraliq xulosa va test** · Dars savollari · Amaliy hisob-kitoblar, 4 ta masala | — | — |
| [6-1](06-1_word2vec_overview.uz.html) | Word2Vec haqida umumiy ma'lumot | Taqsimot gipotezasi · Oʻrganish printsipi · Vektor amallari |  |
| [6-2](06-2_vector_visualization.uz.html) | Soʻz vektorlarini vizualizatsiya qilish | Embedding fazosi · PCA · t-SNE va siljish (bias) |  |
| [6-3](06-3_similarity.uz.html) | Soʻzlar oʻxshashligini oʻlchash | O'xshashlik kerak bo'lgan joylar · O'xshashlik · Boshqa usullar va cheklovlar | Boshqaruv paneli · bellashuv |
| [7-1](07-1_nlp_ai_models.uz.html) | Tasniflash/regressiya va baholash | Tasniflash va regressiya · Vektorlash va model · Tasniflash va baholash | Boshqaruv paneli |
| [7-2](07-2_rnn_lstm.uz.html) | RNN va LSTM | Neyron tarmoq asoslari · RNN va gradiyent yoʻqolishi · RNN va LSTM | Bellashuv |
| [7-3](07-3_seq2seq.uz.html) | Seq2Seq va matn generatsiyasi | Seq2Seq tuzilishi · Seq2Seq · Oʻqitish va baholash |  |
| [8-1](08-1_seq2seq_limits.uz.html) | Seq2Seq cheklovlari va yaxshilash | Modellarning rivoji · Cheklovlar va yaxshilash · Yechimlarni juftlash |  |
| [8-2](08-2_attention.uz.html) | Attention mexanizmi | Q·K·V · Attention · Baholash va izohlash | Boshqaruv paneli |
| [8-3](08-3_transformer.uz.html) | Transformer | Transformer tuzilishi · Transformer · Pozitsion kodlash | Bellashuv |
| [9-1](09-1_modern_lm_overview.uz.html) | Zamonaviy til modellari haqida umumiy ma'lumot | Til modellarining rivoji · GPT va BERT · Boshqa modellar va qoʻllanilishi |  |
| [9-2](09-2_transfer_prompt.uz.html) | Uzatish o'rganish va prompt | Transfer learning · Hugging Face · Transfer learning va prompt | Boshqaruv paneli · bellashuv |
| [9-3](09-3_llm_rag.uz.html) | LLM va RAG | LLM va xizmatlar · Sohaga moslashtirish · LLM va RAG |  |
| [10](10_final_review.uz.html) | **Yakuniy xulosa va test** · Dars savollari · Amaliy hisob-kitoblar, 4 ta masala | — | — |

## Bosh sahifa — Soʻz qishlogʻi (piksel muqova)

Har bir sahifaning bosh qismi 16-bitli RPG piksel-art muqovasidan iborat. Butun seriya bitta RPG qishloq — «Soʻz qishlogʻi»dir: asl kursning har bir mashgʻuloti bitta hudud, har bir oʻquv sahifasi esa bitta bino. Mundarija qishloq kirish joyi, 5-mashgʻulot markaziy maydon, 10-mashgʻulot tepalikdagi kuzatuv minorasi. Muqova uchun prompt: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Har bir sahifada nimalar bor

- Birinchi marta kelganlar uchun 3 qatorli xulosa, ingliz qisqartmalari izohi
- Qism uchta: Olib ketadigan bitta narsa → Nega aynan shu usul ishlatiladi / Yordamchi o'rniga so'raydigan formula (yig'iladi) → Kundalik hayotda → Bosqichma-bosqich suhbat → Tajriba → Yechim va cheklovlar → Tekshiruv testi (AI baholaydigan savollar bilan)
- Har bir mashgʻulot uchun bitta dashbord va bitta bellashuv (tegishli sahifada), bilimlar indeksi hamda ontologiya va bibliografiya toʻplami (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS)
- Barcha tajriba ma'lumotlari tasodifiy urugʻi qat'iy belgilangan tushuntirish modellaridir. Asl ma'lumotlardan farq qilgan joylar har bir sahifa pastki qismida ko'rsatilgan.

## Yig'ish

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Manba: Ahn Sangsun, «Sun'iy intellekt va tabiiy tilni qayta ishlash», 1–8-mashgʻulotlar storyboard va matnlari (2025, v1.0). Tekshiruv yozuvi: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Matn · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari — qahramon nomlari, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli.

---

<a id="ru"></a>

# Искусственный интеллект и анализ данных на естественном языке — лабораторное пояснение

![Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот в лаборатории на белом фоне вокруг карточек со словами — обложка серии](assets/og_series.jpg)

> Как научить машину не просто «слышать» человеческую речь, а «понимать» её — и в какой последовательности это делать?

Серия страниц-пояснений для непрофессионалов, переработанная из курса «Обработка естественного языка с помощью ИИ — Искусственный интеллект и анализ данных на естественном языке», уроки 1–8. 24 учебных содержания из конспекта (по три на урок) разложены **по одной странице на каждое**, а на каждой странице три раздела — почти всё содержание конспекта сохранено. На уроках 5 (промежуточный) и 10 (итоговый) добавлены резюме и тест. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в поединках судьями выступают стажёры Сия и Моа.

- **Открыть:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html
- Номер страницы «n-k» = n-й урок, k-е учебное содержание. Занятия 5–8 исходного курса — это уроки 6–9 серии.

## Язык

Серию можно читать на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли переводную ссылку, она откроется как есть.
- Можно добавить `?lang=en` к адресу, чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Структура (24 страницы + 2 страницы итогов + оглавление)

| Страница | Учебное содержание | Разделы ①②③ | Дополнительно |
|---|---|---|---|
| [1-1](01-1_ai_models.ru.html) | Модели ИИ и анализ естественного языка | Суждение и распознавание · правила и обучение · глубокое обучение и язык | Панель · поединки |
| [1-2](01-2_nl_data_features.ru.html) | Особенности данных на естественном языке | Структурированные и неструктурированные данные · данные естественного языка · разнообразие и изменчивость |  |
| [1-3](01-3_business_cases.ru.html) | Бизнес-примеры | Новости и общественное мнение · анализ тональности · ChatGPT и работа |  |
| [2-1](02-1_analysis_process.ru.html) | Процесс анализа | Сбор · проверка · предобработка | Поединок |
| [2-2](02-2_tools_environment.ru.html) | Среда разработки и инструменты | Библиотеки Python · R и пакеты · IDE и визуализация |  |
| [2-3](02-3_models_methods.ru.html) | Модели и методы анализа | Развитие NLP · языковые модели · статистика и глубокое обучение | Панель |
| [3-1](03-1_morpheme_overview.ru.html) | Обзор морфемного анализа | Что такое обработка естественного языка · токенизация · стоп-слова и начальная форма |  |
| [3-2](03-2_english_nltk.ru.html) | Анализ английских данных | Введение в NLTK · практика предобработки английского · части речи и частотность |  |
| [3-3](03-3_korean_konlpy.ru.html) | Анализ корейских данных | Особенности корейского · выбор анализатора · корпуса и словари | Панель · поединки |
| [4-1](04-1_embedding_overview.ru.html) | Обзор векторных представлений слов | One-hot и векторы · разреженные и плотные · 4 этапа и соображения |  |
| [4-2](04-2_tf_idf.ru.html) | Анализ частот и TF-IDF | Частотный анализ · TF-IDF · настройка весов и ограничения | Панель · поединки |
| [4-3](04-3_topic_lda.ru.html) | Эмбеддинги на основе тем | Развитие эмбеддингов · тематические модели · интерпретация результатов |  |
| [5](05_midterm_review.ru.html) | **Итоговое резюме и тест** · вопросы к занятию · 4 расчётные задачи | — | — |
| [6-1](06-1_word2vec_overview.ru.html) | Word2Vec: обзор | Гипотеза распределения · принцип обучения · векторные операции |  |
| [6-2](06-2_vector_visualization.ru.html) | Визуализация векторов слов | Пространство эмбеддингов · PCA · t-SNE и смещение |  |
| [6-3](06-3_similarity.ru.html) | Измерение сходства слов | Где нужна мера сходства · сходство · сравнение и ограничения | Панель · поединки |
| [7-1](07-1_nlp_ai_models.ru.html) | Классификация, регрессия и оценка | Классификация против регрессии · векторизация и модель · классификация и оценка | Панель |
| [7-2](07-2_rnn_lstm.ru.html) | RNN и LSTM | Основы нейронных сетей · RNN и затухание градиента · RNN и LSTM | Поединок |
| [7-3](07-3_seq2seq.ru.html) | Seq2Seq и генерация текста | Структура Seq2Seq · Seq2Seq · обучение и оценка |  |
| [8-1](08-1_seq2seq_limits.ru.html) | Ограничения и улучшения Seq2Seq | Эволюция моделей · ограничения и улучшения · подбор пар решений |  |
| [8-2](08-2_attention.ru.html) | Механизм внимания | Q·K·V · внимание · оценка и интерпретация | Панель |
| [8-3](08-3_transformer.ru.html) | Трансформер | Структура трансформера · трансформер · позиционное кодирование | Поединок |
| [9-1](09-1_modern_lm_overview.ru.html) | Обзор современных языковых моделей | Рост языковых моделей · GPT и BERT · другие модели и применение |  |
| [9-2](09-2_transfer_prompt.ru.html) | Перенос обучения и промпты | Трансферное обучение · Hugging Face · трансферное обучение и промпты | Панель · поединки |
| [9-3](09-3_llm_rag.ru.html) | LLM и RAG | LLM и сервисы · предметная специализация · LLM и RAG |  |
| [10](10_final_review.ru.html) | **Итоговое резюме и тест за семестр** · вопросы к занятию · 4 расчётные задачи | — | — |

## Первый экран — Деревня Малгви (пиксельная обложка)

Первый экран каждой страницы — пиксель-арт обложка в стиле 16-битной RPG. Вся серия — это одна RPG-деревня «Деревня Малгви»: одно занятие исходного курса — один район, одна страница учебного материала — одно здание. Оглавление — вход в деревню, 5-е занятие — центральная площадь, 10-е — смотровая на холме. Промпты для обложки: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Что есть на каждой странице

- Для тех, кто впервые: краткое резюме в 3 строки и расшифровка английских аббревиатур
- Три части: одна вещь, которую стоит унести с собой → зачем нужен этот метод / формула, о которой спрашивает ассистент (свёрнута) → аналогия из быта → пошаговый диалог → эксперимент → разбор и ограничения → контрольный вопрос (включая вопросы с оценкой ИИ)
- К каждому занятию — одна панель и один поединок (на соответствующей странице), индекс знаний и пакет онтологии и библиографии (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS)
- Все экспериментальные данные — модели с фиксированным seed, созданные для объяснения. Где данные упрощены относительно оригинала, это указано в нижнем колонтитуле соответствующей страницы.

## Сборка

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Источник: Ahn Sangsun, «Обработка естественного языка с помощью ИИ», сценарии и конспекты занятий 1–8 (2025, v1.0). Журнал проверки: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Текст · Ahn Sangsun (www.ahnboat.xyz) · генеральный директор M-Robo — права на имена персонажей, их настройки и иллюстрации принадлежат Ahn Sangsun (лично).

---

<a id="vi"></a>

# Trí tuệ nhân tạo và phân tích dữ liệu ngôn ngữ tự nhiên — Giải thích phòng nghiên cứu

![Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot quanh các thẻ từ trong phòng thí nghiệm nền trắng — ảnh bìa chuỗi](assets/og_series.jpg)

> Muốn máy tính không chỉ “nghe” mà còn “hiểu” lời người, phải làm gì và theo thứ tự nào?

Đây là chuỗi **trang giải thích phòng nghiên cứu dành cho người không chuyên**, được làm lại từ bài giảng “Xử lý ngôn ngữ tự nhiên trong trí tuệ nhân tạo — Trí tuệ nhân tạo và phân tích dữ liệu ngôn ngữ tự nhiên” chương 1–8. Gồm 24 học liệu từ giáo trình (3 mục mỗi chương), **mỗi mục một trang** và chia thành ba phần để bao quát gần như toàn bộ nội dung; chương 5 (giữa kỳ) và chương 10 (cuối kỳ) có tóm tắt và trắc nghiệm. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; trong phần đối đầu, thực tập sinh Sia và Moa làm trọng tài.

- **Xem ngay:** https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html
- Số trang “n-k” = mục học thứ k của chương n. Chương 5–8 của bài giảng gốc là chương 6–9 của chuỗi này.

## Ngôn ngữ

Chuỗi này có thể xem bằng bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Chọn ngôn ngữ ở menu trên cùng, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tên tệp của bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai-nlp-data-analysis/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (24 trang + 2 trang tóm tắt + mục lục)

| Trang | Mục học | Phần ①②③ | Còn có |
|---|---|---|---|
| [1-1](01-1_ai_models.vi.html) | Phân tích mô hình AI và ngôn ngữ tự nhiên | Phán đoán và nhận diện · Quy tắc và học máy · Học sâu và ngôn ngữ tự nhiên | Bảng điều khiển · Đối đầu |
| [1-2](01-2_nl_data_features.vi.html) | Đặc điểm của dữ liệu ngôn ngữ tự nhiên | Dữ liệu có cấu trúc và phi cấu trúc · Dữ liệu ngôn ngữ tự nhiên · Đa dạng và thay đổi |  |
| [1-3](01-3_business_cases.vi.html) | Các trường hợp ứng dụng trong kinh doanh | Tin tức và dư luận · Phân tích cảm xúc · ChatGPT và công việc |  |
| [2-1](02-1_analysis_process.vi.html) | Quy trình phân tích | Thu thập · kiểm chứng · kiểm chứng và tiền xử lý | Đối đầu |
| [2-2](02-2_tools_environment.vi.html) | Môi trường và công cụ phát triển | Thư viện Python · R và các gói · IDE và trực quan hóa |  |
| [2-3](02-3_models_methods.vi.html) | Mô hình và phương pháp phân tích | Sự phát triển của NLP · Mô hình ngôn ngữ · Thống kê và học sâu | Bảng điều khiển |
| [3-1](03-1_morpheme_overview.vi.html) | Tổng quan phân tích hình thái | Xử lý ngôn ngữ tự nhiên là gì · Tách từ · Từ dừng và dạng gốc |  |
| [3-2](03-2_english_nltk.vi.html) | Phân tích dữ liệu tiếng Anh | Giới thiệu NLTK · Thực hành tiền xử lý tiếng Anh · Từ loại và tần suất |  |
| [3-3](03-3_korean_konlpy.vi.html) | Phân tích dữ liệu tiếng Hàn | Đặc thù của tiếng Hàn · Chọn bộ phân tích · Kho ngữ liệu và từ điển | Bảng điều khiển · Đối đầu |
| [4-1](04-1_embedding_overview.vi.html) | Tổng quan embedding từ | One-hot và vector · Thưa và đặc · 4 bước và điểm cần lưu ý |  |
| [4-2](04-2_tf_idf.vi.html) | Phân tích tần suất và TF-IDF | Phân tích tần suất · TF-IDF · Điều chỉnh trọng số và giới hạn | Bảng điều khiển · Đối đầu |
| [4-3](04-3_topic_lda.vi.html) | Embedding dựa trên chủ đề | Sự phát triển của nhúng · Mô hình chủ đề · Diễn giải kết quả |  |
| [5](05_midterm_review.vi.html) | **Tóm tắt giữa kỳ và câu hỏi ôn tập** · 4 câu tính toán nghiệp vụ theo giáo trình | — | — |
| [6-1](06-1_word2vec_overview.vi.html) | Tổng quan Word2Vec | Giả thuyết phân bố · nguyên lý học · phép toán trên vector |  |
| [6-2](06-2_vector_visualization.vi.html) | Trực quan hóa vector từ | Không gian embedding · PCA · t-SNE và độ lệch |  |
| [6-3](06-3_similarity.vi.html) | Đo độ tương đồng giữa các từ | Nơi cần đến độ tương đồng · độ tương đồng · so sánh và giới hạn | Bảng điều khiển · Đối đầu |
| [7-1](07-1_nlp_ai_models.vi.html) | Phân loại·hồi quy và đánh giá | Phân loại và hồi quy · vector hóa và mô hình · phân loại và đánh giá | Bảng điều khiển |
| [7-2](07-2_rnn_lstm.vi.html) | RNN và LSTM | Nền tảng mạng nơ-ron · RNN và suy biến gradient · RNN và LSTM | Đối đầu |
| [7-3](07-3_seq2seq.vi.html) | Seq2Seq và sinh văn bản | Cấu trúc Seq2Seq · Seq2Seq · học và đánh giá |  |
| [8-1](08-1_seq2seq_limits.vi.html) | Giới hạn và cải tiến của Seq2Seq | Sự tiến hóa của mô hình · giới hạn và cải thiện · ghép cặp giải pháp |  |
| [8-2](08-2_attention.vi.html) | Cơ chế chú ý | Q·K·V · chú ý · đánh giá và diễn giải | Bảng điều khiển |
| [8-3](08-3_transformer.vi.html) | Transformer | Cấu trúc Transformer · Transformer · mã hóa vị trí | Đối đầu |
| [9-1](09-1_modern_lm_overview.vi.html) | Tổng quan mô hình ngôn ngữ mới nhất | Sự phát triển của mô hình ngôn ngữ · GPT và BERT · các mô hình khác và ứng dụng |  |
| [9-2](09-2_transfer_prompt.vi.html) | Học chuyển giao và prompt | Học chuyển giao · Hugging Face · học chuyển giao và prompt | Bảng điều khiển · Đối đầu |
| [9-3](09-3_llm_rag.vi.html) | LLM và RAG | LLM và dịch vụ · chuyên biệt hóa theo lĩnh vực · LLM và RAG |  |
| [10](10_final_review.vi.html) | **Tóm tắt cuối kỳ và câu hỏi ôn tập** · 4 câu tính toán nghiệp vụ theo giáo trình | — | — |

## Màn hình đầu — Làng Malgwi (bìa pixel)

Màn hình đầu của mỗi trang là bìa pixel art RPG 16-bit. Toàn bộ loạt bài là một ngôi làng RPG duy nhất, "Làng Malgwi": mỗi buổi học gốc là một khu, mỗi trang nội dung học là một ngôi nhà. Mục lục là cổng làng, buổi 5 là quảng trường trung tâm, buổi 10 là đài quan sát trên đồi. Prompt tạo bìa: [docs/VILLAGE_THUMBNAIL_PROMPTS.md](docs/VILLAGE_THUMBNAIL_PROMPTS.md)

## Những gì có trong mỗi trang

- Tóm tắt 3 dòng cho người mới, giải thích các từ viết tắt tiếng Anh
- Ba phần: một điều cần mang theo → vì sao dùng cách này / công thức trợ lý hỏi thay (thu gọn) → ví von đời thường → hội thoại theo bước → thí nghiệm → lời giải và giới hạn → câu hỏi kiểm tra (có câu hỏi đánh giá bằng AI)
- Mỗi buổi có 1 bảng điều khiển và 1 trận đối đầu (ở trang tương ứng), chỉ mục tri thức và gói bản thể học · thư mục (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS)
- Mọi dữ liệu thí nghiệm là mô hình minh họa với seed cố định. Những chỗ khác với dữ liệu gốc đã được ghi ở chân trang của từng trang.

## Bản dựng

```
python3 src/build/build.py .          # 27쪽 HTML 생성
python3 src/build/make_covers24.py    # 쪽별 표지(covers/, assets/og/)
```

Nguồn: An Sangsun, "Xử lý ngôn ngữ tự nhiên bằng trí tuệ nhân tạo", kịch bản và bản thảo bài giảng buổi 1~8 (2025, v1.0). Hồ sơ rà soát: [docs/REVIEW_supoja_persona.md](docs/REVIEW_supoja_persona.md)

Văn bản · An Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo — Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về An Sangsun (cá nhân).
