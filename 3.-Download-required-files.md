
leADS requires a set of object files to run the core commands along with test files to train and predict pathways. The test files can either be user input files or the files we have used to train and test leADS. Below you will find a short description of each of these.

**Note:** Make sure to store data and objects in a folder different than pre-trained models to avoid any conflicts.

# Required files: 
## Object files 
Object files contain pathway and enzyme information that helps leADS make accurate predictions. Additionally, we also provide pre-trained models that can be used directly with user data. 

File | Description | Size  
--- | --- | --- |
**[biocyc.pkl](https://zenodo.org/record/3993874/files/biocyc.pkl?download=1)**| An object containing the preprocessed MetaCyc database in the form of pathway IDs, Enzyme Commission numbers, Species information, Gene name and Gene IDs etc |  91.8MB 
**[pathway2ec.pkl](https://zenodo.org/record/3993874/files/pathway2ec.pkl?download=1)**| A matrix representing Pathway-Enzyme association. It contains 2526 pathways and 3650 Enzymes (represented as enzyme commission numbers) in rows and columns respectively | 81.0kB
**[pathway2ec_idx.pkl](https://zenodo.org/record/3993874/files/pathway2ec_idx.pkl?download=1)**| A matrix of pathway2ec association indices | 29.4kB
**[hin.pkl](https://zenodo.org/record/3993874/files/hin.pkl?download=1)**| A sample of heterogeneous information network | 10.5MB
**[pathway2vec_embeddings.npz](https://zenodo.org/record/3993874/files/pathway2vec_embeddings.npz?download=1)** | A matrix file containing a sample of embeddings using RUST-norm. The rows (22593) shown in the image below correspond to the pathway, enzyme and compound embeddings and the columns (128) represent the features. These features can be generated using [pathway2vec](https://github.com/hallamlab/pathway2vec) | 11.6MB
**[leADS.pkl](https://zenodo.org/record/3993874/files/leADS.pkl?download=1)** | A pretrained model generated using files- **biocyc21_Xe.pkl** and **biocyc21_y.pkl** with nPSP (k=50), ensemble size 10, and per% = 70%. This model was trained using the class-labels (pathways) approach | 763.7MB
**[leADS_samples.pkl](https://zenodo.org/record/3993874/files/leADS_samples.pkl?download=1)** | A file containaining indices of 4752 samples from **biocyc21_Xe.pkl** | 146.7kB

## Files used for training
The following three files were used for training leADS- 
File | Description | Size  
--- | --- | --- |
**[biocyc21_X.pkl](https://zenodo.org/record/3993874/files/biocyc21_X.pkl?download=1)**| A file containing the Biocyc version 21 tier 2 and tier 3 PGDBs in the form of rows and columns. The rows (9429) represent the taxonomic ID and species name and the columns (3650) represent the Enzyme Commission (EC) number |  27.1MB
**[biocyc21_Xe.pkl](https://zenodo.org/record/3993874/files/biocyc21_Xe.pkl?download=1)**| A file containing the Biocyc version 21 tier 2 and tier 3 PGDBs in the form of rows and columns. The rows (9429) represent the taxonomic ID and species name and the columns (3778) represent the Enzyme embeddings| 79.8MB
**[biocyc21_y.pkl](https://zenodo.org/record/3993874/files/biocyc21_y.pkl?download=1)**| A file containing the Biocyc version 21 tier 2 and tier 3 PGDBs in the form of rows and columns. The rows (9429) represent the taxonomic ID and species name and the columns (2526) represent the Pathway names | 67.6MB

**Note:** The X, Xe and Y extensions represent Enzyme, Enzyme with embeddings and Pathway information respectively. All files used for training leADS or performing pathway predictions have these extensions. These files are generated either during pathway prediction when the user provides a (.pf) file as input or during advanced pre-processing as described in later pages of this wiki! 

## Files used for pathway prediction

These files are inputs provided by the users or one of the five shown in the additional files section below.
 



# Additional Files:
Files | Description | Size  
--- | --- | --- |
**[golden_X.pkl](https://zenodo.org/record/3993874/files/golden_X.pkl?download=1)**; **[golden_Xe.pkl](https://zenodo.org/record/3993874/files/golden_Xe.pkl?download=1)**; **[golden_y.pkl](https://zenodo.org/record/3993874/files/golden_y.pkl?download=1)**| This is the Golden dataset corresponding to AraCyc, EcoCyc, HumanCyc, LeishCyc, TrypanoCyc, and YeastCyc with a total of 63 species in rows and 3650 enzymes, 3778 enzyme embeddings and 2526 pathways in columns.| 4.6MB
**[symbionts_X.pkl](https://zenodo.org/record/3993874/files/symbionts_X.pkl?download=1)**, **[symbionts_Xe.pkl](https://zenodo.org/record/3993874/files/symbionts_Xe.pkl?download=1)**, **[symbionts_y.pkl](https://zenodo.org/record/3993874/files/symbionts_y.pkl?download=1)** | These files correspond to the symbiont dataset with the rows representing three species and the columns representing 3650 enzymes, 3778 enzyme embeddings and 2526 pathways respectively. | 13.5kB
**[cami_X.pkl](https://zenodo.org/record/3993874/files/cami_X.pkl?download=1)**, **[cami_Xe.pkl](https://zenodo.org/record/3993874/files/cami_Xe.pkl?download=1)**, **[cami_y.pkl](https://zenodo.org/record/3993874/files/cami_y.pkl?download=1)** | These files correspond to the CAMI dataset with the rows representing 40 species and the columns representing 3650 enzymes, 3778 enzyme embeddings and 2526 pathways respectively. | 406.4kB
**[hots_4_X.pkl](https://zenodo.org/record/3993874/files/hots_4_X.pkl?download=1)**, **[hots_4_Xe.pkl](https://zenodo.org/record/3993874/files/hots_4_Xe.pkl?download=1)**, **[hots_4_y.pkl](https://zenodo.org/record/3993874/files/hots_4_y.pkl?download=1)** | These files correspond to the HOT metagenomics dataset with the rows representing 6 species and the columns representing 3650 enzymes, 3778 enzyme embeddings and 2526 pathways respectively. | 290.2kB
**[delicious_train_X.pkl](https://zenodo.org/record/3993874/files/delicious_train_X.pkl?download=1)**, **[delicious_train_y.pkl](https://zenodo.org/record/3993874/files/delicious_train_y.pkl?download=1)**| These files correspond to the Delicious training dataset. | 4.4MB
**[delicious_test_X.pkl](https://zenodo.org/record/3993874/files/delicious_test_X.pkl?download=1)**, **[delicious_test_y.pkl](https://zenodo.org/record/3993874/files/delicious_test_y.pkl?download=1)**| These files correspond to the Delicious test dataset. | 1.2MB
 
    
    
    