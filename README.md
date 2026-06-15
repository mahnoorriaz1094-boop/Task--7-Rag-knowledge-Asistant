# Task--7-Rag-knowledge-Asistant
# RAG-Based Knowledge Assistant for Core Tech Innovations

## Project Overview

This project implements a simple Retrieval-Augmented Generation (RAG) style Knowledge Assistant for Core Tech Innovations. The assistant is designed to answer user questions by searching a small knowledge base and retrieving the most relevant information.

The system uses five predefined knowledge base documents related to the company and employs Natural Language Processing (NLP) techniques to identify the most relevant document for a given query.

The retrieved information is then presented as the final answer along with the source document used.

---

## Objectives

The main objectives of this project are:

* Create a knowledge base consisting of five company-related documents.
* Accept natural language questions from users.
* Search and retrieve relevant information from the knowledge base.
* Identify the most relevant document using similarity matching.
* Generate a response based on retrieved content.
* Display the source document used to answer the query.

---

## Knowledge Base Documents

The system contains the following documents:

### 1. Company Profile

Contains information about Core Tech Innovations, its mission, vision, and business focus.

### 2. Services

Provides details about the services offered by the company, including AI solutions, web development, mobile applications, cloud solutions, and automation.

### 3. Project Process

Describes the complete project development lifecycle followed by the company.

### 4. Pricing Sample

Contains sample pricing information for different services and solutions.

### 5. FAQs

Includes frequently asked questions and their answers.

---

## Technologies Used

* Python
* Google Colab
* Scikit-Learn
* TF-IDF Vectorization
* Cosine Similarity

---

## System Workflow

The RAG Assistant follows the workflow below:

1. Load all knowledge base documents.
2. Convert documents into TF-IDF vectors.
3. Accept a user question.
4. Convert the question into a vector representation.
5. Calculate similarity scores between the question and all documents.
6. Retrieve the most relevant document.
7. Generate a final response using retrieved information.
8. Display the source document used.

---

## Architecture

User Question

↓

TF-IDF Vectorization

↓

Similarity Search (Cosine Similarity)

↓

Document Retrieval

↓

Answer Generation

↓

Display Source Document

---

## Retrieval Method

The retrieval component uses:

### TF-IDF (Term Frequency – Inverse Document Frequency)

TF-IDF converts textual documents into numerical vectors by assigning importance scores to words.

### Cosine Similarity

Cosine Similarity measures the similarity between the user's question and each document in the knowledge base.

The document with the highest similarity score is selected as the most relevant source.

---

## Project Structure

Task7_RAG_Knowledge_Assistant/

│

├── Task7_RAG_Knowledge_Assistant.ipynb

│

├── knowledge_base/

│ ├── company_profile.txt

│ ├── services.txt

│ ├── project_process.txt

│ ├── pricing_sample.txt

│ └── faqs.txt

│

└── README.md

---

## Sample Queries

Example questions that can be asked:

* What services do you provide?
* Tell me about Core Tech Innovations.
* What is your project development process?
* How much does a mobile application cost?
* Do you provide support after deployment?

---

## Sample Output

User Question:
What services do you provide?

Answer:
Core Tech Innovations offers Artificial Intelligence Solutions, Web Development, Mobile App Development, Cloud Solutions, Data Analytics, and Business Automation services.

Source Document:
services.txt

---

## Conclusion

This project successfully demonstrates a basic Retrieval-Augmented Generation (RAG) workflow. By combining document retrieval with similarity-based search, the assistant can identify relevant information and provide meaningful responses to user queries.

The project showcases fundamental concepts used in modern AI-powered knowledge assistants and serves as an introductory implementation of RAG systems.
