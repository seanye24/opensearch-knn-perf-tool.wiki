# Installation

Requirements:

- Python 3.7
- Docker

Clone the repo to your machine and install the required packages:

```
git clone https://github.com/jmazanec15/opensearch-knn-perf-tool.git
cd opensearch-knn-perf-tool
pip install -r requirements.txt
```

# Usage

The general syntax of the tool is:

```
python opensearch-knn-perf-tool.py [--log LOGLEVEL] <command> <configuration-options> ...

--log       log level of tool, options are: info, debug, warning, error, critical
```

The tool has three commands:

### **`test`**

```
python opensearch-knn-perf-tool.py test <path-to-config.yml> <path-to-output.json>
```

Running the tests locally can, unfortunately, produce unwanted noise in the test
results, so we’ve provided a Docker setup to help containerize and isolate the
process. To run the OpenSearch tests in a Docker container with the default
configuration and setup, just run:

```
docker compose --file docker/opensearch/docker-compose.yml --env-file docker/opensearch/docker-compose.env --project-directory . up
```

To customize the tool parameters, you need to modify the existing env files at
`docker/<service>/docker-compose.env` and `docker/<service>/container.env`. More
information about the Docker setup can be found [here](docker-wiki-page-link).

### **`diff`** (not implemented yet)

```
python opensearch-knn-perf-tool.py diff <test-result1.json> <test-result2.json> [--file diff-output-path.json] [--metadata] [--keys key1,key2,...]

--file        file path of output, outputs diff to file instead of console
--metadata    add test result metadata into the diff
--keys        specify keys from test result to diff
```

### **`plot`** (not implemented yet)

```
python opensearch-knn-perf-tool.py plot <test-result1.json> <test-result2.json> ...
```

# Configuration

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

## Tests

A key aspect of the performance tool is the ability to run consistent, accurate
tests against OpenSearch, NMSLIB, and any potential k-NN service. Some of the
terminology that this tool uses:

- **Step / Test Step**: A single action made against a k-NN service. This could
  include making a single bulk index request to OpenSearch, refreshing the
  index, or creating an NMSLIB index. A _step_ generally cannot be decomposed
  into smaller units. A _step_ can be profiled by measuring the time before and
  after the step.
- **Measure**: A statistic or measure such `time_took` or `memory_used`.
- **Step Measure**: A _measure_ about a single step. These are often related to
  key performance indicators (KPI).
- **Test Measure**: A statistic or measure about a test. Like a _step measure_,
  this could be `time_took` or `memory_used` but over the entire test, instead
  of a single step. These are often related to key performance indicators (KPI).
  Calculated by aggregating the _measures_ of the test’s respective steps.
- **Test**: A collection of steps. A _test_ can be profiled by
  adding/aggregating the measures of its steps. A _test_ is a general process
  intended to be profiled such indexing or querying in OpenSearch but can be
  decomposed into smaller units.
- **Run / Test Run:** An execution of a single _Test_. A user may want multiple
  runs of a _Test_ to validate a hypothesis across a larger sample size of
  results.

We provide a [Step interface](link-to-Step-interface-code) that generalizes the
functionality of a Step, so to create a Step, you would create a subclass of
Step and add the step specific logic. We have provided some example Steps for
OpenSearch and NMSLIB that represent some common actions that should be used as
templates for implementing a new Step.

We also provide a [Test interface](link-to-Test-interface-code) that generalizes
the functionality of a Test. A test is simply a collection of Steps, so when
defining a new Test, you implement the base interface, then define its steps and
optionally override the pre-test setup and post-test cleanup actions.

All tests are given a unique `test_id` string, described in a
[factory function](link-to-factory-function). A user specifies the `test_id` in
the `tool.yml` file.

## Docker

Running the tests on any machine can be hard to configure consistently and may
produce noisy test results, so it’s a good idea to package the performance tool
into a [container](https://www.docker.com/resources/what-container). There are
different containerization options, but we’ve gone with
[Docker](https://www.docker.com/).

We provide a Docker image for each k-NN service. The Dockerfiles can be found at
`docker/<service>/Dockerfile`.

Each image comes with an accompanying `docker-compose.yml` at
`docker/<service>/docker-compose.yml`.

To customize the docker compose settings, we provide an `.env` file at
`docker/<service>/docker-compose.env`. For example, the default OpenSearch
`docker-compose.env` is:

<!-- prettier-ignore-start -->
```env
IMAGE_NAME=okpt/opensearch
IMAGE_PATH=docker/opensearch/Dockerfile
CONTAINER_ENV_PATH=docker/opensearch/container.env
OPENSEARCH_STARTUP_CONFIG_PATH=config/opensearch/opensearch.yml
```
<!-- prettier-ignore-end -->

To customize the performance tool, there is an `.env` file at
`docker/<service>/container.env`. For example, the default OpenSearch
`container.env` is:

<!-- prettier-ignore-start -->
```env
OKPT_COMMAND=test
OKPT_CONFIG_PATH=config/opensearch/tool.yml
OKPT_OUTPUT_PATH=output/opensearch-index.json
OKPT_LOG_LEVEL=info
```
<!-- prettier-ignore-end -->

The entire Docker setup looks something like: [[/images/docker.png|ALT TEXT]]
