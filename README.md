# vehicle-type-classification
A Machine Learning-based Vehicle Type Classification web application that predicts vehicle categories (Hatchback, Sedan, SUV, Truck, and Sports Car) using vehicle specifications. Built with Python, Scikit-learn, React, Vite, and Tailwind CSS using a Random Forest Classifier.
# 🚗 Vehicle Type Classification Using Machine Learning

## 📌 Project Overview

Vehicle Type Classification is a Machine Learning-based web application that predicts the category of a vehicle based on its specifications.

The project uses a **Random Forest Classifier** algorithm to classify vehicles into five different categories:

- Hatchback
- Sedan
- SUV
- Truck
- Sports Car

Users can enter vehicle details such as engine size, horsepower, weight, fuel efficiency, and vehicle age to predict the vehicle type.

The application provides predictions, confidence scores, class probabilities, dataset information, and model evaluation results through an interactive web interface.

## 🎯 Project Objectives

- To develop a Machine Learning model for vehicle classification.
- To understand and implement the Random Forest Classification algorithm.
- To predict vehicle categories based on vehicle specifications.
- To evaluate model performance using classification metrics.
- To develop an interactive and user-friendly web application.
- To integrate a trained Machine Learning model into a React application.

## 🛠️ Technologies Used

**Programming Languages**
- Python
- JavaScript

**Machine Learning Libraries**
- Scikit-learn
- Pandas
- NumPy

**Frontend Technologies**
- React.js
- Vite
- Tailwind CSS
- React Router DOM

**Development Tools**
- Visual Studio Code
- Git
- GitHub
- Node.js
- npm

## 📊 Dataset Information

The project uses a simulated dataset containing **500 vehicle records** divided equally into five vehicle categories.

Each category contains 100 vehicle records.

### Dataset Features

| Feature | Description |
|---|---|
| engine_size | Engine displacement in liters |
| horsepower | Engine power in horsepower |
| weight | Vehicle weight in kilograms |
| fuel_efficiency | Fuel economy in kilometers per liter |
| vehicle_age | Age of the vehicle in years |
| vehicle_type | Target variable representing vehicle category |

### Vehicle Categories

1. Hatchback
2. Sedan
3. SUV
4. Truck
5. Sports Car

**Note:** The dataset is synthetically generated using Python and NumPy with predefined feature distributions. It is not collected from real-world vehicle records.

## 🤖 Machine Learning Algorithm

The project uses the **Random Forest Classifier** algorithm.

Random Forest is a supervised Machine Learning algorithm that combines multiple decision trees to make predictions.

### Model Configuration

- Algorithm: Random Forest Classifier
- Number of Estimators: 200
- Maximum Depth: 10
- Random State: 42
- Training Data: 80%
- Testing Data: 20%

### Model Evaluation

The trained model achieved the following results on the held-out test dataset:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 98% |
| Precision (Macro) | 98% |
| Recall (Macro) | 98% |
| F1 Score (Macro) | 98% |

These results are based on the project's synthetic dataset and should not be interpreted as performance on real-world vehicle data.

## ✨ Project Features

- **Home Page:** Introduction to the vehicle classification system.
- **Dataset Page:** Displays dataset information, feature descriptions, vehicle distribution, and sample records.
- **Model Results:** Displays accuracy, precision, recall, F1 score, confusion matrix, and feature importance.
- **Vehicle Prediction:** Allows users to enter vehicle specifications and predict the vehicle category.
- **Prediction Confidence:** Displays the model's confidence and probability for each vehicle category.
- **Browser-Based Prediction:** Uses the exported trained Random Forest model directly in the browser without requiring a backend API.

## 📂 Project Structure

```text
vehicle-type-classification/
│
├── ml/
│   ├── make_dataset.py
│   ├── train.py
│   └── vehicle_data.csv
│
├── public/
│   └── vehicle_data.csv
│
├── src/
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Dataset.jsx
│   │   ├── Predict.jsx
│   │   └── Results.jsx
│   │
│   ├── App.jsx
│   ├── main.jsx
│   ├── index.css
│   ├── predict.js
│   └── model.json
│
├── index.html
├── package.json
├── package-lock.json
├── postcss.config.js
├── tailwind.config.js
├── vite.config.js
├── netlify.toml
└── README.md
```

## ⚙️ Installation and Setup

Follow these steps to run the project on your local computer.

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd vehicle-type-classification
```

### Step 3: Install Dependencies

Make sure Node.js and npm are installed.

```bash
npm install
```

### Step 4: Run the Application

```bash
npm run dev
```

Open the local URL displayed in your terminal, usually:

```text
http://localhost:5173
```

## 🔄 Model Training

To regenerate the dataset and train the Machine Learning model, install the required Python libraries:

```bash
pip install pandas numpy scikit-learn
```

Generate the dataset:

```bash
python ml/make_dataset.py
```

Train the Random Forest model:

```bash
python ml/train.py
```

The trained model and evaluation results will be exported to:

```text
src/model.json
```

## 📈 Model Evaluation Techniques

The project evaluates the classification model using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Feature Importance

These evaluation techniques help measure the model's classification performance and identify which vehicle specifications contribute most to its predictions.

## 🚀 Future Enhancements

- Use a larger real-world vehicle dataset.
- Improve model performance using hyperparameter tuning.
- Add more vehicle categories.
- Implement additional Machine Learning algorithms.
- Develop a backend API for model predictions.
- Deploy the application online.
- Add vehicle image-based classification using Deep Learning.

## 👩‍💻 Author

**Project:** Vehicle Type Classification Using Machine Learning

**Domain:** Machine Learning and Web Development

**Purpose:** Educational and practical implementation of a Machine Learning classification system.

## 📄 License

This project is available for educational and learning purposes.
