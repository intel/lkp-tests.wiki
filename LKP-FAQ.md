# Contents
- [General Questions](#general-questions)
  - [Is there a way not to trigger kbuild tests on a specific branch?](#is-there-a-way-not-to-trigger-kbuild-tests-on-a-specific-branch) 

# General Questions
## Is there a way not to trigger kbuild tests on a specific branch
LKP maintains the configurations for each [Repo](https://github.com/intel/lkp-tests/tree/master/repo/linux), there's a item named "blacklist_branch" which defines the blacklisted branches, and details can be found in [Repo Spec](https://github.com/intel/lkp-tests/wiki/Repo-Spec), besides, if you don't want the bot test a branch quickly, please use the following naming conventions when pushing branches: `".*experimental.*"` or `".*dont-build"`.