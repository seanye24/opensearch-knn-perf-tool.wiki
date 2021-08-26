A key aspect of the performance tool is the ability to run consistent, accurate tests against OpenSearch, NMSLIB, and any potential k-NN service. Some of the terminology that this tool uses:

- **Step / Test Step**: A single action made against a k-NN service. This could include making a single bulk index request to OpenSearch, refreshing the index, or creating an NMSLIB index. A _step_ generally cannot be decomposed into smaller units. A _step_ can be profiled by measuring the time before and after the step.
- **Measure**: A statistic or measure such `time_took` or `memory_used`.
- **Step Measure**: A _measure_ about a single step. These are often related to key performance indicators (KPI).
- **Test Measure**: A statistic or measure about a test. Like a _step measure_, this could be `time_took` or `memory_used` but over the entire test, instead of a single step. These are often related to key performance indicators (KPI). Calculated by aggregating the _measures_ of the test’s respective steps.
- **Test**: A collection of steps. A _test_ can be profiled by adding/aggregating the measures of its steps. A _test_ is a general process intended to be profiled such indexing or querying in OpenSearch but can be decomposed into smaller units.
- **Run / Test Run:** An execution of a single _Test_. A user may want multiple runs of a _Test_ to validate a hypothesis across a larger sample size of results.

We provide a [Step interface](link-to-Step-interface-code) that generalizes the functionality of a Step, so to create a Step, you would create a subclass of Step and add the step specific logic. We have provided some example Steps for OpenSearch and NMSLIB that represent some common actions that should be used as templates for implementing a new Step.

We also provide a [Test interface](link-to-Test-interface-code) that generalizes the functionality of a Test. A test is simply a collection of Steps, so when defining a new Test, you implement the base interface, then define its steps and optionally override the pre-test setup and post-test cleanup actions.

All tests are given a unique `test_id` string, described in a [factory function](link-to-factory-function). A user specifies the `test_id` in the `tool.yml` file.
