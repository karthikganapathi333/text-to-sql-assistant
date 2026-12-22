# Text-to-SQL Assistant

A natural language to SQL application that converts English questions into SQL queries, executes them against a sample SQLite database, and displays the results through an interactive Streamlit interface.

## Features

- Natural language to SQL conversion using OpenAI.
- Automatic database schema extraction.
- Read-only SQL query validation and execution.
- Interactive Streamlit interface.
- Generated SQL query visualization.
- Free demo mode without an API key.
- Sample e-commerce database with related tables.

## Technology Stack

- Python
- Streamlit
- SQLite
- LangChain
- OpenAI
- Python-dotenv

## How It Works

1. The user enters a question in natural language.
2. The database schema is provided to the language model.
3. The model generates an SQL query.
4. The query is validated and executed against the database.
5. The generated SQL and query results are displayed.

## Screenshot

![Text-to-SQL Assistant](docs/screenshot.png)

## Installation

Clone the repository:

```bash
git clone https://github.com/karthikganapathi333/text-to-sql-assistant.git
cd text-to-sql-assistant
```

Create and activate a virtual environment using PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Build the sample database:

```bash
python -m src.build_db
```

Run the application:

```bash
streamlit run src/app.py
```

## API Configuration

The application supports demo mode without an API key.

To enable custom natural language questions, create a `.env` file using `.env.example` and configure:

```env
OPENAI_API_KEY=your_api_key
OPENAI_CHAT_MODEL=gpt-4o-mini
```

## Sample Questions

- How many customers are there?
- Which five products earned the most revenue?
- What is the total revenue by product category?
- How many orders are there for each status?
- Who are the top three customers by total spend?

## Project Structure

```text
text-to-sql-assistant/
├── data/
├── docs/
│   └── screenshot.png
├── examples/
│   └── examples.json
├── src/
│   ├── app.py
│   ├── build_db.py
│   ├── config.py
│   ├── db.py
│   └── nl2sql.py
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Acknowledgments

Adapted from the original [Text-to-SQL Assistant](https://github.com/YenuraK/text-to-sql-assistant) by Yenura Kulatunge.

This version is maintained by [Karthik Ganapathi](https://github.com/karthikganapathi333).

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.