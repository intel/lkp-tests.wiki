# Pack
This step is to prepare the test environment such as building the test suite, installing necessary dependencies and etc. It generates ${test_suite}.cgz by below scripts
```bash
pack/${test_suite}
distro/depends/${test_suite}-dev
distro/depends/${test_suite}
```
## Pack Test Suite
A test suite specific script is required to generate the cgz, which is added at pack/${test_suite}. This typically does steps like download the source, build the source and install necessary files to cgz, e.g. [pack/hwsim](../blob/master/pack/hwsim).
Meanwhile, a dependency description file is needed if there's any dependencies required when building the source, which is added at distro/depends/${test_suite}, e.g. [distro/depends/hwsim-dev](../blob/master/distro/depends/hwsim-dev). The packing system will install necessary dependencies according to it before running the pack code.
## Runtime Dependencies
Another dependency description file is used for runtime, which is added at distro/depends/${test_suite}, e.g. [distro/depends/hwsim](../blob/master/distro/depends/hwsim).
# Initial Job File
A job file is in the yaml format to describe the properties of a job. Usually we have one default yaml for each of the test suite, e.g [jobs/hwsim.yaml](../blob/master/distro/jobs/hwsim.yaml).
```bash
$ cat > jobs/${test_suite}.yaml
testcase: ${test_suite}
${test_suite}:
[CTRL+D]
```
We then can use lkp install to verify the pack step.
```bash
$ lkp install jobs/${test_suite}.yaml
```