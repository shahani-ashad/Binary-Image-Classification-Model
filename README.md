Butterfly Binary Image Classification Model

This project implements a Deep Learning Convolutional Neural Network (CNN) designed to perform binary classification on butterfly images. 

The model takes an input image and classifies it into one of two specific categories (e.g., Monarch vs. Viceroy). The solution is built using TensorFlow/Keras and utilizes computer vision techniques for image preprocessing.

Key Features

* Robust Architecture:Utilizes a Sequential CNN architecture with approximately 9.8 Million trainable parameters, capable of learning complex feature maps from insect wing patterns.
* Data Pipeline: Integrated with Google Drive for seamless dataset management and loading.
* Image Processing: Uses OpenCV (`cv2`) for image resizing, normalization, and artifact removal.
* Binary Classification: Optimized output layer (Sigmoid activation) for precise two-class distinction.

Tech Stack

* Language: Python 
* Deep Learning: TensorFlow, Keras
* Computer Vision: OpenCV (cv2)
* Data Manipulation: Pandas, NumPy
* Environment: Google Colab (Jupyter Notebook)
