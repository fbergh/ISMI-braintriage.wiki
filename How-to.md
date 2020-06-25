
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

The command required to run this file from the command prompt has the following shape:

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
???

#### 4. `train_lstm.py`
???

#### 5. `train_combinednet.py`
???

#### 6. `submission.py`
???