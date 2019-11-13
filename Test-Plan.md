# Test1: Generality
We will test generality of the model by training and testing it on different combinations of the datasets.  It will be run with 50000 training steps.  We will use the default hyperparameters: `l2=0.1` ,`dropout_rate=0.5` ,`link_state_dim=32` ,`path_state_dim=32` ,`readout_units=256` ,`learning_rate=0.001` ,`T=8`

| Train       | Eval          |
| ------------- |:-------------:|
|  geantbw | nfsnetbw | 
| geantbw | synth50bw |
| nfsnetbw | geantbw | 
| nfsnetbw | synth50bw |
| synth50bw | nfsnetbw |
| synth50bw | geantbw | 
| geantbw + nfsnetbw | synth50bw|
| geantbw + synth50nw | nfsnetbw |
| nfsnetbw + synth50bw | geantbw|

For each, we will keep track of training and evaluation metrics:
 - label/mean
 - loss
 - Mean Absolute Error
 - Mean Relative Error
 - Prediction/mean
 - Streaming Pearson Correlation (rho)

# Test2: Hyper-parameters

For the second test, we will train the model on nfsnet and synth50, and evaluate on the geant dataset.  It will be run with 50000 training steps.  We will vary the hyper-parameters as follows:

| Name        | Description           | Changes  |
| ------------- |:-------------:| -----:|
|    L2    | Regularization Parameter | Unchanged = 0.1|
|    drop_rate  |    The drop rate for dropout regularization   | Vary from 0 to 1, by steps of 0.2  |
|  link_state_dim |   The dimension of the vector representing link state    |  Vary from 8 to 64, by powers of 2   |
| path_state_dim |  The dimension of the vector representing path state |  Vary from 8 to 64, by powers of 2 |
| readout_units | the number of units as output | Unchanged = 256|
| learning_rate | The learning rate | Unchanged = 0.001 |
| T |  | Unchanged = 8|


Keeping track of the following metrics:
 - label/mean
 - loss
 - Mean Absolute Error
 - Mean Relative Error
 - Prediction/mean
 - Streaming Pearson Correlation (rho)