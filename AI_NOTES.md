# AI_NOTES.md

## Frontend

### How AI was used

AI tools were used during development mainly for:

* Syntax help
* Getting a basic understanding of Folder Structure and how we make code more reusable as much as we can.
* Debugging errors

---

### What was implemented manually

* Making decisions on how the frontend user flow will work, how many components are needed, how we can reuse code as much as possible, and writing the component code.

---

## Backend

### How AI was used

AI tools were used during development mainly for:

* Syntax help
* Getting a basic understanding of LLM models
* Improving some parts of the code
* Debugging a few large errors

---

### What was implemented manually

* Workflow creation logic
* Workflow execution logic
* Health check logic
* LLM integration logic (deciding where and how to call the LLM so the workflow runs step by step based on user-defined steps)

---

### LLM Provider Used

**Provider:** Groq
**Model:** llama-3.1-8b-instant (on-demand)

---

### Why this provider was chosen

For the LLM integration, I used Groq, which provides access to LLaMA models (in this project, LLaMA 3.1).

I chose it because it was simple to integrate and worked well for the workflow steps like summarizing text and extracting key points. Since the focus of this assignment is the workflow pipeline itself, I used a provider that would let me implement and test the features without extra setup.
