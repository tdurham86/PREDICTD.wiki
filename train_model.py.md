## Description
This is the main script for training a single PREDICTD model. It will take in an input RDD, train a model with parallel stochastic gradient descent, save the trained parameters, and then optionally write the imputed data for the genomic windows covered by the RDD to bigWig output.

## Usage and Options
```
usage: train_model.py [-h] [--data_url DATA_URL]
                      [--addl_data_url ADDL_DATA_URL]
                      [--run_bucket RUN_BUCKET] [-o OUT_ROOT]
                      [--fold_idx FOLD_IDX] [--valid_fold_idx VALID_FOLD_IDX]
                      [--factor_init_seed FACTOR_INIT_SEED]
                      [-f LATENT_FACTORS] [-l LEARNING_RATE] [--beta1 BETA1]
                      [--beta2 BETA2] [--epsilon EPSILON] [-b BATCH_SIZE]
                      [-w WIN_PER_SLICE] [--rc RC] [--ra RA] [--ri RI]
                      [--ri2 RI2] [--rbc RBC] [--rba RBA] [--rbi RBI]
                      [--stop_winsize STOP_WINSIZE]
                      [--stop_winspacing STOP_WINSPACING]
                      [--stop_win2shift STOP_WIN2SHIFT]
                      [--stop_pval STOP_PVAL] [--restart]
                      [--checkpoint CHECKPOINT] [--min_iters MIN_ITERS]
                      [--max_iters MAX_ITERS] [--iters_per_mse ITERS_PER_MSE]
                      [--lrate_search_num LRATE_SEARCH_NUM]
                      [--folds_fname FOLDS_FNAME] [--no_bw_sinh]
                      [--training_fraction TRAINING_FRACTION]
                      [--no_browser_tracks]

optional arguments:
  -h, --help            show this help message and exit
  --data_url DATA_URL   S3 url to a data RDD.
  --addl_data_url ADDL_DATA_URL
                        User data RDD to be added to the RDD provided in
                        --data_url before training the model.
  --run_bucket RUN_BUCKET
                        S3 bucket to which all output files associated with
                        this run should be written.
  -o OUT_ROOT, --out_root OUT_ROOT
                        The root key path that all output files for this
                        PREDICTD run should share.
  --fold_idx FOLD_IDX   The index of the test set that should be used for this
                        run.
  --valid_fold_idx VALID_FOLD_IDX
                        The index of the validation set that should be used
                        for the given test set.
  --factor_init_seed FACTOR_INIT_SEED
                        The seed that should be used for the random number
                        generator that initializes the factor matrices.
                        [default: 5]
  -f LATENT_FACTORS, --latent_factors LATENT_FACTORS
                        The number of latent factors to use in the model. This
                        hyperparameter controls the number of parameters in
                        the model and the size of the factor matrices.
                        [default: 100]
  -l LEARNING_RATE, --learning_rate LEARNING_RATE
                        The learning rate for parallel stochastic gradient
                        descent. This hyperparameter controls how far the
                        model steps down the gradient at each training
                        iteration. [default: 0.005]
  --beta1 BETA1         The decay rate of the moving average of the first
                        moment of the gradient in the Adam optimizer.
                        [default: 0.9]
  --beta2 BETA2         The decay rate of the moving average of the second
                        moment of the gradient in the Adam optimizer.
                        [default: 0.999]
  --epsilon EPSILON     A small value used for numerical stability in
                        computing the parameter updates in Adam. [default:
                        1e-08]                                                                                                                                                                                                       [43/336]
  -b BATCH_SIZE, --batch_size BATCH_SIZE
                        The number of stochastic gradient descent iterations
                        that should occur during each parallel SGD iteration
                        before the cell type and assay parameters are averaged
                        for the next parallel iteration. [default: 5000]
  -w WIN_PER_SLICE, --win_per_slice WIN_PER_SLICE
                        The number of genomic windows that should be batched
                        together for stochastic gradient descent updates
                        during each iteration of parallel SGD. This parameter
                        controls the degree of parallelization across the
                        tensor. [default: 1000]
  --rc RC               The L2 regularization coefficient for the cell type
                        factor matrix. [default: 3.66]
  --ra RA               The L2 regularization coefficient for the assay factor
                        matrix. [default: 1.23e-07]
  --ri RI               The L2 regularization coefficient for the genome
                        factor matrix during the parallel SGD iterations.
                        [default: 1.23e-05]
  --ri2 RI2             The L2 regularization coefficient for the genome
                        factor matrix when the cell type and assay factors are
                        fixed and applied across all genome windows using
                        second order updates. [default: 2.9]
  --rbc RBC             The L2 regularization coefficient for the cell type
                        bias vector. [default: 0]
  --rba RBA             The L2 regularization coefficient for the assay bias
                        vector. [default: 0]
  --rbi RBI             The L2 regularization coefficient for the genome bias
                        vector. [default: 0]
  --stop_winsize STOP_WINSIZE
                        The number of parallel SGD iterations that should be
                        taken into account when assessing whether the model
                        has converged. A larger window will result in less
                        noise in the convergence status estimate, but might
                        cause the model to train longer than necessary before
                        stopping. [default: 15]
  --stop_winspacing STOP_WINSPACING
                        The number of parallel SGD iterations that should be
                        left between the two windows testing for model
                        convergence. A higher value here provides more spacing
                        between the windows and will require the model to
                        train longer before it detects model convergence.
                        [default: 5]
  --stop_win2shift STOP_WIN2SHIFT
                        The value by which the second window of parallel SGD
                        results should be shifted in order to detect model
                        convergence. This value is added to the second window
                        of parallel SGD results before testing to see if the
                        second window is shifted up relative to the first.
                        [default: 1e-05]
  --stop_pval STOP_PVAL
                        The p-value of the Wilcoxon rank sum test between
                        window 1 and window 2 at which the model is considered
                        to have converged. [default: 0.05]
  --restart             The training of this model is being restarted from an
                        existing checkpoint.
  --checkpoint CHECKPOINT
                        The S3 URI of the checkpoint the training should be
                        restarted from.
  --min_iters MIN_ITERS
                        The minimum number of parallel SGD iterations this
                        model should train for. Model convergence detection
                        will be skipped until after this number of iterations.
                        [default: None]
  --max_iters MAX_ITERS
                        The maximum number of parallel SGD iterations this
                        model should train for. Model training will stop at
                        convergence or if it reaches this number of training
                        iterations, whichever comes first. [default: None]
  --iters_per_mse ITERS_PER_MSE
                        The number of parallel SGD iterations that should
                        occur between iterations of testing the validation
                        mean squared error for convergence detection. Testing
                        the validation MSE too often wastes time because
                        convergence is a fairly gradual process. Setting this
                        greater than zero causes the model to complete that
                        number of parallel SGD iterations in between
                        validation MSE checks. [default 3]
  --lrate_search_num LRATE_SEARCH_NUM
                        When model convergence is detected, if this parameter
                        is greater than zero, training will continue with
                        --learning_rate = 0.5 * --learning_rate and --beta1 =
                        --beta1 - (1.0 - --beta1), and --lrate_search_num will
                        be decremented by 1. [default: None]
  --folds_fname FOLDS_FNAME
                        Basename for the file containing the definitions of
                        the training, test, and validation sets as created by
                        the generate_folds.py script.
  --no_bw_sinh          If generating bigwig files after model training, do
                        not reverse the inverse hyperbolic sine on these files
                        and simply output the raw imputed values.
  --training_fraction TRAINING_FRACTION
                        The fraction of genomic positions in the RDD tensor to
                        use for model training. Smaller values will result in
                        fewer slices of the tensor to train at each parallel
                        SGD iteration, and will speed up model training as
                        long as the number of slices exceeds the number of
                        available cores. [default: 0.01]
  --no_browser_tracks   If set, do not output any tracks of imputed data after
                        training. Useful if one is training multiple models
                        with the goal of averaging their results or if one is
                        only interested in whole genome imputed tracks and
                        plans to run the impute_data.py script after model
                        training.
```