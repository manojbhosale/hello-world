$ollama

$ollama run gemma3:270 <- runs gemma3 model

$ollama pull llama3.2 <- installs and runs the llama3.2 model

$uv sync <- installs the required packages from .venv

Frontier models / Closed source  models
  - GPT by OpenAI
  - Claude by Anthropic
  - Grok by x.ai
  - Gemini by Google

Open source/weight models:
  - Gemma by Google
  - GPT OSS by OpenAI
  - Deepseek by Deepseek AI
  - Phi by Microsoft
  - Llama by Meta
  - Qwen from Alibaba cloud
  - Mixtral from Mistral

3 Ways to use models
  - Chat interface
    ChatGPT
  - Cloud APIs
    LLM APIs
    Frameworks like LngChain
    Managed AI cloud services: Amazon Bedrock, Google vertex and Azure ML
  - Direct inference
    With the HuggingFace
    Transformers Library
    With Ollama to run locally

Flavors of LLM
  - Base model : No interactive mode. Base model which can be given a skill.
  - Chat/Instruct: Model built on top of the base model to work in interactive work. Mostly for straightforward chat interaction.
  - Reasoning / Thinking: Model specialized to work with additional steps of thinking (mostly steps with "wait"). Takes additional thinking efforts and may over think and give complex answers. Good for puzzle and where thinking is required.
  - Hybrid is combination of Reasoning model and Chat model 
  
