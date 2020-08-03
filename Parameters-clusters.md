The `clusters` parameter group determines how clusterisation should be performed in detail. This is handled by the `ClusterHandler` module in the `module/cluster.py` file. 

###  `init_scheme`

This parameter is usually a list of integers, e.g. `[0, 1]`. Using this particular example, we are telling the program to perform initial clusterisation according to the `0th` clustering scheme first, then re-cluster each resulting subset using the `1st` clustering scheme afterwards. The clustering schemes corresponding to these indices are given to the `clusters` parameter group with integer keys, e.g.:
```python
	'clusters':{
		'init_scheme':[0, 1],
		...
		0:{
			'type':'func:agglomerative_clustering', 
			'n_clusters':10,
			...
			},
		...
```
Here, the first step of the initial clustering scheme is an agglomerative clustering step creating 10 clusters, as given by the `0` parameter of the `clusters` group. 

###  `Clustering schemes`

Many different clustering schemes are possible and can be user-defined by adding functions to the `funcs/cluster.py` file. We will outline here the 2 main algorithms and their parameters, *KMeans* and *agglomerative clustering*. Many of the most important parameters are shared and are described below:

####  `type`

The `type` parameter requires a function as an input. This function is the core of the clustering scheme and it explicitly uses all the other parameters given in the scheme. Examples of such functions are `agglomerative_clustering` and `kmeans_cluster` in the `funcs/cluster.py` file. To define your own custom clustering function, use one of those as a reference. The skeleton of a clustering function is the following:
```python
def clustering_function(self, indices, clustering_index):
	parameters = self.para['clusters'][cluster_index]
	data = self.vars[para['var_index']

	if indices is not None:
		data = data[indices]

	... # perform clustering 

	return cluster_indices
```
