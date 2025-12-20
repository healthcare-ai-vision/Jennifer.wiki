## Week 2: Getting Started with Neural Networks
### Reading Material and Lectures
This week focuses on the transition from traditional image processing to deep learning, specifically how neural networks learn to interpret complex data like medical images.

* [But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk) – Introduces the structure of a neural network, including neurons, layers (input, hidden, output), weights, and biases.
* [Gradient descent, how neural networks learn](https://www.youtube.com/watch?v=IHZwWFHWa-w) – Explains the process of minimizing a cost function to improve network performance using the MNIST handwritten digit dataset as a primary example.
* [Backpropagation, intuitively](https://www.youtube.com/watch?v=Ilg3gGewQ5U) – A deep dive into the algorithm that calculates how weights and biases should be adjusted to reduce error.
* [Convolutional Neural Networks (CNNs)](https://www.youtube.com/watch?v=oGpzWAlP5p0) – Explains specialized architectures designed for grid-like data (images) that use convolution operations to learn spatial features like edges and textures.

### Key Concepts Learned
1. Foundations of Deep Learning: Geoffrey Hinton is widely regarded as the father of deep learning. His work on backpropagation and representation learning is the bedrock of modern AI systems used in vision and language.
2. The "Black Box" Nature: Deep learning models function like black boxes, autonomously extracting knowledge from unstructured data (like images and text) without needing manual human intervention for feature engineering.
3. Neural Network Structure: A basic network consists of an input layer (e.g., pixel values), hidden layers for processing, and an output layer for classification. In the MNIST example, 784 input neurons (28x28 pixels) map to 10 output neurons representing digits 0–9.
4. Learning via Optimization: "Learning" refers to the computer finding a valid setting for thousands of weights and biases to solve a problem. This is achieved through Gradient Descent, which nudges these parameters to minimize a "cost function" or measure of error.
5. CNNs in Healthcare: CNNs are highly effective for medical image analysis, such as identifying tumors or fractures in X-rays, MRIs, and CT scans. They improve diagnostic accuracy and enable early detection by reducing manual workload for clinicians.

## Assignment
### 1: Image Processing in Python
Load any two images (natural or medical) and implement the following steps in a Python notebook:
* Grayscale Conversion: Converting multi-channel color images to single-channel intensity.
* Histogram Visualization: Plotting the distribution of pixel intensities.
* Image Resizing: Adjusting dimensions for model compatibility.
* Edge Detection: Using algorithms (like Canny) to find boundaries.
* Noise Handling: Adding and removing noise [**executed as two independent operations in assignment documentation**]

### 2: Medical Imaging Dataset Exploration
Research and summarize two medical imaging datasets (e.g., from NIH or Kaggle) focusing on:
* Data Type: (e.g., X-ray, CT, MRI, Ultrasound).
* Scale: Number of images and available classes/labels.
* Analysis: Note any dataset imbalance or challenges like noise and annotation quality.

Find it [here!](https://github.com/healthcare-ai-vision/2176_WiDS-25_AI-in-Healthcare/tree/4031de01a0bbc434e00f8fd2c66d44378b1491ca/Week%202)