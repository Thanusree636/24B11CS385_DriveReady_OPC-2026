\# Day 7 – Human-in-the-Loop AI Bakery Order Management



\## Project Overview



This project implements an AI-powered bakery order management system using \*\*LangGraph and Groq LLM\*\*.



The application accepts customer messages, extracts structured cake-order details, calculates the order amount and requests human approval from the bakery owner before confirming and saving the order.



It demonstrates how AI agents can work together with human decision-making in a business workflow.



\## Features



\- \*\*Natural Language Order Processing:\*\* Understands customer messages and extracts order information.

\- \*\*Structured Output:\*\* Uses Pydantic to structure customer order details.

\- \*\*Automatic Price Calculation:\*\* Calculates the total based on the selected cake and quantity.

\- \*\*Human-in-the-Loop Approval:\*\* Pauses the workflow and asks the owner to approve or reject an order.

\- \*\*Order Management:\*\* Saves approved orders into a CSV file.

\- \*\*Conditional Workflow:\*\* Routes orders based on the owner's approval decision.



\## Technology Stack



\- Python

\- LangChain

\- LangGraph

\- Groq LLM (`openai/gpt-oss-120b`)

\- Pydantic

\- python-dotenv

\- CSV



\## Bakery Menu



| Item | Price |

|---|---:|

| Plum Cake | ₹500 |

| Chocolate Cake | ₹650 |

| Cupcake | ₹80 |



\## Project Structure



```text

Day7/

├── app.py

├── graph.py

├── tools.py

├── requirements.txt

├── .gitignore

├── data/

└── tests/

```



\## Workflow



1\. The customer enters an order through the terminal.

2\. The Sales component extracts the order details using the Groq LLM.

3\. The application calculates the total price.

4\. LangGraph pauses execution using a human-in-the-loop interrupt.

5\. The bakery owner reviews the order and enters `yes` or `no`.

6\. Approved orders are stored in `data/orders.csv`.

7\. Rejected orders receive a decline response.



\## Installation and Setup



\### 1. Clone the repository



```bash

git clone https://github.com/Thanusree636/24B11CS385\_DriveReady\_OPC-2026.git

```



\### 2. Navigate to Day7



```bash

cd 24B11CS385\_DriveReady\_OPC-2026/Day7

```



\### 3. Create a virtual environment



```bash

python -m venv .venv

```



Activate it on Windows:



```bash

.venv\\Scripts\\activate

```



\### 4. Install dependencies



```bash

pip install -r requirements.txt

```



\### 5. Configure the API key



Create a `.env` file in the Day7 directory:



```env

GROQ\_API\_KEY=your\_groq\_api\_key

```



Do not upload your `.env` file to GitHub.



\### 6. Run the application



```bash

python app.py

```



Enter a customer order in the terminal. Type `quit` to exit.



\## Learning Outcomes



\- Understanding LangGraph state-based workflows.

\- Using LLMs for structured information extraction.

\- Implementing human-in-the-loop approval with interrupts.

\- Building conditional workflow transitions.

\- Saving application data using CSV files.

\- Integrating Groq models with Python applications.



\---



\*\*Project:\*\* AI Agents Workshop – Day 7  

\*\*Case Study:\*\* Sweet Crumbs Home Bakery

