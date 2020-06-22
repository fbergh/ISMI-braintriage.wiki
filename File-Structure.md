The list below contains all the information you need to understand our file structure. For more information on how to run these files and/or reproduce our results, please see the [[How-to]] page of our wiki.

Deprecated scrips are denoted with _(deprecated)_; scripts that you can run from command line are denoted with __(runnable)__ (see [[How-to]]).

- __dataset__: All of the code for extracting slices from the data, dataset structures for slices and patients that we can feed to data loaders, and splitting the data for cross validation and training.
    + `create_slices.py` __(runnable)__ 
        + ???
    + `cross_validation.py`
        + ???
    + `patient_dataframes.py` 
        + ???
    + `patient_dataset.py` 
        + ???
    + `preprocessing.py` 
        + ???
    + `slice_dataframes.py` 
        + ???
    + `slice_dataset.py` 
        + ???
- __examples__: ???
    + `full-pipeline.ipynb`  _(deprecated)_
        + ???
    + `train_vgg.ipynb` 
        + ???
- __models__: Scripts containing specifications for the various components of our model.
    + `combined_net.py` 
        + ???
    + `feature_vector_model.py`  _(deprecated)_
        + ???
    + `lstm.py` 
        + ???
    + `omnipotent_resnet.py` 
        + ???
    + `resnet.py`  _(deprecated)_
        + Basic implementation of our redefined ResNet model for ResNet-34; this implementation was made redundant by `omnipotent_resnet.py`, which is much more flexible.
- __test__: Code for using a trained (ResNet + LSTM) model to create a valid submission file.
    + `submission.py` __(runnable)__ 
        + Script that takes several parameters (such as the location of a trained model's parameter file and various specifics of the model to test) which it uses to recreate a trained model; this model is then used to obtain probabilities and labels (i.e. "normal"/"abnormal") for every patient in the test set, which are finally written to a submission file.
- __train__: All of the code we used to train our model: a general training loop and specific calls to that loop for different stages in our model training.
    + `train.py` 
        + Script containing the `Trainer` class, that can be instantiated using several training parameters (e.g. model, criterion, optimizer, data loaders, number of epochs) and can then be used to train a model. It has some functions for training and validation and some helper functions, as well as the `train_and_validate` function we use to train (and validate) all of our models and save the best model.
    + `train-combinednet.py` __(runnable)__ 
        + Script that takes several parameters in order to create a `Trainer` instance that  is used to train the combined network (ResNet + LSTM) on a `PatientDataset`, updating parameters of both the ResNet and the LSTM (see [[How-to]]).
    + `train-lstm.py` __(runnable)__ 
	    + Script that takes several parameters in order to create a `Trainer` instance that  is used to train the LSTM part of our network on a `PatientDataset`, freezing the trained ResNet parameters and only updating parameters of the LSTM (see [[How-to]]).
    + `train-resnet.py`  __(runnable)__ 
        + Script that takes several parameters in order to create a `Trainer` instance that  is used to train the ResNet part of our network on a `SliceDataset`; it trains the ResNet so that it should return values close to 1 if slices belong to an "abnormal" patients, and values close to 0 if they belong to "normal" patients (see [[How-to]]).
- __visualization__: The code we used to create visualizations of the data, i.e., to display slices of brain scans.
    + `slice_plotter.py` 
        + Code for plotting slices of patients. The `plot_slices` function shows the T2-Flair acquisition of each slice in a range of slices for a given patient, whereas the `plot_slices_by_acquisition` function plots all three acquisition types (T1, T2, T2-Flair) for a range of slices of a given patient.
+ `differences.png` _(???)_
    + Image showing how every acquisition (T1, T2, T2-Flair) displays particular parts of brain scans (e.g. CSF, gray/white matter, inflamations).
+ `EDA.ipynb` 
    + Notebook with code for exploratory data analysis (EDA). Currently, it contains code that creates intensity histograms for the T2-Flair acquisition, some preliminary preprocessing, and tests for the `plot_slices` and `plot_sices_by_acquistion` functions from `slice_plotter.py`.
+ `utils.py` 
    + File containing basic utility functions used across the code. Currently, the only function it contains is `set_seed`, which makes our pipeline more deterministic by setting seeds for random processes.