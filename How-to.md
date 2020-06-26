
This page contains a detailed explanation of how our code can be used to train and test a model that consists of a ResNet and an LSTM; all files that are denoted as __(runnable)__ in the [[File Structure]] page will be elaborated upon.

Our code does not consist of a single, easy-to-run notebook. Instead, to keep things modular and to allow us to easily run the various components of our code separately on cloud platforms, we opted to use separate scripts all containing different parts of our code. Running our code requires running some of these files from a command prompt; below, we will explain how to run these files in order to reproduce our results.

There are a total of 6 files that can be run from command line: 
1. `create_slices.py`
2. `create_data_split.py`
3. `train_resnet.py`
4. `train_lstm.py`
5. `train_combinednet.py`
6. `submission.py`

In order to reproduce our results, these files need to be run in the order specified above. How to do this is explained below.

#### 1. `create_slices.py`
The first file that needs to be executed is `create_slices.py`, which takes the data (the training and testing files we were given for the project) and splits it into separate slice files, one per slice, using naming scheme `<patient_nr>_<slice_id>.pt`, where `<patient_nr>` is the identifying number of the patient the slice belongs to and `<slice_id>` is the index of the slice (integer between 0 and 31). Splitting the data into separate slice files is required in order to use our dataset structures (see `patient_dataset.py` and `slice_dataset.py` in [[File Structure]]). The script also creates a file, `labels_slices.csv`, which stores (patient number, slice number, class (normal/abnormal)) combinations.

The command required to run this script from the command prompt has the following shape:

```python create_slices.py -d <data path> -o <output path> --train --test```

Note that `create_slices.py` should be replaced with the path leading to the file if you are not currently in the directory that contains the `create_slices.py` script (e.g. `dataset/create_slices.py`).

This file has four parameters:
+ `-d <data path>` The path to the original data; `<data path>` should be replaced with the path where the original data is stored. By default this is `../../../data`, which is where we stored the data on Google Cloud Platform, but when running this on Cartesius, this should be replaced with `/projects/0/ismi2018/BrainTriage`.
+ `-o <output path>` The output path; `<output path>` should be replaced by the path to the location (either relative to the current folder or absolute) where the created slices should be stored (__WARNING__: this can get very big; the slices from the train data alone take up approximately 94 GB)
+ `--train` This parameter specifies whether the slices from the training data should be extracted (leaving it out will result in the training data not being extracted; can be useful if you already have the training data and wish to extract the test data only).
+ `--test` This parameter specifies whether the slices from the test data should be extracted (leaving it out will result in the test data not being extracted; can be useful if you already have the test data and wish to extract the training data only).

#### 2. `create_data_split.py`
After splitting the data into slices, the next step is to split the training data into a training set and a validation set (by default, this is a 90/10 split). This is done by running `create_data_split.py`. This file uses the `labels_slices.csv` file created by `create_slices.py` and splits it into train and validation parts, which it saves to CSV files so that every step in our training process can use the same patients for training and validation. Note that this file did not exist in the old version of our code (see [[Getting started]]).

The command required to run this script from a command prompt has the following form:

```python create_data_split.py -k <k> -d <data path> -ds <data split path>```

Note that `create_data_split.py` should be replaced with the path leading to the file if you are not currently in the directory that contains the `create_data_split.py` script (e.g. `dataset/create_data_split.py`).

This file has three parameters:
+ `-k <k>` The number of "folds" the data should be split into (replace `<k>` with some positive integer). The first fold (by default, 100 patients, evenly split between "normal" and "abnormal") is used as a validation set, whereas the remaining k-1 folds are used as a training set. Note that, due to the need to create k evenly-sized splits, not all values of k work (but e.g. 2, 5, 10, 20 all do work).
+ `-d <data path>` The path to the sliced data (`<data path>` should be replaced with whatever was used in the `-o` parameter of `create_slices.py`).
+ `-ds <data split path>` The path to where the CSV files that store the train/validation split are stored. 

#### 3. `train_resnet.py`
Once the training data has been split into train and validation sets, the next step is training the ResNet component of our network, which is done by `train_resnet.py`. Using the train/validation split created by `create_data_slices.py`, this script trains a residual neural network (ResNet). The ResNet is either ResNet-18, ResNet-34 or ResNet-50, as predefined in `torchvision.models` but with slight alterations (removing the final layer and replacing it with two fully connected layers) in order to enable the network to predict from which class of patient ("normal" or "abnormal") a given slice came.

The command required to run this script from the command prompt has the following shape:

```python train-resnet.py <name> <resnet type> -s <seed> -d <data path> -ds <data split path> -lr <learning rate> -e <epochs> -b <batch size> -m <model path> -f <nr of features> -ts <target slices> -afp <flip probability> -arp <rotate probability> --tuple --pretrained```

This command contains 15 parameters:
+ `<name>` The name of the model (can be any string), for tracking purposes).
+ `<resnet type>` The type of ResNet to use (resnet18, resnet34, resnet50).
+ `-s <seed>` The seed that the random components of the training procedure should use.
+ `-d <data path>` The path to where the separate slices are stored (identical to the `-o` parameter in `create_slices.py`).
+ `-ds <data split path>` The path to where the training/validation data split files are stored (identical to `-ds` in `create_data_split.py`).
+ `-lr <learning rate>` The learning rate to be used during training (default = 0.0001).
+ `-e <epochs>` The number of epochs the model should be trained for (default = 30. __WARNING__: each epoch takes approximately 1.5 hours, depending on hardware. If you do not want to wait for days for this model to stop training, consider lowering the number of epochs).
+ `-b <batch size>` Number of slices in one batch. Default = 16. __WARNING__: batch sizes larger than 16 might result in out-of-memory errors, depending on hardware).
+ `-m <model path>` Path to where the intermediate model parameters should be saved after each epoch. 
+ `-f <nr of features>` The size of the feature vector that the network should produce once the final layer is removed in the combined (ResNet + LSTM) network, i.e. the number of output features of the last fully connected layer. Default = 128.
+ `-ts <target slices>` Which slice indices of each patient to use; this can be a single slice index (in which case only the slices at that position in the list of slices of each patient will be used), a list of slice indices (in which case all slices at the specified indices will be used) or a tuple (in which case all slices starting from the first element up to but not including the last element of the tuple will be used). Note that values should always be between 0 and 31 (except for tuples, in which case ranges ending in 32 are possible). Default = (0, 32).
+ `-afp <flip probability>` Probability that training slices will be flipped left to right (part of our data augmentation). Default = 0.5.
+ `-arp <rotate probability>` Probability that training slices will be randomly slightly rotated (part of our data augmentation). Default = 0.5.
+ `--tuple` Whether or not the `-ts` parameter is a tuple. If this parameter is added, the `-ts` parameters will be treated as a tuple; if not, it will be treated as a list.
+ `--pretrained` Whether to use the pre-trained variant of the ResNet (as provided by `torchvision.models`). If this parameter is added, the pre-trained version is used; if not, the model will be trained from scratch.

#### 4. `train_lstm.py`
???

#### 5. `train_combinednet.py`
???

#### 6. `submission.py`
???