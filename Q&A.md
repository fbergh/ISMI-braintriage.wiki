Below, we will list all questions regarding our project that we had during development.<br>
The questions are split into two parts: questions regarding specific files and general questions.

### Questions regarding File Structure (? = question)
- dataset
    + create_slices.py : Generates slice data
	[] What ist the structure of the created data?
    + cross_validation.py : Splits the data into folds for cross-validation
    + patient_dataframes.py : Creates train and validation patient dataframes
	[] How is this different from get_train_and_val in cross_validation.py?
    + patient_dataset.py : Class for the dataset of patients (for combined model training)
    + preprocessing.py : Contains code for preprocessing the data
	[] Where is this code used?
    + slice_dataframes.py : Creates train and validation slice dataframes
	[] How is this different from get_train_and_val in cross_validation.py?
    + slice_dataset.py : Class for the dataset of slices (for CNN model training)
- examples
    + full-pipeline.ipynb : Non-finished version of our pipeline
	[] Why feature vector model?
    + train_vgg.ipynb : Example pipeline using VGG-11
- models
    + combined_net.py : Contains CombinedNet (CNN + LSTM) class
    + feature_vector_model.py : Contains FeatureVectorModel class
	[] When is this used?
    + lstm.py : Contains class for a (possibly bi-directional) LSTM model
    + omnipotent_resnet.py : Contains Net class (Omnipotent ResNet)
	[] What does this do/what is an omnipotent ResNet?
    + resnet.py : Contains ResNet class
- train
    + submission.py : Code for creating a submission dataframe by making predictions for all test images
	[] Why is this in the train folder?
	[] (Dumb question) What does net.eval() do?
    + train.py : Contains Trainer class, which can train a model using some settings and dataloaders
- visualization
    + slice_potter.py : Functions for plotting slices or acquisitions of slices
+ EDA.ipynb : Chihab's Exploritory Data Analysis
+ test-combinednet.py : Script that trains the full pipeline
    [] Which part of the data does it use for validation?
    [] Doesn't this script test the model? Then why is it called test-combinednet.py?
+ test-resnet.py : Script that trains a ResNet model
    [] When is this used?
    [] Doesn't this script test the model? Then why is it called test-resnet.py?
+ utils.py : set_seed function

### General questions
[] Why is everything in scripts even if only used once? Aren't notebooks more clear?
[] Do we have a single "main" notebook/script?
[] Which files make up our "complete" pipeline, from start to finish, in what order, and what do they do?