Below, we will list all questions regarding our project that we had during development.<br>
The questions are split into two parts: questions regarding specific files and general questions.

### Questions regarding File Structure (? = question)
* dataset
    * create_slices.py : Generates slice data
	    * _What is the structure of the created data?_
    * cross_validation.py : Splits the data into folds for cross-validation
    * patient_dataframes.py : Creates train and validation patient dataframes
	    * _How is this different from get_train_and_val in cross_validation.py?_
    * patient_dataset.py : Class for the dataset of patients (for combined model training)
    * preprocessing.py : Contains code for preprocessing the data
	    * _Where is this code used?_
            * The preprocessing code is called in the [SliceDataset](https://github.com/fbergh/ISMI-braintriage/blob/cd8be8c6d37705ca9a0844e48fbda7940999b73b/code/dataset/slice_dataset.py#L28) class before returning the sample. The [Preprocessing](https://github.com/fbergh/ISMI-braintriage/blob/cd8be8c6d37705ca9a0844e48fbda7940999b73b/code/dataset/preprocessing.py) module contains a preprocess method which Normalizes and Center Crops each image. 
    * slice_dataframes.py : Creates train and validation slice dataframes
	    * _How is this different from get_train_and_val in cross_validation.py?_
            * There is not much difference, the main difference is that the _get_train_and_val_ method in the _cross_validation.py_ module is that in the _slice_dataframes.py_ module the data is split in validation and training data based on a percentage whereas in the _cross_validation.py_ module it is based on a fold.
    * slice_dataset.py : Class for the dataset of slices (for CNN model training)
* examples
    * full-pipeline.ipynb : Non-finished version of our pipeline
	    * _Why feature vector model?_
                    * We created this model as a placeholder for the CNN. We were trying to come up with a model that combines the CNN and LSTM. However, for simplicity we decided to use a simple feature vector model since we knew that we were going to extract the featurevectors from the last but one layer of the ResNet Model.
            * __NEW__ _Why do we still have this notebook?_
    * train_vgg.ipynb : Example pipeline using VGG-11
* models
    * combined_net.py : Contains CombinedNet (CNN + LSTM) class
    * feature_vector_model.py : Contains FeatureVectorModel class
	    * _When is this used?_
    * lstm.py : Contains class for a (possibly bi-directional) LSTM model
    * omnipotent_resnet.py : Contains Net class (Omnipotent ResNet)
	    * _What does this do/what is an omnipotent ResNet?_
            * The omni potent is a Class that can take any Resnet Model as its parameter. We knew that we were going to use a Resnet model, change the output layer and maybe the input layer as well. However, we were not sure about which Resnet Model exactly. The omnipotent resnet is usefull because it can take in any Resnet and change the output layers etc. The idea is that we do not have to reuse code.
    * resnet.py : Contains ResNet class
* train
    * submission.py : Code for creating a submission dataframe by making predictions for all test images
	    * _Why is this in the train folder?_
             * You're right, I think it should be in another folder, for example a test folder. 
	    * _What does net.eval() do?_
             * It makes sure the model is in evaluation mode, according to this [tutorial](https://pytorch.org/tutorials/beginner/saving_loading_models.html?highlight=eval) which states

```Remember that you must call model.eval() to set dropout and batch normalization layers to evaluation mode before running inference. Failing to do this will yield inconsistent inference results.```
The following discussion is interesting [discussion](https://discuss.pytorch.org/t/model-eval-vs-with-torch-no-grad/19615/38)

    * train.py : Contains Trainer class, which can train a model using some settings and dataloaders
* visualization
    * slice_potter.py : Functions for plotting slices or acquisitions of slices
* EDA.ipynb : Chihab's Exploritory Data Analysis
* test-combinednet.py : Script that trains the full pipeline
    * _Which part of the data does it use for validation?_
    * _Doesn't this script test the model? Then why is it called test-combinednet.py?_
* test-resnet.py : Script that trains a ResNet model
    * _When is this used?_
        * This is used to train the network on the Cartesius server. It is easier to start the training/testing with a script compared to a notebook. You can write a bash script on the cartesius server and call this test-resnet.py script with some parameters to start training the network. 
    * _Doesn't this script ~test~ train the model? Then why is it called test-resnet.py?_
        * I agree, it would be more appropriate to call it train-resnet.py
* utils.py : set_seed function

### General questions
* _Why is everything in scripts even if only used once? Aren't notebooks more clear?_
    * Initially we had a lot of repeating code because everyone was testing/working in a separate notebook. So another persons progress could be missed if someone did not look into that particular notebook. We decided to put everthing in scripts because the code is then more centralised and easier to maintain. In a notebook you can import these scripts and use one liners to call the modules and methods with the correct parameters.
* _Do we have a single "main" notebook/script?_
* _Which files make up our "complete" pipeline, from start to finish, in what order, and what do they do?_