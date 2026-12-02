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
