- dataset
    + create_slices.py : Generates slice data
    + cross_validation.py : Splits the data into folds for cross-validation
    + patient_dataframes.py : Creates train and validation patient dataframes
    + patient_dataset.py : Class for the dataset of patients (for combined model training)
    + preprocessing.py : Contains code for preprocessing the data
    + slice_dataframes.py : Creates train and validation slice dataframes
    + slice_dataset.py : Class for the dataset of slices (for CNN model training)
- examples
    + full-pipeline.ipynb : Non-finished version of our pipeline
    + train_vgg.ipynb : Example pipeline using VGG-11
- models
    + combined_net.py : Contains CombinedNet (CNN + LSTM) class
    + feature_vector_model.py : Contains FeatureVectorModel class
    + lstm.py : Contains class for a (possibly bi-directional) LSTM model
    + omnipotent_resnet.py : Contains Net class (Omnipotent ResNet)
    + resnet.py : Contains ResNet class
- train
    + submission.py : Code for creating a submission dataframe by making predictions for all test images
    + train.py : Contains Trainer class, which can train a model using some settings and dataloaders
- visualization
    + slice_potter.py : Functions for plotting slices or acquisitions of slices
+ EDA.ipynb : Chihab's Exploritory Data Analysis
+ test-combinednet.py : Script that trains the full pipeline
+ test-resnet.py : Script that trains a ResNet model
+ utils.py : set_seed function