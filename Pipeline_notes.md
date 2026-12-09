Skipped Tests: only tests/crud  ran, with continue-on-error: true, so 1 failing test showed green. Fix: run all of /tests, remove continue-on-error, and --fail-under=90. Result:10 to 58 tests, all passing.

Old image released: the fixed cache key backend-mage-v1 skipped the build, so version 1.0.0. was released while the code said 1.1.0. Fix: a hashFiles cache key. Result:1.1.0 released with a new ImageID.

Slow pipeline: 9 browser test groups, run one at a Time. Fix: run them side-by-side with 4 groups, result 24 minutes to 2 minutes 41 seconds and all 61 browser test passing
