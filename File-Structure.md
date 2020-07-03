The list below contains all the information you need to understand all of the file structure in our project's `code` folder. For more information on how to run these files and/or reproduce our results, please see the [[How-to]] page of our wiki. Aside from the `code` folder, our project also has an `images` folder, which is described in the [[Images]] page of this Wiki.

Some remarks on notation:
+ Deprecated scrips are denoted with _(deprecated)_; these files are no longer used in the final version of our model but were left in for completeness.
+ Scripts that you can run from command line are denoted with __(runnable)__; the [[How-to]] page of this Wiki explains how to run them, and in what order.
+ Notebooks can be recognized by the file extension `.ipynb`; the notebooks themselves contain further information regarding what they do.


### File structure of the `code` folder

- __analysis__: Notebooks we used for analysis; both for exploratory data analysis (EDA) and analysis of the performance of the trained models on the validation set ("Failure Analysis").
	+ `EDA_Histograms_Notebook_Creator.ipynb`
		+ A notebook which can be used to create other notebooks filled with scripts that are responsible for creating histograms. You have to specify the location of the data, the slices you would like to use, whether you would like to use normal and/or abnormal patient data and the name of the new notebook. When these parameters are specified you can run the cells and a new notebook will be created in the folder. If you open and run this newly created notebook you can inspect the histograms. The goal was to create an easy way to create and inspect histograms for each group member.
	+ `EDA_histograms_overlapping_patients.ipynb`
		+ A notebook used to inspect the differences in average pixel intesities of slices of normal and abnormal brains. The notebook with output can be found on [this Google Drive](https://drive.google.com/drive/folders/1spe5uzaxuAWm_Les6Fyl_Y5BEq9CoS6D?usp=sharing). The "unrun" cells can be found in this repository.
	+ `EDA_nonoverlapping_histograms_abnormal_patients.ipynb`
		+ A notebook used to create histograms based on the average pixel intensities of slices or abnormal brains.
	+ `EDA_nonoverlapping_histograms_normal_patients.ipynb`
		+ A notebook used to create histograms based on the average pixel intensities of slices or normal brains.
	+ `EDA_RandomPlotter.ipynb`
		+ A notebook used for visual inspection of the slices. In this notebook brains and slices of patients are randomly plotted and compared. Afterwards the most interesting patients are investigated more thoroughly by plitting all slices for each patient. The notebook with output can be found on [this Google Drive](https://drive.google.com/drive/folders/1spe5uzaxuAWm_Les6Fyl_Y5BEq9CoS6D?usp=sharing). The "unrun" cells can be found in this repository.
	+ `Failure_Analysis_CombinedNet.ipynb`
		+ A notebook used to perform failure analysis on the full combined network finetuning the combined network. The analysis consists of a confusion matrix, classification metrics, ROC-curve and AUC, and visualisations of misclassified patients.
    + `Failure_Analysis_LSTM.ipynb`
		+ A notebook identical used to `Failure_Analysis_CombinedNet.ipynb` but instead used to analyse the combined network after training the LSTM, and thus before fine tuning the combined network. 
	+ `Failure_Analysis_ResNet.ipynb`
		+ A notebook used to perform failure analysis on the ResNet part of our network. Analysis consists of the same steps as in `Failure_Analysis_CombinedNet.ipynb` and `Failure_Analysis_LSTM.ipynb`, as well as visualisation of probability predictions for each slice of patients labeled as normal or abnormal.
    + `Preproc_Augment_Visualisation.ipynb`
	    + A notebook with example visualisations of the original acquisitions of a random slice, the preprocessed version of this slice, and the augmented (flipped, rotated, flipped+rotated) versions of this slice, as a test and for clarification purposes.
- __dataset__: All of the code for extracting slices from the data, splitting the training data into a training set and a validation set for training, and dataset structures for slices and patients that we can feed to data loaders.
	+ `create_data_split.py` __(runnable)__
		+ Runnable script containing functions for randomly splitting the data into a training and a validation set, making sure that there is no overlap between patients in the training and validation set (i.e. all slices of a patient are either part of train or part of validation). Running this file results in a train/validation split which is saved for use during training (so that all steps of our training procedure use the same validation set).
    + `create_slices.py` __(runnable)__ 
        + Runnable script that extracts all slices for all participants from the data and stores them in separate files, while also storing a CSV file that keeps track of which slice belongs to which patient and the label (normal/abnormal) belonging to that patient. This CSV is used as a reference by the slice and patient datasets, so that they know which files belong to which patient/label. 
    + `patient_dataset.py` 
        + File containing a class for the dataset structure for patients, which is compatible with data loaders. The getter function for this dataset can return a single slice or a set of slices for a given patient; it also applies our preprocessing (and possibly augmentation) steps to the slices before returning them. This dataset structure is used to trainthe LSTM part of our network, as well as to fine-tune the combined network.
    + `preprocessing.py` 
        + Script containing functions for preprocessing and augmenting slices. The `preprocess` function preprocesses slices by standardizing and center cropping them (leaving images of 426 by 426 pixels). The `augment` function augments a slice by flipping it horizontally (i.e. swapping left and right) with a certain probability and rotating it with a random small angle (between -10 and 10) with a certain probability. The `get_dataset_mean_std` function was used to find the mean and standard deviation per acquisition over the training set; the outputs of this function are now hardcoded into the standardisation. 
    + `slice_dataset.py` 
        + Script containing the class for the dataset structure for slices, which is compatible with data loaders. The getter function for this dataset structure applies our preprocessing (and possibly augmentation) steps to the slices before returning them. This dataset structure is used to train the ResNet component of our network, which predicts whether a slice came from a "normal" or an "abnormal" patient.
- __models__: Scripts containing specifications for the various components of our model.
    + `combined_net.py` 
        + The implementation of our complete network, which combines a ResNet (see `omnipotent_resnet.py`) and an LSTM (see `lstm.py`). The combined net takes a ResNet that has been trained to predict whether a slice came from a "normal" or an "abnormal" patient, removes the final layer in order to make the ResNet produce "feature vectors", and feeds these feature vectors to the LSTM. The `CombinedNet` class also contains a function that allows us to "freeze" the weights of the ResNet component, so that they will not be updated during training. This is used when we train only the LSTM part of the network.
    + `feature_vector_model.py`  _(deprecated)_
        + An implementation of a simple feature vector model,  consisting of several linear layers. This network was used as a placeholder for the ResNet part of our network; it is not used anymore, since we now use the ResNet.
    + `lstm.py` 
        + Script containing the implementation of the LSTM component of our network; the user can specify the number of features that are fed into the LSTM as input, the number of hidden units the network contains, and whether the LSTM is bidirectional or not.
    + `omnipotent_resnet.py` 
        + Script containing code for our redefined ResNet architecture, which takes a ResNet as implemented in `torchvision.models`, removes the final layer, and replaces it with two fully connected layers in order for the model to be able to predict whether a slice came from a "normal" or an "abnormal" patient. The user can specify the number of hidden units in the first fully connected layer, as this corresponds to the length of the "feature vectors" produced by the  ResNet once the final layer is removed. 
    + `resnet.py`  _(deprecated)_
        + Basic implementation of our redefined ResNet model for ResNet-34; this implementation was made redundant by `omnipotent_resnet.py`, which is much more flexible.
- __test__: Code for using a trained (ResNet + LSTM) model to create a valid submission file.
    + `submission.py` __(runnable)__ 
        + Script that takes several parameters (such as the location of a trained model's parameter file and various specifics of the model to test) and uses them to recreate a trained model. This model is then used to obtain probabilities and labels (i.e. "normal"/"abnormal") for every patient in the test set, which are finally written to a submission file that can be submitted to [Grand Challenge](https://braintriage.grand-challenge.org/).
- __train__: All of the code we used to train our model: a general training loop and specific calls to that loop for different stages in our model training.
    + `train.py` 
        + Script containing the `Trainer` class, that can be instantiated using several training parameters (e.g. model, criterion, optimizer, data loaders, number of epochs) and can then be used to train a model. It has some functions for training and validation and some helper functions, as well as the `train_and_validate` function we use to train (and validate) all of our models and save model parameters. The trainer logs training and validation losses and accuracies to [Weights and Biases](https://www.wandb.com/).
    + `train-combinednet.py` __(runnable)__ 
        + Script that takes several parameters in order to create a `Trainer` instance that  is used to fine-tune the combined network (ResNet + LSTM) on the  `PatientDataset` created from the data split obtained by running `create_data_split.py`, updating parameters of both the ResNet and the LSTM with a smaller learning rate.
    + `train-lstm.py` __(runnable)__ 
        + Script that takes several parameters in order to create a `Trainer` instance that  is used to train the LSTM part of our network on the  `PatientDataset` created from the data split obtained by running `create_data_split.py`, freezing the trained ResNet parameters and only updating parameters of the LSTM. The network is trained so that it should return values close to 1 for "abnormal" patients, and values close to 0 for "normal" patients.
    + `train-resnet.py`  __(runnable)__ 
        + Script that takes several parameters in order to create a `Trainer` instance that  is used to train the ResNet part of our network on the `SliceDataset` created from the data split obtained by running `create_data_split.py`; it trains the ResNet so that it should return values close to 1 if slices belong to an "abnormal" patients, and values close to 0 if they belong to "normal" patients.
- __visualisation__: The code we used to create visualisations of the data, i.e., to display slices of brain scans, as well as to create several kind of plots used for our analysis.
    + `analysis_plotter.py` 
        + Code for creating plots used for "failure analysis" (see `Failure_Analysis_Full.ipynb` & `Failure_Analysis_ResNet.ipynb`). `plot_roc_curve` plots the ROC-curve and shows the AUC score. `plot_confusion_matrix` creates a confusion matrix given a list of targets and predictions. 
    + `blob_plotter.py`
	    + This module contains methods that can be used to plot the slices with red circles around the brightest spots. It is especially usefull for slices with the T2-FLAIR acquisition.
	+ `intensity_histogram.py`
		+ This module contains methods that are used to create histograms based on the average pixel intensities of slices and all normal and or abnormal patients. The average pixel intensities can be calculated over all slices, groups of slices and over all patients or only normal / abnormal patients. The histograms for both normal and abnormal patients are plotted in the same figure to make analysing more user-friendly. 
    + `slice_plotter.py` 
        + Code for plotting slices of patients. `plot_patient_slices` plots all 32 T2-Flair images of a patient, given all patient image data. The `plot_slices` function shows the T2-Flair acquisition of each slice in a range of slices for a given patient, whereas the `plot_slices_by_acquisition` function plots all three acquisition types (T1, T2, T2-Flair) for a range of slices of a given patient, and `plot_slice_by_acquisition` plots all three acquisitions for a single slice.
+ `full-pipeline.ipynb` 
    + Notebook that contains the full pipeline of our project. This notebook can be used to reproduce our results (see [[How-to]]). It contains parameters for all of the components of the pipeline, and runs them all in order: generating slice data, creating the train/validation split, training ResNet, training the LSTM, fine-tuning the CombinedNet, and predicting test data. In order to keep track of the best model, it creates a temporary folder in which it stores some strings; this folder is cleaned up (i.e. removed) afterwards. 
+ `utils.py`
    + File containing basic utility functions used across the code. It contains is `set_seed`, which makes our pipeline more deterministic by setting seeds for random processes. It also contains the function `clean_up`, which removes a temporary directory that is created when running the full pipeline for our project (see `full-pipeline.ipynb`).