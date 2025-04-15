# Overview
The [MaxwellianDeepFit] application is a Python-based tool designed to fit kappa electron energy distributions using a neural network approach. It employs a combination of Maxwellian components to approximate the target distribution, providing a robust and flexible method for analyzing energy distributions.

# Features
* Custom Neural Network Architecture: Implements a PyTorch-based model ([MaxwellianModel] for Maxwellian decomposition fitting.
* Custom Loss Function: Uses a weighted logarithmic mean ratio loss ([MeanRatioLoss] for efficient fitting accuracy.
* Diagnostic Plotting: Generates plots during training to visualize the fitting progress and Maxwellian components.
* Early Stopping: Stops training when the relative error between predictions and targets falls below an expected threshold.
* Hyperparameter Flexibility: Allows customization of learning rate, number of Maxwellian components, and training epochs.

# How to Run it
1. Set the Target Kappa Distribution
Define the target kappa distribution using the [func_kappa_e] function.
Generate input energy values ([x_fit_input] and corresponding target distribution values ([y_fit_input]).
2. Prepare Output Folder
Check if the folder ./epoch_animation exists. If not, create it to store diagnostic plots during training.
3. Initialize Neural Network
Define hyperparameters such as:
Learning rate ([lrate])
Number of Maxwellian components ([nparams])
Training epochs ([epochs])
Generate initial guesses for Maxwellian component parameters ([kbt_guess] and [ws_guess]).
Normalize and sort the initial guesses for better training stability.
4. Train the Neural Network
Instantiate the [MaxwellianDeepFit] class with the specified hyperparameters and initial guesses.
Append an additional value to the target distribution ([y_fit_input_ext] for training.
Train the model using the [train] method, which optimizes the Maxwellian components to fit the target distribution.
5. Extract and Save Results
Extract the trained Maxwellian component weights ([ci_arr]) and parameters ([ai_arr]).
Compute the predicted distribution ([y_fit_predict]) using the trained model.
Save the results, including hyperparameters, input data, trained parameters, and training metrics, to a pickle file (output_test.p).

# Usage
1. Clone the repository and navigate to the project directory.
2. Run the script:
   ```bash
   python specific_linearregression_model.py
3. View the diagnostic plots in the ./epoch_animation folder.

# Output
1. Diagnostic Plots: Saved in the ./epoch_animation folder, showing:
* Input vs. predicted distributions
* Relative differences
* Maxwellian component weights and parameters
2. Pickle File: output_test.p containing:
* Hyperparameters
* Input data
* Trained parameters
* Training metrics