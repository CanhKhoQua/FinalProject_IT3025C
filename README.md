# Personal Finance Assistant

Final project for **IT3025C — Introduction to Agentic AI**. A notebook-based
personal finance assistant built with the OpenAI Agents SDK, Azure OpenAI, and
a Gradio chat interface.

## Agents

| Agent | Role |
|---|---|
| Orchestrator | Routes requests to the appropriate specialist agents. |
| Expense Analyst | Reads CSV/PDF files, validates transactions, and summarizes spending. |
| Budget Optimizer | Compares grocery prices, identifies possible recurring charges, and verifies proposed budget cuts. |
| Savings Planner | Saves goals and progress, calculates monthly contributions, and checks affordability. |

Conversation history, verified financial context, and savings goals are stored
in SQLite. Input guardrails reject unrelated requests; an output guardrail checks
for advice outside the assistant's scope, including specific investment recommendations.

## Setup

Use Python 3.12, `uv`, and a notebook editor such as VS Code with Jupyter support.
From the project directory:

```sh
uv venv --python 3.12
uv pip install --python .venv/bin/python -r requirements.txt
```

Create a `.env` file in the project root:

```dotenv
AZURE_OPENAI_ENDPOINT=https://YOUR_RESOURCE.openai.azure.com/
AZURE_OPENAI_API_KEY=YOUR_AZURE_API_KEY

# Optional: enable live Kroger price comparisons.
KROGER_CLIENT_ID=YOUR_KROGER_CLIENT_ID
KROGER_CLIENT_SECRET=YOUR_KROGER_CLIENT_SECRET
```

For cached grocery prices, omit both Kroger credentials. The assistant then uses
`data/kroger_price_cache.json`.

Open [the notebook](FinalProject_IT3025C_Notebook.ipynb), select the `.venv`
Python kernel, and set `DEPLOYMENT` to your Azure OpenAI deployment name. Run the
cells in order; the final cell launches Gradio and prints its local URL.
Restart the kernel after changing installed dependencies.

## Example Conversation

Introduce your files once:

```text
My monthly spending is in data/sample_transactions.csv.
That file contains all my October expenses.
I also have a grocery receipt in data/grocery_receipt_test.pdf
and subscription history in data/recurring_transactions_test.csv.
How much am I currently spending?
```

Then ask follow-up questions in the same conversation:

```text
How could I reduce my spending without changing my rent?
I'm interested in cheaper groceries near ZIP code 45221
and subscriptions I could consider cancelling.
```

```text
I'd like to save $1,000 for an emergency fund by the end of June 2027.
I take home $2,000 a month and haven't saved anything yet.
Can you save this goal and tell me how much to put aside each month?
```

## Project Files

- `FinalProject_IT3025C_Notebook.ipynb`: tools, agents, checks, and chat interface.
- `requirements.txt`: Python dependencies and compatibility constraints.
- `data/`: fictional sample transactions, receipts, and cached grocery prices.
- `user_expenses.db`: local SQLite storage, created when running the notebook.

Receipts and subscription-history samples support analysis; they should not be
added to the monthly baseline as extra expenses. Affordability calculations
require income and confirmed complete monthly expenses.
