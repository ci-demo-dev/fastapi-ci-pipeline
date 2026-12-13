Tests: Fixed the incorrect test assertion, removed the setting that ignored test failures, expanded the backend test suit from 10 to 58 tests, and introduced a minimum code coverage of 90%. a failed backend test now prevent the image released.

Image: Replaced the fixed docker cache key with a content-based cache key, ensuring that changes to the relevant source files, trigger a fresh image build instead of releasing an outdated verison.

Speed: Enabled dependency caching, removed unnecessary job dependencies, configured all nine browser test groups to run in parallel, reducing pipeline execution time without removing any tests. 
