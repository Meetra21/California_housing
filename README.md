# An Algorithm for California Housing Price Estimation using Deep Learning  

This project develops a **deep learning regression model** to predict **California housing prices** using the **California Housing Dataset**.  

The dataset includes housing-related attributes such as median income, house age, number of rooms, and location. By leveraging deep learning, the project aims to capture complex relationships between these features and accurately estimate housing prices.  

---

## 🎯 Project Objective  

- Predict **median house values** in California districts.  
- Use a **deep neural network (DNN)** to model non-linear feature relationships.  
- Compare model performance with baseline regression approaches.  

---

## 📂 Dataset  

- **Name**: California Housing Dataset  
- **Source**: [Scikit-learn built-in dataset](https://scikit-learn.org/stable/datasets/real_world.html#california-housing-dataset)  
- **Samples**: 20,640 entries (1990 U.S. Census data)  
- **Features** (8 numeric features):  

| Feature              | Description |
|----------------------|-------------|
| MedInc               | Median income in block group |
| HouseAge             | Median house age in block group |
| AveRooms             | Average number of rooms per household |
| AveBedrms            | Average number of bedrooms per household |
| Population           | Block group population |
| AveOccup             | Average household size |
| Latitude             | Block group latitude |
| Longitude            | Block group longitude |
| **Target (MedHouseVal)** | Median house value (in $100,000s) |

---

## 🧭 Workflow  

### 1. Data Preprocessing  
- Load dataset from scikit-learn  
- Normalize/scale features  
- Train-test split (80%-20%)  

### 2. Deep Learning Model  
- Framework: TensorFlow / Keras  
- Architecture:  
  - Input layer (8 features)  
  - Multiple hidden dense layers (ReLU activation)  
  - Dropout for regularization  
  - Output layer: 1 neuron (linear activation for regression)  
- Optimizer: Adam  
- Loss function: Mean Squared Error (MSE)  

### 3. Training & Evaluation  
- Train model on training set  
- Validate on test set  
- Evaluate with:  
  - Mean Squared Error (MSE)  
  - Root Mean Squared Error (RMSE)  
  - R² score  

### 4. Prediction  
- Predict house value given feature input  
- Compare predicted vs actual housing values  

---

## 📂 Repository Structure  

- `data/` – California housing dataset (loaded via scikit-learn or CSV)  
- `notebooks/` – Jupyter notebooks for EDA, preprocessing, and model training  
- `models/` – Deep learning model scripts and saved weights  
- `results/` – Model performance metrics and plots  

---

## 🚀 How to Run  

1. Clone the repository:  
   ```bash
   git clone https://github.com/your-username/California_Housing_Price_Estimation.git
   cd California_Housing_Price_Estimation
