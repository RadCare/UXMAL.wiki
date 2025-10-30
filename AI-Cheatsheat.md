### Core Architecture & Components

| Term | Definition | Simple Analogy |
| :--- | :--- | :--- |
| **Large Language Model (LLM)** | The core AI "engine." A neural network trained on vast text data to predict the next word. | A student who has read the entire internet. |
| **Parameters/Weights** | The numerical values in the LLM that store its knowledge and define its behavior. Billions of these create the model's "intelligence." | The synapses in a brain. |
| **Orchestrator** | **Your core application.** The software that manages the user interaction, applies the system prompt, manages memory, and calls the LLM. | The director of a play. |
| **Inference** | The process of using a trained LLM to generate text. | Asking the student a question and getting an answer. |
| **Inference Endpoint** | The API or service where you send your prompt to get a response from the LLM. | The microphone you use to talk to the student. |
| **System Prompt** | The primary set of instructions defining the AI's persona, rules, and goals. It is the "constitution" for the interaction. | The director's script and rulebook. |
| **Context Window** | The finite amount of text (in tokens) the LLM can consider at one time. This is its "working memory." | The director's short-term memory for the current scene. |

### Memory & Data

| Term | Definition | Simple Analogy |
| :--- | :--- | :--- |
| **Vector Database** | A database that stores data as numerical representations ("embeddings"), allowing for semantic search. Used for long-term memory. | A hyper-intelligent filing cabinet that finds files by their meaning, not just a filename. |
| **Embedding** | A numerical representation of text that captures its semantic meaning. Similar ideas have similar vectors. | A unique barcode for the *meaning* of a sentence. |
| **Retrieval-Augmented Generation (RAG)** | The technique of fetching relevant information from a database (like a vector DB) and injecting it into the context window before generating a response. | The director quickly looks up a past scene in the script to inform the next line. |

### Training & Improvement

| Term | Definition | Simple Analogy |
| :--- | :--- | :--- |
| **Fine-Tuning** | The process of further training a pre-existing LLM on a specialized dataset to adapt it to a specific task or style. | Taking a general medical student and giving them a specialized course to become a cardiologist. |
| **Supervised Fine-Tuning (SFT)** | Fine-tuning using a dataset of input-output pairs (e.g., your chat logs) to teach the model a desired behavior. | Reheasing lines with an actor using a specific script. |
| **Reinforcement Learning from Human Feedback (RLHF)** | A training method where human preferences are used to train a "reward model," which then guides the LLM to generate more desirable outputs. | A director giving an actor feedback after each take ("more emotion," "less sarcasm") until the performance is perfect. |
| **Dataset** | A curated collection of data used for training or fine-tuning an AI model. | The textbook for a course. |

### Model Types

| Term | Definition | Simple Analogy |
| :--- | :--- | :--- |
| **Dense Model** | A standard LLM where all parameters are used for every computation. | A single, giant brain that works on every problem. |
| **Mixture of Experts (MoE)** | An LLM architecture that uses a "router" to send inputs to specialized sub-networks ("experts"), making it more efficient. | A team of specialists (a cardiologist, a neurologist). A manager (router) directs your question to the right doctor. |

### Key Processes & Concepts

| Term | Definition | Simple Analogy |
| :--- | :--- | :--- |
| **Prompt Engineering** | The art of crafting instructions and context to reliably get the desired output from an LLM. | Learning how to phrase a question to get the best answer from an expert. |
| **Hallucination** | When an LLM generates plausible but incorrect or fabricated information. | The student confidently giving a wrong answer they invented. |
| **Token** | The basic unit of text for an LLM (can be a word, part of a word, or a punctuation mark). | A piece of a puzzle that the LLM assembles into text. |
| **Quantization** | A technique to reduce the memory footprint of a model by using lower-precision numbers, enabling it to run on less powerful hardware. | Compressing a high-quality image into a smaller JPEG file. It's still the same picture, but it takes up less space. |