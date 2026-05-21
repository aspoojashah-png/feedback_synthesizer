# Quick Start Guide - User Feedback Synthesizer

## Prerequisites

- Python 3.11+
- Node.js 16+
- npm or yarn

## 30-Second Setup

### Windows
```bash
cd c:\Users\aspoo\OneDrive\Desktop\microsoft
setup.bat
```

### macOS/Linux
```bash
cd ~/path/to/microsoft
chmod +x setup.sh
./setup.sh
```

## Manual Setup (if automated setup doesn't work)

### Backend Setup

```bash
# Navigate to backend
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Copy environment variables
cp .env.example .env
# Edit .env with your API keys if needed

# Start server
uvicorn main:app --reload --port 8000
```

The backend will run at `http://localhost:8000`

### Frontend Setup

```bash
# In a new terminal, navigate to frontend
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

The frontend will run at `http://localhost:5173`

## First Run

1. Go to `http://localhost:5173` in your browser
2. You'll see the upload panel with an empty state
3. Try one of these:
   - **Paste text**: Copy the sample feedback below and paste into "Paste Text" tab
   - **Upload CSV**: Use the included `sample_feedback.csv`
   - **Drag & drop**: Drag the CSV file onto the upload zone

### Sample Feedback (paste this to try it out)

```
The app crashes every time I try to checkout on iOS 17
Love the new dashboard design, much cleaner
Why does it take 10 seconds to load my order history?
Please add dark mode, I keep asking for this
Pricing went up 20% with no notice, seriously reconsidering
Onboarding is confusing, took me 30 min to figure out basic setup
Search actually works now! Big improvement
The export to CSV feature is broken since the last update
Would love Zapier integration
App is way faster than before, great job
```

## What to Expect

1. **Upload Panel**: Choose between CSV upload or paste text
2. **Real-time Processing**: Watch the pipeline status update in real-time
   - ✓ Loaded (ingestion complete)
   - ✓ Recalled (history retrieved)
   - ✓ Classified (sentiment/category detected)
   - ✓ Synthesized (themes extracted)
   - ✓ Stored (saved to memory)
3. **Theme Grid**: View extracted themes with:
   - Theme name and description
   - Evidence quote from feedback
   - Suggested action
   - Trend badge (NEW, GROWING, STABLE, DECLINING)
   - Item count
4. **History Sidebar**: Track all previous runs and reload them
5. **Real-time Updates**: All powered by WebSocket for instant feedback

## Troubleshooting

### Port Already in Use
If port 8000 is already in use:
```bash
# Backend: change port
uvicorn main:app --reload --port 8001
# Update frontend: change ws://localhost:8000 to ws://localhost:8001
```

If port 5173 is already in use:
```bash
# Frontend will automatically find an available port
npm run dev
# Check console output for the actual URL
```

### CORS Errors
The backend has CORS enabled for development. If you see CORS errors:
1. Make sure backend is running on port 8000
2. Make sure frontend is running on port 5173 (or the URL shown in console)
3. Refresh the page

### WebSocket Connection Failed
If WebSocket doesn't connect:
1. Check that backend is running
2. Check browser console for specific errors
3. Verify the URL is correct (should be `ws://localhost:8000/ws/run`)
4. Try refreshing the page

### Python Module Errors
If you see "ModuleNotFoundError":
1. Make sure virtual environment is activated
2. Run `pip install -r requirements.txt` again
3. Check Python version: `python --version` (should be 3.11+)

## Project Files

All files have been generated:

✓ Backend:
  - main.py (FastAPI server with all routes)
  - src/ingestion/loader.py (data parsing)
  - src/routing/router.py (classification)
  - src/synthesis/synthesizer.py (theme extraction)
  - src/memory/hindsight_client.py (history storage)
  - src/output/reporter.py (response formatting)
  - requirements.txt (dependencies)
  - .env.example (configuration template)

✓ Frontend:
  - src/App.jsx (main app component)
  - src/main.jsx (React entry point)
  - src/styles/global.css (design system)
  - src/styles/components.css (component styles)
  - src/components/ (all UI components)
  - package.json (dependencies)
  - vite.config.js (build configuration)
  - index.html (HTML template)

✓ Other:
  - README.md (full documentation)
  - sample_feedback.csv (example data)
  - .gitignore (git configuration)
  - setup.bat (Windows setup)
  - setup.sh (macOS/Linux setup)
  - QUICKSTART.md (this file)

## Next Steps

1. **Customize API Keys**: Update `.env` with your actual API keys for cascadeflow and hindsight-sdk
2. **Modify Design**: All CSS variables in `frontend/src/styles/global.css` can be customized
3. **Extend Pipeline**: Add custom logic to `src/routing/` and `src/synthesis/` modules
4. **Deploy**: Build frontend with `npm run build` and deploy backend with Docker

## API Reference

### REST Endpoints

```bash
# Run pipeline
POST /api/run
Content-Type: multipart/form-data
Body: { "feedback": [...], "content_type": "text|json|csv" }

# Get all history
GET /api/history

# Get specific run
GET /api/history/{run_id}

# Clear history
DELETE /api/history

# Health check
GET /
```

### WebSocket Events

```json
{ "event": "ingested",    "count": 15 }
{ "event": "recalled",    "count": 2 }
{ "event": "classified",  "count": 15 }
{ "event": "synthesized", "theme_count": 6 }
{ "event": "storing" }
{ "event": "done",        "themes": [...], "trend_summary": {...} }
{ "event": "error",       "message": "..." }
```

## Design System

The app includes a complete, minimalist design system:

**Colors**
- Primary: #2b2d42 (deep navy)
- Secondary: #8d99ae (slate)
- Background: #f8f9fa
- Growing: #4a7c59, Stable: #8d99ae, Declining: #b5838d

**Typography**
- Headlines: DM Serif Display
- Body: DM Sans
- Code: JetBrains Mono

**Spacing**: 8px grid
**Border Radius**: 4px inputs/buttons, 8px cards
**Transitions**: 0.15s ease-in-out

All values are CSS variables, easily customizable!

## Support

Check the main README.md for complete documentation, architecture notes, and advanced configuration.
