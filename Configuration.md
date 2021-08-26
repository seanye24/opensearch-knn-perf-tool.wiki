The tool is configured using YAML files. There is one top level tool
configuration file tool.yml that has general tool settings along with k-NN
service specific settings in `service.yml` files.

For example, the default OpenSearch `tool.yml` is:

```yaml
test_name: opensearch_test
test_id: opensearch_index
knn_service: opensearch
service_config: config/opensearch/service.yml
dataset: dataset/data.hdf5
dataset_format: hdf5
test_parameters:
  num_runs: 10
```

and default OpenSearch `service.yml` is:

```yaml
index_spec: config/opensearch/index-spec.json
max_num_segments: 10
index_thread_qty: 1
bulk_size: 500
k: 10
```

The format of the configuration files are defined with Cerberus'
[validation schema](https://docs.python-cerberus.org/en/stable/schemas.html) and
can be found [here](link-to-schema-files).
