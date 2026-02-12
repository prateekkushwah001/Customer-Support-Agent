# Customer Support Agent

A simple but intelligent customer support agent built with LangGraph and Mistral AI that automatically categorizes queries, analyzes sentiment, and provides appropriate responses.

## Features

- **Query Categorization**: Automatically classifies customer queries into Technical, Billing, or General categories
- **Sentiment Analysis**: Analyzes customer sentiment (Positive, Neutral, or Negative)
- **Smart Routing**: Routes queries to specialized handlers based on category and sentiment
- **Escalation**: Automatically escalates queries with negative sentiment to human agents
- **Visual Workflow**: Interactive graph visualization of the support workflow

## Technologies Used

- **LangGraph**: For building the state-based workflow graph
- **LangChain**: For prompt templates and chain composition
- **Mistral AI**: Using Mistral-7B-Instruct-v0.2 model via HuggingFace
- **Python**: Core programming language

## Installation

1. Clone this repository
2. Install required packages:
```bash
pip install langgraph langchain-core langchain-huggingface python-dotenv ipython
```

3. Create a `.env` file and add your HuggingFace API token:
```
HUGGINGFACEHUB_API_TOKEN=your_token_here
```

## Usage

Open `main.ipynb` in Jupyter Notebook and run the cells sequentially. The notebook includes:

1. Environment setup and package installation
2. Model configuration (Mistral AI)
3. State definition and handler functions
4. Workflow graph creation
5. Test cases demonstrating different query types


## Example Queries

The notebook includes test cases for:
- Technical issues (application crashes, connectivity problems)
- Billing inquiries (charges, receipts)
- General questions (business hours, discounts)
- Negative sentiment handling (escalation to human agents)
