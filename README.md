# 🧠 Mini RAG System

## 📘 Overview
This project is a **simple Retrieval-Augmented Generation (RAG) system** built using Python and Hugging Face Transformers.  
It combines a **retriever** model to find the most relevant information from a knowledge base, and a **generator** model to extract or generate the final answer based on the retrieved context.  

It demonstrates how modern AI systems can **combine search and language understanding** to answer factual questions accurately.

---

## ⚙️ Technologies Used
- 🐍 Python  
- 🤗 Hugging Face Transformers  
- 🧠 Sentence Transformers (`all-MiniLM-L6-v2`)  
- ⚡ PyTorch  
- 💬 DistilBERT QA Model (`distilbert-base-cased-distilled-squad`)

---

## 🚀 How It Works
1. **Retriever**:  
   - Uses `SentenceTransformer` (`all-MiniLM-L6-v2`) to encode both the **knowledge base** and the **user’s question** into embeddings (numerical vectors).  
   - Finds the most relevant text using **cosine similarity**.  

2. **Generator**:  
   - Uses a pre-trained **question-answering model** (`distilbert-base-cased-distilled-squad`) to extract the answer from the retrieved context.

3. **Evaluation**:  
   - The system is tested with multiple questions to ensure both **retrieval** and **generation** steps are accurate.

---

## 📚 Example Knowledge Base
```python
knowledge_base = [
    "The capital of France is Paris, a city famous for the Eiffel Tower and the Louvre museum.",
    "The Amazon rainforest is the world's largest tropical rainforest, known for its incredible biodiversity.",
    "Mount Everest is the highest mountain on Earth, located in the Himalayas.",
    "The Great Wall of China is a series of fortifications stretching over 13,000 miles.",
    "Photosynthesis is the process used by plants to convert light energy into chemical energy."
]
💡 Example Questions & Results
Example 1:

Question: What is the highest mountain?
Retrieved Context: “Mount Everest is the highest mountain on Earth, located in the Himalayas.”
Answer: ✅ Mount Everest

Example 2:

Question: Which city is home to the Louvre museum?
Retrieved Context: “The capital of France is Paris, a city famous for the Eiffel Tower and the Louvre museum.”
Answer: ✅ Paris

Example 3 (Extended Knowledge Base):

Question: Who developed ChatGPT?
Retrieved Context: “ChatGPT was developed by OpenAI to assist users with generating human-like text based on prompts.”
Answer: ✅ OpenAI

🧩 Tasks Implemented
✅ Task 1 & 2:

Built a retriever and generator pipeline.

Tested with 4 knowledge questions.

Achieved a perfect retrieval and generation score (8/8).

✅ Task 3:

Added a new fact about ChatGPT.

Re-encoded knowledge base and tested new question.

Achieved a perfect score (2/2).

🧪 Final Output Example
🎯 Final Score: 8 / 8
🏆 Perfect! Your RAG system works flawlessly!

🎯 Final Score: 2 / 2
🏆 Success! You extended the RAG system successfully!

🧰 How to Run

Clone this repository:

git clone https://github.com/yourusername/mini-rag-system.git
cd mini-rag-system


Install dependencies:

pip install -r requirements.txt


Run the notebook or Python script:

python mini_rag.py

👩‍💻 Author

Name: Sanaa Obied
Project: Mini RAG System
