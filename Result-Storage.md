Results will be stored in a `json` file of the following format:

```
"test_id: {
    "inputs": {
        "train_set": "name of set used for training",
        "train_set2": "name of second set used for training",
        "test_set": "names of sets used for testing",
        "num_steps": "The number of training steps",
        "L2": "L2 param value",
        "drop_rate": "Drop rate param value",
        "link_state_dim": "link_state_dim param value",
        "path_state_dim": "path_state_dim param value",
        "readout_units": "readout_units param value",
        "learning_rate": "learning_rate param value",
        "T": " T param value",
    },
    "outputs": {
        "label_mean": " The label/mean metric",
        "loss": "Eval loss",
        "mae": "Mean absolute error",
        "mre":  "Mean relative error",
        "pred_mean": "Prediction Mean",
        "rho": "Streaming Pearson Correlation"
    }
}
...
```