# Overview 

leADS can be trained using either labels or bags. For bags, there are two flavours: factorization and dependency-based approaches, where a bag is comprised of correlated labels. While the former strategy demo poses labels and bags for efficient training, the latter approach assumes samples are conditionally independent of bags given labels. The two approaches are depicted below:

![](https://github.com/hallamlab/leADS/blob/master/flavours.png)

We provide some examples in this documentation below. **Note:** The runtime depends on the size of the dataset.

Common arguments used in all examples below are: 
* --train-labels is a boolean variable suggesting to train leADS using only class-labels data (e.g. "biocyc21_Xe.pkl" and "biocyc21_y.pkl")
* --binarize is a boolean variable indicating whether to binarize data
* --use-external-features is a boolean variable indicating whether to use external features that are included in data
* --cutting-point is the cutting point after which binarize operation is halted in the input data 
* --calc-ads is a boolean variable indicating whether to subsample dataset using active dataset subsampling (ADS)
* --ads-percent corresponds the dataset subsampling size (within [0, 1])
* --acquisition-type is the acquisition function for estimating the predictive uncertainty (["entropy", "mutual", "variation", "psp"])
* --top-k is the top k labels to be considered for variation ratio or psp acquisition functions
* --ssample-input-size corresponds to the  size of random subsampled inputs 
* --ssample-label-size corresponds to the  size of random subsampled pathway labels
* --calc-subsample-size is the number of samples on which the cost function is computed
* --lambdas corresponds to the six hyper-parameters, 
* --penalty is the type of regularization term to be applied 
* --batch is batch size
* --num-jobs corresponds to the number of parallel workers
* --max-inner-iter corresponds to the number of inner iteration for logistic regression
* --num-epochs corresponds to the number of iterations over the training set
* --num-models corresponds to the number of base learners in an ensemble
* --model-name corresponds to the name of the model excluding any *EXTENSION*. The model name will have *.pkl* extension
* --X-name is the input space of multi-label data
* --y-name is the pathway space of multi-label data

**Please** change the names of "leADS.pkl", "leADS_F.pkl", and "leADS_D.pkl" or store them in a different folder to avoid name conflicts during this step.


# Examples for training leADS 
## Example 1
If you wish to train a multi-label dataset (e.g. "biocyc21_Xe.pkl" and "biocyc21_y.pkl") without the subsampling step, execute the following command:

``python main.py --train --train-labels --binarize --use-external-features --cutting-point 3650 --ssample-input-size 0.7 --ssample-label-size 2000 --calc-subsample-size 1000 --lambdas 0.01 0.01 0.01 0.01 0.01 10 --penalty "l21" --X-name "biocyc21_Xe.pkl" --y-name "biocyc21_y.pkl" --model-name "[model name (without extension)]" --mdpath "[path to store model]" --dspath "[path to the dataset]" --ospath "[path to all object files (e.g. "biocyc.pkl" and "pathway2vec_embeddings.npz")]" --rspath "[path to store costs]" --logpath "[path to the log directory]" --batch 50 --max-inner-iter 5 --num-epochs 10 --num-models 3 --num-jobs 2``

To train on any other multi-label dataset (e.g. "delicious_train_X.pkl" and "delicious_train_y.pkl"), run the following command:

``python main.py --train --train-labels --binarize --ssample-input-size 0.7 --ssample-label-size 50 --calc-subsample-size 1000 --lambdas 0.01 0.01 0.01 0.01 0.01 10 --penalty "l21" --X-name "delicious_train_X.pkl" --y-name "delicious_train_y.pkl" --model-name "[model name (without extension)]" --mdpath "[path to store model]" --dspath "[path to the dataset]" --rspath "[path to store costs]" --logpath "[path to the log directory]" --batch 50 --max-inner-iter 5 --num-epochs 10 --num-models 3 --num-jobs 2``

## Example 2
If you wish to train a multi-label dataset (e.g. "biocyc21_Xe.pkl" and "biocyc21_y.pkl") using the subsampling step with **entropy** as an acquisition function, execute the following command:

``python main.py --train --train-labels --binarize --use-external-features --cutting-point 3650 --calc-ads --ads-percent 0.7 --acquisition-type "entropy" --ssample-input-size 0.7 --ssample-label-size 2000 --calc-subsample-size 1000 --lambdas 0.01 0.01 0.01 0.01 0.01 10 --penalty "l21" --X-name "biocyc21_Xe.pkl" --y-name "biocyc21_y.pkl" --model-name "[model name (without extension)]" --mdpath "[path to store model]" --dspath "[path to the dataset]" --ospath "[path to all object files (e.g. "biocyc.pkl" and "pathway2vec_embeddings.npz")]" --rspath "[path to store costs and resulted samples indices]" --logpath "[path to the log directory]" --batch 50 --max-inner-iter 5 --num-epochs 10 --num-models 3 --num-jobs 2``

To train on any multi-label datasets (e.g. "delicious_train_X.pkl" and "delicious_train_y.pkl"), run the following command:

``python main.py --train --train-labels --binarize --calc-ads --ads-percent 0.7 --acquisition-type "entropy" --ssample-input-size 0.7 --ssample-label-size 50 --calc-subsample-size 1000 --lambdas 0.01 0.01 0.01 0.01 0.01 10 --penalty "l21" --X-name "delicious_train_X.pkl" --y-name "delicious_train_y.pkl" --model-name "[model name (without extension)]" --mdpath "[path to store model]" --dspath "[path to the dataset]" --rspath "[path to store costs and resulted samples indices]" --logpath "[path to the log directory]" --batch 50 --max-inner-iter 5 --num-epochs 10 --num-models 3 --num-jobs 2``


## Example 3

If you wish to train a multi-label dataset (e.g. "biocyc21_Xe.pkl" and "biocyc21_y.pkl") using the subsampling step with **variation** or **psp** as an acquisition function, you will need to provide an additional argument **--top-k**. Run the following command:

``python main.py --train --train-labels --binarize --use-external-features --cutting-point 3650 --calc-ads --ads-percent 0.7 --acquisition-type "psp" --top-k 50 --ssample-input-size 0.7 --ssample-label-size 2000 --calc-subsample-size 1000 --lambdas 0.01 0.01 0.01 0.01 0.01 10 --penalty "l21" --X-name "biocyc21_Xe.pkl" --y-name "biocyc21_y.pkl" --model-name "[model name (without extension)]" --mdpath "[path to store model]" --dspath "[path to the dataset]" --ospath "[path to all object files (e.g. "biocyc.pkl" and "pathway2vec_embeddings.npz")]" --rspath "[path to store costs and resulted samples indices]" --logpath "[path to the log directory]" --batch 50 --max-inner-iter 5 --num-epochs 10 --num-models 3 --num-jobs 2``

For any multi-label datasets (e.g. "delicious_train_X.pkl" and "delicious_train_y.pkl"), run the following command:

``python main.py --train --train-labels --binarize --calc-ads --ads-percent 0.7 --acquisition-type "psp" --top-k 50 --ssample-input-size 0.7 --ssample-label-size 50 --calc-subsample-size 1000 --lambdas 0.01 0.01 0.01 0.01 0.01 10 --penalty "l21" --X-name "delicious_train_X.pkl" --y-name "delicious_train_y.pkl" --model-name "[model name (without extension)]" --mdpath "[path to store model]" --dspath "[path to the dataset]" --rspath "[path to store costs and resulted samples indices]" --logpath "[path to the log directory]" --batch 50 --max-inner-iter 5 --num-epochs 10 --num-models 3 --num-jobs 2``

## Example 4

To train a multi-label dataset (e.g. "biocyc21_Xe.pkl" and "biocyc21_y.pkl") using predefined samples, you need to provide an additional arguments **---train-selected-sample** and the name of the file in **--samples-ids** (e.g."leADS_samples.pkl") that is stored in *rspath*:

``python main.py --train --train-labels ---train-selected-sample --binarize --use-external-features --cutting-point 3650 --ssample-input-size 0.7 --ssample-label-size 2000 --calc-subsample-size 1000 --lambdas 0.01 0.01 0.01 0.01 0.01 10 --penalty "l21" --X-name "biocyc21_Xe.pkl" --y-name "biocyc21_y.pkl" --samples-ids "leADS_samples.pkl" --model-name "[model name (without extension)]" --mdpath "[path to store model]" --dspath "[path to the dataset]" --ospath "[path to all object files (e.g. "biocyc.pkl" and "pathway2vec_embeddings.npz")]" --rspath "[path to store costs and resulted samples indices]" --logpath "[path to the log directory]" --batch 50 --max-inner-iter 5 --num-epochs 10 --num-models 3 --num-jobs 2``

## Example 5

To train leADS using either factorization or dependency predictive uncertainty approaches, you need to obtain bags using [reMap](https://github.com/hallamlab/reMap). For example to train using factorization approach with variation based subsampling, run the following command:

``python main.py --train --binarize --use-external-features --cutting-point 3650 --calc-bag-cost --calc-ads --ads-percent 0.7 --acquisition-type "variation" --label-uncertainty-type "factorize" --top-k 50 --ssample-input-size 0.7 --ssample-label-size 2000 --calc-subsample-size 1000 --lambdas 0.01 0.01 0.01 0.01 0.01 10 --penalty "l21" --bags-labels "bag_pathway.pkl" --features-name "biocyc_features.pkl" --centroids "bag_centroid.npz" --X-name "biocyc21_Xe.pkl" --y-name "biocyc21_y.pkl" --yB-name "biocyc21_B.pkl" --model-name "[model name (without extension)]" --mdpath "[path to store model]" --dspath "[path to the dataset]" --ospath "[path to all object files (e.g. "biocyc.pkl" and "pathway2vec_embeddings.npz")]" --rspath "[path to store costs and resulted samples indices]" --logpath "[path to the log directory]" --batch 50 --max-inner-iter 5 --num-epochs 10 --num-models 3 --num-jobs 2 --display-interval 1``

For _dependency-based_ approach, run the below command:

``python main.py --train --binarize --use-external-features --cutting-point 3650 --calc-bag-cost --calc-ads --ads-percent 0.7 --acquisition-type "variation" --label-uncertainty-type "dependent" --top-k 50 --ssample-input-size 0.7 --ssample-label-size 2000 --calc-subsample-size 1000 --lambdas 0.01 0.01 0.01 0.01 0.01 10 --penalty "l21" --bags-labels "bag_pathway.pkl" --features-name "biocyc_features.pkl" --centroids "bag_centroid.npz" --X-name "biocyc21_Xe.pkl" --y-name "biocyc21_y.pkl" --yB-name "biocyc21_B.pkl" --model-name "[model name (without extension)]" --mdpath "[path to store model]" --dspath "[path to the dataset]" --ospath "[path to all object files (e.g. "biocyc.pkl" and "pathway2vec_embeddings.npz")]" --rspath "[path to store costs and resulted samples indices]" --logpath "[path to the log directory]" --batch 50 --max-inner-iter 5 --num-epochs 10 --num-models 3 --num-jobs 2 --display-interval 1``

where, in both commands, _--bags-labels_ is the file name to bagging pathways (e.g. "bag_pathway.pkl"), _--features-name_ corresponds to the file name of the features (e.g. "biocyc_features.pkl"), _--centroids_ corresponds the file name of bags centroids (e.g. "bag_centroid.npz"). 

**Note** that you need to incoperate class-bags datasets (e.g. "biocyc21_B.pkl").