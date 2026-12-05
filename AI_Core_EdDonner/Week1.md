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
  - Base model : No interactive mode. Base model which can be given a skill. Predict sequence of words/tokens with a probability.
  - Chat/Instruct: Model built on top of the base model to work in interactive work. Mostly for straightforward chat interaction.
  - Reasoning / Thinking: Model specialized to work with additional steps of thinking (mostly steps with "wait"). Takes additional thinking efforts and may over think and give complex answers. Good for puzzle and where thinking is required.
  - Hybrid is combination of Reasoning model and Chat model

Evolution of LLMs:
 - LSTM(Long short term memory) / RNN -> Transformers architecture
 - Google paper in 2017 "Attention is all you need" was about how to structure the network to train in parallel and enable attention to self.
 - Without transformers to achieve same AI results like LLMs it would have taken more time due to sequential nature of training requiring larger training infra resulting in more cost and time.
 - Transformers architecture accelerated the progress
 - GPT was an application of concept described in google paper.
 - We know how and what of the intelligent nature of the transformers but still lack clarity on WHY it works. At the core the models are nothing but predicting next correct token based on some probability but the intelligence is what emerged when the transformers were scaled to larger level. Intelligence emerged as a part of scaling and was a surprise for researchers. Predicting next token is one thing and predicting meaningful token is like a magic. Writing some good looking solution for a math problem which can be totally wrong is one thing but writing correct solution is like a magic which researchers cant answer as of yet.
 - There are other approaches than transformers to train models but none are better as of now.

Parameters:
 - Number of parameters directly correlates to the size of training data and capability of the model
 - But #parameters is just one part which is in model training stage. Another part is to train the model to answer the questions with relevant details(context) which is equally important which makes the model usable for real world use cases. The second type is also called in INFERENCE TIME SCALING and first type is called as TRAINING TIME SCALING.
 - Models started with approx. hundred million parameters to couple of trillion parameters as of now for some frontier models.
