# Overview

leADS can be trained by users in multiple different ways. The pre-trained model file made available to users has been trained based on the enzyme with embedding ([biocyc21_Xe.pkl](https://zenodo.org/record/3993874/files/biocyc21_Xe.pkl?download=1)) and pathways ([biocyc21_y.pkl](https://zenodo.org/record/3993874/files/biocyc21_y.pkl?download=1)) files. To train leADS as per user specifications, a preprocessing step has to be first executed. 

# Preprocessing

This step is crucial if users wish to use a different input file (other than just enzyme commission numbers) for training followed by pathway prediction. 

## Input 
The input file used for preprocessing is [biocyc21_X.pkl](https://zenodo.org/record/3993874/files/biocyc21_X.pkl?download=1). 

## Other files required for preprocessing
1. biocyc.pkl
1. pathway2ec.pkl
1. pathway2ec_idx.pkl
1. pathway2vec_embeddings.npz
1. hin.pkl

## Output
The output files generated after running the command shown below are: 
File | Description |
--- | --- | 
[input file name]_Xa.pkl  | A file containing the taxonomic IDs and species names in rows (number of rows depends on the input file provided) and the concatenated abundance features in the columns |
[input file name]_Xc.pkl   | A file containing the taxonomic IDs and species names in rows (number of rows depends on the input file provided) and concatenated coverage features in the columns |
[input file name]_Xe.pkl  | A file containing the taxonomic IDs and species names in rows (number of rows depends on the input file provided) and the concatenated EC features in the columns |
[input file name]_Xea.pkl   | A file containing the taxonomic IDs and species names in rows (number of rows depends on the input file provided) and concatenated EC and abundance features in the columns |
[input file name]_Xec.pkl  | A file containing the taxonomic IDs and species names in rows (number of rows depends on the input file provided) and concatenated EC and coverage features in the columns |
[input file name]_Xm.pkl   | A file containing the taxonomic IDs and species names in rows (number of rows depends on the input file provided) and concatenated EC, abundance, and coverage features in the columns |
[input file name]_Xp.pkl  | A file containing the taxonomic IDs and species names in rows (number of rows depends on the input file provided) and the transformed instances to EC in the columns |

**Note:** Each of these files differs in the total number of columns they contain, which is why the file used for training should also be used during prediction if one decides to train their own model based on certain specifications as mentioned above. 

## Command
```python main.py \
--preprocess-dataset \
--cutting-point 3650 \
--object-name "biocyc.pkl" \
--pathway2ec-name "pathway2ec.pkl" \
--pathway2ec-idx-name "pathway2ec_idx.pkl" \
--hin-name "hin.pkl" \
--features-name "pathway2vec_embeddings.npz" \
--X-name "input-file.pf" \
--file-name "input file name" \
--ospath "[path to the object files (e.g. 'biocyc.pkl')]" \
--dspath "[path to dataset and to store results]" \
--batch 50 \
--num-jobs 2
```

## Specific arguments used
The table below summarizes all the command-line arguments that are specific to this framework:

Argument name | Description | Default Value
--- | --- | --- | 
--preprocess-dataset | Preprocess inputs based on Biocyc collection | True 
--cutting-point | The point after which binarize operation is halted for the input data. This value represents the number of enzymes for which the model has to be trained. | 3650 
--object-name | The preprocessed MetaCyc database file | biocyc.pkl
--pathway2ec-name | The matrix file representing Pathway-EC association | pathway2ec.pkl
--pathway2ec-idx-name | The pathway2ec association indices file | pathway2ec_idx.pkl
--hin-name | The heterogeneous information network file | hin.pkl
--features-name | The features corresponding ECs and pathways | pathway2vec_embeddings.npz
--X-name | The Input file name to be provided for preprocessing | biocyc_Xe.pkl
--file-name | The names of input files (without extension) | biocyc
--ospath |  The path to the data object that contains extracted information from the MetaCyc database (biocyc.pkl)| Outside source code
--dspath | The path to the datasets | Outside source code
--batch | Batch size | 30
--num-jobs | The number of parallel workers | 1

## Example Usage 
Execute the following command to preprocess "cami" data (as an example):

``python main.py --preprocess-dataset --cutting-point 3650 --object-name "biocyc.pkl" --pathway2ec-name "pathway2ec.pkl" --pathway2ec-idx-name "pathway2ec_idx.pkl" --hin-name "hin.pkl" --features-name "pathway2vec_embeddings.npz" --X-name "cami_X.pkl" --file-name "cami" --ospath "[path to the object files (e.g. 'biocyc.pkl')]" --dspath "[path to dataset and to store results]" --batch 50 --num-jobs 2``

# Training 

Training can be done on one of the output files from the preprocessing step but one has to keep in mind to use the same file during predictions to avoid errors since each output file from the preprocessing step contain different number of columns. Here we show you the recommended command but you can also use other flags as described in the arguments table to suit your requirements. 

## Input
The input to the command is the output obtained from the preprocessing step above (input_X[].pkl and input_y.pkl)

## Ouput 
File | Description |
--- | --- | 
model.pkl  | The trained model |
model_cost.txt  |  |
model_samples.pkl  |  |

## Recommended command: 

```python main.py \
--train \
--train-labels \
--binarize \
--use-external-features \
--cutting-point 3650 \
--calc-ads \
--ads-percent 0.7 \
--acquisition-type "psp" \
--top-k 50 \
--ssample-input-size 0.7 \
--ssample-label-size 2000 \
--calc-subsample-size 1000 \
--lambdas 0.01 0.01 0.01 0.01 0.01 10 \
--penalty "l21" \
--X-name "input_X[].pkl" \
--y-name "input_y.pkl" \
--model-name "[model name (without extension)]" \
--mdpath "[path to store model]" \
--dspath "[path to the dataset]" \
--ospath "[path to all object files (e.g. "biocyc.pkl" and "pathway2vec_embeddings.npz")]" \
--rspath "[path to store costs and resulted samples indices]" \
--logpath "[path to the log directory]" \
--batch 50 \
--max-inner-iter 5 \
--num-epochs 10 \
--num-models 3 \
--num-jobs 2 \
```

## Specific arguments used
The table below summarizes all the command-line arguments that are specific to this framework:

Argument name | Description | Default Value
--- | --- | --- | 
--train | Training the leADS model | True 
--train-labels | A boolean variable to suggest training leADS using only class-labels data (e.g. "biocyc21_Xe.pkl" and "biocyc21_y.pkl") | False
--binarize | Boolean variable indicating whether to binarize the data that is set the features to either 0 or 1 | False
--use-external-features | Boolean variable indicating whether to use external features that are included in data or not | False
--cutting-point | The point after which binarize operation is halted for the input data. This value represents the number of enzymes for which the model has to be trained. | 3650 
--calc-ads |  A boolean variable indicating whether to subsample dataset using active dataset subsampling (ADS) | False
--ads-percent | Corresponds the dataset subsampling size (within [0, 1]) | 0.3
--acquisition-type | The acquisition function for estimating the predictive uncertainty (["entropy", "mutual", "variation", "psp"]) | User choice- "entropy", "mutual", "variation", "psp"
--top-k  | The  labels to be considered for variation ratio or psp acquisition functions | 10
--ssample-input-size | Corresponds to the size of random subsampled inputs | 0.7
--ssample-label-size | Corresponds to the size of random subsampled pathway labels | 50
--calc-subsample-size | The number of samples on which the cost function is computed | 50
--lambdas | Corresponds to the six hyper-parameters for constraints | 0.01, 0.01, 0.01, 0.01, 0.01, 10
--penalty | The type of regularization term to be applied | 121
--X-name | Input space of multi-label data | biocyc_Xe.pkl
--y-name | Pathway space of multi-label data | biocyc_y.pkl
--model-name | Corresponds to the name of the model excluding any EXTENSION. The model name will have .pkl extension | leADS
--mdpath | Path to store model | Outside source code
--rspath | Path to store costs and resulting samples indices | Outside source code
--logpath | path to the log directory | Outside source code
--ospath |  The path to the data object that contains extracted information from the MetaCyc database (biocyc.pkl)| Outside source code
--dspath | The path to the datasets | Outside source code
--batch | Batch size | 30
--max-inner-iter | Corresponds to the number of inner iteration for logistic regression | 15
--num-epochs | Corresponds to the number of iterations over the training set | 3
--num-models | Corresponds to the number of base learners in an ensemble | 3
--num-jobs | The number of parallel workers | 2


## Example Usage 

* **Recommended:** If you wish to train a multi-label dataset (e.g. "biocyc21_Xe.pkl" and "biocyc21_y.pkl") using the subsampling step with variation or psp as an acquisition function, you will need to provide an additional argument --top-k. Run the following command:

```python main.py --train --train-labels --binarize --use-external-features --cutting-point 3650 --calc-ads --ads-percent 0.7 --acquisition-type "psp" --top-k 50 --ssample-input-size 0.7 --ssample-label-size 2000 --calc-subsample-size 1000 --lambdas 0.01 0.01 0.01 0.01 0.01 10 --penalty "l21" --X-name "biocyc21_Xe.pkl" --y-name "biocyc21_y.pkl" --model-name "[model name (without extension)]" --mdpath "[path to store model]" --dspath "[path to the dataset]" --ospath "[path to all object files (e.g. "biocyc.pkl" and "pathway2vec_embeddings.npz")]" --rspath "[path to store costs and resulted samples indices]" --logpath "[path to the log directory]" --batch 50 --max-inner-iter 5 --num-epochs 10 --num-models 3 --num-jobs 2```

* To train a multi-label dataset using subsampling and a different acquisition function, execute the following command: 

```python main.py --train --train-labels --binarize --use-external-features --cutting-point 3650 --calc-ads --ads-percent 0.7 --acquisition-type "entropy" --ssample-input-size 0.7 --ssample-label-size 2000 --calc-subsample-size 1000 --lambdas 0.01 0.01 0.01 0.01 0.01 10 --penalty "l21" --X-name "biocyc21_Xe.pkl" --y-name "biocyc21_y.pkl" --model-name "[model name (without extension)]" --mdpath "[path to store model]" --dspath "[path to the dataset]" --ospath "[path to all object files (e.g. "biocyc.pkl" and "pathway2vec_embeddings.npz")]" --rspath "[path to store costs and resulted samples indices]" --logpath "[path to the log directory]" --batch 50 --max-inner-iter 5 --num-epochs 10 --num-models 3 --num-jobs 2```

* To train a multi-label dataset without the subsampling step, execute the following command:

```python main.py --train --train-labels --binarize --use-external-features --cutting-point 3650 --ssample-input-size 0.7 --ssample-label-size 2000 --calc-subsample-size 1000 --lambdas 0.01 0.01 0.01 0.01 0.01 10 --penalty "l21" --X-name "biocyc21_Xe.pkl" --y-name "biocyc21_y.pkl" --model-name "[model name (without extension)]" --mdpath "[path to store model]" --dspath "[path to the dataset]" --ospath "[path to all object files (e.g. "biocyc.pkl" and "pathway2vec_embeddings.npz")]" --rspath "[path to store costs]" --logpath "[path to the log directory]" --batch 50 --max-inner-iter 5 --num-epochs 10 --num-models 3 --num-jobs 2```

* To train a multi-label dataset using predefined samples, you need to provide an additional arguments ---train-selected-sample and the name of the file in --samples-ids (e.g."leADS_samples.pkl") that is stored in rspath:

```python main.py --train --train-labels ---train-selected-sample --binarize --use-external-features --cutting-point 3650 --ssample-input-size 0.7 --ssample-label-size 2000 --calc-subsample-size 1000 --lambdas 0.01 0.01 0.01 0.01 0.01 10 --penalty "l21" --X-name "biocyc21_Xe.pkl" --y-name "biocyc21_y.pkl" --samples-ids "leADS_samples.pkl" --model-name "[model name (without extension)]" --mdpath "[path to store model]" --dspath "[path to the dataset]" --ospath "[path to all object files (e.g. "biocyc.pkl" and "pathway2vec_embeddings.npz")]" --rspath "[path to store costs and resulted samples indices]" --logpath "[path to the log directory]" --batch 50 --max-inner-iter 5 --num-epochs 10 --num-models 3 --num-jobs 2```

