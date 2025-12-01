# RefinerySense - Digital Twin & Predictive Maintenance System

A production-ready MVP for a Digital Twin + Predictive Maintenance System for refinery equipment. This system uses simulated or real-time sensor data to build asset-level digital twins, run predictive maintenance models, and display results in a multi-page dashboard UI with an AI assistant.

## Features

- **Real-Time Sensor Data Streaming**: WebSocket-based live data streaming with 1-5 second updates
- **Digital Twin Modeling**: Expected behavior curves for each asset with deviation scoring
- **Predictive Maintenance**: ML-powered forecasting, anomaly detection, and RUL estimation
- **Health Score Engine**: Combined health index from multiple factors
- **Smart Alerts**: Threshold-based and ML-driven alerting system
- **AI Assistant**: Groq LLM-powered chat assistant for equipment insights
- **Modern Dashboard**: Multi-page Next.js frontend with real-time charts

## Tech Stack

### Backend
- Python 3.9+
- FastAPI
- SQLAlchemy (SQLite/PostgreSQL)
- WebSockets for real-time streaming
- ML Models: Forecasting, Anomaly Detection, RUL Estimation
- Groq LLM API for AI Assistant

### Frontend
- Next.js 14
- React 18
- TypeScript
- Tailwind CSS
- Recharts for visualizations
- WebSocket client for real-time updates

## Project Structure

```
RefinerySense/
├── backend/
│   ├── app/
│   │   ├── routers/          # API routes
│   │   ├── services/          # Business logic
│   │   │   ├── ml/           # ML models
│   │   │   ├── data_simulator.py
│   │   │   ├── data_pipeline.py
│   │   │   ├── digital_twin.py
│   │   │   ├── health_score.py
│   │   │   ├── alerts.py
│   │   │   └── ai_assistant.py
│   │   ├── models.py         # Database models
│   │   ├── schemas.py        # Pydantic schemas
│   │   ├── database.py       # DB setup
│   │   ├── config.py         # Configuration
│   │   └── main.py           # FastAPI app
│   ├── scripts/
│   │   └── init_demo_data.py # Demo data generator
│   ├── requirements.txt
│   └── run.py
├── frontend/
│   ├── app/                  # Next.js app directory
│   │   ├── page.tsx         # Landing page
│   │   ├── monitoring/      # Live monitoring page
│   │   ├── digital-twin/    # Digital twin page
│   │   ├── predictive/      # Predictive maintenance page
│   │   ├── alerts/          # Alerts page
│   │   └── assistant/       # AI assistant page
│   ├── components/          # React components
│   ├── lib/                 # Utilities
│   └── package.json
└── README.md
```

## Setup Instructions

### Prerequisites

- Python 3.9 or higher
- Node.js 18 or higher
- npm or yarn

### Backend Setup

1. **Navigate to backend directory:**
   ```bash
   cd backend
   ```

2. **Create virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables:**
   ```bash
   cp .env.example .env
   ```
   
   Edit `.env` and add your Groq API key (optional for basic functionality):
   ```
   GROQ_API_KEY=your_groq_api_key_here
   ```

5. **Initialize database and demo data:**
   ```bash
   python scripts/init_demo_data.py
   ```

6. **Run the backend server:**
   ```bash
   python run.py
   ```
   
   The API will be available at `http://localhost:8000`
   API documentation: `http://localhost:8000/docs`

### Frontend Setup

1. **Navigate to frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up environment variables (optional):**
   Create `.env.local`:
   ```
   NEXT_PUBLIC_API_URL=http://localhost:8000
   ```

4. **Run the development server:**
   ```bash
   npm run dev
   ```
   
   The frontend will be available at `http://localhost:3000`

## Usage

### Starting the Application

1. Start the backend server (from `backend/` directory):
   ```bash
   python run.py
   ```

2. Start the frontend server (from `frontend/` directory):
   ```bash
   npm run dev
   ```

3. Open your browser and navigate to `http://localhost:3000`

### Pages

- **Landing Page** (`/`): Welcome page with feature overview
- **Live Monitoring** (`/monitoring`): Real-time sensor data with charts
- **Digital Twin** (`/digital-twin`): Expected vs actual behavior comparison
- **Predictive Maintenance** (`/predictive`): RUL estimates and forecasts
- **Alerts & Logs** (`/alerts`): View and manage alerts
- **AI Assistant** (`/assistant`): Chat with AI about equipment health

### API Endpoints

- `GET /api/assets` - List all assets
- `GET /api/assets/{id}/metrics` - Get asset metrics
- `GET /api/sensors/readings` - Get sensor readings
- `POST /api/sensors/readings` - Create sensor reading
- `GET /api/health/scores` - Get health scores
- `GET /api/health/forecast/{asset_id}` - Get forecast
- `GET /api/alerts` - Get alerts
- `POST /api/alerts/{id}/resolve` - Resolve alert
- `POST /api/chat` - Chat with AI assistant
- `WS /ws/sensors/{asset_id}` - WebSocket for real-time data

## Demo Data

The initialization script creates:
- 6 demo assets (pumps, compressors, heat exchangers)
- 7 days of historical sensor data
- Health scores and predictions
- Sample alerts

## Configuration

### Backend Configuration

Edit `backend/app/config.py` or set environment variables:
- `DATABASE_URL`: Database connection string
- `GROQ_API_KEY`: Groq API key for AI assistant
- `SIMULATION_ENABLED`: Enable/disable data simulation
- `SIMULATION_INTERVAL_SECONDS`: Data generation interval

### Frontend Configuration

Edit `frontend/next.config.js` or set environment variables:
- `NEXT_PUBLIC_API_URL`: Backend API URL

## ML Models

### Forecasting
- Simple Moving Average
- Exponential Smoothing
- Prophet-style (trend + seasonality)

### Anomaly Detection
- Statistical methods (Z-score)
- Isolation Forest

### RUL Estimation
- Health-based degradation modeling
- Parameter-based trend analysis

## Digital Twin

The digital twin model:
- Creates expected behavior curves for each asset type
- Compares actual vs expected values
- Calculates deviation scores
- Supports "what-if" scenarios (load changes, temperature spikes)

## Health Score

Combines:
- Twin Deviation Score (30%)
- Anomaly Score (30%)
- RUL-based Health (25%)
- Failure Risk Score (15%)

Outputs: Health Index (0-100, higher = healthier)

## Alerts

Alert types:
- **Threshold-based**: Parameter exceeds warning/critical thresholds
- **Anomaly-based**: ML detects anomalous behavior
- **Health-based**: Health index drops below threshold
- **RUL-based**: Remaining Useful Life is critically low

## AI Assistant

The AI assistant uses Groq LLM API to answer questions about:
- Equipment health status
- Sensor readings
- Anomalies and alerts
- Maintenance predictions
- RUL estimates

## Development

### Adding New Asset Types

1. Update `data_simulator.py` with new asset profile
2. Update `digital_twin.py` with baseline expectations
3. Update `alerts.py` with thresholds

### Extending ML Models

Add new models in `app/services/ml/`:
- Implement forecasting methods in `forecasting.py`
- Add anomaly detection algorithms in `anomaly_detection.py`
- Enhance RUL estimation in `rul_estimation.py`

### Adding New Pages

1. Create new page in `frontend/app/`
2. Add route to `Navbar.tsx`
3. Create API endpoints in `backend/app/routers/`

## Production Deployment

### Backend
- Use PostgreSQL instead of SQLite
- Set up proper environment variables
- Use production WSGI server (e.g., Gunicorn)
- Enable CORS for specific origins
- Set up authentication/authorization

### Frontend
- Build for production: `npm run build`
- Deploy to Vercel, Netlify, or similar
- Configure API URL for production backend

## Troubleshooting

### Backend Issues
- Ensure Python 3.9+ is installed
- Check virtual environment is activated
- Verify database file permissions
- Check Groq API key if using AI assistant

### Frontend Issues
- Clear `.next` cache: `rm -rf .next`
- Reinstall dependencies: `rm -rf node_modules && npm install`
- Check API URL configuration
- Verify backend is running

### WebSocket Issues
- Check firewall settings
- Verify WebSocket URL matches backend
- Check browser console for connection errors

## License

This project is provided as-is for demonstration purposes.

## Support

For issues or questions, please check the code comments or create an issue in the repository.

