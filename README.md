# User Feedback Synthesizer

A production-ready AI application that ingests user feedback, classifies items, synthesizes themes and trends, and displays results in a real-time dashboard.

## Features

- 📤 **Multiple Input Methods**: Upload CSV, paste JSON, or enter raw text
- 🤖 **AI Classification**: Automatic sentiment and category detection
- 🔍 **Theme Synthesis**: Extract patterns and actionable insights
- 📊 **Trend Detection**: Track new, growing, stable, and declining themes
- 💾 **Memory Persistence**: Store and recall synthesis history
- 🎨 **Modern Dashboard**: Real-time WebSocket updates, minimalist design
- 📱 **Responsive UI**: Custom CSS, no component libraries

## Tech Stack

**Backend**
- Python 3.11+
- FastAPI
- WebSocket for real-time streaming
- Uvicorn server

**Frontend**
- React 18
- Vite
- Custom CSS (design system included)
- WebSocket client

## Setup

### Backend

1. Navigate to the backend directory:
```bash
cd backend
```

2. Create a Python virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Create a `.env` file from the example:
```bash
cp .env.example .env
```

5. Start the backend server:
```bash
uvicorn main:app --reload --port 8000
```

The backend will be available at `http://localhost:8000`

### Frontend

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The frontend will be available at `http://localhost:5173`

## API Endpoints

### REST API

- `POST /api/run` - Trigger a pipeline run with feedback data
- `GET /api/history` - Fetch all past synthesis sessions
- `GET /api/history/{run_id}` - Fetch a specific run
- `DELETE /api/history` - Clear all memory

### WebSocket

- `WS /ws/run` - Stream real-time pipeline events

## Project Structure

```
microsoft/
├── backend/
│   ├── main.py              # FastAPI app
│   ├── requirements.txt
│   ├── .env.example
│   └── src/
│       ├── ingestion/       # Data parsing
│       ├── routing/         # Model classification
│       ├── synthesis/       # Theme extraction
│       ├── memory/          # History storage
│       └── output/          # Response formatting
│
└── frontend/
    ├── package.json
    ├── vite.config.js
    ├── index.html
    └── src/
        ├── App.jsx
        ├── main.jsx
        ├── styles/
        │   ├── global.css
        │   └── components.css
        └── components/
            ├── Sidebar.jsx
            ├── UploadPanel.jsx
            ├── PipelineStatus.jsx
            ├── ThemeCard.jsx
            ├── ThemeGrid.jsx
            ├── TrendBadge.jsx
            ├── HistoryDrawer.jsx
            └── EmptyState.jsx
```

## Design System

The app uses a minimalistic, modern design system:

**Colors**
- Primary: `#2b2d42` (deep navy)
- Secondary: `#8d99ae` (cool slate)
- Background: `#f8f9fa`
- Trend indicators: Growing (#4a7c59), Stable (#8d99ae), Declining (#b5838d)

**Typography**
- Display: DM Serif Display
- Body: DM Sans
- Monospace: JetBrains Mono

**Spacing**: Multiples of 8px

## Usage

1. **Upload Feedback**: Use the upload panel to paste feedback or drag a CSV file
2. **Watch Processing**: See real-time pipeline status as the app processes your feedback
3. **View Themes**: Themes are displayed as cards with sentiment, trends, and suggested actions
4. **Track History**: View and reload previous synthesis runs from the sidebar
5. **Manage Data**: Clear history when needed to reset the memory

## Sample CSV Format

```csv
id,text,source,date,rating
1,"The app crashes every time I try to checkout on iOS 17",app_store,2025-05-01,1
2,"Love the new dashboard design, much cleaner",app_store,2025-05-01,5
3,"Why does it take 10 seconds to load my order history?",app_store,2025-05-02,2
```

## WebSocket Events

The backend streams these events during pipeline execution:

```json
{ "event": "ingested",    "count": 15 }
{ "event": "recalled",    "count": 2 }
{ "event": "classified",  "count": 15 }
{ "event": "synthesized", "theme_count": 6 }
{ "event": "stored" }
{ "event": "done",        "themes": [...] }
```

## Quality Checklist

✓ WebSocket connection opens and closes cleanly
✓ Pipeline steps animate in real time as events arrive
✓ ThemeCards render with correct TrendBadge colors
✓ History sidebar updates after each run
✓ Upload panel accepts both CSV drag-drop and pasted text
✓ Empty state shows before first run
✓ All CSS uses variables — no hardcoded hex values
✓ Google Fonts loaded in index.html
✓ No component library imports — custom CSS only
✓ .env.example present with all required keys

## Development

The application runs end-to-end with:

```bash
# Terminal 1: Backend
cd backend
uvicorn main:app --reload --port 8000

# Terminal 2: Frontend
cd frontend
npm run dev
```

Visit `http://localhost:5173` to see the app.

## License

Built as a production-ready AI application template.
