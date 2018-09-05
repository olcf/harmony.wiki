# What
**Harmony** is a Harness Monitoring System for the OLCF acceptance test harness.

# Goals
Harmony has three major goals:
1. **Monitor** : Ensure that every intended acceptance testcase is somewhere in the queue
2. **Record**  : Collect and store results from jobs launched by the harness in a database for ease of future querying and reporting
3. **Display** : Display job statuses, current pass rate, failures, etc on demand

## Monitor
* _FIXME:_ Need a way to get the list of test cases
* For every testcase, find the `JobID` of that test case, and check the status of the job
    * if the job is neither `Running` or `Pending`, trigger `notification`
    * `JobID` can be found in `<Application>/<Testcase>/Status/<TestID>/job_id.txt`
