A table of hyper-parameters, what they do, and how I will change them is below:

| Name        | Description           | Changes  |
| ------------- |:-------------:| -----:|
|    L2    | Regularization Parameter | Unchanged = 0.1|
|    drop_rate  |    The drop rate for dropout regularization   | Vary from 0 to 1, by steps of 0.2  |
|  link_state_dim |   The dimension of the vector representing link state    |  Vary from 8 to 64, by powers of 2   |
| path_state_dim |  The dimension of the vector representing path state |  Vary from 8 to 64, by powers of 2 |
| readout_units | the number of units as output | Unchanged = 256|
| learning_rate | The learning rate | Unchanged = 0.001 |
| T |  | vary from 1 to 16|