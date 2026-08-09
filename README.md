# NYC Airbnb Room Type Predictor 🏙️

![App Screenshot](screenshot.png)

Welcome to the **NYC Airbnb Room Type Predictor** project! This web application uses machine learning to predict the type of Airbnb listing (Entire home/apt, Private room, or Shared room) in New York City based on various listing characteristics.

## 🚀 Features

- **Interactive UI**: A modern, beautifully designed web interface with dynamic visual feedback (buildings lighting up based on predictions).
- **FastAPI Backend**: A lightning-fast API backend that serves our machine learning model predictions.
- **Machine Learning**: A pre-trained `scikit-learn` model pipeline (`Model_Pipeline.pkl`) that accurately classifies listings.

## 🧠 How It Works

The model takes in 10 specific features about a listing and returns the predicted room type along with the confidence probabilities for each class. 

**Input Features:**
1. **Location**: Latitude, Longitude, Borough (neighbourhood_group), and specific Neighbourhood.
2. **Pricing & Availability**: Price per night, Minimum nights required, and Availability out of 365 days.
3. **Host & Reviews**: Total number of reviews, Reviews per month, and Host's total listings count.

## 🛠️ Technology Stack

- **Frontend**: HTML5, Vanilla JavaScript, CSS3 (Custom animations & styling)
- **Backend API**: Python, [FastAPI](https://fastapi.tiangolo.com/), Uvicorn, Pydantic
- **Machine Learning**: pandas, scikit-learn, joblib

## 💻 Running the Project Locally

### 1. Install Dependencies
First, make sure you have Python installed. Then install the required Python packages from the `requirements.txt` file:

```bash
pip install -r requirements.txt
```

### 2. Start the Backend Server
Run the FastAPI backend using `uvicorn`:

```bash
uvicorn main:app --reload
```
The API will start running locally at `http://127.0.0.1:8000`. 
- You can access the interactive Swagger API documentation at `http://127.0.0.1:8000/docs`.

### 3. Open the Frontend
Simply open the `index.html` file in your preferred web browser. It will automatically connect to your local backend API to make predictions.

---

*Model trained on NYC Airbnb Open Data.*
