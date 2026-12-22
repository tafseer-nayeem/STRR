<h1 align="center">STRR: Single Token Retention Rate</h1>
<p align="center"><strong><a href="https://neurips.cc/virtual/2025/loc/san-diego/122433">Beyond Fertility: Analyzing STRR as a Metric for Multilingual Tokenization Evaluation</a></strong></p>
<p align="center">
  <a href="https://tafseer-nayeem.github.io/">Mir Tafseer Nayeem</a> · Sawsan Alqahtani · Md Tahmid Rahman Laskar · Tasnim Mohiuddin · M Saiful Bari
</p>
<p align="center">
  <a href="https://neurips.cc/virtual/2025/loc/san-diego/122433"><img src="https://img.shields.io/badge/NeurIPS_2025-Workshop-19476B" alt="NeurIPS 2025 Workshop"></a>
  <a href="https://arxiv.org/abs/2510.09947"><img src="https://img.shields.io/badge/arXiv-2510.09947-B31B1B" alt="Paper on arXiv"></a>
  <a href="https://tafseer-nayeem.github.io/files/NeurIPS2025_STRR_poster.pdf"><img src="https://img.shields.io/badge/Poster-PDF-08736B" alt="Poster PDF"></a>
</p>
<p align="center">
  <a href="data/">Word lists</a> · <a href="code/">Notebooks</a> · <a href="plots/">Results and plots</a> · <a href="#citation">Citation</a>
</p>

## How equitably do multilingual tokenizers allocate vocabulary across languages?

Two people expressing the same idea in different languages can face different token costs. STRR measures how often a tokenizer keeps common words whole in each language. Comparing words with their translations reveals gaps in vocabulary coverage that an average token count can hide.

Two tokenizers can average **two tokens per word** and treat the same four words very differently. Suppose one splits every word in two. The other keeps two words whole, splits one in two, and splits the last into four.

| Example | Tokens per word | Fertility | STRR |
| :--- | :--- | ---: | ---: |
| Tokenizer A | 2, 2, 2, 2 | 2.0 | 0% |
| Tokenizer B | 1, 1, 2, 4 | 2.0 | 50% |

**Fertility** measures the average number of tokens per word in a text. **STRR** measures the percentage of entries in a reference word list that a tokenizer encodes as a single token. By comparing common words with their translations, we can see which languages receive whole-word coverage.

<p align="center">
  <a href="plots/STRR-analysis.png"><img src="plots/STRR-analysis.png" width="800" alt="Six tokenizer comparisons showing high English and Chinese retention and frequent splitting of Hindi words."></a><br>
  <sub>Figure 1. Each comparison uses the English translations of the words in that language’s list.</sub>
</p>

## Results across seven languages

The study starts with 1,000 translation pairs per list. The table shows STRR (%) for the non-English side of each comparison. Select a tokenizer to see both sides in its plot.

| Tokenizer | French | German | Italian | Spanish | Hindi | Chinese |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| [Aya Expanse 32B](plots/Aya.png) | 48.46 | 31.62 | 28.37 | 25.41 | 4.51 | 92.54 |
| [DeepSeek-V3](plots/deepseek.png) | 27.67 | 16.21 | 14.59 | 13.07 | 1.18 | 98.61 |
| [GPT-4o](plots/GPT-40.png) | 32.20 | 27.69 | 19.22 | 21.91 | 9.23 | 84.75 |
| [Llama 3.1 70B](plots/Llama.png) | 27.06 | 15.51 | 15.21 | 16.56 | 2.68 | 85.61 |
| [Mistral Small 24B](plots/Mistral.png) | 29.12 | 21.05 | 16.65 | 16.98 | 2.47 | 78.25 |
| [Qwen2.5 72B](plots/Qwen.png) | 28.91 | 16.31 | 15.31 | 16.56 | 0.32 | 97.65 |

- **English and Hindi.** GPT-4o kept 89.06% of English entries whole in the Hindi comparison, versus 9.23% of their Hindi counterparts. Even this highest Hindi score leaves over nine in ten entries split.
- **Chinese.** Qwen2.5 kept 97.65% of Chinese entries whole, compared with 82.94% in English. Its Chinese fertility was 2.40 in both news and informal text ([Table 1](https://arxiv.org/pdf/2510.09947#page=3)). Common words can have strong coverage even when running text takes many tokens to encode.

The notebooks exclude a pair if either entry contains a space, so the English reference changes across columns. [All 36 comparisons (CSV)](plots/strr-results.csv) include the corresponding English scores from the saved notebook outputs.

## Using STRR

1. Choose a [bilingual word list](data/) or prepare one for your audience.
2. Follow the [notebook guide](code/) to measure both languages with the same tokenizer.
3. Inspect which frequent words split. When comparing vocabulary changes, measure retention again on the same entries and check fertility on text your users encounter.

The [paper](https://arxiv.org/pdf/2510.09947#page=4) proposes adding frequently split words to the vocabulary and training the model on multilingual text. This repository covers the evaluation step. For related work, see our [EACL 2026 study](https://aclanthology.org/2026.eacl-long.394/) and [LexCore and LIFT](https://github.com/tafseer-nayeem/LexCore-LIFT).

## Citation

Presented at the [NeurIPS 2025 Workshop on Evaluating the Evolving LLM Lifecycle: Benchmarks, Emergent Abilities, and Scaling](https://sites.google.com/view/llm-eval-workshop/home).

```bibtex
@misc{nayeem2025strrmetric,
      title={Beyond Fertility: Analyzing STRR as a Metric for Multilingual Tokenization Evaluation},
      author={Mir Tafseer Nayeem and Sawsan Alqahtani and Md Tahmid Rahman Laskar and Tasnim Mohiuddin and M Saiful Bari},
      year={2025},
      eprint={2510.09947},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2510.09947},
}
```
