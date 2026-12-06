# Why AI Context Windows Are Not Unlimited Memory

- Pillar: AI
- Status: Evergreen / research required
- Audience: Developers, students, technology users
- Series: AI Explained

## Editorial angle
Explain what tokens and context windows actually represent in large language models, why stuffing more text into a prompt does not guarantee reliable recall, and how teams design around context limits in real applications.

## Key questions
- What is a token, and how does a context window act like working memory rather than permanent storage?
- Why can accuracy degrade when relevant details are buried inside very long prompts?
- How do longer contexts affect latency, compute cost, and response consistency?
- When should builders use summarization, retrieval, or structured state instead of larger prompts?

## Accuracy notes
Context window sizes and long-context evaluation scores vary by model and version. Verify model-specific token limits against official documentation and distinguish advertised maximum length from effective recall.
