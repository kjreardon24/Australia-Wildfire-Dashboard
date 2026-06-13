# Australia Wildfire Dashboard

An interactive web dashboard built with Python Dash for analyzing 
historical wildfire data across Australian regions.

## Features
- Filter by Australian region (NSW, QL, SA, TA, VI, WA)
- Filter by year
- Monthly average estimated fire area (pie chart)
- Monthly average pixel count for vegetation fires (bar chart)
- Charts update dynamically based on user selection

## Technologies Used
- Python
- Dash
- Plotly Express
- Pandas

## Dataset
Historical Australian wildfire data including estimated fire area,
vegetation fire pixel counts, and regional classifications from 
IBM Developer Skills Network.

## How to Run
1. Install dependencies: pip install dash plotly pandas
2. Run: python wildfire_dashboard.py
3. Open browser at: http://127.0.0.1:8050/

## Dashboard Preview
- Select a region using the radio buttons
- Select a year from the dropdown
- Charts automatically update to show wildfire trends for that region and year
