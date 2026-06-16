# Airline Performance Dashboard

Interactive Python dashboard analyzing US airline performance metrics with real-time filtering and visualizations.

## Features

- **Interactive Filters**
  - Year selector
  - Month range slider (1-12)
  - Multi-airline selector
  - Delay threshold slider

- **Visualizations**
  - KPI cards: Total flights, avg departure/arrival delays, airline count
  - Distance groups pie chart
  - Delay comparison bar chart (by carrier)
  - Flight distance histogram
  - Top 10 busiest routes
  - Cancellation reasons breakdown
  - Monthly flight trends
  - US state choropleth map
  - Delay distribution violin plots

- **Real-time Updates**: All charts update instantly based on filter selection

## Tech Stack

- Python 3.x
- Dash - Web dashboard framework
- Dash Bootstrap Components - Responsive UI
- Plotly - Interactive charts
- Pandas - Data processing

## Installation

```bash
pip install -r requirements.txt
```

## Usage

```bash
python advanced_airline_dashboard.py
```

Opens at `http://127.0.0.1:8050`

## Data Source

IBM-hosted airline dataset with 2000 sampled flights including:
- Flight details (dates, distances)
- Delay information (departure/arrival)
- Carrier information
- Origin/destination locations
- Cancellation codes

## Project Structure

```
airline-performance-dashboard/
├── advanced_airline_dashboard.py   # Main dashboard
├── README.md
├── requirements.txt
└── .gitignore
```

## Key Skills Demonstrated

- Interactive dashboard development with Dash
- Real-time data filtering and callbacks
- Multiple chart types (pie, bar, histogram, choropleth, violin)
- Professional UI/UX design
- Bootstrap responsive layout

## License

MIT License
