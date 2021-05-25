Please download all files from [Zenodo](https://zenodo.org/record/3993874#.YK0bvxJlA5m). 

Make sure to store data and objects in a folder different than pre-trained models to avoid any conflicts.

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
    - **biocyc21_X.pkl**: BioCyc (v21 tier 2 \& 3) dataset of size (9429, 3650).
    - **biocyc21_Xe.pkl**: BioCyc (v21 tier 2 \& 3) dataset of size (9429, 3778).
    - **biocyc21_y.pkl**: BioCyc (v21 tier 2 \& 3) dataset of size (9429, 2526).
    - **biocyc21_B.pkl**: BioCyc (v21 tier 2 \& 3) dataset of size (9429, 200).
    - **delicious_train_X.pkl**: Delicious training X dataset of size (12920, 500).
    - **delicious_test_X.pkl**: Delicious test X dataset of size (3185, 500).
    - **delicious_train_y.pkl**: Delicious training Y dataset of size (12920, 983).
    - **delicious_test_y.pkl**: Delicious test Y dataset of size (3185, 983).

# Objects

- The link in [Zenodo](https://zenodo.org/record/3993874#.YK0bvxJlA5m) contains the following pre-trained models and preprocessed *object* files:
    - **biocyc.pkl**: an object containing the preprocessed MetaCyc database.
    - **pathway2ec.pkl**: a matrix representing Pathway-EC association of size (3650, 2526).
    - **pathway2ec_idx.pkl**: the pathway2ec association indices.                        
    - **hin.pkl**: a sample of heterogeneous information network.
    - **pathway2vec_embeddings.npz**: a sample of embeddings (22593, 128) using RUST-norm. Based on your tests, you need to generate features using [pathway2vec](https://github.com/hallamlab/pathway2vec).
    - **biocyc_features.pkl**: related features used for bag based learning. 
    - **bag_pathway.pkl**: grouping pathways to bags of size (200, 2526).
    - **bag_centroid.npz**: bags centroid of size (200, 128).
    - **leADS.pkl**: a pretrained model using **biocyc21_Xe.pkl** and **biocyc21_y.pkl** with nPSP (k=50), ensemble size 10, , and per% = 70%. This model was trained using class-labels (pathways) approach.
    - **leADS_samples.pkl**: indices of 4752 samples from **biocyc21_Xe.pkl**.
    - **leADS_F.pkl**: a pretrained model using **biocyc21_Xe.pkl**, **biocyc21_y.pkl**, and **biocyc21_B.pkl** with variation ( k=50), ensemble size = 10, and per% = 70%. This model was trained using factorization approach.
    - **leADS_F_samples.pkl**: indices of 5940 samples from **biocyc21_Xe.pkl**.
    - **leADS_D.pkl**: a pretrained model using **biocyc21_Xe.pkl**, **biocyc21_y.pkl**, and **biocyc21_B.pkl** with variation ( k=50), ensemble size = 10, and per% = 30%. This model was trained using dependency approach.
    - **leADS_D_samples.pkl**: indices of 2545 samples from **biocyc21_Xe.pkl**.
    - **leADS_Dy.pkl**: a pretrained model using **biocyc21_Xe.pkl** and **biocyc21_y.pkl** using leADS_D_samples.pkl samples with ensemble size = 10.
    