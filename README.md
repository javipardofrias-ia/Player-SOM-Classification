

# Player-SOM-Classification — Player Classification with Self-Organizing Maps (SOM)

## 📘 Description

This project implements a Self-Organizing Map (SOM) from scratch in Python, using the NumPy library, for the unsupervised classification of a player characteristics dataset (`Jugadores_Característica.csv`). The main objective is to organize the player data into a two-dimensional map, where the proximity between neurons in the map represents the similarity between players.

The notebook follows a practical approach, guiding the user through the essential steps: preprocessing the dataset to handle mixed data, configuring the SOM network with customizable variables, implementing the training algorithm, and finally, classifying the data and calculating errors to evaluate the quality of the map.

## 🛠️ Requirements

Ensure you have Python and the following libraries installed:

```bash
pip install numpy pandas matplotlib
```

Libraries used:

  * `numpy` – For all matrix and vector operations.
  * `pandas` – For loading and manipulating the dataset.
  * `matplotlib.pyplot` – For visualizing the resulting map.
  * `re` – For text string preprocessing with regular expressions.

## 📊 Data Preprocessing

Dataset preprocessing is a key phase to ensure that the data is suitable for SOM training. The notebook performs the following actions:

1.  **Handling Mixed Data**: The CSV file contains columns with numerical values and text strings representing mathematical operations (e.g., `25k`, `1m`). A function is implemented that uses regular expressions to evaluate these expressions and convert them to integers, ensuring data consistency.
2.  **Column Removal**: The `ID` column is deemed unnecessary for training and is removed from the DataFrame.
3.  **Normalization**: The data is normalized by dividing each value by the maximum value of its respective column. This normalization is optional and is controlled by the `normalizar_datos` variable. Normalization is crucial for the SOM to function correctly, as the training algorithm relies on the Euclidean distance between input vectors and neuron weights.

## 🧠 SOM Model Structure

The Self-Organizing Map is defined by the following hyperparameters and functions:

  * **Kohonen Map**: A two-dimensional map of `40x40` neurons is configured.
  * **Weights**: The weight matrix is initialized with random values between `0` and `1` and has the dimensions of the map (`40x40`) and the number of features of the input data.
  * **Decay**: The `learning_rate` (`0.05`) and the neighborhood size (`vecindario_initial = 20`) decay over the 5000 iterations (`periodo`) of training. This decay is fundamental for the map to self-organize, transitioning from a state of high plasticity to a more stable and refined one. Custom functions are used to calculate the decay of both the `learning_rate` and the `neighborhood`.

## 🧬 Training and Classification

SOM training is an iterative process of unsupervised learning:

1.  **Pattern Selection**: In each iteration, a random data pattern is selected from the dataset.
2.  **Best Matching Unit (BMU)**: The neuron on the map whose weights are closest to the input pattern is calculated using Euclidean distance.
3.  **Weight Update**: The weights of the winning neuron and its neighboring neurons are updated. The magnitude of this update is inversely proportional to their distance from the BMU and the decay of the `learning_rate` and neighborhood, which allows the map to organize coherently.

Once trained, the map is used to classify the input data, assigning each pattern to its corresponding winning neuron. The model's performance is evaluated through two metrics:

  * **Quantization Error**: Measures the average distance between each input pattern and the winning neuron that represents it, indicating the fidelity of the map to the original data.
  * **Topological Error**: Measures how many times adjacent data patterns in the input dataset are not assigned to adjacent neurons on the map, indicating the preservation of the data's topological structure.

## 🚀 How to Run

1.  Ensure the `Jugadores_Característica.csv` file is in the same directory.
2.  Open the notebook:
    ```bash
    jupyter notebook NO_MODIFICAR_EJERCICIO2 (1).ipynb
    ```
3.  Run the cells sequentially to:
      * Import the necessary libraries.
      * Load and preprocess the dataset.
      * Configure and train the SOM.
      * Visualize the results and calculate the errors.
