# HedgeGuard AI - Portfolio Risk Management Dashboard

A modern React frontend for AI-powered portfolio hedging and risk management.

## Features

- **Real-time Portfolio Dashboard**: View your holdings with interactive pie charts and detailed tables
- **AI Agents Flow**: Watch 4 specialized AI agents work in sequence:
  - Data Ingestion Agent
  - Risk Analysis Agent
  - Strategy Agent
  - Execution Agent
- **Agent Decision Chain**: See the detailed decision-making process of each AI agent
- **Risk Analysis**: Comprehensive risk metrics including VaR, Beta, and exposure analysis
- **Hedge Recommendations**: AI-generated strategy recommendations for portfolio protection
- **Execution Reports**: Real-time trade execution status and details
- **Before/After Comparison**: Visual charts showing portfolio improvements after hedging

## Tech Stack

- **React 18** with Vite
- **Tailwind CSS** for modern styling
- **Recharts** for interactive charts and graphs
- **Axios** for API communication
- **Modern Dashboard UI** with animations and responsive design

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd hedgeguard-ai
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

## API Integration

The application connects to a backend API at `http://localhost:8000/run-hedge`.

### API Endpoint

**POST** `/run-hedge`

**Request Body:**
```json
{
  "holdings": {
    "AAPL": 200,
    "TSLA": 100,
    "MSFT": 50
  }
}
```

**Response Format:**
```json
{
  "risk": {
    "VaR": -12000,
    "Beta": 1.45,
    "exposure": "Overexposed to TSLA"
  },
  "strategy": [
    "Short 100 TSLA shares",
    "Buy 10 SPY PUT options"
  ],
  "execution": {
    "status": "Executed",
    "details": [
      "Shorted 100 TSLA @ 249.0",
      "Bought 10 SPY PUTs"
    ]
  }
}
```

## Usage

1. **View Portfolio**: The dashboard displays a sample portfolio with current holdings
2. **Run Simulation**: Click "Run Hedge Simulation" to start the AI analysis
3. **Watch Agents**: Observe the 4 AI agents working in sequence with real-time status updates
4. **Review Decisions**: See detailed decision-making process in the Agent Decision Chain
5. **Analyze Results**: Review risk metrics, strategy recommendations, and execution reports
6. **Compare Performance**: View before/after charts showing portfolio improvements

## Demo Mode

If the backend API is not available, the application will automatically fall back to demo mode with mock data, allowing you to explore all features without a backend connection.

## Components

- `Navbar.jsx` - Dark header with HedgeGuard AI branding
- `Dashboard.jsx` - Portfolio table, pie chart, and simulation trigger
- `AgentsFlow.jsx` - 4 agent cards with sequential animation
- `Results.jsx` - Risk reports, strategies, and execution details with charts
- `AgentDecisionChain.jsx` - Detailed AI decision-making process
- `App.jsx` - Main application with state management and API integration

## Styling

The application uses Tailwind CSS for a modern, professional dashboard appearance with:
- Responsive grid layouts
- Smooth animations and transitions
- Professional color schemes
- Interactive hover effects
- Loading states and progress indicators

## Development

To modify the application:

1. Components are located in `src/components/`
2. Styling uses Tailwind CSS classes
3. Charts are built with Recharts library
4. State management uses React hooks
5. API calls use Axios with error handling

## Build for Production

```bash
npm run build
```

The built files will be in the `dist/` directory, ready for deployment.