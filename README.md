# Bangalore Home Price Prediction

This project is a full-stack application that predicts house prices in Bangalore using a trained ML model. It includes a Flask backend and a frontend served via Nginx on an AWS EC2 instance.

## Technologies Used

- Python, Flask
- HTML, CSS (Frontend)
- Nginx (Web Server)
- AWS EC2
- Pandas, NumPy, Scikit-Learn

## Features

- API endpoint to serve predictions
- Web interface to input data and get predictions
- Hosted on a public IP accessible across devices

## How to Run

```bash
# Create and activate virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Start the server
python server.py
