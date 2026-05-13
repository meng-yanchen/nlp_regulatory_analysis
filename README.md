# nlp-regulatory-text-analysis

**NLP analysis of AI governance documents**: uncovering themes, linguistic priorities, and regulatory tone using unsupervised machine learning.

This project applies natural language processing to the **UK AI Regulation White Paper (2023)** to quantitatively examine what the document actually emphasizes, how the language signals political intent, and whether its five stated principles receive equal treatment in the text.

---

## Methods

| Technique | Purpose |
|---|---|
| Keyword Frequency | Reveal the document's actual priorities beyond stated ones |
| TF-IDF | Identify what makes each section linguistically distinctive |
| LDA Topic Modelling | Discover latent themes without predefined labels |
| Sentiment Analysis | Test whether "pro-innovation" framing is measurable in language |
| Obligation vs Aspiration | Distinguish binding regulatory duties from political intent |
| Principle Mapping | Track how the five core principles distribute across the document |

---

## Key Findings

- **Safety dominates** in frequency and TF-IDF salience — the UK's safety-first framing is real in the text
- **Contestability is the weakest principle** by keyword density, aligning with civil society critiques
- **Aspiration language outweighs obligation language** in every section — consistent with the "soft law" regulatory posture
- **Accountability is cross-cutting** — present in 8 of 9 sections, acting as the framework's connective tissue
- **International coordination is siloed** — treated as a standalone section rather than integrated across principles

---

## Visualisations

| Chart | What it shows |
|---|---|
| `01_keyword_frequency.png` | Top 30 terms by raw frequency + word cloud |
| `02_tfidf_heatmap.png` | TF-IDF scores across sections — what makes each section distinct |
| `03_lda_topic_distribution.png` | LDA topic mix per section |
| `04_sentiment_tone.png` | Sentiment scores + obligation vs aspiration scatter |
| `05_principle_heatmap.png` | Keyword density for all 5 principles across all 9 sections |

---

## Setup

```bash
pip install numpy pandas matplotlib seaborn wordcloud scikit-learn gensim nbformat
jupyter notebook nlp_regulatory_analysis.ipynb
```

No external API calls or data downloads required — the notebook is fully self-contained.

---

## Structure

```
nlp-regulatory-text-analysis/
├── nlp_regulatory_analysis.ipynb   ← main analysis notebook (with outputs)
└── README.md
```

---

## Extensions

- Compare against the **EU AI Act** or **NIST AI RMF** to quantify regulatory divergence
- Apply **named entity recognition** to map sectors and organisations mentioned
- Build a **RAG-based QA system** to answer policy questions from the document
- Extend to the UK's 2024 **AI Opportunities Action Plan** for longitudinal comparison

---

*Corpus: [UK DSIT — A pro-innovation approach to AI regulation (2023)](https://www.gov.uk/government/publications/ai-regulation-a-pro-innovation-approach/white-paper)*  
*Author: [Meng-Yan Chen](https://github.com/meng-yanchen)*
