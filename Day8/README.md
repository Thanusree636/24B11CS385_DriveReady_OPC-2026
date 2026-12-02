\# Day 8 – Multi-Agent Bakery Management System



\## Project Overview



This project implements a multi-agent AI system for \*\*Sweet Crumbs Home Bakery\*\* using LangGraph and Groq LLM.



Multiple specialized agents work together under the supervision of a Supervisor Agent to handle customer queries, process cake orders, generate marketing posts, and manage order approvals.



The system uses human-in-the-loop approval to ensure that orders are confirmed by the bakery owner before being saved.



\## Features



\- \*\*Supervisor Agent:\*\* Analyzes incoming requests and assigns tasks to the appropriate agent.

\- \*\*Sales Agent:\*\* Handles customer queries, checks menu prices, answers FAQs, and collects order details.

\- \*\*Marketing Agent:\*\* Generates short promotional Instagram posts based on owner requests.

\- \*\*Owner Approval:\*\* Requests the owner's approval before processing an order.

\- \*\*Operations Agent:\*\* Saves approved orders and generates invoices.

\- \*\*FAQ Search:\*\* Uses ChromaDB to retrieve bakery policies and frequently asked questions.

\- \*\*Logging:\*\* Records agent activities and workflow events in `team.log`.



\## Technology Stack



\- Python

\- LangChain

\- LangGraph

\- Groq LLM (`openai/gpt-oss-120b`)

\- ChromaDB

\- Pydantic

\- Python-dotenv

\- CSV



\## Menu



| Item | Price |

|---|---:|

| Plum Cake | ₹500 |

| Chocolate Cake | ₹650 |

| Cupcake | ₹80 |



\## Project Structure



```text

Day8/

│

├── app.py

├── team.py

├── agents.py

├── tools.py

├── requirements.txt

├── README.md

│

└── data/

&#x20;   ├── orders.csv

&#x20;   └── chroma/

```



\*The `orders.csv` and `chroma/` data are created when the application runs.\*



\## Agent Workflow



1\. The user enters a customer message or an owner request.

2\. The Supervisor Agent decides which agent should handle the request.

3\. The Sales Agent handles customer queries and extracts complete order details.

4\. The Marketing Agent creates promotional posts for owner requests.

5\. When a complete order is available, the workflow pauses for owner approval.

6\. If approved, the Operations Agent saves the order and generates an invoice.

7\. If rejected, the system sends a rejection response.

8\. Agents report back to the Supervisor, which decides whether the workflow is complete.



\## Setup and Installation



\### 1. Install dependencies



```bash

pip install -r requirements.txt

```



\### 2. Configure the API key



Create a `.env` file inside the Day8 folder:



```env

GROQ\_API\_KEY=your\_groq\_api\_key

```



Replace the placeholder with your actual Groq API key.



\*\*Important:\*\* Never upload the `.env` file or expose your API key on GitHub.



\### 3. Run the application



```bash

python app.py

```



Enter a customer message to interact with the system.



For owner requests, begin the message with:



```text

Owner: 

```



Type `quit` to exit the application.



\## Learning Outcomes



\- Understanding multi-agent AI architectures.

\- Building agent workflows using LangGraph.

\- Implementing supervisor-based task routing.

\- Integrating Groq LLM with LangChain.

\- Using structured output with Pydantic.

\- Implementing human-in-the-loop approval.

\- Using ChromaDB for FAQ retrieval.

\- Managing order records and application logs.



\## Conclusion



This project demonstrates how multiple specialized AI agents can collaborate to automate bakery operations. The Supervisor coordinates the agents, while human approval ensures that order processing remains under the owner's control.

