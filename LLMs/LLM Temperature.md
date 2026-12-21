# LLM Temperature

## 1. What is Temperature in an LLM?

Temperature is a parameter that controls the randomness and creativity of an LLM's responses.

It determines how the LLM selects the next token (word or part of a word) from the available probability distribution.

- **Low temperature:** More predictable, consistent, and deterministic responses.
- **High temperature:** More random, diverse, and creative responses.

Temperature does not change the knowledge of the LLM. It changes how the model selects the next token.

## 2. Temperature Values

Temperature is commonly configured between 0 and 2, depending on the model and API.

| Temperature | Behavior | Typical usage |
|---|---|---|
| 0.0 | Very predictable | Data extraction, classification |
| 0.1–0.3 | Highly consistent | Financial calculations, RAG |
| 0.4–0.6 | Balanced | General question answering |
| 0.7–0.9 | More creative | Brainstorming, content generation |
| 1.0–1.5 | Highly diverse | Creative writing |
| 1.5–2.0 | Very experimental | Unusual creative outputs |

Note: These are illustrative ranges, not universal behavior guarantees. Some models restrict the supported temperature range or do not expose the parameter.

## 3. How Does Temperature Work?

An LLM predicts probabilities for the next token.

For example, suppose the model generates a response to:

**Question:** What is the capital of France?

The model might produce the following probabilities:

| Possible next token | Probability |
|---|---:|
| Paris | 90% |
| London | 5% |
| Berlin | 3% |
| Rome | 2% |

Temperature adjusts the probability distribution before the next token is selected.

### Low temperature (0.1)

- The probability distribution becomes sharper.
- The most likely tokens become more dominant.
- Responses are more predictable.

### High temperature (1.5)

- The probability distribution becomes flatter.
- Less likely tokens have a greater chance of being selected.
- Responses become more diverse.

## 4. Technical Explanation

Temperature is applied to the model's logits before the softmax function.

Formula:

P(token) = softmax(logits / temperature)

Where:

- Logits: Raw scores produced by the LLM for possible next tokens.
- Temperature: Controls how sharply probabilities are distributed.
- Softmax: Converts scores into probabilities.

When temperature approaches zero, the highest-scoring token becomes increasingly dominant.

When temperature increases, the probability distribution becomes flatter.

## 5. Practical Examples

### Example 1: Financial Data Extraction

Prompt:

Extract the following information from a financial document:

- Fund name
- Investment amount
- NAV
- Date

Recommended temperature: 0.0–0.2

Reason:

We need consistent, factual, structured output rather than creative responses.

### Example 2: RAG Chatbot

Prompt:

Answer the user's retirement-plan question using only the retrieved documents.

Recommended temperature: 0.1–0.3

Reason:

We want grounded, consistent answers and less unnecessary variation.

Important: Low temperature alone does not prevent hallucinations. We also need retrieval quality, prompt instructions, citations, and guardrails.

### Example 3: Creative Content Generation

Prompt:

Write an engaging marketing campaign for a new investment product.

Recommended temperature: 0.7–1.0

Reason:

We want creative and diverse ideas.

### Example 4: Classification

Prompt:

Classify a document into one of the following categories:

- Marketing
- Compliance
- Legal
- Financial

Recommended temperature: 0.0–0.2

Reason:

We want consistent classification results.

## 6. Python Example Using OpenAI API

```python
from openai import OpenAI

client = OpenAI()

response = client.chat.completions.create(
    model="YOUR_SUPPORTED_MODEL",
    messages=[
        {
            "role": "user",
            "content": "Explain what RAG is."
        }
    ],
    temperature=0.2
)

print(response.choices[0].message.content)
```

Note: Temperature support varies by model and API. Check the model's documentation before configuring it.

## 7. Temperature in Enterprise AI Applications

| Application | Suggested temperature |
|---|---:|
| Financial data extraction | 0.0–0.2 |
| Compliance document review | 0.0–0.2 |
| RAG chatbot | 0.1–0.3 |
| AI classification | 0.0–0.2 |
| General-purpose assistant | 0.4–0.7 |
| Marketing content generation | 0.7–1.0 |

These are starting points. Evaluate the output against your application's accuracy and consistency requirements.

## 8. Interview Questions

**Q1. What is temperature in an LLM?**

Temperature controls the randomness of token selection during text generation. Lower temperatures produce more predictable responses, while higher temperatures produce more diverse responses.

**Q2. What temperature would you use for a RAG application?**

I would generally start with a low temperature, around 0.1–0.3, because enterprise RAG applications require consistent and grounded answers. I would validate the setting through evaluation rather than relying on temperature alone.

**Q3. Does temperature affect the knowledge of an LLM?**

No. Temperature does not change the model's underlying knowledge or weights. It changes the probability distribution used to select the next token.

**Q4. Does temperature 0 guarantee deterministic responses?**

Not necessarily. It makes generation more predictable, but exact reproducibility can still depend on the model, serving infrastructure, and other generation settings.

**Q5. What is the difference between temperature and Top-P?**

Temperature controls how sharply or smoothly the token probability distribution is shaped.

Top-P (nucleus sampling) limits token selection to a group of the most probable tokens whose cumulative probability reaches a configured threshold.

## 9. Key Takeaways

- Temperature controls randomness in LLM generation.
- Low temperature is useful for factual and structured tasks.
- High temperature is useful for creative tasks.
- Temperature is applied to logits before softmax.
- Temperature does not improve the model's knowledge.
- Low temperature does not guarantee factual accuracy.
- Temperature and Top-P are different sampling parameters.
