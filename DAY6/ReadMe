# Day 6 – Sweet Crumbs LangGraph Router

## Overview

This project is part of the **AI Agents Workshop – Day 6: Multi-Agent Systems**.

It demonstrates how to build a multi-agent customer support system for a fictional home bakery called **Sweet Crumbs** using LangGraph and LangChain.

The system receives customer messages, identifies their intent, and routes them to the appropriate specialized agent.

## Project Name

`Day6_SweetCrumbs_LangGraph_Router`

## Objectives

- Understand workflows and multi-agent systems.
- Learn how to build a router using LangGraph.
- Classify customer messages using an LLM.
- Create specialized FAQ and Order agents.
- Integrate tools with AI agents.
- Store and retrieve FAQ information using ChromaDB.
- Manage order information using Python.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| LangChain | Building AI agents and tools |
| LangGraph | Workflow orchestration and routing |
| Groq | LLM inference |
| ChromaDB | Vector database for FAQ retrieval |
| HuggingFace Embeddings | Convert FAQ text into embeddings |
| Pydantic | Structured output validation |
| Pandas | Display saved order information |
| Google Colab | Development environment |

## System Architecture

The project follows a router-based multi-agent architecture.

Customer Message → Intent Classifier → Conditional Router

Based on the identified intent, the message is sent to one of three paths:

1. **FAQ Agent:** Handles questions about prices, opening hours, delivery, ingredients, allergies and bakery policies.
2. **Order Agent:** Collects customer details and saves demo orders.
3. **Other Response:** Handles greetings and unrelated questions with a fixed response.

Each path ends after generating its response.

## Agents and Tools

### 1. FAQ Agent

Answers customer questions using the following tools:

- `search_faq()` – Retrieves relevant bakery information from ChromaDB.
- `get_price()` – Checks menu item prices.
- `is_open()` – Checks bakery opening hours.

### 2. Order Agent

Handles customer orders using:

- `get_price()` – Checks the selected item's price.
- `log_order()` – Saves customer order details.

The order requires:
- Customer name
- Menu item
- Quantity
- Required date
- Additional preferences (optional)

### 3. Intent Classifier

Uses structured output with Pydantic to classify messages into:

- `order`
- `faq`
- `other`

### 4. LangGraph Router

Uses a StateGraph with conditional edges to direct customer messages to the appropriate node.

## Sample Menu

| Item | Price |
|---|---:|
| Chocolate Cake | ₹650 |
| Plum Cake | ₹700 |
| Red Velvet Cake | ₹750 |
| Butterscotch Cake | ₹600 |
| Photo Cake | ₹1,200 |
| Vanilla Cupcake | ₹80 |
| Chocolate Cupcake | ₹80 |
| Brownie Box | ₹350 |

## Sample Test Cases

| Customer Message | Expected Route |
|---|---|
| Is the plum cake nut-free? | FAQ |
| Do you deliver to my area? | FAQ |
| Book 2 plum cakes for 24 Dec | Order |
| Who won the cricket match? | Other |

## Sample Output

**FAQ Query**

Customer: Is the plum cake nut-free?

Path: `classify → faq`

Reply: The plum cake contains cashews and almonds, so it is not nut-free.

**Delivery Query**

Customer: Do you deliver to my area, and is delivery free for a Rs 1,300 order?

Path: `classify → faq`

Reply: We deliver within 5 km. Delivery is free for orders above ₹1,000.

**Order Booking**

Customer: I am Ravi. I want 2 eggless plum cakes for 24 Dec.

Path: `classify → order`

Reply: Order saved (demo): 2 × Plum Cake for Ravi, needed by 24 Dec. This is a demo and no real order was placed.

**Unrelated Query**

Customer: Who won the cricket match?

Path: `classify → other`

Reply: I can help with cakes, orders and our policies. What would you like?

## Project Structure

```text
Day6_SweetCrumbs_LangGraph_Router/
│
├── Day6_SweetCrumbs_LangGraph_Router.ipynb
├── README.md
├── requirements.txt
│
├── data/
│   └── business_facts.txt
│
└── tests/
    └── test_cases.csv
```

## How to Run

1. Open the notebook in Google Colab.
2. Install the required dependencies.
3. Configure your Groq API key using Colab Secrets.
4. Run the notebook cells sequentially.
5. Initialize the FAQ vector database.
6. Create the tools and specialized agents.
7. Build and compile the LangGraph workflow.
8. Test the router with different customer messages.

## Important Notes

- Sweet Crumbs is a fictional bakery used for demonstration.
- Contact details and business information in this project are sample data.
- Orders are stored in an in-memory Python list.
- No actual customer orders or payments are processed.
- Orders are lost when the Python runtime resets.
- The project is an educational prototype, not a production-ready ordering system.

## Learning Outcomes

Through this project, I learned:

- How multi-agent systems work.
- How to create specialized AI agents.
- How to use LangGraph StateGraph.
- How conditional routing works.
- How to integrate tools with LLMs.
- How to use ChromaDB for semantic FAQ retrieval.
- How to use structured outputs for intent classification.
- How to build and test an AI-powered customer support workflow.

---

**Project:** Day 6 – Sweet Crumbs LangGraph Router  
**Workshop:** AI Agents Workshop – Level 3: Multi-Agent Systems  
**Built using:** Python, LangChain, LangGraph and Groq
