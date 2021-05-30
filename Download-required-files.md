
leADS requires a set of object files to run the core commands along with test files to train and predict pathways. The test files can either be user input files or the files we have used to train and test leADS. Below you will find a short description of each of these.

**Note:** Make sure to store data and objects in a folder different than pre-trained models to avoid any conflicts.

# Required files: 
## Object files: 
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

## Files used for training:
The following three files were used for training leADS- 
File | Description | Size  
--- | --- | --- |
**[biocyc21_X.pkl](https://zenodo.org/record/3993874/files/biocyc21_X.pkl?download=1)**| A file containing the Biocyc version 21 tier 2 and tier 3 PGDBs in the form of rows and columns. The rows (9429) represent the taxonomic ID and species name and the columns (3650) represent the Enzyme Commission (EC) number |  27.1MB
**[biocyc21_Xe.pkl](https://zenodo.org/record/3993874/files/biocyc21_Xe.pkl?download=1)**| A file containing the Biocyc version 21 tier 2 and tier 3 PGDBs in the form of rows and columns. The rows (9429) represent the taxonomic ID and species name and the columns (3778) represent the Enzyme embeddings| 79.8MB
**[biocyc21_y.pkl](https://zenodo.org/record/3993874/files/biocyc21_y.pkl?download=1)**| A file containing the Biocyc version 21 tier 2 and tier 3 PGDBs in the form of rows and columns. The rows (9429) represent the taxonomic ID and species name and the columns (2526) represent the Pathway names | 67.6MB



Please download all files from [Zenodo](https://zenodo.org/record/3993874#.YK0bvxJlA5m). 



# Datasets
- The link in [Zenodo](https://zenodo.org/record/3993874#.YK0bvxJlA5m) contains the following samples for testing:
    - **golden_X.pkl**: Golden dataset of size (63, 3650). First six examples correspond to: AraCyc, EcoCyc, HumanCyc, LeishCyc, TrypanoCyc, and YeastCyc.
    - **golden_Xe.pkl**: Golden dataset of size (63, 3778). First six examples correspond to: AraCyc, EcoCyc, HumanCyc, LeishCyc, TrypanoCyc, and YeastCyc.
    - **golden_y.pkl**: Golden dataset of size (63, 2526). First six examples correspond pathways to: AraCyc, EcoCyc, HumanCyc, LeishCyc, TrypanoCyc, and YeastCyc.
    - **symbionts_X.pkl**: Symbiont dataset of size (3, 3650).
    - **symbionts_Xe.pkl**: Symbiont dataset of size (3, 3778).
    - **symbionts_y.pkl**: Symbiont dataset of size (3, 2526).
    - **cami_X.pkl**: CAMI dataset of size (40, 3650).
    - **cami_Xe.pkl**: CAMI dataset of size (40, 3778).
    - **cami_y.pkl**: CAMI dataset of size (40, 2526).
    - **hots_4_X.pkl**: HOT metagenomics dataset of size (6, 3650).
    - **hots_4_Xe.pkl**: HOT metagenomics dataset of size (6, 3778).
    - **hots_4_y.pkl**: HOT metagenomics dataset of size (6, 2526).
    
    - **delicious_train_X.pkl**: Delicious training X dataset of size (12920, 500).
    - **delicious_test_X.pkl**: Delicious test X dataset of size (3185, 500).
    - **delicious_train_y.pkl**: Delicious training Y dataset of size (12920, 983).
    - **delicious_test_y.pkl**: Delicious test Y dataset of size (3185, 983).
    
    
    