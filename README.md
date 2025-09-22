# Bangladesh Stock Market API

An unofficial REST API that provides real-time and historical data from the Dhaka Stock Exchange (DSE).

## Features

- Real-time stock data from Dhaka Stock Exchange
- Historical data with date range queries
- Top 30 performing stocks
- DSEX index data
- RESTful JSON API
- CORS enabled
- Health monitoring

## Installation

```bash
npm install
```

## Configuration

Create a `.env` file:

```env
PORT=3000
NODE_ENV=development
```

## Usage

```bash
# Development
npm run dev

# Production
npm start
```

## API Endpoints

### Health & Status
- `GET /health` - Check if API is running
- `GET /v1/dse/status` - Detailed API information
- `GET /v1/dse/hello` - Simple greeting
- `GET /api-info` - JSON API documentation

### Stock Data
- `GET /v1/dse/latest` - Current market data
- `GET /v1/dse/top30` - Best performing stocks
- `GET /v1/dse/dsexdata` - Complete DSEX index
- `GET /v1/dse/dsexdata?symbol=BEXIMCO` - Specific symbol data

### Historical Data
- `GET /v1/dse/historical?start=2024-01-01&end=2024-01-07` - Date range query
- `GET /v1/dse/historical?start=2024-01-01&end=2024-01-07&code=BEXIMCO` - Specific instrument

## Tech Stack

- Node.js
- Express.js
- Axios
- Cheerio (web scraping)
- CORS

## Data Source

Data is crawled from dsebd.org and served in JSON format.
