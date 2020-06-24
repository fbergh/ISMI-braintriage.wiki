
The list below contains all the information you need to understand our file structure. For more information on how to run these files and/or reproduce our results, please see the [[How-to]] page of our wiki.

Deprecated scrips are denoted with _(deprecated)_; scripts that you can run from command line are denoted with __(runnable)__ (see [[How-to]]).

- __dataset__: All of the code for extracting slices from the data, dataset structures for slices and patients that we can feed to data loaders, and splitting the data for cross validation and training.
    + `create_slices.py` __(runnable)__ 
        + Runnable script that extracts all slices for all participants from the data and stores them in a separate folder, while also storing a CSV file that keeps track of which slice belongs to which patient and the label (normal/abnormal) belonging to that patient. This CSV is used as a reference by the slice and patient datasets, so that they know which files belong to which patient/label (see [[How-to]] for how this works). 
    + `cross_validation.py`
        + Script that contains functions related to cross-validation: `create_k_strat_folds` splits the sets of normal and abnormal patients into a specified (k) number of stratified folds, whereas `get_train_and_val` returns the folds that belong to the training set and the validation set, given a particular validation fold index.
    + `patient_dataframes.py` 
        + Script containing the `get_patient_train_val_dataframes` function, which randomly splits the data into a training and a validation set, making sure that there is no overlap between patients in the training and validation set (i.e. all slices of a patient are either part of train or part of validation). A list of which slices/patients are part of the validation set is stored in a CSV file for retrieval during failure analysis.
    + `patient_dataset.py` 
        + File containing a class for the dataset structure for patients, which is compatible with data loaders. The getter function for this dataset can return a single slice or a set of slices for a given patient; it also applies our preprocessing steps to the slices before returning them. This dataset structure is used to train our complete network (ResNet + LSTM).
    + `preprocessing.py` 
        + Script containing functions for preprocessing slices. `preprocess` preprocesses images by standardizing and center cropping them (leaving images of 426 by 426 pixels). The `get_dataset_mean_std` function was used to find the mean and standard deviation per acquisition over the entire training set; the outputs of this function are now hardcoded into the preprocessing process.
    + `slice_dataframes.py` 
        + Script containing the `get_slice_train_val_dataframes` which randomly shuffles the slices and splits them into a training and validation set using some specified training percentage. This function does not take patients into account; it could be that slices belonging to one patient end up in both the training and the validation set.
    + `slice_dataset.py` 
        + Script containing the class for the dataset structure for slices, which is compatible with data loaders. The getter function for this dataset structure applies our preprocessing steps to the slices. This dataset structure is used to train the ResNet component of our network, which simply predicts whether a slice came from a "normal" or an "abnormal" patient.
- __examples__: Some notebooks showing examples of pipelines for this project.
    + `full-pipeline.ipynb`  _(deprecated)_
        + A notebook containing an old version of our pipeline; it extracts slices from our dataset (now handled by `create_slices.py`, plots some slices (`slice_plotter.py`), splits both the the slice and the patient data into training and validation sets (`slice_dataframes.py`, `patient_dataframes.py`), defines an implementation of slice and patient datasets (`slice_dataset.py`, `patient_dataset.py`), combines the old feature vector model (`feature_vector_model.py`) with an LSTM (`lstm.py`) to create a combined network (`combined_net.py`), and trains the components of the network (contents of the __train__ folder).
    + `train_vgg.ipynb` 
        + The  baseline notebook that was provided in the project assignment; it trains and tests a VGG-based network to predict whether a patient is "normal" or "abnormal".
- __models__: Scripts containing specifications for the various components of our model.
    + `combined_net.py` 
        + The implementation of our complete network, which combines a ResNet (see `omnipotent_resnet.py`) and an LSTM (see `lstm.py`). The combined net takes a ResNet that has been trained to predict whether a slice came from a "normal" or an "abnormal" patient, removes the final layer in order to make the ResNet produce "feature vectors", and feeds these feature vectors to the LSTM. The `CombinedNet` class also contains a function that allows us to "freeze" the weights of the ResNet component, so that they will not be updated during training.
    + `feature_vector_model.py`  _(deprecated)_
        + An implementation of a simple feature vector model,  consisting of several linear layers. This network was used as a placeholder for the ResNet part of our network; it is not used anymore, since we now use the ResNet.
    + `lstm.py` 
        + Script containing the implementation of the LSTM component of our network; the user can specify the number of features that are fed into the LSTM as input, the number of hidden units the network contains, and whether the LSTM is bidirectional or not.
    + `omnipotent_resnet.py` 
        + Script containing code for our redefined ResNet architecture, which takes a ResNet as implemented in `torchvision.models`, removes the final layer, and replaces it with two fully connected layers in order for the model to be able to predict whether a slice came from a "normal" or an "abnormal" patient.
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