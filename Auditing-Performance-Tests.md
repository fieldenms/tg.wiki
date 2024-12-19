### Test conditions

Let's use a new entity, `TestActivity`, whose structure resembles that of `WorkActivity`, and which is audited.
`TestActivity` has only persistent properties. There are 67 of them and all are audited.

### Variations on test data

1. PK on `id`.
2. 1 + unique index for key members.
   * Audit entity: UNIQUE INDEX on (`auditedVersion`, `auditedEntity`).  
   * Audit-prop: UNIQUE INDEX on (`auditEntity`, `property`).  
3. 2 + FKs.
   * Audit entity: FK on entity-typed properties.
   * Audit prop: FK on `auditEntity`.
4. 3 + indices.

These are referred to as `TestDataN` with `N` varying.

### Test models

* Batch model: operations are performed in batches over `n` iterations.
  A batch involves running `k` threads, each performing one operation.
  E.g., if `n = 100`, `k = 10`, then each of the 10 threads saves a new entity, and a batch
  completes when all threads complete.
* Queue model: a server-client simulation.
  There is a server with a thread pool of size `k`.
  The main thread simulates concurrent users by generating `n` concurrent tasks and scheduling them
  for execution.
  Such groups of tasks are generated every `m` seconds.
  Values for `n` and `m` are sampled randomly.

  For example:
  1. 3 tasks arrive after 0.5 seconds.
  2. 7 tasks arrive after 2 seconds.

  The simulation ends after a certain number of iterations (i.e., generations).

### Test categories

* Test A: saving a new entity
* Test B: saving a modified entity

### Interpreting results

*Note*: 1E9 in nanoseconds = 1 second.

Interpreting results:
* `Mean [x,y]` represents an arithmetical mean on a subrange of values from `x%` to `y%`.
  The values in a range are ordered chronologically by their recorded time.
  This information can be used to estimate the effects of database operations that happened prior to
  the range start.
  For exampe, the first value in the range `[75,100]` is recorded after 75% of operations were
  performed.

Format of test titles: `TD{n}_{m}{suffix}?`
* `TD{n}` is the test data variant, where `{n}` is a variable.
* `{m}` identifies the variant of auditing:
  * 1: auditing is disabled.
  * 2: auditing is enabled.
  * 3: auditing is enabled without audit-props.
* `{suffix}?` is an optional suffix:
  * `_vt`: a test is using virtual threads.
  * `_vt_c`: a test is using virtual threads and a concurrent version of the meta-property factory
    (see https://github.com/fieldenms/tg/commit/a5214f2dcb02e6d02fa141ddf4695f29d0b3ea80).

### Test A, Batch model

The following table summarises the results of tests in category A.
Times are given in seconds.

| Title | Threads | Tasks | Warmup Iters | Iters | Mean | Standard deviation | Min | Max | 10th percentile | 25th percentile | 50th percentile | 75th percentile | 90th percentile | Mean [0,25] | Mean [25,50] | Mean [50,75] | Mean [75,100] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TD2_1 | 10 | 10 | 30 | 100 | 0.28688 | 0.06790 | 0.20001 | 0.56952 | 0.22879 | 0.23922 | 0.26035 | 0.31787 | 0.38722 | 0.31509 | 0.31509 | 0.31509 | 0.28688 |
| TD2_1 | 25 | 25 | 30 | 100 | 0.73867 | 0.16826 | 0.37097 | 1.73597 | 0.57359 | 0.61944 | 0.68875 | 0.83172 | 0.98813 | 0.59423 | 0.59423 | 0.59423 | 0.73867 |
| TD2_1 | 50 | 50 | 10 | 40 | 1.14478 | 0.23861 | 0.44465 | 1.88860 | 0.83061 | 0.96533 | 1.14153 | 1.32059 | 1.45462 | 0.95782 | 0.95782 | 0.95782 | 1.14478 |
| TD2_1 | 100 | 100 | 10 | 30 | 1.60036 | 0.53333 | 0.42990 | 3.21784 | 0.85204 | 1.12232 | 1.63244 | 2.02664 | 2.23987 | 0.61623 | 0.61623 | 0.61623 | 1.60036 |
| TD2_1 | 1 | 1 | 30 | 100 | 0.16112 | 0.03921 | 0.11085 | 0.26826 | 0.12114 | 0.13161 | 0.14282 | 0.19376 | 0.22759 | 0.16055 | 0.16055 | 0.16055 | 0.16112 |
| TD2_1_vt_c | 10 | 10 | 30 | 100 | 0.32619 | 0.07905 | 0.16858 | 0.57899 | 0.23803 | 0.26296 | 0.30933 | 0.38002 | 0.44432 | 0.34726 | 0.34726 | 0.34726 | 0.32619 |
| TD2_2 | 10 | 10 | 30 | 100 | 2.36215 | 0.22345 | 1.41063 | 3.17053 | 2.10375 | 2.21166 | 2.37907 | 2.51399 | 2.60570 | 2.11482 | 2.11482 | 2.11482 | 2.36215 |
| TD1_2 | 10 | 10 | 30 | 100 | 2.34165 | 0.22923 | 1.51283 | 2.88804 | 2.03568 | 2.16540 | 2.40063 | 2.51221 | 2.59121 | 2.35229 | 2.35229 | 2.35229 | 2.34165 |
| TD2_2 | 25 | 25 | 20 | 80 | 3.61950 | 0.26193 | 1.72217 | 4.18076 | 3.37387 | 3.51762 | 3.64727 | 3.76655 | 3.88753 | 3.20549 | 3.20549 | 3.20549 | 3.61950 |
| TD2_2 | 50 | 50 | 10 | 40 | 5.32332 | 1.43829 | 2.29621 | 9.81939 | 3.93199 | 4.16907 | 4.66365 | 6.81549 | 7.29864 | 4.04481 | 4.04481 | 4.04481 | 5.32332 |
| TD2_2 | 100 | 100 | 10 | 30 | 7.95757 | 3.12549 | 2.18205 | 13.16977 | 3.97068 | 4.30568 | 8.07762 | 11.46172 | 12.10003 | 4.10329 | 4.10329 | 4.10329 | 7.95757 |
| TD2_2 | 1 | 1 | 30 | 100 | 0.50852 | 0.10945 | 0.40022 | 0.81107 | 0.41373 | 0.42971 | 0.45203 | 0.57366 | 0.70481 | 0.48073 | 0.48073 | 0.48073 | 0.50852 |
| TD2_2_vt | 10 | 10 | 30 | 100 | 2.47672 | 0.41191 | 0.96604 | 3.26253 | 1.92406 | 2.22002 | 2.54456 | 2.79492 | 2.94500 | 2.93718 | 2.93718 | 2.93718 | 2.47672 |
| TD2_2_vt | 50 | 50 | 15 | 40 | 4.97231 | 3.44457 | 0.89725 | 14.15482 | 1.80197 | 2.21589 | 3.70587 | 6.76283 | 11.17395 | 3.89528 | 3.89528 | 3.89528 | 4.97231 |
| TD2_2_vt | 25 | 25 | 20 | 80 | 4.23331 | 1.69327 | 0.86676 | 7.63850 | 1.96726 | 2.81508 | 4.22246 | 5.69017 | 6.52687 | 4.97275 | 4.97275 | 4.97275 | 4.23331 |
| TD2_2_vt_c | 10 | 10 | 30 | 100 | 2.49965 | 0.40549 | 0.94536 | 3.19572 | 1.94852 | 2.24538 | 2.57026 | 2.81630 | 2.97127 | 2.59161 | 2.59161 | 2.59161 | 2.49965 |
| TD2_3 | 10 | 10 | 30 | 100 | 0.81429 | 0.18245 | 0.57962 | 1.57477 | 0.65514 | 0.69057 | 0.74268 | 0.89488 | 1.10182 | 0.72717 | 0.72717 | 0.72717 | 0.81429 |
| TD2_3 | 25 | 25 | 20 | 80 | 2.05373 | 0.26340 | 1.36312 | 3.25692 | 1.77710 | 1.87048 | 2.00373 | 2.18410 | 2.40306 | 2.60058 | 2.60058 | 2.60058 | 2.05373 |
| TD2_3 | 50 | 50 | 10 | 40 | 3.43335 | 0.89213 | 1.93899 | 5.78285 | 2.35051 | 2.58625 | 3.37910 | 4.17824 | 4.57786 | 3.29293 | 3.29293 | 3.29293 | 3.43335 |
| TD2_3 | 100 | 100 | 10 | 30 | 5.46097 | 2.03747 | 1.87716 | 9.30651 | 2.50117 | 3.35214 | 5.50278 | 7.28700 | 7.90574 | 2.22647 | 2.22647 | 2.22647 | 5.46097 |
| TD2_3 | 1 | 1 | 30 | 100 | 0.36391 | 0.10063 | 0.26340 | 0.61026 | 0.28282 | 0.29233 | 0.31825 | 0.43407 | 0.55913 | 0.33696 | 0.33696 | 0.33696 | 0.36391 |

**Test `TD1_2`**.
With 100 threads some threads have to wait longer. 
The measured times are evenly distributed between threads in the range [2s, 13s].

**TestData1**.
This test data variation does not include an index for key members of audit types, which is expected
to speed up insertions as there is no index to maintain.
However, the current implementation of `PersistentEntitySaver` guards against saving a duplicate
entity by issuing a query that searches by the key of the entity being saved.
Absence of an index for key members thus leads to worse performance.
Therefore, the mentioned guard code in `PersistentEntitySaver` was temporarily removed.

Test `TD1_2` shows that with this variation throughput is a bit higher, but not significantly.

**Virtual threads**.
* CPU is doing less work.
* Measured times are very similar to those measured without virtual threads.

