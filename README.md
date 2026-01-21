Lip Reading & Translation App 

A deep learning-based lip reading system that predicts spoken words and short phrases from video clips. It uses OpenCV for preprocessing, TensorFlow/Keras for model inference, and Streamlit for an interactive web interface. The app also supports offline and online translation to multiple Indian languages.

⭐ Features

Detects and processes mouth movements from uploaded videos

Predicts words/phrases using a trained CNN + LSTM model

Multi-language translation with custom translation support

Clean Streamlit UI with user login system

Model upload and result sharing options

📂 Project Structure

LipReading/
│── app.py — Streamlit app
│── preprocessing.py — Video preprocessing
│── config.py — Model labels and constants
│── translations.py — Offline/online translation
│── models/ — Trained models
│── users.json — Local login data
│── requirements.txt
│── README.md

🛠️ Tech Stack

Python · TensorFlow/Keras · OpenCV · Streamlit · NumPy

▶️ Usage
git clone <repo-url>
cd LipReading
pip install -r requirements.txt
streamlit run app.py

Upload a video → Predict → Translate → Download results.

👨‍💻 Author

Developed by Sreyas (Computer Science Student).
