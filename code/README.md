# STRR notebooks

Each notebook evaluates a tokenizer on the six [bilingual word lists](../data/). To inspect the results without installing anything, open a notebook on GitHub or browse the [plots and CSV](../plots/).

| Notebook | Tokenizer source | Plot |
| :--- | :--- | :--- |
| [Aya Expanse 32B](STRR%20-%20Aya-expanse-32b.ipynb) | [CohereForAI/aya-expanse-32b](https://huggingface.co/CohereForAI/aya-expanse-32b) | [View](../plots/Aya.png) |
| [DeepSeek-V3](STRR%20-%20DeepSeek-V3.ipynb) | [deepseek-ai/DeepSeek-V3](https://huggingface.co/deepseek-ai/DeepSeek-V3) | [View](../plots/deepseek.png) |
| [GPT-4o](STRR%20-%20GPT-4o.ipynb) | `tiktoken.encoding_for_model("gpt-4o")` | [View](../plots/GPT-40.png) |
| [Llama 3.1 70B](STRR%20-%20Llama-3.1-70B.ipynb) | [meta-llama/Llama-3.1-70B-Instruct](https://huggingface.co/meta-llama/Llama-3.1-70B-Instruct) | [View](../plots/Llama.png) |
| [Mistral Small 24B](STRR%20-%20Mistral-Small-24B.ipynb) | [mistralai/Mistral-Small-24B-Base-2501](https://huggingface.co/mistralai/Mistral-Small-24B-Base-2501) | [View](../plots/Mistral.png) |
| [Qwen2.5 72B](STRR%20-%20Qwen2.5-72B.ipynb) | [Qwen/Qwen2.5-72B-Instruct](https://huggingface.co/Qwen/Qwen2.5-72B-Instruct) | [View](../plots/Qwen.png) |

## Local setup

From the repository root on macOS or Linux:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Open one notebook in `code/` and run its cells in order. The kernel should start in `code/` so that `../data/` resolves correctly. The first run needs network access for tokenizer files. For gated tokenizers, obtain access on Hugging Face and sign in locally before launching Jupyter. No model weights or generation API calls are required.

## Calculation

After filtering, the notebook tokenizes each string on its own. GPT-4o uses `encode` and the other notebooks use `AutoTokenizer.tokenize`. For each side, divide the number of entries producing exactly one token by the number of retained pairs and multiply by 100.

Keep whitespace and capitalization consistent when comparing tokenizers. Record the tokenizer revision and package versions for new experiments, since the original notebooks load tokenizers by name.
