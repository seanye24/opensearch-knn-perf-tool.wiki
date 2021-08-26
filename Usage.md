The general syntax of the tool is:

```
python opensearch-knn-perf-tool.py --log [LOGLEVEL] <command> <configuration-options> ...

--log       log level of tool, options are: info, debug, warning, error, critical
```

The tool has three commands:

### **`test`**

```
python opensearch-knn-perf-tool.py test <tool-config-path.yml> <test-result-output-path.json>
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
python opensearch-knn-perf-tool.py diff <test-result1.json> <test-result2.json> --file [diff-output-path.json] --metadata

--file                    file path of output, outputs diff to file instead of console
--metadata                add test result metadata into the diff
--keys [key1,key2,...]    specify keys from test result to diff
```

### **`plot`** (not implemented yet)

```
python opensearch-knn-perf-tool.py plot <test-result1.json> <test-result2.json> ...
```
