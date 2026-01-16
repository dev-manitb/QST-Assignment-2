# QST Assignment 2: Neural Network State Reconstruction

## 1. Model Working (Track 2: Hardware-Centric)
We implemented a **Physics-Informed Neural Network (MLP)** to reconstruct quantum states from measurement data.

* **Architecture:** A 3-layer Multi-Layer Perceptron (Input 6 -> Hidden 64 -> Output 4).
* **Physical Constraints:** To ensure the output is a valid density matrix (Hermitian, Positive Semi-Definite, Trace=1), the network does not predict the density matrix $\rho$ directly. Instead, it predicts a lower-triangular matrix $L$ (Cholesky Factorization).
* **Reconstruction:** The final state is computed as:
  $$\rho = \frac{L L^\dagger}{\text{Tr}(L L^\dagger)}$$
* **Loss Function:** Mean Squared Error (MSE) between the predicted and true density matrices.
* **Optimization:** The model was trained using the Adam optimizer on a dataset of 10,000 random quantum states.

## 2. Replication Guide
To replicate these results using the provided source code:

1.  **Install Dependencies:**
    Ensure you have Python installed, then run:
    ```bash
    pip install numpy torch
    ```

2.  **Run the Source Code:**
    * Navigate to the `src/` folder.
    * Open the notebook `QST_Track2_Model.ipynb` in Jupyter Notebook or VS Code.
    * **Run All Cells:** The notebook contains the full pipeline in sequence:
        1.  **Data Generation:** Generates 10,000 synthetic quantum states and simulates measurement counts (saved to `dataset.npz`).
        2.  **Model Training:** Trains the Physics-Informed MLP for 50 epochs.
        3.  **Evaluation:** automatically runs inference on the test set and calculates the metrics.

3.  **Outputs:**
    * The trained model weights are saved to `outputs/model_weights.pth`.
    * The dataset is cached in `qst_data_ml/dataset.npz`.

## 3. Performance Metrics
The model was evaluated on a held-out test set of 2,000 samples.

* **Mean Fidelity:** 0.7960
* **Mean Trace Distance:** 0.0177
* **Inference Latency:** < 0.001 ms/sample (Negligible)

## 4. AI Usage Policy
See `AI_USAGE.md` for details on how AI tools were used to assist in code generation, debugging, and documentation for this assignment.