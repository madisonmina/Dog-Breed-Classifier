## Dog Breed Classification
By: Madison Mina, Helina Mulugeta, and Georgia Ridgeway

This project builds a machine learning model to classify dog breeds using image data. The goal is to explore the full ML workflow: loading and inspecting image datasets, preprocessing, model development, optimization, and evaluation.

#### Dataset

We load a dog-breed image dataset using kagglehub, which allows us to download large datasets without storing the entire dataset on the device. After loading, we preview example images to understand the distribution and diversity of the dataset.

#### Approach
1. Data Import & Visualization

  - Loaded the dataset through kagglehub

  - Displayed sample images to confirm data quality and labeling

2. Optimized CNN Model

  - The heart of the project is a Convolutional Neural Network (CNN) designed to classify images into dog breeds.
Key steps include:

  - Building a custom CNN architecture

  - Training and validating the model

- Experimenting with hyperparameters

- Evaluating performance and refining the model

#### Tools & Libraries

- Python

- TensorFlow / Keras

- NumPy, Pandas

- Matplotlib

- kagglehub

#### Results

We trained an optimized CNN capable of learning breed-specific visual patterns from the dataset. The notebook includes model accuracy, loss plots, and performance evaluations.



All code, outputs, and visualizations are included in the DogBreedClassification.ipynb notebook.
