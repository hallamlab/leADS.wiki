# Overview
leADS is used to accurately predict pathways in both organismal and multi-organismal genomes. This tutorial is meant to walk you through the basic steps of pathway prediction using either your own input data or the test data provided by us. Once the input (in the specified format below), trained model and other required files are provided, a detailed pathway report is generated that can be used for further inference and analysis. 

## Input
The input for pathway predictions is either a .pf file generated directly by [MetaPathways v2](https://github.com/hallamlab/metapathways2) or a .pkl file generated after following the steps under [Advanced Usage](https://github.com/hallamlab/leADS/wiki/Preprocessing). One can also use the [files](https://github.com/hallamlab/leADS/wiki/Download-required-files#additional-files) provided by us. 

**Note:** Any multi-label dataset can be used as input for prediction. 

## Other files required for predictions
In addition to the input data, some of the object files listed [here](https://github.com/hallamlab/leADS/wiki/Download-required-files#object-files) are also required to carry out a successful run. The required object files include: 
* biocyc.pkl
* pathway2ec.pkl 	
* pathway2ec_idx.pkl 	
* hin.pkl 	
* pathway2vec_embeddings.npz 	
* leADS.pkl

## Output
The output files generated after running the command shown below are: 
File | Description |
--- | --- | 
[input file name]_y.pkl   | A file containing the taxonomic IDs and species names in rows (number of rows depends on the input file provided) and the Pathway names in the columns |
[input file name]_report.tsv  | A pathway report file (tab-separated values) indicating all predicted pathways and their associated scores |

## Command
The basic command looks like this: 

```
python main.py --predict \
--pred-labels \
--pathway-report \
--parse-pf \
--build-features \
--soft-voting \
--binarize \
--use-external-features \
--cutting-point 3650 \
--decision-threshold 0.5 \
--object-name "biocyc.pkl" \
--pathway2ec-idx-name "pathway2ec_idx.pkl" \
--pathway2ec-name "pathway2ec.pkl" \
--hin-name "hin.pkl" \
--features-name "pathway2vec_embeddings.npz" \
--X-name "input-file.pf or pre-processed-file.pkl" \
--file-name "leADS" \
--model-name "leADS" \
--dsfolder "[Input dataset folder]" \
--rsfolder "[Results folder]" \
--ospath "[path to the object files]" \
--dspath "[path to the dataset folder]" \
--mdpath "[path to the pretrained model]" \
--rspath "[path to storing results]" \
--batch 30 \
--num-jobs 2 
```
## leADS specific arguments: 
The table below summarizes all the command-line arguments that are specific to this framework:

Argument name | Description | Default Value
--- | --- | --- | 
--predict | Predicting bags_labels distribution from inputs using leADS | False
--pred-label | Predicting labels in input | False
--pathway-report | Enables to generate a detailed report for pathways for each instance | False
--parse-pf | Boolean variable implying whether to parse Pathologic format file (.pf) from a given folder | False
--build-features | Indicates whether to construct features for each example | False
--soft-voting| Boolean variable indicating whether to predict labels based on the calibrated sums of the predicted probabilities from an ensemble | False
--binarize | Boolean variable indicating whether to binarize the data that is set the features to either 0 or 1 | False
--use-external-features | Boolean variable indicating whether to use external features that are included in data or not | False
--cutting-point | The point after which binarize operation is halted for the input data. This value represents the number of enzymes for which the model has been trained. | 3650 
--decision-threshold | The cutoff threshold for prediction | 0.5
--object-name | The preprocessed MetaCyc database file used for predictions | biocyc.pkl
--pathway2ec-name | The matrix file representing Pathway-EC association | pathway2ec.pkl
--pathway2ec-idx-name | The pathway2ec association indices file | pathway2ec_idx.pkl
--hin-name | The heterogeneous information network file | hin.pkl
--features-name | The features corresponding ECs and pathways | pathway2vec_embeddings.npz
--X-name | The Input file name to be provided for predictions | biocyc_Xe.pkl
--file-name | The names of input preprocessed files (without extension) | biocyc
--model-name | The name of the model excluding any *EXTENSION* | leADS
--dsfolder | The dataset folder name | SAG
--rsfolder | The results/output folder name | prediction_leADS
--ospath |  The path to the data object that contains extracted information from the MetaCyc database (biocyc.pkl)| Outside source code
--dspath | The path to the datasets | Outside source code
--mdpath | The path to the pre-trained model (leADS.pkl)| Outside source code
--rspath | The path to store results | Outside source code
--batch | Batch size | 30
--num-jobs | The number of parallel workers | 1

**Note:** The default values can be changed in the main.py file before running the command to suit user requirements. For instance, the --pathway-report flag can be changed to TRUE to generate a detailed pathway report. --parse-pf flag can be changed depending on if the input is a .pf file or not. 

# Example Usage: 

## Example 1
To predict outputs and **compile pathway report** from a dataset (e.g. "symbionts_Xe.pkl"), generated by MetaPathways v2, using a pre-trained model ("leADS.pkl"), execute the following command:

``python main.py --predict --pred-labels --pathway-report --parse-pf --build-features --soft-voting --binarize --use-external-features --cutting-point 3650 --decision-threshold 0.5 --object-name "biocyc.pkl" --pathway2ec-idx-name "pathway2ec_idx.pkl" --pathway2ec-name "pathway2ec.pkl" --hin-name "hin.pkl" --features-name "pathway2vec_embeddings.npz" --X-name "symbionts_X.pkl" --file-name "leADS" --model-name "leADS" --dsfolder "[name of the Pathologic MetaPathways generated main directory]" --rsfolder "[name of the the results folder]" --ospath "[path to the object files (e.g. 'biocyc.pkl')]" --dspath "[path to the dataset and to store predicted results]" --mdpath "[path to the pretrained model "leADS.pkl"]" --rspath "[path to storing results]" --batch 50 --num-jobs 2``



## Example 2
To predict outputs from a CAMI dataset using a pre-trained model ("leADS.pkl") with **soft-voting** prediction strategy, execute the following command:

``python main.py --predict --pred-labels --soft-voting --binarize --use-external-features --cutting-point 3650 --decision-threshold 0.5 --X-name "cami_Xe.pkl" --file-name "leADS" --model-name "leADS" --dspath "[path to the dataset and to store predicted results]" --mdpath "[path to the pretrained model "leADS.pkl"]" --batch 50 --num-jobs 2``



