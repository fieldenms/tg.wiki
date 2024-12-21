### Test conditions

Let's use a new entity, `TestActivity`, whose structure resembles that of `WorkActivity`, and which is audited.
`TestActivity` has only persistent properties. There are 67 of them and all are audited.

### Variations on test data

* 1: PK on `id`.
* 2: 1 + unique index for key members.
  * Audit entity: UNIQUE INDEX on (`auditedVersion`, `auditedEntity`).  
  * Audit-prop: UNIQUE INDEX on (`auditEntity`, `property`).  
* 3: 2 + index for `AbstractAuditProp.auditEntity`.
* 4: 2 + indices for audit-entity.
* 4.1: 4 without the index on `AbstractAuditEntity.auditEntity`.
  This was used to test a certain hypothesis, which involved a comparison with variation 4.
* 5: 3 + 4
* 6: FK on entity-typed properties of the audit-entity.
* 7: FK on `AbstractAuditProp.auditEntity`.
* 8: 6 + 7
* 9: 5 + 8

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

### Test A, Queue Model

The following table summarises the results of tests in category A.
Times are given in seconds.

Meaning of columns:
* Duration -- time to perform a save operation.
* Response -- time to process a task; starts when a task arrives, and ends when the
  coresponding save operation completes.
* Delay -- time period between the arrival of one task group and the next; is given is milliseconds.

| Title | Threads | Warmup Iters | Iters | Delay | Group Size | Duration Mean | Duration Standard deviation | Duration Min | Duration Max | Duration 10th percentile | Duration 25th percentile | Duration 50th percentile | Duration 75th percentile | Duration 90th percentile | Duration Mean [0,25] | Duration Mean [25,50] | Duration Mean [50,75] | Duration Mean [75,100] | Response Mean | Response Standard deviation | Response Min | Response Max | Response 10th percentile | Response 25th percentile | Response 50th percentile | Response 75th percentile | Response 90th percentile | Response Mean [0,25] | Response Mean [25,50] | Response Mean [50,75] | Response Mean [75,100] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TD2_1 | 10 | 300 | 50 | random(500, 5000) | random(1, 10) | 0.22245 | 0.06143 | 0.12386 | 0.45864 | 0.15308 | 0.17874 | 0.21689 | 0.25219 | 0.29321 | 0.19323 | 0.19323 | 0.19323 | 0.22245 | 0.24557 | 0.06566 | 0.13010 | 0.47749 | 0.16776 | 0.19990 | 0.23791 | 0.27448 | 0.32205 | 0.20122 | 0.20122 | 0.20122 | 0.24557 |
| TD2_1 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 0.66120 | 0.16543 | 0.16672 | 1.29241 | 0.44457 | 0.53565 | 0.66593 | 0.77449 | 0.86811 | 0.92109 | 0.92109 | 0.92109 | 0.66120 | 0.77783 | 0.20153 | 0.18197 | 1.31856 | 0.48657 | 0.62959 | 0.80512 | 0.92970 | 1.02085 | 0.92937 | 0.92937 | 0.92937 | 0.77783 |
| TD2_1 | 10 | 300 | 50 | random(500, 5000) | random(1, 25) | 0.42914 | 0.13061 | 0.15249 | 0.93229 | 0.26929 | 0.32470 | 0.43496 | 0.49905 | 0.59434 | 0.54683 | 0.54683 | 0.54683 | 0.42914 | 0.67529 | 0.22107 | 0.16000 | 1.38066 | 0.44457 | 0.50355 | 0.61305 | 0.82764 | 1.00185 | 0.56960 | 0.56960 | 0.56960 | 0.67529 |
| TD2_2 | 10 | 300 | 50 | random(500, 5000) | random(1, 10) | 1.88440 | 0.40005 | 0.45344 | 2.70279 | 1.31100 | 1.68413 | 1.98646 | 2.14418 | 2.31905 | 2.12373 | 2.12373 | 2.12373 | 1.88440 | 1.99386 | 0.46462 | 0.46073 | 3.33262 | 1.46550 | 1.74854 | 2.04744 | 2.23037 | 2.44543 | 2.12716 | 2.12716 | 2.12716 | 1.99386 |
| TD2_2 | 10 | 300 | 50 | random(500, 5000) | random(1, 25) | 2.09594 | 0.47421 | 0.84967 | 4.37532 | 1.48202 | 1.75287 | 2.11979 | 2.41381 | 2.65481 | 2.84475 | 2.84475 | 2.84475 | 2.09594 | 6.06466 | 3.76538 | 1.26641 | 15.99844 | 2.23294 | 2.70287 | 4.73117 | 9.13869 | 12.04477 | 2.85323 | 2.85323 | 2.85323 | 6.06466 |
| TD2_2 | 4 | 300 | 50 | random(500, 5000) | random(1, 25) | 1.21128 | 0.22337 | 0.65083 | 2.03800 | 0.93413 | 1.06602 | 1.20309 | 1.34439 | 1.50039 | 1.49183 | 1.49183 | 1.49183 | 1.21128 | 44.73766 | 25.98703 | 1.32049 | 89.95063 | 10.91760 | 22.58453 | 39.67883 | 70.53757 | 82.36500 | 1.49926 | 1.49926 | 1.49926 | 44.73766 |
| TD2_2 | 8 | 300 | 50 | random(500, 5000) | random(1, 25) | 1.83544 | 0.31807 | 0.97293 | 2.66672 | 1.44165 | 1.59609 | 1.81607 | 2.08172 | 2.25196 | 0.97293 | 0.97293 | 0.97293 | 1.83544 | 9.06915 | 5.48382 | 0.97556 | 22.93415 | 2.63081 | 4.96301 | 7.69721 | 12.75751 | 17.97806 | 0.97556 | 0.97556 | 0.97556 | 9.06915 |
| TD2_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 3.08561 | 0.67730 | 1.15067 | 4.33253 | 2.09990 | 2.61234 | 3.30218 | 3.63099 | 3.80978 | 1.48265 | 1.48265 | 1.48265 | 3.08561 | 3.31159 | 0.79666 | 1.17499 | 6.09311 | 2.17876 | 2.76945 | 3.52880 | 3.82954 | 4.02315 | 1.49022 | 1.49022 | 1.49022 | 3.31159 |
| TD2_2 | 50 | 300 | 50 | random(500, 5000) | random(1, 25) | 3.16714 | 0.67079 | 0.75979 | 5.58984 | 2.35628 | 2.79656 | 3.16408 | 3.54285 | 3.96311 | 2.54803 | 2.54803 | 2.54803 | 3.16714 | 3.22943 | 0.70303 | 0.77370 | 5.86904 | 2.38551 | 2.83093 | 3.22418 | 3.61134 | 4.01097 | 2.55402 | 2.55402 | 2.55402 | 3.22943 |
| TD2_2 | 10 | 300 | 50 | random(500, 5000) | random(1, 10) | 0.99655 | 0.27129 | 0.35376 | 1.71700 | 0.60858 | 0.85308 | 1.02007 | 1.16612 | 1.33236 | 1.71700 | 1.71700 | 1.71700 | 0.99655 | 1.02157 | 0.28340 | 0.35562 | 1.72596 | 0.61095 | 0.86870 | 1.03669 | 1.19727 | 1.37129 | 1.72596 | 1.72596 | 1.72596 | 1.02157 |
| TD2_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 2.34940 | 0.79637 | 0.48519 | 4.94551 | 1.35242 | 1.83976 | 2.32185 | 2.82897 | 3.46752 | 2.31774 | 2.31774 | 2.31774 | 2.34940 | 2.56046 | 0.91356 | 0.48984 | 6.49235 | 1.37703 | 1.99579 | 2.49982 | 3.13443 | 3.71042 | 2.32052 | 2.32052 | 2.32052 | 2.56046 |
| TD2_3 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 2.02565 | 0.86504 | 0.38089 | 5.51907 | 0.94209 | 1.35068 | 2.03566 | 2.44312 | 3.19072 | 1.27018 | 1.27018 | 1.27018 | 2.02565 | 2.24226 | 0.98467 | 0.39413 | 5.56269 | 0.97925 | 1.44110 | 2.21138 | 2.71073 | 3.55811 | 1.28153 | 1.28153 | 1.28153 | 2.24226 |
| TD3_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 3.61349 | 0.85724 | 0.69315 | 5.16838 | 2.31587 | 3.03671 | 3.85684 | 4.26242 | 4.53442 | 4.40403 | 4.40403 | 4.40403 | 3.61349 | 4.54478 | 1.32731 | 0.69908 | 9.79130 | 2.99657 | 3.76895 | 4.43212 | 5.19682 | 6.36373 | 4.41319 | 4.41319 | 4.41319 | 4.54478 |
| TD4.1_2 | 10 | 300 | 50 | random(500, 5000) | random(1, 10) | 1.09173 | 0.40210 | 0.36390 | 1.98150 | 0.58790 | 0.73259 | 1.09350 | 1.33109 | 1.68478 | 0.46021 | 0.46021 | 0.46021 | 1.09173 | 1.11283 | 0.40618 | 0.36581 | 1.99977 | 0.60436 | 0.75044 | 1.10939 | 1.37142 | 1.70833 | 0.46242 | 0.46242 | 0.46242 | 1.11283 |
| TD4.1_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 2.28484 | 0.88349 | 0.38756 | 4.38407 | 1.06168 | 1.55508 | 2.40170 | 2.98838 | 3.40053 | 0.85788 | 0.85788 | 0.85788 | 2.28484 | 2.71752 | 1.18123 | 0.38957 | 7.86732 | 1.08583 | 1.72809 | 2.83449 | 3.45088 | 4.16601 | 0.85994 | 0.85994 | 0.85994 | 2.71752 |
| TD4_2 | 10 | 300 | 50 | random(500, 5000) | random(1, 10) | 0.95484 | 0.30179 | 0.37919 | 2.15183 | 0.56430 | 0.71951 | 0.93805 | 1.16928 | 1.30489 | 0.45453 | 0.45453 | 0.45453 | 0.95484 | 0.97277 | 0.30994 | 0.38095 | 2.15551 | 0.56812 | 0.74069 | 0.95137 | 1.19298 | 1.32636 | 0.45635 | 0.45635 | 0.45635 | 0.97277 |
| TD4_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 2.25768 | 0.76675 | 0.38450 | 4.10739 | 1.20627 | 1.71569 | 2.21538 | 2.90543 | 3.13869 | 1.42913 | 1.42913 | 1.42913 | 2.25768 | 2.47256 | 0.96297 | 0.38683 | 5.36830 | 1.24052 | 1.77789 | 2.54089 | 3.04796 | 3.52702 | 1.43202 | 1.43202 | 1.43202 | 2.47256 |

**TestData4**. 
SQL Server crashes with 25 threads, so results could be obtained with 10 threads only.
They show that indices for audit-entity columns do not negatively affect performance, and the
opposite effect is observed.
It was hypothesised that this could be explained by too little variability in the contents of
entities being saved. 
To test this, the size of an entity pool for each entity-typed property was increased from 100 to
1000 (such pools are used to randomly select values for entity-typed properties).
It was observed that this did not have a significant effect.
Therefore, the hypothesis was rejected.

