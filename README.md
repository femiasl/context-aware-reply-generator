# Context-Aware Reply Generator

Reads an incoming message, detects its intent, tone and sentiment, then drafts a reply in a Professional, Casual or Friendly style.

**[Open in Colab](https://colab.research.google.com/github/YOUR-USERNAME/context-aware-reply-generator/blob/main/chatbot.ipynb)** (choose a GPU runtime, then Run all)

## How it works
| Step | Model |
|---|---|
| Intent and tone | `facebook/bart-large-mnli` (zero-shot classification) |
| Sentiment | `cardiffnlp/twitter-roberta-base-sentiment-latest` |
| Reply | `Qwen/Qwen2.5-1.5B-Instruct` |

The interface is built with Gradio. All three models are pre-trained; none was fine-tuned.

## Example
Input: "I've been waiting three days for my order. This is unacceptable!"
Output: complaint (0.57), negative (0.91), frustrated (0.45)

## Limitations
- Intent can be wrong. A follow-up about an unanswered report was labelled "sharing information".
- Replies can invent details despite the prompt. One claimed it had been two days since the report was sent.
- Tone scores are often low, so treat the tone label as a hint.

## Next steps
Build a labelled test set, measure intent accuracy, and check replies for invented facts.
