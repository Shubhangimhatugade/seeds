# 🎃 Seed Quality Classification System
## Automated Pumpkin Seed Classification Using Machine Learning & Flask Web Application

The Seed Quality Classification System is a Machine Learning–based web application developed to classify pumpkin seeds into predefined quality categories using their physical and morphological characteristics. The system applies supervised learning algorithms trained on a structured dataset and provides instant predictions through a Flask web interface. Users can enter seed measurement values such as area, perimeter, axis lengths, solidity, roundness, and related geometric properties to determine the seed quality class automatically.

---

## 🚀 Features

- Machine Learning Based Seed Classification
- Flask Web Application Interface
- Real-Time Prediction Results
- Feature Scaling and Label Encoding Support
- Easy Form-Based Input System
- Pre-trained Model Integration (.pkl)

---

## 🧠 Workflow

Dataset Collection → Data Preprocessing → Feature Scaling → Model Training → Model Serialization → Flask Integration → Web-Based Prediction Output

---

## 📂 Project Structure

pumpkin-seed/

app.py — Flask Application  
model.pkl — Trained Machine Learning Model + Scaler + Encoder  
pumpkin.ipynb — Model Training Notebook  
Pumpkin_Seeds_Dataset.xlsx — Dataset Used  
readme.txt — Basic Instructions  

templates/  
index.html — User Input Page  
predict.html — Prediction Result Page  

static/  
css/style.css — Styling  
images/seed.jpg — Image Asset  

Screenshots/  
dash.png  
result.PNG  
value.PNG  

Project_Doc/  
pumpkin-seed.pdf — Documentation

---

## ⚙️ Technologies Used

Python • Flask • Scikit-Learn • NumPy • Pandas • HTML • CSS

---

## 📊 Input Features Used for Prediction

Area, Perimeter, Major Axis Length, Minor Axis Length, Eccentricity, Convex Area, Equivalent Diameter, Solidity, Extent, Roundness, Aspect Ratio, Compactness.

---

## 💻 Installation & Setup

1. Download or extract the project folder.

2. Install required libraries:

pip install flask scikit-learn numpy pandas

3. Run the application:

python app.py

4. Open browser:

http://127.0.0.1:5000

---

## 🔎 How It Works

User opens the web application → enters seed measurement values → Flask collects form data → saved scaler preprocesses input → trained machine learning model predicts seed category → label encoder converts prediction into readable class → result displayed on prediction page.

---

## 📷 Screenshots

Application screenshots are available inside the Screenshots folder.

---

## 📈 Dataset

Pumpkin_Seeds_Dataset.xlsx contains morphological pumpkin seed features used for supervised machine learning model training.

---

## 📄 Model Details

model.pkl includes:

- Trained Machine Learning Model
- Feature Scaler
- Label Encoder

---

## 👨‍💻 Author

Machine Learning + Flask Academic Project.

---

## 📜 License

Developed for educational and academic purposes.

---

## ⭐ Future Improvements

- Image-Based Seed Detection using Computer Vision
- Cloud Deployment
- REST API Integration
- Admin Dashboard
