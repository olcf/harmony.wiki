# What
**Harmony** is a Harness Monitoring System for the OLCF acceptance test harness.

# Goals
Harmony has three major goals:
1. **Monitor** : Ensure that every intended acceptance testcase is somewhere in the queue
2. **Record**  : Collect and store results from jobs launched by the harness in a database for ease of future querying and reporting
3. **Display** : Display job statuses, current pass rate, failures, etc on demand

## Monitor
* Runs as a background process that wakes every `n` minute  
* _FIXME:_ Need a way to get the list of test cases
* For every testcase, find the `JobID` of that test case, and check the status of the job
    * `JobID` can be found in `App/<Application>/<Testcase>/Status/latest/job_id.txt`
    * if `JobID` does not exist, trigger `notification`
    * if the job is neither `Running` or `Pending`, check whether `job_status.txt` exists, otherwise trigger `notification`
    * _FIXME_: Need to deal with corner case of a testcase initially run from terminal

## Infrastucture
* `source rgt_environmental_variables.bash.x` should be done prior to starting Harmony session
* We need to add a unique `SESSION_TAG` or something similar (or automatically generated in `rgt_environmental_variables.bash.x`)
