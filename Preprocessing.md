# Overview

Please follow guidelines in [Test Samples and Objects](https://github.com/hallamlab/leADS/wiki/Test-Samples-and-Objects) section to obtain the following files:

1. **biocyc.pkl**
1. **pathway2ec.pkl**
1. **pathway2ec_idx.pkl**
1. **pathway2vec_embeddings.npz**
1. **hin.pkl**

Having obtained the above files, you may now pre-process any dataset in a matrix format. Here we show an example with the "cami_X.pkl" dataset by executing the following command:

``python main.py --preprocess-dataset --cutting-point 3650 --object-name "biocyc.pkl" --pathway2ec-name "pathway2ec.pkl" --pathway2ec-idx-name "pathway2ec_idx.pkl" --hin-name "hin.pkl" --features-name "pathway2vec_embeddings.npz" --X-name "cami_X.pkl" --file-name "cami" --ospath "[path to the object files (e.g. 'biocyc.pkl')]" --dspath "[path to dataset and to store results]" --batch 50 --num-jobs 2``

where
* --cutting-point: the number of [ECs](https://www.qmul.ac.uk/sbcs/iubmb/enzyme/)
* --object-name: an object containing the preprocessed [MetaCyc](https://metacyc.org/) database 
* --pathway2ec-name: a matrix representing Pathway-EC association
* --pathway2ec-idx-name: indices corresponding the Pathway-EC association matrix 
* --hin-name: the name for the heterogeneous information network graph file
* --features-name: the features file corresponding ECs and pathways
* --file-name: corresponds the name of preprocessed files (excluding extension)
* --batch: the size of each [batch](https://machinelearningmastery.com/difference-between-a-batch-and-an-epoch/)
* --num-jobs: corresponds the number of parallel workers
* --X-name: is the input space of [multi-label](https://en.wikipedia.org/wiki/Multi-label_classification) data

