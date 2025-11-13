# myfile
from pathlib import Path

readme_content = """# 🩸 Blood Cancer Detection 

## 📘 Project Overview
This project aims to **detect blood cancer from microscopic blood cell images** using **Deep Learning (Convolutional Neural Networks - CNNs)**.  
By training a CNN model on a dataset containing images of **cancerous** and **healthy blood cells**, the model can automatically classify whether a given image indicates cancer or not.

The project demonstrates how AI can assist in **early diagnosis of leukemia or related blood cancers**, potentially supporting medical professionals in making faster and more accurate decisions.

---

## 🧠 Key Features
- Image-based classification of **Cancerous vs Normal** blood samples.  
- Built using **TensorFlow** and **Keras**.  
- Real-time prediction using **Gradio interface**.  
- Visualizations of model **accuracy** and **loss** over epochs.  
- Clean dataset structure with **train**, **test**, and **validation** folders.  

---

## ⚙️ Technologies Used
- **Python**
- **TensorFlow / Keras**
- **NumPy**
- **Matplotlib**
- **Gradio**
- **Google Colab / Jupyter Notebook**

---

## 📂 Dataset
The dataset contains microscopic images of blood samples divided into:
- `train/` → used for training the model  
- `test/` → used for evaluation  
- `val/` → used for validation  

Each folder has two subdirectories:
- `Cancer/`
- `Normal/`

📦 Dataset example (from Kaggle):  
👉 [Blood Cancer Cell Images Dataset (Leukemia Classification)](https://www.kaggle.com/datasets/mehradaria/leukemia-classification)

---

## 🧩 Model Architecture
The CNN model consists of:
- **Convolutional layers** for feature extraction  
- **MaxPooling layers** to reduce dimensionality  
- **Dense (Fully Connected) layers** for classification  
- **Sigmoid activation** for binary prediction (Cancer / Normal)

---

## 📊 Model Training
The model was trained for **30 epochs**, achieving:
- **Training Accuracy:** ~94%
- **Validation Accuracy:** ~93%
- **Low Loss**, indicating good learning

The following graphs visualize training progress:
- **Accuracy Curve:** shows improvement of accuracy per epoch  
- **Loss Curve:** shows reduction in training and validation loss  

---

## 🧪 Prediction
After training, the model can predict blood samples:
- 🩸 **Cancer Detected**
- ✅ **Healthy Blood Sample**

Example usage:
```python
img_path = '/content/cancer-blood/val/Normal/sample.jpeg'
img = image.load_img(img_path, target_size=(128,128))
x = image.img_to_array(img)
x = np.expand_dims(x, axis=0)
x = x / 255.0
prediction = model.predict(x)
