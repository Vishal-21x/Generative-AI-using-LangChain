# Generative-AI-using-LangChain

GenAI contribution in real world 
1. Customer support   - problem was before companies has to put a lot of manpower for the better customer support now, mostly it handled with bot and complex problem carries forward so less manpower.
2. Content Creation -
3. Education -
4. Software Development -

Foundation models - Center of GenAI - these are types of AI model big scaled model to train those we need huge amount of data, high computing power, unlike ML models(Task specific models) they are generalized models(Multi task actions), because they have big architecture, high no of parameters and huge amount of data.

Types of Foundation Models
LMMs - Large Multi Model Models - text, images, videos
LLMs - solves different type of problems text generation, sentiment analysis, sumarrisation , Question&Answers,

2 parts of GenAI - Use foundation models or use foundation models  - 1. Users perspective 2. Builders perspective(Making model from stratch and deploy)

few common keywords -
1. Prompt engineering
2. RLHF
3. RAG
4. Pretraining
5. Quantization - model ko potimise so that we can run the model in different environment
6. AI Agents
7. Vector Databases
8. Fine tuning

BUILDERS PERSPECTIVE -
Transformer Architecture
Types of transformers -
Pretraining -
optimization -
Fine tuning - 
Evaluation -
Deployment -


USERS PERSPECTIVE -
Buidling basics LLM Apps - 
Prompt Engineering -
RAG -
Fine Tuning-
Agents -
LLMOps -
Miscellaneous -


STARTING WITH LANGCHAIN - Definition - Its an open source framework that helps in building LLM based applications. It provies Modeular components and end to end tools that help developers build complex AI applications, such as chatbots, question-answering system, retrieval augmented generation, autonomous agents and more.

1. Support all the major LLMs,
2. Simplifes developing LLM based applications
3. Integration available for all major tools
4. open source/free/Actively developed
5. Supports all major GenAI use cases

LANGCHAIN STRUCTURE -
fundamentals
RAG
Agents


Semantic search -- vector embedding  -- chunking  
challenges In earlier time - LLM were not there 2. Computing 
SOlution company provide LLM API to use their LLMs


so while builing a whole end to pipeline we have so many different components and tasks and if we have to change any one of this could be trouble so using LangChain we could change with a built in functionality in which we can pulg-play with different components.


BENEFITS OF LANGCHAIN -
1. concept of chains - chain structure for complex pipelines
2. Model agnostic development
3. complete ecosystem
4. Memory and state handling


 Langchain competitors- LlamaIndex, Haystack 




 LANGCHAIN COMPONENTS -
 1. Models  - Had 2 problems - NLU and context aware text generation ) - LLMs  provides standrad API interface to connect to differnt LLMS
 2. Prompts - dynamic & Reusable prompts, Role based prompt, Few Shot prompting, 
 3. Chains - pipelines
 4. Memory - LLM APIs calls are stateless(this is a problem), 4 types - ConversationBufferMemory, ConversationBufferWindowMemory, Summarizer-Based Memory, Custom Memory
 5. Indexes - connects your app to ext. knowledge, it has 4 parts - Doc loader, Text Spliter, vector store and retrievers   - LLM + External Knowledge sources
 6. Agents - reasoning capability, tools access


Models - 2 types - LLMs and ChatModels im using langchain 1.5.2 version
Now I am doing the setup for working with moddels from scratch - starting my work with openAI LLMs for whichi need API Keys   - creating a account platform.openai.com - and creating open API keys and did a basic API call to model 'gpt-5.2-pro-2025-12-11' with prompt #what is the captial of germany  -- also changed temperature value for different output{Temperature controls teh randomness of a language model#s output how creative and deterministic the responses are.} and also max_completion_tokens
same with Anthropic claude and same with Google Gemini.

Now I moved on to open source models
downloadable, modified, fine-tuned and deployed without restrictions from a central provider. allow fulll control of customisation

<img width="632" height="297" alt="image" src="https://github.com/user-attachments/assets/1d2897d4-f1da-4e3c-9446-a68e1aadcc10" />

I have downloaded them from the huggingFace - Hugging Face is largest repository of open-source LLMs.

ways to use open source models-
1. using HF Inference API (Free tier)
2. Running Locally



after doing it, I have finished working with language Model and now moving on to Embedding Models
now this the same techniique i called an embedding model and tested documents to change it to vectors and then i query and check what it gets based on the cosine_similarity score.



NEXT COMPONENTS -  Prompting

PROMPTS are of 2 types - static and dynamic - dynamics helps to preserve a certain format for the response. In this we have pre written prompt with the place holders which will just fill the relevant keywords and the prompt structure remain same.
for example - you give options to pick something and based on the choice the prompt will generate the answer so that user dont have to write anything. In this case everything will be handled by selection rather then typing manually.

now we can just make this prompts as a template so that we have advantages 1. Default Validations 2. Reusable 3. Langchain Ecosystem(easy to chain)

I made a file called prompt generator which takes the prompt and convert it into JSON format. so that we can just load the template straight into application. So if some other file needs same prompt, we can load this template.

We designed a very simple chatbot for console and then added a list to store its all chat history, but now problem the message are not classified if its a user input or AI generated so have langchain classes 
For this we have Messages - 1. system msg 2. Human msg 3. AI Msg

Real Business use list of messages(Multi-turn-chatbot) static message and dynamic message in which the system msg and human msg are Dynamic for this we have to use a different class called "ChatPromptTemplate"


Next I studied about output parsers - typedict. pydantic, JSON for LLM models when they can provide structure in the output.
Output parser for those LLMs which output is unstructured - types mainly - stroutputparser, Jsonoutputparser, Structuredoutputparser, pydanticoutput parser

with_structured_output(Method) - as a parameter when we need output in certain way. types -json format and function calling(This is important because we need this for agent calling tools) 



LANGCHAIN- to make pipeline so no complex code - we have implemented 4 types - sequential(simple and 2 LLM calls), parallel chains, conditional chains
structure of parallel chain - detailed description about topic send to model 1 get notes and send again to model 2 get quiz parallelly then in the end send again to model and merge and display output.
for conditional chains the case was we had feedback -- send it to model -- guess it sentiments and based on positive/negative sentiment do either this or that.


Runnables -








