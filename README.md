# 💎 Diamond Price Prediction – End-to-End Machine Learning Project

## 📌 Overview

This project is a complete **End-to-End Machine Learning Pipeline** that predicts the price of a diamond based on its physical and categorical characteristics.

It demonstrates how a machine learning model can be trained, evaluated, and integrated into a real-world web application using Flask.

The system covers the full ML lifecycle:

- Data Ingestion  
- Data Transformation  
- Feature Engineering  
- Model Training  
- Model Evaluation  
- Model Selection  
- Model Serialization  
- Flask Web Application Integration  

This project follows an industry-level modular structure and is deployment-ready.

---

## 🚀 Problem Statement

The objective of this project is to develop a robust regression model that predicts the price of a diamond using the following features:

- Carat  
- Depth  
- Table  
- Dimensions (x, y, z)  
- Cut  
- Color  
- Clarity  

The model is designed to generalize well on unseen data and provide accurate predictions through a web-based interface.

---

## 🛠️ Tech Stack

- Python 3.10  
- Flask  
- Scikit-learn  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- HTML/CSS  

---

## 📂 Project Structure

```
DiamondPricePrediction/
│
├── artifacts/
│   ├── model.pkl
│   └── preprocessor.pkl
│
├── src/
│   ├── components/
│   │   ├── data_ingestion.py
│   │   ├── data_transformation.py
│   │   └── model_trainer.py
│   │
│   ├── pipelines/
│   │   ├── training_pipeline.py
│   │   └── prediction_pipeline.py
│   │
│   ├── utils.py
│   ├── exception.py
│   └── logger.py
│
├── templates/
│   ├── index.html
│   └── form.html
│
├── application.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/DiamondPricePrediction.git
cd DiamondPricePrediction
```

### 2️⃣ Create Virtual Environment

```bash
conda create -n venv python=3.10
conda activate venv
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Train the Model

```bash
python -m src.pipelines.training_pipeline
```

This will generate:

```
artifacts/model.pkl
artifacts/preprocessor.pkl
```

### 5️⃣ Run the Application

```bash
python application.py
```

Open your browser and go to:

```
http://127.0.0.1:5000/predict
```

---

## 📊 Model Training & Selection

The following regression models were evaluated:

- Linear Regression  
- Lasso Regression  
- Ridge Regression  
- ElasticNet  
- Decision Tree Regressor  

The best model is automatically selected based on **R² Score**.

---

## 🧪 Sample Input

| Feature | Example |
|----------|----------|
| Carat | 1.0 |
| Depth | 61.5 |
| Table | 55 |
| x | 6.5 |
| y | 6.4 |
| z | 4.0 |
| Cut | Ideal |
| Color | G |
| Clarity | VS2 |

---

## 🎯 Key Highlights

- Modular ML pipeline architecture  
- Custom exception handling  
- Logging mechanism  
- Automated model selection  
- Production-ready structure  
- Web-based prediction interface  

---

## 📈 Future Enhancements

- Deployment on Render / AWS  
- Docker containerization  
- CI/CD integration  
- REST API implementation  
- Performance monitoring dashboard  

---

## 👨‍💻 Author

**Sandeep Mishra**  
Aspiring Data Scientist  
Passionate about Machine Learning and Data-Driven Solutions  

