# Single Token Retention Rate by tokenizer

[Figure 1](STRR-analysis.png) compares six tokenizers across seven languages. The [results CSV](strr-results.csv) records the percentages printed in the saved [notebooks](../code/), rounded to two decimal places.

Each cell below shows **language / English** STRR (%). Read across a row to compare language coverage or down a column to compare tokenizers on the same list.

| Plot | French | German | Italian | Spanish | Hindi | Chinese |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| [Aya Expanse 32B](Aya.png) | 48.46 / 93.93 | 31.62 / 93.66 | 28.37 / 93.73 | 25.41 / 93.42 | 4.51 / 93.78 | 92.54 / 89.23 |
| [DeepSeek-V3](deepseek.png) | 27.67 / 81.48 | 16.21 / 81.17 | 14.59 / 81.40 | 13.07 / 81.28 | 1.18 / 81.33 | 98.61 / 79.00 |
| [GPT-4o](GPT-40.png) | 32.20 / 88.79 | 27.69 / 88.62 | 19.22 / 88.80 | 21.91 / 88.58 | 9.23 / 89.06 | 84.75 / 87.53 |
| [Llama 3.1 70B](Llama.png) | 27.06 / 87.96 | 15.51 / 87.71 | 15.21 / 87.98 | 16.56 / 87.76 | 2.68 / 87.98 | 85.61 / 82.94 |
| [Mistral Small 24B](Mistral.png) | 29.12 / 74.38 | 21.05 / 74.12 | 16.65 / 73.90 | 16.98 / 74.07 | 2.47 / 74.46 | 78.25 / 76.65 |
| [Qwen2.5 72B](Qwen.png) | 28.91 / 87.86 | 16.31 / 87.61 | 15.31 / 87.87 | 16.56 / 87.65 | 0.32 / 87.88 | 97.65 / 82.94 |

For example, DeepSeek-V3 retains 98.61% of the Chinese entries and 79.00% of their English translations. The English column in the CSV always refers to the [same filtered rows](../data/) as the language in that record.
