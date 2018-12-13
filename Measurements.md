These measurements were taken using real-world code & data. Memory measurements were taken using the `memory_profiler` gem, and time measurements using `benchmark` from the Ruby stdlib.

You can take your own measurements (time only) using `bundle exec rake bench`.

### Scenario 1
Loading 1k records + ~5k eager loaded
* ActiveRecord: 20MB, 2.1s
* OccamsRecord: 7MB, 0.6s

### Scenario 2
Loading 1k records + ~15k eager loaded
* ActiveRecord: 98MB, 11s
* OccamsRecord: 22MB, 3.5s

### Scenario 3
Loading 1k records + ~15k eager loaded, converting all rows to Hashes to force type-conversion on all values
* ActiveRecord: 355MB, 39s
* OccamsRecord: 79MB, 9s