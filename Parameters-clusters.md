The `clusters` parameter group determines how clusterisation should be performed in detail. This is handled by the `ClusterHandler` module in the `module/cluster.py` file. 

### `init_scheme`

This parameter is usually a list of integers, e.g. `[0, 1]`. Using this particular example, we are telling the program to perform initial clusterisation according to the `0th` clustering scheme first, then re-cluster each resulting subset using the `1st` clustering scheme afterwards. The clustering schemes corresponding to these indices are given to the `clusters` parameter group with integer keys, e.g.:
```python
	'clusters':{
		'init_scheme':[0, 1],
		...
		0:{
			'type':'func:agglomerative_clustering', 
			'n_clusters':10,
			'initial_number':20000,

			'custom': False, ## distance_matrix_func and linkage only active if True
			'distance_matrix_function':'func:distance_matrix_euclidean',
			'linkage':'complete',

			'cluster_choice_criterion':'func:smallest_max_distance_euclidean',
			'var_index':0,
			},
		...
```