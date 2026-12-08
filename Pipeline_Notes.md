Skipped tests: The test step ran only tests/crud and had continue-on-error: true .Prrof:10 tests ran and 1 failed , but the run still showed green . Fix: run all of tests/, remove continue on error, and add - failure-under=90 to the coverage step . Result: 58 tests pass, and failures now stop the pipeline

An old image is released. The cache key backend-image-v1 never changed, so the build step was skipped and the cache image was reused. Proof:runs released the same Image Id with version 1.0.0, while the code said 1.1.0. Fix: a cache key built with hashFiles(..) from the backend soirce. Result: version 1.1.0 is released with a new image ID.

The pipeline was slow. The browser tests ran as 9 groups , one at a time , after the other jobs . Fix: run them in parallel with the other jobs and split them into 4 groups. Result: 24m to about 3m with all 61 browser tests passing in both before and after.
