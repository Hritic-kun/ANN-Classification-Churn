# 📌 Customer Churn Prediction — ANN Classification  
![Python](https://img.shields.io/badge/Python-3.10-blue)  ![TensorFlow](https://img.shields.io/badge/TensorFlow-ANN-orange)  ![Streamlit](https://img.shields.io/badge/Streamlit-WebApp-red)  


This project predicts **customer churn** using a **Deep Learning (ANN)** model and provides an interactive **Streamlit web app** for real-time predictions.

---

# 🚀 Features  
✔ ANN Model (TensorFlow/Keras)  
✔ Preprocessing using encoders & scaler  
✔ Real-time prediction using Streamlit  
✔ Clean UI with probability-based output  
✔ Includes model, encoders, notebooks & dataset  

---

# 🧠 Project Architecture  
                   ┌─────────────────────────┐
                   │   Churn_Modelling.csv   │
                   └──────────┬──────────────┘
                              │
                              ▼
                   ┌──────────────────────────┐
                   │ Data Preprocessing       │
                   │ • Label Encode Gender    │
                   │ • One-Hot Encode Geo     │
                   │ • Standard Scaling       │
                   └──────────┬───────────────┘
                              │
                              ▼
                ┌────────────────────────────┐
                │      ANN Model (Keras)     │
                │  • Hidden Layers           │
                │  • Sigmoid Output          │
                └──────────┬─────────────────┘
                           │
                           ▼
             ┌────────────────────────────────────┐
             │        Saved Files (.pkl, .h5)     │
             └──────────┬─────────────────────────┘
                        │
                        ▼
          ┌────────────────────────────────────────┐
          │          Streamlit Web App (app.py)    │
          │  User Inputs → Encoding → Scaling → ANN│
          │        → Churn Probability Output      │
          └────────────────────────────────────────┘

---

# 🧪 Streamlit App Overview  
link to visit the site: https://ann-classification-churn-dut4xkk9mym3vjdmlwhhqn.streamlit.app/

Streamlit app:

- Loads the **trained ANN model (`model.h5`)**  
- Loads the encoders & scaler (`.pkl` files)  
- Takes user inputs (gender, age, geography, etc.)  
- Encodes them exactly as done during training  
- Predicts churn probability  
- Displays:  
  - ✔ **Likely to churn**  
  - ❌ **Unlikely to churn**  

The ANN model + preprocessors ensure accurate prediction flow.

---

# 🛠 Tools & Technologies  
| Category | Technology |
|---------|------------|
| Programming | Python |
| Deep Learning | TensorFlow, Keras |
| Encoding | LabelEncoder, OneHotEncoder |
| Scaling | StandardScaler |
| Web App | Streamlit |
| Model Storage | H5, Pickle |

---

# 📊 Model Summary  

- Type: **Binary Classification ANN**  
- Output: **Churn Probability (0–1)**  
- Threshold: **0.5**  
- Architecture:  
  - Dense → Dense → Dense → Sigmoid  
- Optimizer: **Adam**  
- Loss Function: **Binary Crossentropy**

---

# 📜 License  
This project is licensed under the terms provided in the **LICENSE** file.

---

# ⭐ Final Notes  

This project demonstrates a complete **end-to-end ANN classification pipeline**:  
Data → Preprocessing → Model Training → Saving Encoders → Deployment via Streamlit
