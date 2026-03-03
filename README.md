# stock-price-prediction
This project is an advanced Stock Price Prediction and Analysis Web Application built using Python and Streamlit.
📈 Advanced Stock Price Predictor

A simple and interactive Stock Price Prediction Web App built using Python, Streamlit, Machine Learning, and Yahoo Finance API.

This project predicts the next 30 days of stock prices using Linear Regression based on historical stock data.

🚀 Features

📊 Real-time stock data using Yahoo Finance

📈 Historical stock price visualization

🔮 30-Day Future Price Prediction

📉 Model Accuracy (R² Score)

🌍 Supports:

Apple (AAPL)

Microsoft (MSFT)

Tesla (TSLA)

TCS (India)

Reliance (India)

Infosys (India)

Custom Stock Symbols

🛠️ Technologies Used

Python

Streamlit

Pandas

NumPy

Scikit-learn

Matplotlib

yFinance API

📂 Project Structure
│── app.py                # Streamlit Web Application
│── stock_predictor.py     # Standalone ML Script
│── README.md
📌 How It Works

The app fetches historical stock data from Yahoo Finance.

It selects the Closing Price column.

A new column called Prediction is created by shifting data 30 days forward.

A Linear Regression Model is trained.

The model predicts the next 30 days of stock prices.

R² score is calculated to measure accuracy.

Results are displayed in charts and tables.

💻 Installation & Setup
1️⃣ Clone the Repository
git clone https://github.com/your-username/stock-price-predictor.git
cd stock-price-predictor
2️⃣ Create Virtual Environment (Recommended)
python -m venv venv
venv\Scripts\activate   # For Windows
3️⃣ Install Dependencies
pip install -r requirements.txt

If requirements.txt is not available, install manually:

pip install streamlit yfinance pandas numpy scikit-learn matplotlib
▶️ Run the Streamlit App
streamlit run app.py

The app will open in your browser at:

http://localhost:8501
🧠 Machine Learning Model

The project uses:

Linear Regression Algorithm

Train/Test Split (in standalone script)

R² Score for accuracy measurement

This is a basic regression model suitable for learning and demonstration purposes.

