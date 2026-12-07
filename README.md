# AI Multi-Agent Travel Planner with LangGraph

Four agents work together in LangGraph to gather flight and hotel information, draft an itinerary, and assemble a trip plan. Use the planner from a Streamlit dashboard or the command line.

## Features

- ✈️ **Flight Search Agent** fetches flight data from Aviationstack.
- 🏨 **Hotel Search Agent** finds hotel information through Tavily.
- 🗓️ **Itinerary Planning Agent** drafts an itinerary from the trip request and search results.
- 🤖 **Final Response Agent** combines the results into one trip plan.
- 🧠 **MySQL conversation memory** saves LangGraph checkpoints by thread ID.
- 🌐 **Live API integrations** provide flight data and hotel search results.
- 💻 **Streamlit web interface** lets you submit requests and view the results.

## Tech Stack

- Python
- LangGraph
- LangChain Core
- Groq
- GPT-OSS 120B
- MySQL with PyMySQL
- Streamlit
- Tavily API
- Aviationstack API

## Step 1. Create a Python environment

Run these commands from the project folder in Windows PowerShell.

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

## Step 2. Install dependencies

```powershell
python -m pip install streamlit langgraph langchain-core langchain-groq python-dotenv requests tavily-python
python -m pip install "langgraph-checkpoint-mysql[pymysql]"
```

## Step 3. Install MySQL

Start MySQL from Laragon if it is already installed. For a standalone installation, select the 8.4 LTS release from the [MySQL Community Server download page](https://dev.mysql.com/downloads/mysql/).

Keep your MySQL username, password, and port handy for `DATABASE_URL`. The examples below use `localhost` and port `3306`.

## Step 4. Create the database

Connect to your MySQL server and run the following SQL.

```sql
CREATE DATABASE IF NOT EXISTS travel_planner;
```

The app creates the LangGraph checkpoint tables when it starts.

## Step 5. Configure `.env`

Create a local `.env` in the project folder. Use the providers in Step 6 to get your API keys, then replace the placeholders with your keys and MySQL connection details.

```dotenv
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
DATABASE_URL=mysql://USERNAME:PASSWORD@localhost:3306/travel_planner
```

If your local Laragon MySQL server uses `root` with an empty password, set `DATABASE_URL=mysql://root:@localhost:3306/travel_planner`. Keep `.env` local so your credentials stay out of Git.

The app uses `openai/gpt-oss-120b` by default. To use a different model available to your Groq project, set `GROQ_MODEL` in `.env`.

## Step 6. Get API keys

- **Groq** for itinerary generation. [Groq Console](https://console.groq.com/)
- **Tavily** for hotel searches. [Tavily](https://tavily.com/)
- **Aviationstack** for flight data. [Aviationstack](https://aviationstack.com/)

## Step 7. Run the application

### Command line

```powershell
python main.py
```

### Streamlit dashboard

```powershell
python -m streamlit run frontend.py
```

Reuse a User ID to continue the same checkpoint thread or enter a new one to start a separate thread.

### Example prompt

> Plan a seven-day trip from Karachi to Tokyo with flights, hotels, and sightseeing. Keep the total budget under PKR 200,000 and include estimated daily costs.

## Project workflow

1. The flight agent fetches flight data from Aviationstack.
2. The hotel agent searches for hotels with Tavily.
3. The itinerary agent drafts a travel plan with Groq.
4. The final response agent combines the flight, hotel, and itinerary results.
5. LangGraph saves workflow checkpoints in MySQL by thread ID.
