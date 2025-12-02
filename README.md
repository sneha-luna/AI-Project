HibiCare – Hibiscus Leaf Disease Detection Using CNN (MobileNetV2)

HibiCare is a machine learning–based application designed to detect diseases in hibiscus leaves using deep learning (MobileNetV2).
The system classifies leaf images into four categories:

Chlorotic Ringspot Virus

Fungal Root Rot

Fungal Infected

Healthy

It also provides treatment and prevention recommendations based on the predicted disease.

📁 Project Structure
HIBICARE/
│
├── data/
│   ├── train/
│   │   ├── Chlorotic Ringspot Virus/
│   │   ├── Fungal Root Rot/
│   │   ├── Fungal_Infected/
│   │   └── Healthy/
│   └── test/
│       ├── Chlorotic Ringspot Virus/
│       ├── Fungal Root Rot/
│       ├── Fungal_Infected/
│       └── Healthy/
│
├── hibicare/
│   ├── app.py
│   ├── plant_disease_model.h5  (Saved CNN model)
│   ├── models/
│   ├── visualizations/
│       ├── accuracy_plot.png
│       ├── confusion_matrix.png
│       ├── loss_plot.png
│   ├── predict_disease.py
│   ├── requirements.txt
│   └── train_model.py

🧠 Model Overview

Architecture: MobileNetV2

Input Size: 224×224

Dataset: Custom hibiscus dataset (4 classes)

Training: train_model.py

Saved Model: models/plant_disease_model.h5

Evaluation Outputs: Accuracy, Loss curves, Confusion Matrix

⚙️ Installation & Setup
1️⃣ Clone the project
git clone <your-repository-link>
cd HIBICARE

2️⃣ Create & activate environment (recommended)
python -m venv venv
source venv/bin/activate      # Linux/Mac
venv\Scripts\activate         # Windows

3️⃣ Install dependencies
pip install -r requirements.txt

🚀 Running the Application
To test disease prediction:

Open app.py

Update this line with your image:

sample_image_path = "path/to/your/new_image.jpg"


Run the script:

py -m streamlit run app.py


You will see:

Predicted class

Confidence score

Treatment recommendations

🧪 Training Your Model

To retrain the MobileNetV2 model, run:

python train_model.py


This will:

Load data from data/train and data/test

Train the CNN model

Save it as:

models/plant_disease_model.h5


Generate: accuracy, loss, confusion matrix plots in /visualizations

🖼️ Model Visualizations

The project automatically generates:

accuracy_plot.png – Training vs. Validation Accuracy

loss_plot.png – Training vs. Validation Loss

confusion_matrix.png – Classification results

These help understand model performance.

🩺 Disease Classes & Recommendations

Your application provides recommendations for:

Class	Type	Recommendations
Chlorotic Ringspot Virus	Cultural	Sterilize tools, buy virus-free plants, remove infected plants.
Fungal Root Rot	Cultural/Physical	Dry roots, trim rot, re-pot in fresh soil.
Fungal_Infected	Chemical/Cultural	Prune infected parts, improve airflow, apply neem/copper fungicide.
Healthy	Prevention	Maintain proper watering, drainage, pruning, avoid wet foliage.
🧩 Main Prediction Script (app.py)

The script:

Loads the trained MobileNetV2 model

Preprocesses new leaf images

Predicts the disease

Returns treatment suggestions

It uses the class order preserved from training data using train_generator.class_indices.

🛠️ Tech Stack

TensorFlow / Keras

MobileNetV2 (Transfer Learning)

NumPy

PIL (Pillow)

Matplotlib (for visualization)

Python 3.10+