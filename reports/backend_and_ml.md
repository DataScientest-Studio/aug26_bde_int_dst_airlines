# Backend API and Machine Learning Model

## Machine Learning Model

### Purpose
The machine learning model predicts if a flight will go into a holding pattern, using weather and flight data. We get the prediction (true if a flight enters a holding pattern) and the probability (a number between 0 and 1 showing how likely the prediction is).

### Data & Problems
Data source: We used flight and weather data from our database

Missing target variable **is_holding**:
Since our data did not have a label for holding patterns, we created our own column **is_holding** using these rules:
- Distance to the airport
- Flights under 3000 meters (baro_altitude)
- Flights under 140 m/s (velocity)
- Vertical rate between -1.5 and 1.5 m/s (vertical_rate)

We transformed the text columns airport_icao and main into numbers using OneHotEncoder.

## Backend API

### Purpose
It gets the data from the database and sends it as JSON to the frontend.

### Structure (fapi folder)
- fast_api.py: Registers all application routers
- models folder: Contains the Python models, so the response structure is clean, consistent, and reusable.
- routers: Contains the API endpoints

### Problem with PyPika:
Normally, we build our SQL queries safely in Python using PyPika. However, in **get_flight_list** we had the problem that joining flights with the matching weather data by airport and timestamp caused random duplicate matches. Because this join was difficult to write with PyPika, we wrote that specific SQL query as a normal SQL string instead.
