# Assignment 27 – Chatbots with Conversation History using LangChain

## Overview
This project implements a stateful chatbot using LangChain and Ollama models with proper conversation history management. The chatbot is designed to remember previous interactions, respond contextually, and handle token overflow through trimming techniques. 

## Features
- Message-based prompting using LangChain  
- Use of MessagePlaceholder for dynamic history injection  
- Stateful conversation memory  
- Chat history trimming to avoid token overflow  
- Context-aware question answering  
- Support for local Ollama models (llama3.2:1b )

## Technologies Used
- Python  
- LangChain  
- Ollama  
- Jupyter Notebook

## Model Used
- Ollama – llama3.2:1b  
 

## Tasks Implemented

### Task 1 – Conceptual Understanding
Explanation of SystemMessage, HumanMessage, AIMessage and advantages of message-based prompting.

### Task 2 – MessagePlaceholder Usage
- Created ChatPromptTemplate  
- Implemented MessagesPlaceholder  
- Injected dynamic chat history

### Task 3 – Basic Message History
- Stored conversation in list  
- Appended Human and AI messages  
- Passed full history to the model

### Task 4 – Trimming Chat History
- Implemented message limit logic  
- Removed older messages when limit exceeded  
- Ensured chatbot still responds correctly

### Task 5 – Q&A Chatbot
- Built chatbot accepting user questions  
- Utilized history for context  
- Supported follow-up questions

### Task 6 – Stateful Chatbot Application
- Demonstrated multi-turn conversation  
- Maintained memory across interactions  
- Contextual responses based on history

### Task 7 – Observations & Insights
- Importance of chat history  
- Trade-offs of long memory  
- When to summarize vs trim  
- Difference between placeholders and memory



