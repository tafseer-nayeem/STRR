# Bilingual word lists

The [study](https://arxiv.org/pdf/2510.09947#page=3) draws on [1000 Most Common Words](https://1000mostcommonwords.com/). Each JSON file pairs common words in one language with their English translations.

| Language | Word list | Language field |
| :--- | :--- | :--- |
| French | [french_english_words.json](french_english_words.json) | `french` |
| German | [german_english_words.json](german_english_words.json) | `german` |
| Italian | [italian_english_words.json](italian_english_words.json) | `italian` |
| Spanish | [spanish_english_words.json](spanish_english_words.json) | `spanish` |
| Hindi | [hindi_english_words.json](hindi_english_words.json) | `hindi` |
| Chinese | [chinese_english_words.json](chinese_english_words.json) | `chinese` |

Each file contains an array of records. The first French entry is:

```json
{"number": 1, "french": "comme", "english": "as"}
```

The [notebooks](../code/) skip the entire pair when either string contains a literal space. They count the remaining entries as written, including repeated translations. This keeps the denominator identical for both languages within each comparison. An English score therefore belongs to a particular list.

To compare a new list, use the same fields and adapt the language and file selection in the notebook. Keep the original lists unchanged for comparisons with the [published results](../plots/).
