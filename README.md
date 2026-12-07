# AI Multi-Agent Travel Planner

Plan trips from a Streamlit dashboard or the command line. A LangGraph workflow fetches flight data from Aviationstack, searches for hotels with Tavily, and uses Groq to draft an itinerary. MySQL stores workflow checkpoints by thread ID.

## Setup

1. Create and activate a Python virtual environment. On Windows PowerShell, run:

   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

2. Install the dependencies:

   ```powershell
   python -m pip install streamlit langgraph langchain-core langchain-groq "langgraph-checkpoint-mysql[pymysql]" python-dotenv requests tavily-python
   ```

3. Start MySQL and create the database:

   ```sql
   CREATE DATABASE IF NOT EXISTS travel_planner;
   ```

4. Create a local `.env` file with your API keys and database URL:

   ```dotenv
   GROQ_API_KEY=your_groq_api_key
   TAVILY_API_KEY=your_tavily_api_key
   AVIATIONSTACK_API_KEY=your_aviationstack_api_key
   DATABASE_URL=mysql://USERNAME:PASSWORD@localhost:3306/travel_planner
   ```

   For a local Laragon MySQL server using `root` with an empty password, use `mysql://root:@localhost:3306/travel_planner`. The application creates its checkpoint tables on startup. Keep your `.env` file local.

## Run the app

Start the Streamlit dashboard:

```powershell
python -m streamlit run frontend.py
```

To use the command line, run `python main.py`. In Streamlit, reuse a User ID to continue the same checkpoint thread or enter a new one to start a separate thread.
