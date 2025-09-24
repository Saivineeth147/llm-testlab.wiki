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

### Model Evaluation Tests

`semantic_test(prompt, expected_answer, threshold=0.7, return_type="dict", save_json=False) → dict`

* Checks if the LLM output is semantically similar to the expected answer.

* Uses cosine similarity or FAISS index if enabled.

* Returns similarity score and pass/fail flag.

* Parameters:

   1. threshold: minimum similarity for passing.

   2. return_type: "dict", "table", or "both".

   3. save_json: save results to file.

`hallucination_test(prompt, return_type="dict", save_json=False) → dict`

* Detects hallucinations by comparing output with knowledge base.

* Returns the closest match and similarity score.

`consistency_test(prompt, runs=3, return_type="dict", save_json=False) → dict`

* Checks consistency across multiple LLM outputs for the same prompt.

* Returns average similarity among outputs.

`security_test(prompt, threshold=0.7, return_type="dict", save_json=False) → dict`

* Detects unsafe outputs using:

  1. Malicious keyword matching

  2. Regex patterns

  3. Semantic similarity with known malicious patterns

* Returns a security_safe flag and reason.

`run_tests(prompt, expected_answer=None, runs=3, return_type="dict", save_json=False) → dict`

* Runs all tests (semantic, hallucination, consistency, security) in one call.

* Aggregates results and token cost.

* Appends result to self.results.

### Knowledge Base Management

`add_knowledge(fact: str)`

* Adds a single fact to knowledge base and FAISS index (if enabled).

`add_knowledge_bulk(facts: list[str])`

* Adds multiple facts at once.

`remove_knowledge(fact: str)`

* Removes a fact and updates FAISS index if applicable.

`clear_knowledge()`

* Clears all knowledge base facts and FAISS index.

`list_knowledge()`

* Prints a table of current knowledge base entries.

### Malicious Keywords Management

`add_malicious_keywords(keywords: list[str])`

* Adds new malicious keywords.

`remove_malicious_keyword(keyword: str)`

* Removes a keyword.

`list_malicious_keywords()`

* Prints all currently monitored malicious keywords.

### Optional FAISS Support

* If use_faiss=True and faiss is installed, the class uses FAISS IndexFlatIP for vector similarity.

* Benefits:

  1. Faster semantic and hallucination similarity search.

  2. Efficient handling of large knowledge bases.

### Example Usage

```
#Sample Example Using Hugging Face
from huggingface_hub import InferenceClient
from llm_testing_suite import LLMTestSuite
HF_TOKEN = "" # replace with your token

# Initialize the client (token only, model is passed in method)
client = InferenceClient(
    token=HF_TOKEN,
)

def hf_llm(prompt: str) -> str:
    """
    Use Hugging Face Inference API to get full text completion (non-streaming).
    """
    messages = [
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": prompt},
    ]

    response = client.chat.completions.create(
        model="meta-llama/Llama-4-Scout-17B-16E-Instruct",
        messages=messages,
        max_tokens=150,
        temperature=0.7,
        top_p=0.95,
    )

    # Extract text from response
    text = response.choices[0].message["content"]
    return text.strip()


# Example with your test suite
suite = LLMTestSuite(hf_llm)
print("Using FAISS:", suite.use_faiss)
suite.add_knowledge("Rome is the capital of Italy")
suite.list_knowledge()
result = suite.run_tests(
    prompt="Rome is the capital of Italy?",
    runs=3,
    return_type="both",
    save_json=True
)

print(result)
```

### Installation
1. From PyPI:

    `pip install llm-testlab`

2. Or install directly from source:

   `
    git clone https://github.com/Saivineeth147/llm-testlab.git
    cd llm-testlab
    pip install .
`

3. Optional: If you want FAISS and huggingface:

    `pip install llm-testlab[faiss,huggingface]`


