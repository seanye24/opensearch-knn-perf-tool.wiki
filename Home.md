Welcome to the `opensearch-knn-perf-tool` wiki! The wiki is intended to help you install, setup, and run the performance tool. The tool is designed for running regression tests against the k-NN OpenSearch plugin and the various k-NN libraries that it utilizes (at the moment just NMSLIB).

# Terminology

Since the tool and the OpenSearch k-NN plugin are quite specialized, here is some important terminology that’ll be helpful when browsing the wiki and source code.

- **k-NN (k-nearest neighbors)**: A classification method that searches for vectors given a query vector and distance metric
- **OpenSearch k-NN Performance Tool / Performance Tool / Testing Tool / Tool**: The python library/executable
- **OpenSearch**: A community-driven, open source fork of Elasticsearch and Kibana
- **k-NN library**: A library that provides k-NN algorithms, for example, NMSLIB
- **k-NN service**: Any k-NN library or OpenSearch, which uses k-NN libraries to power its k-NN
- **NMSLIB**: A library that provides a fast implementation of HNSW (an approximate k-NN algorithm)
