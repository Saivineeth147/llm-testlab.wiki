# Overview

### This is a Python class designed to test  Large Language Models (LLMs). It includes:

* Semantic similarity tests

* Hallucination detection

* Consistency evaluation

* Security checks for malicious outputs

* Knowledge base management

* It can optionally leverage FAISS for fast vector similarity computations.

### Class Initialization

``` 
LLMTestSuite(
    llm_func,
    embedder_model="all-MiniLM-L6-v2",
    tokenizer=None,
    knowledge_base=None,
    malicious_keywords=None,
    regex_patterns=None,
    use_faiss=False,
    debug=False
)
```

### Parameters


Parameter | Type | Description
-- | -- | --
llm_func | callable | Function that takes a prompt string and returns LLM output.
embedder_model | str | SentenceTransformer model for embeddings.
tokenizer | optional | Tokenizer object to calculate token usage.
knowledge_base | list[str] | List of factual statements for hallucination testing.
malicious_keywords | list[str] | Keywords used to flag unsafe outputs.
regex_patterns | list[str] | Regex patterns to detect unsafe outputs.
use_faiss | bool | Whether to use FAISS for vector similarity.
debug | bool | Enable debug-level logging.

### Utility Methods

`clean_answer(prompt, output) → str`

* Removes the prompt prefix from the LLM output.

* Usage: Clean raw LLM responses.

`total_token_cost(prompt, output) → int`

* Calculates token count (uses tokenizer if provided, else splits by spaces).

* Usage: Track LLM token consumption.

`save_json(result, test_name="result")`

* Saves a Python dictionary to a JSON file.

* Usage: Persist test results.

`display_table(result, title="LLM Test Suite Result")`

* Displays test results in a console table using rich.Table.

* Usage: Human-readable output.
