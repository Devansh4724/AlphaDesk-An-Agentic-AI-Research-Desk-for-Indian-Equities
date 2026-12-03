# AlphaDesk-An-Agentic-AI-Research-Desk-for-Indian-Equities

AlphaDesk is a multi-agent LLM research desk for Indian large-cap stocks. It reads filings and news, tests trade ideas with backtests, checks risk, and runs a paper portfolio. Every claim it makes is grounded in retrieved documents and cited.

# Resources

## Week 0

### NLP Basics

Tokenization, text cleaning, stemming and lemmatization, Bag of Words and TF-IDF, embeddings and sentiment analysis.

- **CampusX: Natural Language Processing (NLP) playlist**
  - https://www.youtube.com/playlist?list=PLKnIA16_RmvZo7fp5kkIth6nRTeQQsjfX
  - (Main resource. Short playlist covering the NLP pipeline from text preprocessing to text representation.)
- **Alternative Resources:**
  - Krish Naik: Complete NLP Machine Learning In One Shot: https://www.youtube.com/watch?v=ENLEjGozrio (A single video of about 3.5 hours covering classical NLP end to end. Use it instead of the playlist or for revision.)
  - GeeksforGeeks NLP Tutorial: https://www.geeksforgeeks.org/nlp/natural-language-processing-nlp-tutorial/ (Written reference. Good for quickly looking up a single topic such as stemming or TF-IDF.)

## Week 1

### Transformers

Attention, multi-head attention, positional encoding, the encoder and decoder blocks, and how LLMs generate text.

- **CampusX Video Series**
  - https://www.youtube.com/watch?v=8fX3rOjTloc&list=PLKnIA16_RmvYuZauWaPlRTC54KxSNLtNn&index=67
  - (Watch videos 67 to 84 of this playlist. The lectures are long, so 1.5x or 2x speed works well.)
- **Alternative Resources:**
  - Jay Alammar: The Illustrated Transformer: https://jalammar.github.io/illustrated-transformer/ (Must-read. A visual, high-level walkthrough of the architecture. Read this first if you are short on time.)
  - Krish Naik: Transformer explained: https://www.youtube.com/watch?v=3bPhDUSAUYI (A single video of about 5 hours covering the whole architecture. Use it instead of the CampusX series.)
  - Attention Is All You Need (Vaswani et al., 2017): https://arxiv.org/abs/1706.03762 (Must-read. The original paper that introduced the Transformer.)

### LLM APIs

Calling hosted LLMs from Python, structured output and tool calling.

- Groq documentation: https://console.groq.com/docs/models (Models available on Groq, our main free LLM provider. Check here for current model IDs and rate limits.)
- Gemini OpenAI compatibility: https://ai.google.dev/gemini-api/docs/openai (How to call Gemini, our backup provider, with the same `openai` Python client.)
