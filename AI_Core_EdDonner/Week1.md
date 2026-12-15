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

Tokens:
  - Early NNs were trained on characters. Small vocab but expects too much from network in terms of prediction
  - Then NNs were trained on words. Enormous vocab with rare words omitted
  - Real breakthrough was to work with TOKENS which are chunks of words. So vocab is manageable. Elegantly handles word stems.
  - Space is part of the token telling start of new word
  - Less common words broken in to multiple tokens.
  - 1 token is approx. 4 characters
  - 1 token is approx. 0.75 words
  - Token count is high for code and scientific terms.

Memory illusion:
  - Every call to an LLM is stateless
  - We pass the entire conversation so far in the input prompt, every time.
  - This gives illusion that the LLM has memory - it apparently keeps the context of the conversation
  - Memory is byproduct of the providing entire conversation every time
  - ChatGPT uses same trick
  - We have to pay extra each time for all the conversation so far.

Context window
- Its max number of tokens a model can consider while generating next token
- It includes original input prompt, subsequent conversation, the latest input prompt and almost all the output prompt.
- It governs how much model remembers and quality of output
- Currently models like Gemini can support 1million tokens which is max

Costs
- For tools like ChatGPT subscription model is offered where rate limiting is applied on exhausting the tokens
- For API calls the cost is charged per API call
- In case of reasoning models the background reasoning the models does is also included in cost as it involves use of compute in backend
- Cost is based on number of input tokens and number of output tokens.

Inference improvement
- Model response con improve either by using larger model or using smaller model with higher reasoning efforts.

Huggingface
  - Its like repo for open source models and datasets
  - Spaces: apps hosting
  - It has 2 parts 1) Huggingface website/platform 2) Huggingface libraries/software
 
Huggingface Libraries
  - Get to play with actual transformer backend code and change the parameters which is not possible with ollama
  - Uses python libraries like pytorch in google collab 
  - Ollama has packaged and optimized model built to run on your machine and made accessible to OpenAI API
  - Hub - used to connect to hub
  - datasets - used to get datasets
  - transformers - used to tweak transformes
  - peft - used for fine tuning
  - trl - transformers reinforcement library
  - accelerate - distributed training for models.

Google collab
- Its jupyter like environment with real GPU/CPU available for training the models in cloud
- Can collaborate with others
- Integrate with other Google services
- T4 google GPU 15GB RAM available at low cost or free
