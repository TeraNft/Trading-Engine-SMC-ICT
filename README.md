# Trading Engine v2 - Smart Money Concepts & ICT Analysis

## 🚀 Advanced Trading Analysis Platform

A real-time, production-grade trading analysis engine combining Smart Money Concepts (SMC), Institutional Order Flow (ICT), and Machine Learning for professional traders.

## ✨ Features

### Core Analysis
- **Smart Money Concepts (SMC)**
  - Order Blocks Detection
  - Fair Value Gaps (FVG) Analysis
  - Liquidity Sweeps Identification
  - Break of Structure (BOS) & Change of Character (CHoCH)
  - Premium/Discount Zones
  - Volume Profile Analysis

- **Institutional Order Flow (ICT)**
  - STH/STL, ITH/ITL, LTH/LTL Detection
  - Killzone Analysis (London, New York, Asian Sessions)
  - Daily Levels (PDH, PDL, Session Opens)
  - Unmitigated Level Tracking
  - HTF Reversals & Divergences

- **Advanced Technical Analysis**
  - Multi-Timeframe Confluence
  - Volume Spread Analysis (VSA)
  - Rolling Quartiles for Price/Volume
  - Dynamic Channel Calculation
  - VWAP & CVD Indicators
  - Session Deviation Analysis

### Real-Time Features
- WebSocket live price updates
- Instant signal generation
- Live position management
- Equity curve tracking
- Real-time market regime detection

### AI Integration
- Google Gemini AI analysis
- Deep market intelligence reports
- Trade setup validation
- Risk assessment automation

### Blockchain
- Ethereum Sepolia testnet integration
- Trade history recording on-chain
- Transaction transparency

## 🛠️ Tech Stack

### Frontend
- **React 18** with TypeScript
- **Vite** for ultra-fast HMR
- **TailwindCSS** for styling
- **Lightweight Charts** for professional charting
- **Framer Motion** for animations
- **Socket.IO Client** for real-time updates

### Backend
- **Express.js** with TypeScript
- **Socket.IO** for real-time communication
- **Firebase** for real-time database & auth
- **Ethers.js** for blockchain integration
- **Google Gemini API** for AI analysis

## 📋 Installation

### Prerequisites
```bash
Node.js >= 18.0.0
npm or yarn
```

### Setup

1. **Clone the repository**
```bash
git clone https://github.com/TeraNft/Trading-Engine-SMC-ICT.git
cd Trading-Engine-SMC-ICT
```

2. **Install dependencies**
```bash
npm install
```

3. **Configure environment**
```bash
cp .env.example .env
# Edit .env with your API keys
```

4. **Start development**
```bash
npm run dev
```

The application will be available at `http://localhost:5173`

## 🏗️ Project Structure

```
├── src/
│   ├── components/          # React components
│   ├── pages/              # Page components
│   ├── hooks/              # Custom hooks
│   ├── types/              # TypeScript types
│   ├── lib/                # Utilities & helpers
│   └── main.tsx            # Entry point
├── server/
│   ├── index.ts            # Express server
│   ├── routes/             # API routes
│   ├── middleware/         # Express middleware
│   ├── services/           # Business logic
│   ├── websocket/          # WebSocket handlers
│   ├── types/              # Server types
│   └── config/             # Configuration
├── public/                 # Static assets
└── package.json
```

## 🔌 API Endpoints

### Market Data
```
GET  /api/market/price/:pair       # Get current price
GET  /api/market/candles/:pair     # Get OHLCV data
GET  /api/market/tickers           # Get all tickers
```

### Analysis
```
POST /api/analysis/structures      # Analyze market structures
POST /api/analysis/signals         # Generate trading signals
GET  /api/analysis/bias/:pair      # Get market bias
```

### AI
```
POST /api/ai/chat                  # Chat with AI analyst
POST /api/ai/deep-analysis         # Deep market analysis
POST /api/ai/setup-validation      # Validate trade setup
```

### Trading
```
GET  /api/trading/signals          # Get active signals
POST /api/trading/signals          # Create new signal
GET  /api/trading/history          # Get trade history
GET  /api/trading/performance      # Get performance metrics
```

## 🔌 WebSocket Events

### Subscribe to Real-Time Updates
```javascript
// Price updates
socket.on('price:update', (data) => {
  // { pair, price, timestamp, bid, ask }
});

// Signal generation
socket.on('signal:generated', (signal) => {
  // { id, pair, direction, entryPrice, ... }
});

// Structure detection
socket.on('structure:detected', (structure) => {
  // { type, data, confidence }
});

// Regime change
socket.on('regime:changed', (regime) => {
  // { from, to, confidence }
});
```

## 📊 Usage Example

```typescript
import { MLTradingEngineV2 } from '@/lib/trading-engine-v2';

// Initialize engine
const engine = new MLTradingEngineV2({
  instrument: 'EURUSD',
  pipValue: 0.0001,
  defaultRR: 2.99
});

// Update with price data
engine.updatePriceData(priceData);

// Analyze market
const bias = engine.getCurrentBias();
const structures = engine.smcStructure;
const regime = engine.currentRegime;

// Generate signal
engine.generateBestSignal();

// Listen to events
engine.on('signal_generated', (signal) => {
  console.log('New Signal:', signal);
});
```

## 🐛 Bug Fixes in v2.0

- ✅ Fixed NaN in ATR calculation
- ✅ Fixed floating point precision in pip calculations
- ✅ Fixed race conditions in WebSocket handlers
- ✅ Fixed memory leaks in chart updates
- ✅ Fixed session detection timezone issues
- ✅ Fixed order block detection algorithm
- ✅ Fixed FVG fill percentage calculations
- ✅ Fixed ICT pivot detection accuracy
- ✅ Optimized performance with throttled updates
- ✅ Added comprehensive error handling

## 📈 Real-Time Dashboard Features

- **Live Charts** with Lightweight Charts
- **Multi-Timeframe** analysis (1m to D1)
- **AI Deep Analysis** panel with Gemini integration
- **Signal History** with performance metrics
- **Position Analysis** with confluence factors
- **Volume Profile** with POC/VAH/VAL
- **Blockchain Integration** for trade recording
- **Performance Dashboard** with equity curve

## 🔒 Security

- Environment variables for sensitive data
- CORS configuration
- Input validation on all endpoints
- Rate limiting on API routes
- Secure WebSocket connections

## 📝 License

MIT License - See LICENSE file for details

## 🤝 Contributing

Contributions welcome! Please follow the coding standards and create pull requests.

## 📧 Support

For issues and feature requests, please visit: https://github.com/TeraNft/Trading-Engine-SMC-ICT/issues
