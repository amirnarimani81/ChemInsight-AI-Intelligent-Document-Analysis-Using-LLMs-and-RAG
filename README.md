<div align="center">

<h1>
 ChemInsight AI
</h1>

<h2>
An LLM-Powered Scientific Document Intelligence Assistant for Knowledge Retrieval, Analysis, and AI-Based Reasoning
</h2>

<p align="center">
  <a href="https://youtu.be/LPH0JbFurS8" target="_blank">
    <img src="https://img.youtube.com/vi/LPH0JbFurS8/maxresdefault.jpg" width="900" alt="Project Demo">
  </a>
</p>

<p align="center">
  <a href="https://youtu.be/LPH0JbFurS8" target="_blank">
    <img src="assets/demo_thumbnail.png" width="900" alt="ChemInsight AI Project Demo">
  </a>
</p>

<i>
▶️ AI Document Intelligence Assistant in Action
</i>

<br><br>

<h3>
Large Language Models | Retrieval-Augmented Generation | LangChain | FAISS | AI Agents | Conversational AI
</h3>

</div>

---

<h2> The Story Behind ChemInsight AI</h2>

<h3>A Problem That Kept Me Thinking</h3>

<p>
Scientific and technical knowledge is continuously expanding through research papers, technical reports, engineering documents, and experimental records.
However, extracting meaningful information from large volumes of unstructured documents remains a time-consuming and challenging process.
</p>


<p>
Researchers, engineers, and professionals often need to quickly answer questions such as:
</p>


<ul>

<li>
What are the key findings and conclusions of this document?
</li>

<li>
What methods, approaches, or technologies were used?
</li>

<li>
What limitations and future opportunities are discussed?
</li>

<li>
How can specific information be retrieved from large technical documents?
</li>

</ul>


<p>
Traditional document analysis requires manually reading hundreds of pages, searching for relevant information, and connecting knowledge across different sections.
</p>


<h3>The Turning Point</h3>


<p>
I asked myself:
</p>


<blockquote>
<b>
"Can we build an AI system that can read, understand, and interact with scientific and technical documents?"
</b>
</blockquote>


<p>
This question motivated the development of <b>ChemInsight AI</b> — an AI-powered document intelligence assistant designed to transform unstructured documents into searchable, interactive, and actionable knowledge.
</p>

---

<h2> The Solution: ChemInsight AI</h2>


<p>
ChemInsight AI combines Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), vector databases, and specialized AI agents to create an intelligent document interaction platform.
</p>


<p>
Users can upload different document formats:
</p>


<ul>

<li>
PDF Documents
</li>

<li>
DOCX Reports
</li>

<li>
TXT Files
</li>

</ul>


<p>
Instead of generating answers only from general model knowledge, ChemInsight AI retrieves relevant information directly from uploaded documents and generates context-aware responses based on document evidence.
</p>


<h2> End-to-End RAG Architecture</h2>

<pre>


                 Scientific Research Paper
                    PDF | DOCX | TXT

                          |

                          ↓
              Document Intelligence Layer
          Extraction | Cleaning | Processing

                          |

                          ↓
              Scientific Text Processing
        Recursive Semantic Chunking

                          |
                          ↓
              Knowledge Representation
       Sentence Transformer Embeddings
              (384-dimensional vectors)

                          |

                          ↓
              Scientific Knowledge Memory
                  FAISS Vector Database

                          |
                          ↓
          Retrieval-Augmented Generation
        Relevant Scientific Contet Retrieval

                          |
                          ↓
              Large Language Model Reasoning
              GPT-4o-mini | DeepSeek

                          |
        ------------------------------------------------

        |                 |                |            |

        ↓                 ↓                ↓            ↓


 Scientific        Translation       Deep Research   Chemistry

 Summary Agent        Agent          Analysis Agent  Optimization


                          |
                          ↓


          AI Scientific Decision Support System

</pre>



---

<h2> AI System Architecture</h2>


<div align="center">

<img src="pic.png" width="850">

</div>


<p>
ChemInsight AI follows a layered AI architecture where each component transforms raw scientific documents into structured scientific intelligence.
</p>


<h3>1. Document Intelligence Layer</h3>

<p>
The platform supports multiple scientific document formats:
</p>


<ul>

<li>
Research Papers (PDF)
</li>

<li>
Technical Reports (DOCX)
</li>

<li>
Scientific Notes (TXT)
</li>

</ul>


<p>
Documents are automatically extracted and converted into machine-readable scientific text.
</p>


<h3>2. Scientific Knowledge Processing Layer</h3>

<p>
Large scientific documents are divided into smaller semantic sections using recursive text chunking.
</p>

<pre><code>

RecursiveCharacterTextSplitter(
    chunk_size=800,
    chunk_overlap=100)

</code></pre>


<p>
This approach maintains scientific relationships while improving retrieval accuracy and reducing unnecessary context.
</p>


<h3>3. Semantic Knowledge Memory</h3>

<p>
Instead of storing documents as plain text, ChemInsight AI converts scientific concepts into numerical vector representations.
</p>


<pre>


Scientific Concept:
"CO₂ electrochemical reduction using copper catalyst"


                 ↓
Sentence Transformer Embedding
                 ↓


[0.231, 0.543, -0.112, ...]

</pre>


<p>
These embeddings are stored in FAISS, creating a searchable scientific memory layer.
</p>



<h3>4. Retrieval-Augmented Generation Engine</h3>
<p>
Before generating an answer, ChemInsight AI retrieves the most relevant scientific information from uploaded documents.
</p>

<p>
This enables evidence-based reasoning instead of unsupported text generation.
</p>


<ul>

<li>
Improved scientific accuracy
</li>

<li>
Better document understanding
</li>

<li>
Reduced hallucination risk
</li>

<li>
Context-aware responses
</li>

</ul>


<h3>5. AI Reasoning Layer</h3>

<p>
Retrieved scientific knowledge is processed by Large Language Models to perform:
</p>


<ul>

<li>
Scientific interpretation
</li>

<li>
Research comparison
</li>

<li>
Technical evaluation
</li>

<li>
Chemical process optimization
</li>

</ul>
---

<h2> Core Technical Components: The AI Engineering Behind ChemInsight AI</h2>


<p>
ChemInsight AI is built using a Retrieval-Augmented Generation (RAG) architecture that combines semantic search, vector databases, prompt engineering, and Large Language Models to create an intelligent scientific assistant.
</p>



<h3>1. Scientific Text Embedding Model</h3>

<p>
To enable semantic search, ChemInsight AI converts scientific text into numerical vector representations using the HuggingFace Sentence Transformer model:
</p>


<pre><code>

sentence-transformers/all-MiniLM-L6-v2
</code></pre>



<p>
The embedding model transforms scientific concepts into high-dimensional vectors that capture semantic relationships between documents.
</p>

<pre>


Input Scientific Text:
"Electrochemical reduction of CO₂ using copper catalyst"
                    ↓


Sentence Transformer Model
                    ↓


384-Dimensional Vector Representation
[0.231, 0.543, -0.112, 0.876, ...]

</pre>



<h3>Why all-MiniLM-L6-v2?</h3>


<table>

<tr>
<th>Feature</th>
<th>Benefit</th>
</tr>


<tr>
<td>
Lightweight Architecture
</td>

<td>
Fast inference suitable for interactive applications
</td>
</tr>


<tr>
<td>
384-Dimensional Embeddings
</td>

<td>
Efficient vector storage and similarity search
</td>
</tr>


<tr>
<td>
Semantic Understanding
</td>

<td>
Captures relationships between scientific concepts
</td>
</tr>


<tr>
<td>
Open Source
</td>

<td>
No additional API cost and local deployment capability
</td>
</tr>


</table>



<p>
For a scientific research assistant, retrieval quality is critical. Therefore, a lightweight but effective embedding model was selected to maximize retrieval speed while maintaining semantic accuracy.
</p>



---

<h3>2. Recursive Semantic Document Chunking</h3>


<p>
Scientific papers are usually long and contain complex relationships between materials, methods, operating conditions, and results.
</p>


<p>
To improve retrieval accuracy, ChemInsight AI divides documents into smaller overlapping semantic sections using recursive chunking.
</p>



<pre><code>

RecursiveCharacterTextSplitter(
    chunk_size=800,
    chunk_overlap=100)
</code></pre>



<h3>Chunking Strategy</h3>
<pre>
Original Scientific Paper
              ↓


       Recursive Chunking


              ↓


Chunk 1:
Introduction + Research Motivation

Chunk 2:
Materials + Experimental Methods

Chunk 3:
Operating Conditions + Results

Chunk 4:
Discussion + Limitations
</pre>



<h3>Why chunk_size = 800?</h3>

<p>
Scientific documents contain important relationships between:
</p>


<ul>

<li>
Catalyst properties
</li>

<li>
Experimental conditions
</li>

<li>
Performance metrics
</li>

<li>
Material characteristics
</li>

</ul>


<p>
Very small chunks may lose scientific relationships, while very large chunks may introduce irrelevant information.
</p>

<p>
A chunk size of 800 characters provides a balance between:
</p>


<ul>

<li>
✅ Retrieval accuracy
</li>

<li>
✅ Scientific context preservation
</li>

<li>
✅ Efficient LLM token usage
</li>

</ul>



<h3>Why overlap = 100?</h3>

<p>
Chunk overlap prevents information loss between document boundaries.
</p>


<pre>


Without Overlap:

Chunk 1:
"The catalyst achieved 95% selectivity under"


Chunk 2:
"high temperature and pressure conditions"

❌ Scientific relationship is disconnected



With Overlap:
Chunk 1:
"The catalyst achieved 95% selectivity under high"


Chunk 2:
"high temperature and pressure conditions"

✅ Context is preserved
</pre>



---
<h3>3. FAISS Scientific Knowledge Memory</h3>


<p>
ChemInsight AI uses FAISS (Facebook AI Similarity Search) as the vector database for storing and retrieving scientific knowledge.
</p>


<p>
After scientific documents are converted into embeddings, FAISS enables fast similarity-based retrieval.
</p>



<pre>


Scientific Document
        ↓
Text Extraction


        ↓
Semantic Chunking
        ↓

Embedding Generation
        ↓

FAISS Vector Database
        ↓


Similarity Search
        ↓


Relevant Scientific Context
        ↓

LLM Response Generation
</pre>



<h3>Why FAISS?</h3>


<table>

<tr>
<th>Feature</th>
<th>Benefit</th>
</tr>


<tr>
<td>
Fast Similarity Search
</td>

<td>
Rapid retrieval of relevant scientific information
</td>
</tr>


<tr>
<td>
Open Source
</td>

<td>
Free and flexible deployment
</td>
</tr>


<tr>
<td>
Local Execution
</td>

<td>
Suitable for Streamlit applications
</td>
</tr>


<tr>
<td>
Scalable Vector Search
</td>

<td>
Can handle thousands of scientific text chunks
</td>
</tr>

</table>

<p>
FAISS was selected because scientific literature datasets are usually static after upload, making a local vector database an efficient and practical solution.
</p>
---

<h3>4. Retrieval-Augmented Generation (RAG) Workflow</h3>


<p>
ChemInsight AI does not rely only on LLM memory. Before generating responses, the system retrieves relevant scientific evidence from uploaded documents.
</p>

<pre>


User Question
      ↓

Semantic Search
      ↓


FAISS Retrieval

      ↓


Relevant Scientific Passages
      ↓


Large Language Model
      ↓


Evidence-Based Scientific Answer
</pre>



<p>
The RAG approach improves:
</p>


<ul>

<li>
Scientific reliability
</li>

<li>
Context awareness
</li>

<li>
Reduction of hallucinated information
</li>

<li>
Document-grounded reasoning
</li>

</ul>

---

<h3>5. Scientific Prompt Engineering Framework</h3>


<p>
ChemInsight AI uses specialized prompts for different scientific reasoning tasks.
Instead of one general chatbot, the system contains multiple AI agents with dedicated responsibilities.
</p>



<h4> Agent 1: Scientific Summary Agent</h4>


<pre><code>

Task:

Generate a structured scientific summary.

Rules:

- Use only information from the document
- Avoid unsupported claims
- Mention missing information as "Not mentioned"
- Organize into:
  Introduction
  Methods
  Results
  Conclusion


</code></pre>

<p>
Purpose:
Transform complex research papers into structured scientific summaries.
</p>



<h4> Agent 2: Scientific Translation Agent</h4>

<pre><code>

Task:

Translate scientific explanations into fluent Persian.

Rules:

- Preserve scientific terminology
- Maintain engineering meaning
- Keep technical accuracy
- Preserve research context


</code></pre>

<p>
Purpose:
Improve accessibility of scientific knowledge while maintaining technical accuracy.
</p>


<h4> Agent 3: Deep Scientific Analysis Agent</h4>


<pre><code>

Task:
Perform scientific evaluation.
Analyze:

1. Research innovation
2. Technical methodology
3. Research limitations
4. Future recommendations
</code></pre>

<p>
Purpose:
Act as an AI scientific reviewer by evaluating research quality and future opportunities.
</p>


<h4> Agent 4: Chemistry Optimization Agent</h4>


<pre><code>
Task:
Optimize chemical processes.
Evaluate:

- Catalyst modification
- Operating conditions
- Material selection
- Process improvement strategies
</code></pre>

<p>
Purpose:
Bridge scientific discoveries with engineering recommendations.
</p>



---
<h3>6. Large Language Model Architect</h3>

<p>
ChemInsight AI uses different LLMs depending on the scientific task requirements.
</p>

<table>

<tr>
<th>Model</th>
<th>Role</th>
</tr>

<tr>

<td>
<b>GPT-4o-mini</b>
</td>

<td>
Used for scientific summarization, translation, general reasoning, and chatbot interaction due to strong instruction following, efficiency, and low latency.
</td>

</tr>


<tr>

<td>
<b>DeepSeek Chat</b>
</td>

<td>
Used for deeper scientific analysis, technical evaluation, limitations assessment, and complex reasoning tasks.
</td>

</tr>


<tr>

<td>
<b>LangChain ChatOpenAI Wrapper</b>
</td>

<td>
Provides the connection between LangChain retrieval pipelines and selected LLMs, enabling conversational memory and document-based question answering.
</td>

</tr>


</table>



<pre>


LangChain

    ↓

ChatOpenAI Wrapper

    ↓

OpenRouter API

    ↓

Selected LLM Model

    ↓

Scientific Response


</pre>

---

<h2> Multi-Agent Scientific Intelligence System</h2>


<p>
ChemInsight AI extends beyond traditional document retrieval by introducing specialized scientific AI agents.
Each agent performs a dedicated reasoning task, creating a complete AI-assisted scientific workflow.
</p>



---

<h2> Conversational Scientific Intelligence</h2>


<h3>ChatGPT-Style Scientific Document Interaction</h3>


<p>
ChemInsight AI provides an interactive chatbot interface that enables researchers to communicate directly with scientific documents.
</p>


<p>
The system uses LangChain conversational memory to maintain previous discussions and support multi-turn scientific reasoning.
</p>

<pre><code>

ConversationBufferMemory(
    return_messages=True,
    memory_key="chat_history")

</code></pre>
---

<h2> Technology Stack</h2>



<table>


<tr>
<th>Category</th>
<th>Technologies</th>
</tr>


<tr>

<td>
Large Language Models
</td>

<td>
OpenRouter API, GPT-4o-mini, DeepSeek Chat
</td>

</tr>


<tr>

<td>
RAG Framework
</td>

<td>
LangChain, Conversational Retrieval Chain
</td>

</tr>


<tr>

<td>
Vector Database
</td>

<td>
FAISS (Facebook AI Similarity Search)
</td>

</tr>


<tr>

<td>
Embedding Model
</td>

<td>
HuggingFace Sentence Transformer (all-MiniLM-L6-v2)
</td>

</tr>


<tr>

<td>
Document Processing
</td>

<td>
PyPDF2, python-docx
</td>

</tr>


<tr>

<td>
Programming Language
</td>

<td>
Python 3.9+
</td>

</tr>


<tr>

<td>
Deployment
</td>

<td>
Streamlit Interactive Application
</td>

</tr>

</table>


---

<h2> Project Outcomes & Impact</h2>

<p>
ChemInsight AI demonstrates how Large Language Models and Retrieval-Augmented Generation can transform the way professionals interact with technical knowledge.
</p>


<h3>What I Built</h3>


<ul>


<li>

<b>✅ AI-Powered Document Intelligence Assistant</b>

<p>
Developed an end-to-end RAG system using LangChain and FAISS to analyze, retrieve, and summarize information from PDF, DOCX, and TXT documents.
</p>

</li>


<li>

<b>✅ Conversational AI Document Chatbot</b>

<p>
Built an interactive Streamlit application with LangChain ConversationBufferMemory, enabling multi-turn conversations and context-aware question answering based on uploaded documents.
</p>

</li>


<li>

<b>✅ Evidence-Based AI Reasoning System</b>

<p>
Integrated semantic retrieval and LLM reasoning to generate document-grounded responses while reducing unsupported information generation.
</p>

</li>


<li>

<b>✅ Multi-Domain Knowledge Assistant</b>

<p>
Designed a flexible AI platform applicable to:
</p>


<ul>

<li>
Scientific literature analysis
</li>

<li>
Technical report understanding
</li>

<li>
Engineering knowledge management
</li>

<li>
Energy and hydrogen research
</li>

<li>
Chemical process optimization
</li>

<li>
Research and development workflows
</li>

</ul>

</li>

</ul>
