## Advanced RAG Techniques

A hands-on exploration of advanced Retrieval-Augmented Generation (RAG) techniques using LangChain and LangGraph.

This repository focuses on understanding RAG architectures, experimenting with different retrieval and generation strategies, and implementing intelligent workflows through practical notebooks.

Currently exploring Self-RAG and its retrieval, evaluation, and refinement mechanisms.

## 🚀 Current Focus: Self-RAG

Self-RAG (Self-Reflective Retrieval-Augmented Generation) is an advanced RAG approach that enables an LLM to decide when external retrieval is necessary and evaluate the quality and reliability of its generated responses.

The current implementation explores a workflow that combines conditional retrieval, document evaluation, answer generation, and iterative refinement.

## 📂 Repository Structure

Advanced-RAG-Techniques/
│
├── self_rag_1.ipynb
├── self_rag_2.ipynb
├── self_rag_3.ipynb
├── self_rag_4.ipynb
├── self_rag_5.ipynb
├── self_rag_6.ipynb
├── self_rag_7.ipynb
│
├── notes.txt
└── README.md


### 1. ChatPromptTemplate

- Creating structured chat prompts using `ChatPromptTemplate`.
- Using `ChatPromptTemplate.from_messages()` to define system and human messages.
- Using `.format_messages()` to format prompts into chat messages.
- Passing formatted messages to an LLM using `llm.invoke()`.

Example:

```python
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant."),
    ("human", "Explain {question}")
])

messages = prompt.format_messages(
    question="What is Machine Learning?"
)

response = llm.invoke(messages)
```

### 2. Retrieval Decision

- Understanding when retrieval is required.
- Using structured output to obtain a retrieval decision.
- Working with a decision model to determine whether documents should be retrieved.

### 3. LangGraph Implementation

Building a workflow using `StateGraph`.

Current graph structure:

```text
START
  |
  v
decide_retrieval
  |
  |--- Retrieval not required ---> generate_direct
  |                                  |
  |                                  v
  |                                 END
  |
  |--- Retrieval required ------> retrieve
                                     |
                                     v
                                    END
```

Implemented components:

- `StateGraph` for defining the workflow.
- `add_node()` for registering graph nodes.
- `add_edge()` for defining normal transitions.
- `add_conditional_edges()` for conditional routing.
- `START` and `END` for defining workflow boundaries.

### 4. Conditional Routing

The retrieval decision determines which node executes next.

```python
def route_decide(state):
    if state["need_retrieval"]:
        return "retrieve"
    else:
        return "generate_direct"
```

Conditional routing:

```python
g.add_conditional_edges(
    "decide_retrieval",
    route_decide,
    {
        "generate_direct": "generate_direct",
        "retrieve": "retrieve"
    }
)
```

### 5. Understanding LangGraph Output

- `app.invoke()` returns the final graph state.
- The final state is returned as a Python dictionary.
- Each state field can contain a different data type.
- Always inspect the type of a state field before accessing its contents.

```python
result = app.invoke(input_data)

print(type(result))          # dict
print(type(result["answer"])) 
```

If the answer contains a list of text content blocks, the text can be extracted using:

```python
print(result["answer"][0]["text"])
```

## 📂 Repository Structure

```text
Advanced-RAG-Techniques/
│
├── Self-RAG/
│   ├── self_rag_step1.ipynb
│   └── README.md
│
└── README.md
```


## 🔮 Upcoming Improvements

This repository will be expanded gradually with:

- [ ] Generation using retrieved documents
- [ ] Document relevance evaluation
- [ ] Self-RAG reflection and evaluation
- [ ] Retrieval and generation improvements
- [ ] Additional advanced RAG techniques
- [ ] Practical experiments and comparisons

## 🎯 Objective

The goal is to build a strong practical understanding of advanced RAG systems, learn how to design retrieval and evaluation workflows, and develop the ability to implement these architectures independently using LangChain and LangGraph.

This repository is a work in progress and will be updated as new concepts, experiments, and implementations are added.
