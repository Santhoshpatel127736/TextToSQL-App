# Text-to-SQL App

An AI-powered Text-to-SQL application built using:

- Python
- Streamlit
- LangChain
- Ollama
- Llama 3
- SQLite

## Features

- Convert natural language to SQL
- Execute SQL queries automatically
- Display query results
- Local LLM using Ollama

## Example

Input:
Show me all grades for Aman

Generated SQL:
SELECT * FROM grades WHERE name='Aman';

Output:
(1, 'Aman', 'Math', 95, 'A')
