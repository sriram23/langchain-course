# LangChain fundamentals

## PromptTemplate
**Prompt**
- Simply the text input we give the LLM.

**PromptTemplate**
- Prompt along with some dynamic values (as far as I understand)
- Simply a wrapper class around prompt.
- Ref: [Prompt Template](https://docs.langchain.com/langsmith/prompt-engineering-concepts#prompts-vs-prompt-templates)


## Chat Models
- Primary interface for interacting with LLM
- Standard way the LangChain help us to talk to LLMs like GPT-4, Anthropic Claude, Google Gemini, Sarvam 105B, llama, etc.
- We feed the Human message, AI response and System message. We get AI response as result.
- Beyond text, they have cool capabilities (like image generation, etc).

## LangChain chain
- A workflow that connects multiple components in LangChain together in a sequence.
- Output of one will become input of another.
- They can be LLM call, prompt template, data transformation, or tool call, or even can be another chain.


