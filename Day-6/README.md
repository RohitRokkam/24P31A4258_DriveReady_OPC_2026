# Day 6 – Tools, Structured Output and Google Sheets

## Project: ByteFix Electronics Repair AI Agent

### Overview
Build an AI-powered customer support assistant for ByteFix Electronics Repair using LangChain, Groq, and Google Sheets.

## Objectives

1. Create custom tools using LangChain's `@tool` decorator.
2. Generate structured output using Pydantic.
3. Integrate Google Sheets to store repair bookings.
4. Experiment with tool naming and descriptions.
5. Track model calls and tool calls using `pretty_print()`.

## Technologies Used

- Python
- Google Colab
- LangChain
- LangChain Groq
- LangGraph
- ChromaDB
- Pydantic
- Google Sheets
- gspread

## Tasks Implemented

### 1. Custom Tools
- `get_repair_cost`
- `check_repair_slot`
- `search_bytefix_faq`
- `log_repair_booking`

### 2. Structured Output
- Created the `RepairBooking` Pydantic model.
- Extracted customer name, service, device, drop date, and issue description.
- Tested with five sample customer messages.

### 3. Google Sheets Integration
- Connected Google Sheets using `gspread`.
- Created or opened `ByteFix Repair Bookings`.
- Saved repair booking details in spreadsheet rows.

### 4. Tool Selection Experiment
- Created a temporary tool named `tool1`.
- Used the docstring `"does stuff"`.
- Tested the agent's tool selection.
- Restored the original tool.

### 5. Agent Tracing
- Used `pretty_print()` to inspect agent messages.
- Counted model calls.
- Counted tool calls.
- Counted tool results.

## Learning Outcomes

- Creating custom AI agent tools.
- Using Pydantic for structured output.
- Connecting Python applications to Google Sheets.
- Understanding tool selection.
- Tracking agent execution.

## Project Files

- `untitled9.py` – Python implementation.
- `bytefix_facts.txt` – Business information for the next RAG task.
- `README.md` – Project documentation.

## Important Notes

- The repair-cost tool returns only known diagnostic prices.
- The opening-hours tool checks shop timings, not live appointment availability.
- Booking records are validated before saving.
- API keys are accessed using Google Colab Secrets.

---

**Day 6 – AI Agent Learning Journey**
