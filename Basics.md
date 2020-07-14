For all applications, your work directory should be the Cluster_tools main folder. The default way to run a script is the following:

```
python run.py <command> <args>
```

To see a list of all available commands:

```
python run.py -h
```

A basic explanation as well as a list of arguments is available for each command using
```
python run.py <command> -h
```

### Common arguments

Common arguments given to commands include:

`-d <dataset_path>`

This tells the script to load the dataset found on the given path. Currently only .npz and .xyz (extended) are supported. Extension to arbitrary datasets with arbitrary loading functions will be implemented soon. 

`-c <clusters_path>` 

This argument allows the script to skip the clustering step and instead use pre-made clusters from a .npy file. The file must be a list of list containing the indices of each cluster. The indices must match those of the given dataset. Common usage includes re-using the clusters made from a previous command, which can be found in `/storage/<name>/cluster_indices.npy`. 