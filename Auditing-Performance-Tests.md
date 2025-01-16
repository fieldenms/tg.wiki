### Test conditions

Let's use a new entity, `TestActivity`, whose structure resembles that of `WorkActivity`, and which is audited.
`TestActivity` has only persistent properties. There are 67 of them and all are audited.

### Variations on test data

* TestData1: PK on `id`.
* TestData2: 1 + unique index for key members.
  * Audit entity: UNIQUE INDEX on (`auditedVersion`, `auditedEntity`).  
  * Audit-prop: UNIQUE INDEX on (`auditEntity`, `property`).  
* TestData3: 2 + index for `AbstractAuditProp.auditEntity`.
* TestData4: 2 + indices for audit-entity.
* 4.1: 4 without the index on `AbstractAuditEntity.auditEntity`.
  This was used to test a certain hypothesis, which involved a comparison with variation 4.
* TestData5: 3 + 4
* TestData6: 2 + FK on entity-typed properties of the audit-entity.
* TestData7: FK on `AbstractAuditProp.auditEntity`.
* TestData8: 6 + 7
* TestData9: 5 + 8
* TestData10: audit-entity with 2 partitions on `auditDate`:
  * Partition 1: 1071626 records.
  * Partition 2: 46408 records.
  non-aligned indices for audit-entity; indices for audit-prop entity.
* TestData11: audit-entity with 2 partitions on `auditDate`:
  * Partition 1: 1071626 records.
  * Partition 2: 46408 records.
  aligned indices for audit-entity; indices for audit-prop entity.
* TestData12:
  * Audit-entity with 2 partitions on `auditDate`:
    * Partition 1: 1071626 records.
    * Partition 2: 46408 records.
    * non-aligned indices.
  * Audit-prop with a partition for each property.
    * non-aligned index on (`auditEntity`) in audit-prop entity.
* TestData13:
  * audit-prop entity with a partition for each property;
  * non-aligned index on (`auditEntity`) in audit-prop entity.


These are referred to as `TestDataN` with `N` varying.

### Variations on audit-entity configurations

`AuditConfig0`:
* 1 audit-entity.
* Audit-entity 1 has 1,118,030 records.

`AuditConfig1`:
* 2 audit-entities with change history:
  * Add property `prop1 : String`.
* Audit-entity 2 has 1,118,030 records.
* Audit-entity 1 has 1,118,030 records.

`AuditConfig2`:
* 10 audit-entities with change history:
  1. Add `b1 : boolean`, add `b2 : boolean`.
  2. Add `person1 : Person`.
  3. Remove `b2 : boolean`.
  4. Add `string1 : String`, add `date1 : Date`.
  5. Add `rotable1 : Rotable`, `person2: Person`.
  6. Remove `person1 : Person`.
  7. Add `string2 : String`, `date2 : Date`.
  8. Add `service1 : Service`.
  9. Remove `string1 : String`.
* Each audit-entity has ~111k records.

These are referred to as `AuditConfigN` with `N` varying.

If no configuration is explicitly mentioned, then `AuditConfig0` should be assumed.

### Insertion tests

#### Test models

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

#### Test categories

* Test A: saving a new entity
* Test B: saving a modified entity

#### Interpreting results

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

#### Test A, Batch model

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

#### Test A, Queue Model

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

Below is another table containing results of performance tests peformed on a different date than
those in the table above.
The two tables should be viewed independently, their contents should not be compared.

| Title | Threads | Warmup Iters | Iters | Delay | Group Size | Duration Mean | Duration Standard deviation | Duration Min | Duration Max | Duration 10th percentile | Duration 25th percentile | Duration 50th percentile | Duration 75th percentile | Duration 90th percentile | Duration Mean [0,25] | Duration Mean [25,50] | Duration Mean [50,75] | Duration Mean [75,100] | Response Mean | Response Standard deviation | Response Min | Response Max | Response 10th percentile | Response 25th percentile | Response 50th percentile | Response 75th percentile | Response 90th percentile | Response Mean [0,25] | Response Mean [25,50] | Response Mean [50,75] | Response Mean [75,100] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TD2_1 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 0.41443 | 0.15398 | 0.13295 | 0.92271 | 0.21465 | 0.28878 | 0.42168 | 0.51676 | 0.60475 | 0.57616 | 0.57616 | 0.57616 | 0.41443 | 0.47025 | 0.17404 | 0.14517 | 0.99374 | 0.24630 | 0.32592 | 0.48289 | 0.58564 | 0.68407 | 0.58496 | 0.58496 | 0.58496 | 0.47025 |
| TD2_2 | 10 | 300 | 50 | random(500, 5000) | random(1, 10) | 0.99655 | 0.27129 | 0.35376 | 1.71700 | 0.60858 | 0.85308 | 1.02007 | 1.16612 | 1.33236 | 1.71700 | 1.71700 | 1.71700 | 0.99655 | 1.02157 | 0.28340 | 0.35562 | 1.72596 | 0.61095 | 0.86870 | 1.03669 | 1.19727 | 1.37129 | 1.72596 | 1.72596 | 1.72596 | 1.02157 |
| TD2_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 1.91310 | 0.68265 | 0.43501 | 3.34162 | 0.93182 | 1.43091 | 1.85755 | 2.57080 | 2.77023 | 1.34630 | 1.34630 | 1.34630 | 1.91310 | 2.09461 | 0.76708 | 0.44173 | 4.40445 | 0.97894 | 1.51892 | 2.04786 | 2.72568 | 3.01338 | 1.35675 | 1.35675 | 1.35675 | 2.09461 |
| TD2_2 | 50 | 300 | 50 | random(500, 5000) | random(1, 50) | 4.81148 | 1.47248 | 0.45411 | 8.77738 | 2.61142 | 3.85745 | 4.86124 | 5.79147 | 6.65562 | 2.40341 | 2.40341 | 2.40341 | 4.81148 | 13.46868 | 7.32214 | 0.46153 | 29.25869 | 2.77173 | 6.22160 | 15.28299 | 19.61109 | 21.79947 | 2.41181 | 2.41181 | 2.41181 | 13.46868 |
| TD2_2 | 1 | 100 | 200 | random(500, 5000) | random(1, 1) | 0.50370 | 0.09033 | 0.41386 | 0.76917 | 0.43817 | 0.44707 | 0.46527 | 0.51296 | 0.64976 | 0.60345 | 0.60345 | 0.60345 | 0.50370 | 0.51166 | 0.09053 | 0.41684 | 0.77618 | 0.44549 | 0.45504 | 0.47336 | 0.52061 | 0.65707 | 0.61129 | 0.61129 | 0.61129 | 0.51166 |
| TD3_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 2.01663 | 0.63461 | 0.52473 | 3.62835 | 1.02860 | 1.54072 | 2.17950 | 2.49150 | 2.70922 | 2.34737 | 2.34737 | 2.34737 | 2.01663 | 2.21341 | 0.76424 | 0.53142 | 4.93130 | 1.08658 | 1.66090 | 2.33974 | 2.63847 | 3.03559 | 2.35880 | 2.35880 | 2.35880 | 2.21341 |
| TD41_2 | 10 | 300 | 50 | random(500, 5000) | random(1, 10) | 1.09173 | 0.40210 | 0.36390 | 1.98150 | 0.58790 | 0.73259 | 1.09350 | 1.33109 | 1.68478 | 0.46021 | 0.46021 | 0.46021 | 1.09173 | 1.11283 | 0.40618 | 0.36581 | 1.99977 | 0.60436 | 0.75044 | 1.10939 | 1.37142 | 1.70833 | 0.46242 | 0.46242 | 0.46242 | 1.11283 |
| TD41_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 2.28484 | 0.88349 | 0.38756 | 4.38407 | 1.06168 | 1.55508 | 2.40170 | 2.98838 | 3.40053 | 0.85788 | 0.85788 | 0.85788 | 2.28484 | 2.71752 | 1.18123 | 0.38957 | 7.86732 | 1.08583 | 1.72809 | 2.83449 | 3.45088 | 4.16601 | 0.85994 | 0.85994 | 0.85994 | 2.71752 |
| TD4_2 | 10 | 300 | 50 | random(500, 5000) | random(1, 10) | 0.95484 | 0.30179 | 0.37919 | 2.15183 | 0.56430 | 0.71951 | 0.93805 | 1.16928 | 1.30489 | 0.45453 | 0.45453 | 0.45453 | 0.95484 | 0.97277 | 0.30994 | 0.38095 | 2.15551 | 0.56812 | 0.74069 | 0.95137 | 1.19298 | 1.32636 | 0.45635 | 0.45635 | 0.45635 | 0.97277 |
| TD4_2 | 1 | 100 | 200 | random(500, 5000) | random(1, 1) | 0.50905 | 0.08825 | 0.41432 | 0.76518 | 0.44033 | 0.45124 | 0.46439 | 0.55265 | 0.64619 | 0.52420 | 0.52420 | 0.52420 | 0.50905 | 0.51680 | 0.08879 | 0.41686 | 0.77875 | 0.44743 | 0.45908 | 0.47286 | 0.56068 | 0.65431 | 0.53483 | 0.53483 | 0.53483 | 0.51680 |
| TD4_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 2.09603 | 0.68250 | 0.43460 | 3.79040 | 1.19129 | 1.56180 | 2.13529 | 2.65858 | 2.93415 | 2.53214 | 2.53214 | 2.53214 | 2.09603 | 2.42586 | 0.88742 | 0.44900 | 6.31004 | 1.26631 | 1.74869 | 2.46637 | 2.98985 | 3.54995 | 2.54299 | 2.54299 | 2.54299 | 2.42586 |
| TD5_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 1.99472 | 0.65685 | 0.46507 | 4.84908 | 1.08003 | 1.50303 | 2.04433 | 2.43371 | 2.75323 | 2.03524 | 2.03524 | 2.03524 | 1.99472 | 2.19400 | 0.80099 | 0.47269 | 5.03370 | 1.14301 | 1.65556 | 2.19279 | 2.60445 | 3.27640 | 2.03834 | 2.03834 | 2.03834 | 2.19400 |
| TD5_2 | 50 | 300 | 50 | random(500, 5000) | random(1, 25) | 2.06247 | 1.06431 | 0.46379 | 6.61832 | 1.03743 | 1.48971 | 1.86747 | 2.32781 | 3.15838 | 0.78325 | 0.78325 | 0.78325 | 2.06247 | 2.12976 | 1.11385 | 0.47723 | 6.83157 | 1.04901 | 1.53187 | 1.92210 | 2.41921 | 3.19127 | 0.78713 | 0.78713 | 0.78713 | 2.12976 |
| TD5_2 | 50 | 300 | 50 | random(500, 5000) | random(1, 50) | 5.13454 | 1.38406 | 1.37346 | 9.16762 | 3.23145 | 4.45829 | 5.07837 | 5.91884 | 7.01361 | 1.49213 | 1.49213 | 1.49213 | 5.13454 | 13.12611 | 6.88219 | 1.39676 | 27.75254 | 3.65286 | 6.14092 | 14.49635 | 19.11821 | 21.69444 | 1.50018 | 1.50018 | 1.50018 | 13.12611 |
| TD6_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 1.85433 | 0.55401 | 0.42814 | 2.94196 | 1.03667 | 1.47993 | 1.95208 | 2.19146 | 2.60441 | 2.28251 | 2.28251 | 2.28251 | 1.85433 | 1.96692 | 0.60182 | 0.43533 | 3.46068 | 1.07631 | 1.56610 | 2.03751 | 2.31270 | 2.79917 | 2.29016 | 2.29016 | 2.29016 | 1.96692 |
| TD7_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 2.00165 | 0.65993 | 0.47691 | 3.67193 | 1.04696 | 1.52027 | 2.02787 | 2.54816 | 2.86524 | 0.55713 | 0.55713 | 0.55713 | 2.00165 | 2.16114 | 0.76931 | 0.48356 | 4.46787 | 1.07116 | 1.59833 | 2.15832 | 2.71775 | 3.21068 | 0.56932 | 0.56932 | 0.56932 | 2.16114 |
| TD9_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 2.11021 | 0.68284 | 0.43815 | 4.62987 | 1.17165 | 1.66020 | 2.13156 | 2.56238 | 3.00604 | 1.89079 | 1.89079 | 1.89079 | 2.11021 | 2.60402 | 1.14086 | 0.44524 | 7.77706 | 1.23651 | 1.88714 | 2.49552 | 3.13353 | 3.94732 | 1.90114 | 1.90114 | 1.90114 | 2.60402 |
| TD10_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 1.97325 | 0.60379 | 0.44291 | 3.13974 | 1.13632 | 1.47864 | 2.04304 | 2.47729 | 2.75245 | 2.13765 | 2.13765 | 2.13765 | 1.97325 | 2.11674 | 0.61392 | 0.44898 | 3.21201 | 1.22399 | 1.64216 | 2.17461 | 2.66256 | 2.87280 | 2.14017 | 2.14017 | 2.14017 | 2.11674 |
| TD12_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 1.90106 | 0.71306 | 0.44055 | 3.38301 | 0.96863 | 1.26036 | 1.89072 | 2.52243 | 2.81731 | 3.29192 | 3.29192 | 3.29192 | 1.90106 | 2.04752 | 0.78403 | 0.44748 | 4.53650 | 1.00037 | 1.34646 | 2.06364 | 2.74412 | 3.00817 | 3.29913 | 3.29913 | 3.29913 | 2.04752 |


**Indices for audit data**. 
It was observed that indices for columns in audit tables have insignificant effect on performance.
It was hypothesised that this could be explained by too little variability in the contents of
entities being saved. 
To test this, the size of an entity pool for each entity-typed property was increased from 100 to
1000 (such pools are used to randomly select values for entity-typed properties).
It was observed that this did not have a significant effect.
Therefore, the hypothesis was rejected.

**Foreign Key constraints for audit data**.
It was observed that FKs affect performance less than indices.

**Table partitioning**.
No significant effect on performance is observed.

#### Test B, Queue Model

Meaning of columns:
* Mods -- average number of modified properties for a save operation.

| Title | Threads | Warmup Iters | Iters | Delay | Group Size | Mods | Duration Mean | Duration Standard deviation | Duration Min | Duration Max | Duration 10th percentile | Duration 25th percentile | Duration 50th percentile | Duration 75th percentile | Duration 90th percentile | Duration Mean [0,25] | Duration Mean [25,50] | Duration Mean [50,75] | Duration Mean [75,100] | Response Mean | Response Standard deviation | Response Min | Response Max | Response 10th percentile | Response 25th percentile | Response 50th percentile | Response 75th percentile | Response 90th percentile | Response Mean [0,25] | Response Mean [25,50] | Response Mean [50,75] | Response Mean [75,100] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TD2_1 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 2 | 0.19542 | 0.07769 | 0.04718 | 0.63357 | 0.10027 | 0.14740 | 0.19155 | 0.22684 | 0.30262 | 0.26928 | 0.26928 | 0.26928 | 0.19542 | 0.20397 | 0.07790 | 0.06468 | 0.63389 | 0.11514 | 0.15849 | 0.19708 | 0.23373 | 0.31122 | 0.27139 | 0.27139 | 0.27139 | 0.20397 |
| TD2_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 2 | 0.51252 | 0.19105 | 0.09275 | 1.06921 | 0.27195 | 0.38137 | 0.49300 | 0.63289 | 0.77870 | 0.71103 | 0.71103 | 0.71103 | 0.51252 | 0.52069 | 0.19534 | 0.09547 | 1.07712 | 0.27438 | 0.38994 | 0.50196 | 0.64041 | 0.80719 | 0.71210 | 0.71210 | 0.71210 | 0.52069 |
| TD2_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 4 | 0.63192 | 0.25168 | 0.15095 | 1.72776 | 0.30463 | 0.44114 | 0.63209 | 0.78789 | 0.95915 | 0.55946 | 0.55946 | 0.55946 | 0.63192 | 0.64794 | 0.25780 | 0.15151 | 1.72935 | 0.30621 | 0.45444 | 0.64053 | 0.81259 | 0.98278 | 0.56114 | 0.56114 | 0.56114 | 0.64794 |
| TD2_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 8 | 0.77122 | 0.29024 | 0.17842 | 1.59877 | 0.38527 | 0.53417 | 0.76540 | 0.97632 | 1.15011 | 0.87391 | 0.87391 | 0.87391 | 0.77122 | 0.79561 | 0.29398 | 0.21085 | 1.60533 | 0.41578 | 0.55634 | 0.78595 | 1.00739 | 1.19588 | 0.87651 | 0.87651 | 0.87651 | 0.79561 |
| TD2_3 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 2 | 0.61162 | 0.20262 | 0.08127 | 1.35962 | 0.36140 | 0.47085 | 0.60470 | 0.74731 | 0.87533 | 0.34042 | 0.34042 | 0.34042 | 0.61162 | 0.62000 | 0.20351 | 0.08148 | 1.36066 | 0.36817 | 0.47925 | 0.61225 | 0.75982 | 0.88660 | 0.34171 | 0.34171 | 0.34171 | 0.62000 |
| TD5_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 2 | 0.66253 | 0.26927 | 0.07745 | 1.66642 | 0.31133 | 0.47329 | 0.66656 | 0.83394 | 0.98772 | 0.30307 | 0.30307 | 0.30307 | 0.66253 | 0.68160 | 0.28324 | 0.07848 | 1.70556 | 0.31981 | 0.48296 | 0.67692 | 0.85100 | 1.04868 | 0.30431 | 0.30431 | 0.30431 | 0.68160 |
| TD6_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 2 | 0.66494 | 0.26133 | 0.05319 | 1.33691 | 0.31571 | 0.47129 | 0.66489 | 0.83864 | 1.02091 | 1.09396 | 1.09396 | 1.09396 | 0.66494 | 0.68995 | 0.28710 | 0.05424 | 1.64538 | 0.32236 | 0.47712 | 0.67253 | 0.88316 | 1.09132 | 1.09480 | 1.09480 | 1.09480 | 0.68995 |
| TD8_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 2 | 0.62027 | 0.23145 | 0.13868 | 1.37268 | 0.33015 | 0.44706 | 0.60547 | 0.79090 | 0.93881 | 0.67272 | 0.67272 | 0.67272 | 0.62027 | 0.62895 | 0.23130 | 0.13949 | 1.37586 | 0.33633 | 0.45845 | 0.61798 | 0.80226 | 0.94379 | 0.67401 | 0.67401 | 0.67401 | 0.62895 |
| TD9_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 2 | 0.71211 | 0.25782 | 0.09382 | 1.57428 | 0.35755 | 0.54246 | 0.71262 | 0.88674 | 1.05135 | 0.48514 | 0.48514 | 0.48514 | 0.71211 | 0.72137 | 0.26118 | 0.09464 | 1.57675 | 0.36342 | 0.54668 | 0.72182 | 0.90464 | 1.06481 | 0.48621 | 0.48621 | 0.48621 | 0.72137 |
| TD10_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 2 | 0.72594 | 0.33382 | 0.10136 | 1.64948 | 0.32221 | 0.44754 | 0.71118 | 0.93286 | 1.20394 | 0.81929 | 0.81929 | 0.81929 | 0.72594 | 0.73224 | 0.33419 | 0.10209 | 1.65069 | 0.32606 | 0.45108 | 0.71766 | 0.94258 | 1.20721 | 0.82121 | 0.82121 | 0.82121 | 0.73224 |
| TD12_2 | 25 | 300 | 50 | random(500, 5000) | random(1, 25) | 2 | 0.73690 | 0.30506 | 0.07257 | 1.72641 | 0.29954 | 0.48570 | 0.75467 | 0.96293 | 1.11247 | 0.86829 | 0.86829 | 0.86829 | 0.73690 | 0.74543 | 0.30699 | 0.07387 | 1.72930 | 0.30732 | 0.49196 | 0.76644 | 0.97489 | 1.12278 | 0.86873 | 0.86873 | 0.86873 | 0.74543 |

* Expectedly, auditing the modification of a persisted entity is faster than auditing the saving of a new entity, as the number of created audit-prop records is significantly lower.
  It is around 2-4 times faster.
* Indices and FKs do not have a significant effect on performance.
* Table partitioning does not have a significant effect on performance.

### Search tests

* Test A: find all audit records for an entity using only the latest audit-entity version.
* Test B: property history: find all audit records that changed a given property in a given entity.
* Test C: using a synthetic audit-entity, find all audit records for a given audited entity.
* Test D: find all audit records for an entity in a specific time period.

#### Test A

Find all audit records for an entity.

Test A, TestData5, AuditConfig0, 2025-01-15:

| TestActivity | Audits | Mean | Std | Min | Max | 10th pctl | 25th pctl | 50th pctl | 75th pctl | 90th pctl | Mean [0,25] | Mean [25,50] | Mean [50,75] | Mean [75,100] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 110947998 | 5004 | 13.05209 | 0.14674 | 12.80852 | 13.27023 | 12.81573 | 12.93570 | 13.05323 | 13.19847 | 13.26416 | 12.80852 | 12.80852 | 12.80852 | 13.05209 |
| 110927212 | 1004 | 3.08603 | 0.04258 | 3.03086 | 3.15436 | 3.03099 | 3.03653 | 3.09005 | 3.11296 | 3.15257 | 3.10511 | 3.10511 | 3.10511 | 3.08603 |
| 111065032 | 504 | 1.70640 | 0.06856 | 1.62263 | 1.81961 | 1.62368 | 1.64547 | 1.70680 | 1.74507 | 1.81920 | 1.81961 | 1.81961 | 1.81961 | 1.70640 |
| 111108897 | 104 | 0.41606 | 0.01825 | 0.39469 | 0.44599 | 0.39474 | 0.39807 | 0.41406 | 0.43576 | 0.44503 | 0.43555 | 0.43555 | 0.43555 | 0.41606 |
| 111013325 | 54 | 0.24215 | 0.01736 | 0.22382 | 0.26981 | 0.22384 | 0.22763 | 0.23320 | 0.25895 | 0.26883 | 0.22881 | 0.22881 | 0.22881 | 0.24215 |
| 111167014 | 4 | 0.04711 | 0.0028 | 0.04441 | 0.05236 | 0.04445 | 0.04514 | 0.04642 | 0.04896 | 0.05209 | 0.04968 | 0.04968 | 0.04968 | 0.04711 |

Profiling statistics (percent of total execution time):
* ua.com.fielden.platform.entity.query.EntityFetcher.getEntitiesOnPage() : 59%
  * ua.com.fielden.platform.entity.query.EntityFetcher.instantiateFromContainers() : 49.6%
  * ua.com.fielden.platform.entity.query.EntityFetcher.getContainers() : 9.4%

---

Test A, TestData5, AuditConfig1, 2025-01-15 (from the latest audit-entity only):

| TestActivity | Audits | Mean | Std | Min | Max | 10th pctl | 25th pctl | 50th pctl | 75th pctl | 90th pctl | Mean [0,25] | Mean [25,50] | Mean [50,75] | Mean [75,100] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 110947998 | 5004 | 12.83515 | 0.18116 | 12.60839 | 13.14404 | 12.61464 | 12.67323 | 12.81280 | 13.03446 | 13.13363 | 13.14404 | 13.14404 | 13.14404 | 12.83515 |
| 110927212 | 1004 | 2.94063 | 0.05942 | 2.88975 | 3.08470 | 2.88987 | 2.89321 | 2.93192 | 2.96656 | 3.07363 | 3.08470 | 3.08470 | 3.08470 | 2.94063 |
| 111065032 | 504 | 1.63224 | 0.04085 | 1.59277 | 1.71386 | 1.59374 | 1.60349 | 1.62297 | 1.64798 | 1.71227 | 1.69787 | 1.69787 | 1.69787 | 1.63224 |
| 111108897 | 104 | 0.40854 | 0.01634 | 0.39276 | 0.43806 | 0.39307 | 0.39753 | 0.40088 | 0.42749 | 0.43717 | 0.42918 | 0.42918 | 0.42918 | 0.40854 |
| 111013325 | 54 | 0.23196 | 0.01490 | 0.21826 | 0.26888 | 0.21858 | 0.22401 | 0.22693 | 0.23555 | 0.26655 | 0.23221 | 0.23221 | 0.23221 | 0.23196 |
| 111167014 | 4 | 0.04498 | 0.003 | 0.04139 | 0.05066 | 0.04148 | 0.04259 | 0.04453 | 0.04683 | 0.05047 | 0.04880 | 0.04880 | 0.04880 | 0.04498 |

---

Test A, TestData5, AuditConfig2, 2025-01-15 (from the latest audit-entity only):

| TestActivity | Audits | Mean | Std | Min | Max | 10th pctl | 25th pctl | 50th pctl | 75th pctl | 90th pctl | Mean [0,25] | Mean [25,50] | Mean [50,75] | Mean [75,100] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 110947998 | 5004 | 12.72398 | 0.12975 | 12.56427 | 12.99764 | 12.56538 | 12.63338 | 12.70428 | 12.80460 | 12.98290 | 12.56427 | 12.56427 | 12.56427 | 12.72398 |
| 110927212 | 1004 | 2.92826 | 0.07405 | 2.83316 | 3.05549 | 2.83433 | 2.87023 | 2.91936 | 2.97179 | 3.05447 | 3.04530 | 3.04530 | 3.04530 | 2.92826 |
| 111065032 | 504 | 1.60041 | 0.02346 | 1.55866 | 1.63846 | 1.55953 | 1.58805 | 1.60362 | 1.61519 | 1.63630 | 1.60141 | 1.60141 | 1.60141 | 1.60041 |
| 111108897 | 104 | 0.40471 | 0.01403 | 0.38659 | 0.43429 | 0.38700 | 0.39186 | 0.40644 | 0.41211 | 0.43216 | 0.40561 | 0.40561 | 0.40561 | 0.40471 |
| 111013325 | 54 | 0.23524 | 0.01905 | 0.22042 | 0.27049 | 0.22045 | 0.22113 | 0.22432 | 0.25703 | 0.26924 | 0.25792 | 0.25792 | 0.25792 | 0.23524 |
| 111167014 | 4 | 0.04912 | 0.0075 | 0.04541 | 0.07045 | 0.04544 | 0.04577 | 0.04685 | 0.04797 | 0.06824 | 0.04785 | 0.04785 | 0.04785 | 0.04912 |

---

Test A, TestData10, AuditConfig0, 2025-01-15:

| TestActivity | Audits | Mean | Std | Min | Max | 10th pctl | 25th pctl | 50th pctl | 75th pctl | 90th pctl | Mean [0,25] | Mean [25,50] | Mean [50,75] | Mean [75,100] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 110947998 | 5004 | 12.34572 | 0.46244 | 12.01246 | 13.60014 | 12.01834 | 12.07757 | 12.20992 | 12.36068 | 13.48921 | 13.60014 | 13.60014 | 13.60014 | 12.34572 |
| 110927212 | 1004 | 3.31960 | 0.21796 | 3.05435 | 3.69068 | 3.05500 | 3.11403 | 3.28208 | 3.53837 | 3.67669 | 3.22013 | 3.22013 | 3.22013 | 3.31960 |
| 111065032 | 504 | 1.80507 | 0.12772 | 1.58831 | 1.98985 | 1.59289 | 1.68453 | 1.85851 | 1.88080 | 1.98178 | 1.85522 | 1.85522 | 1.85522 | 1.80507 |
| 111108897 | 104 | 0.42140 | 0.06983 | 0.36611 | 0.54676 | 0.36655 | 0.37309 | 0.38245 | 0.50187 | 0.54366 | 0.37054 | 0.37054 | 0.37054 | 0.42140 |
| 111013325 | 54 | 0.23638 | 0.02990 | 0.20823 | 0.30275 | 0.20853 | 0.21604 | 0.22438 | 0.25354 | 0.29960 | 0.24765 | 0.24765 | 0.24765 | 0.23638 |
| 111167014 | 4 | 0.04931 | 0.0090 | 0.04265 | 0.06971 | 0.04273 | 0.04359 | 0.04631 | 0.05196 | 0.06891 | 0.04577 | 0.04577 | 0.04577 | 0.04931 |

---

Test A, TestData11, AuditConfig0, 2025-01-15:

| TestActivity | Audits | Mean | Std | Min | Max | 10th pctl | 25th pctl | 50th pctl | 75th pctl | 90th pctl | Mean [0,25] | Mean [25,50] | Mean [50,75] | Mean [75,100] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 110947998 | 5004 | 12.68783 | 0.18118 | 12.50435 | 13.09849 | 12.50499 | 12.51299 | 12.68630 | 12.75955 | 13.07038 | 12.51083 | 12.51083 | 12.51083 | 12.68783 |
| 110927212 | 1004 | 2.93720 | 0.14583 | 2.81464 | 3.33464 | 2.81938 | 2.86750 | 2.88958 | 2.94708 | 3.29750 | 3.33464 | 3.33464 | 3.33464 | 2.93720 |
| 111065032 | 504 | 1.58533 | 0.03437 | 1.54020 | 1.65003 | 1.54085 | 1.55188 | 1.58926 | 1.60485 | 1.64660 | 1.61569 | 1.61569 | 1.61569 | 1.58533 |
| 111108897 | 104 | 0.38525 | 0.0089 | 0.37194 | 0.40460 | 0.37273 | 0.38013 | 0.38383 | 0.38975 | 0.40354 | 0.38500 | 0.38500 | 0.38500 | 0.38525 |
| 111013325 | 54 | 0.21790 | 0.0087 | 0.20570 | 0.23510 | 0.20614 | 0.21182 | 0.21675 | 0.22515 | 0.23428 | 0.22456 | 0.22456 | 0.22456 | 0.21790 |
| 111167014 | 4 | 0.04309 | 0.0019 | 0.04162 | 0.04816 | 0.04162 | 0.04164 | 0.04263 | 0.04359 | 0.04777 | 0.04424 | 0.04424 | 0.04424 | 0.04309 |

---

Columns:
* TestActivity - ID of an audited instance.
* Audits - number of audit records for the audited instance.

Measurement times are given in seconds.

It was observed that having an index for `auditedEntity` - the property that is searched on - improves performance but the effect is insignificant compared to the total execution time - both with and without an index, execution of an SQL query takes less than 0.1 seconds.

With test data variants 10, 11 & 12, results differ insignificantly. 
It is hypothesised that 1m records is not enough to observe effects of table partitioning.

#### Test B

Property history: find all audit records that changed a given property in a given entity.

| TestActivity | Audits | Changes | Mean | Std Dev | Min | Max | 10th Pctl | 25th Pctl | 50th Pctl | 75th Pctl | 90th Pctl | Mean [0,25] | Mean [25,50] | Mean [50,75] | Mean [75,100] |
|--------------|--------|---------|----------|-------------|---------|---------|---------------|---------------|---------------|---------------|---------------|------------------|-------------------|-------------------|--------------------|
| 110947998    | 5004 | 169     | 0.7957   | 0.2555      | 0.6490  | 1.5007  | 0.6494        | 0.6550        | 0.7156        | 0.7941        | 1.4356        | 1.5007           | 1.5007            | 1.5007            | 0.7957             |
| 110927212    | 1004 | 30      | 0.1712   | 0.0506      | 0.1440  | 0.3129  | 0.1442        | 0.1465        | 0.1581        | 0.1664        | 0.2987        | 0.3129           | 0.3129            | 0.3129            | 0.1712             |
| 111065032    | 504  | 13      | 0.0957   | 0.0423      | 0.0763  | 0.2150  | 0.0763        | 0.0791        | 0.0817        | 0.0876        | 0.2033        | 0.2150           | 0.2150            | 0.2150            | 0.0957             |
| 111108897    | 104  | 3       | 0.0520   | 0.0281      | 0.0400  | 0.1306  | 0.0400        | 0.0404        | 0.0413        | 0.0479        | 0.1233        | 0.1306           | 0.1306            | 0.1306            | 0.0520             |

Columns:
* TestActivity - ID of an audited instance.
* Audits - number of audit records for the audited instance.
* Changes - number of entries in the property history (i.e., number of audit records that modified the property).

An arbitrary audited property was chosen, as property modifications had been evenly distributed during the generation of audit data for testing.

It was observed that by default no index is generated for properties typed with `PropertyDescriptor`.
It was then hypothesised that having an index for `AbstractAuditProp.property` may improve performance for searching property history.
An experiment showed that performance indeed improves, but insignificantly, even for audited entities with a lot of audit records (e.g., 5k audit records, 10k audit-prop records).

TestData13:

| TestActivity | Audits | Changes | Mean| Std Dev| Min| Max| 10th Percentile| 25th Percentile| 50th Percentile| 75th Percentile| 90th Percentile| Mean [0,25]| Mean [25,50]| Mean [50,75]| Mean [75,100]|
|--------------|--------|---------|----------|-------------|---------|---------|----------------------|----------------------|----------------------|----------------------|----------------------|------------------|-------------------|-------------------|--------------------|
| 110947998    | 5004   | 169     | 0.808978 | 0.154522    | 0.667377 | 1.205225 | 0.668359 | 0.711426 | 0.778385 | 0.841490 | 1.169460 | 1.205225 | 1.205225 | 1.205225 | 0.808978        |
| 110927212    | 1004   | 30      | 0.174773 | 0.012058    | 0.159202 | 0.201935 | 0.159697 | 0.166876 | 0.173322 | 0.179671 | 0.200262 | 0.201935 | 0.201935 | 0.201935 | 0.174773        |
| 111065032    | 504    | 13      | 0.090232 | 0.007451    | 0.080934 | 0.104998 | 0.080968 | 0.084405 | 0.089210 | 0.095343 | 0.104212 | 0.104998 | 0.104998 | 0.104998 | 0.090232        |
| 111108897    | 104    | 3       | 0.045044 | 0.002819    | 0.040394 | 0.050274 | 0.040523 | 0.043620 | 0.044892 | 0.046541 | 0.050052 | 0.044266 | 0.044266 | 0.044266 | 0.045044        |

Measured times are the same as without table partitioning, even though the search query was optimised to leverage partition elimination.
The non-aligned index on `auditEntity` in the audit-prop entity has a significant effect on performance (its absence leads to a slowdown of 2.5x).

With test data variants 10, 11 & 12, results differ insignificantly. 
It is hypothesised that 1m records is not enough to observe effects of table partitioning.

#### Test C

Using a synthetic audit-entity, find all audit records for a given audited entity.

Test C, TestData5, AuditConfig0, 2025-01-15:

| TestActivity | Audits | Mean | Std | Min | Max | 10th pctl | 25th pctl | 50th pctl | 75th pctl | 90th pctl | Mean [0,25] | Mean [25,50] | Mean [50,75] | Mean [75,100] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 110947998 | 5004 | 12.72398 | 0.12975 | 12.56427 | 12.99764 | 12.56538 | 12.63338 | 12.70428 | 12.80460 | 12.98290 | 12.56427 | 12.56427 | 12.56427 | 12.72398 |
| 110927212 | 1004 | 2.92826 | 0.07405 | 2.83316 | 3.05549 | 2.83433 | 2.87023 | 2.91936 | 2.97179 | 3.05447 | 3.04530 | 3.04530 | 3.04530 | 2.92826 |
| 111065032 | 504 | 1.60041 | 0.02346 | 1.55866 | 1.63846 | 1.55953 | 1.58805 | 1.60362 | 1.61519 | 1.63630 | 1.60141 | 1.60141 | 1.60141 | 1.60041 |
| 111108897 | 104 | 0.40471 | 0.01403 | 0.38659 | 0.43429 | 0.38700 | 0.39186 | 0.40644 | 0.41211 | 0.43216 | 0.40561 | 0.40561 | 0.40561 | 0.40471 |
| 111013325 | 54 | 0.23524 | 0.01905 | 0.22042 | 0.27049 | 0.22045 | 0.22113 | 0.22432 | 0.25703 | 0.26924 | 0.25792 | 0.25792 | 0.25792 | 0.23524 |
| 111167014 | 4 | 0.04912 | 0.0075 | 0.04541 | 0.07045 | 0.04544 | 0.04577 | 0.04685 | 0.04797 | 0.06824 | 0.04785 | 0.04785 | 0.04785 | 0.04912 |

Profiling statistics (percent of total execution time):
* ua.com.fielden.platform.entity.query.EntityFetcher.getEntitiesOnPage() : 62.8%
  * ua.com.fielden.platform.entity.query.EntityFetcher.instantiateFromContainers() : 53.2%
  * ua.com.fielden.platform.entity.query.EntityFetcher.getContainers() : 9.6%

---

Test C, TestData5, AuditConfig1, 2025-01-15:

| TestActivity | Audits | Mean | Std | Min | Max | 10th pctl | 25th pctl | 50th pctl | 75th pctl | 90th pctl | Mean [0,25] | Mean [25,50] | Mean [50,75] | Mean [75,100] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 110947998 | 5004 | 15.50312 | 0.17040 | 15.27006 | 15.82552 | 15.27113 | 15.36292 | 15.49537 | 15.62461 | 15.80802 | 15.39030 | 15.39030 | 15.39030 | 15.50312 |
| 110927212 | 1003 | 3.56198 | 0.19150 | 3.40682 | 4.08712 | 3.40982 | 3.47836 | 3.51358 | 3.55960 | 4.03660 | 4.08712 | 4.08712 | 4.08712 | 3.56198 |
| 111065032 | 501 | 1.89772 | 0.03167 | 1.84710 | 1.93822 | 1.84881 | 1.86426 | 1.90124 | 1.92871 | 1.93732 | 1.92855 | 1.92855 | 1.92855 | 1.89772 |
| 111108897 | 104 | 0.47161 | 0.01773 | 0.45769 | 0.51688 | 0.45774 | 0.45923 | 0.46689 | 0.47452 | 0.51365 | 0.48455 | 0.48455 | 0.48455 | 0.47161 |
| 111013325 | 54 | 0.27918 | 0.01173 | 0.26224 | 0.29434 | 0.26261 | 0.26800 | 0.27901 | 0.29159 | 0.29409 | 0.28335 | 0.28335 | 0.28335 | 0.27918 |
| 111167014 | 4 | 0.06305 | 0.00246 | 0.05938 | 0.06705 | 0.05953 | 0.06147 | 0.06272 | 0.06459 | 0.06704 | 0.06094 | 0.06094 | 0.06094 | 0.06305 |

---

Test C, TestData5, AuditConfig2, 2025-01-15:

| TestActivity | Audits | Mean | Std | Min | Max | 10th pctl | 25th pctl | 50th pctl | 75th pctl | 90th pctl | Mean [0,25] | Mean [25,50] | Mean [50,75] | Mean [75,100] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 110947998 | 5004 | 15.50312 | 0.17040 | 15.27006 | 15.82552 | 15.27113 | 15.36292 | 15.49537 | 15.62461 | 15.80802 | 15.39030 | 15.39030 | 15.39030 | 15.50312 |
| 110927212 | 1003 | 3.56198 | 0.19150 | 3.40682 | 4.08712 | 3.40982 | 3.47836 | 3.51358 | 3.55960 | 4.03660 | 4.08712 | 4.08712 | 4.08712 | 3.56198 |
| 111065032 | 501 | 1.89772 | 0.03167 | 1.84710 | 1.93822 | 1.84881 | 1.86426 | 1.90124 | 1.92871 | 1.93732 | 1.92855 | 1.92855 | 1.92855 | 1.89772 |
| 111108897 | 104 | 0.47161 | 0.01773 | 0.45769 | 0.51688 | 0.45774 | 0.45923 | 0.46689 | 0.47452 | 0.51365 | 0.48455 | 0.48455 | 0.48455 | 0.47161 |
| 111013325 | 54 | 0.27918 | 0.01173 | 0.26224 | 0.29434 | 0.26261 | 0.26800 | 0.27901 | 0.29159 | 0.29409 | 0.28335 | 0.28335 | 0.28335 | 0.27918 |
| 111167014 | 4 | 0.06305 | 0.00246 | 0.05938 | 0.06705 | 0.05953 | 0.06147 | 0.06272 | 0.06459 | 0.06704 | 0.06094 | 0.06094 | 0.06094 | 0.06305 |

#### Test D

Find all audit records for an entity in a specific time period.
The result is ordered by `auditDate` descendingly.

Test D, TestData10, AuditConfig0:

| n | Start | End | Audits | Mean | Std | Min | Max | 10th pctl | 25th pctl | 50th pctl | 75th pctl | 90th pctl | Mean [0,25] | Mean [25,50] | Mean [50,75] | Mean [75,100] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1910-01-01 | 2030-01-01 | 100 | 0.48955 | 0.03982 | 0.45776 | 0.59352 | 0.45812 | 0.46324 | 0.47732 | 0.49895 | 0.58480 | 0.50629 | 0.50629 | 0.50629 | 0.48955 |
| 2 | 2024-01-01 | 2025-01-01 | 100 | 0.49702 | 0.07042 | 0.42892 | 0.64211 | 0.42982 | 0.44045 | 0.46248 | 0.54505 | 0.63486 | 0.45906 | 0.45906 | 0.45906 | 0.49702 |
| 3 | 2024-06-01 | 2024-07-01 | 100 | 0.55535 | 0.13998 | 0.45040 | 0.85467 | 0.45115 | 0.46571 | 0.47941 | 0.68844 | 0.83923 | 0.48388 | 0.48388 | 0.48388 | 0.55535 |
| 4 | 2023-01-01 | 2023-12-31 | 100 | 0.52949 | 0.05490 | 0.45041 | 0.65336 | 0.45318 | 0.49810 | 0.52435 | 0.54750 | 0.64526 | 0.57238 | 0.57238 | 0.57238 | 0.52949 |
| 5 | 2023-12-01 | 2023-12-31 | 100 | 0.45126 | 0.02562 | 0.42329 | 0.49757 | 0.42346 | 0.42548 | 0.44358 | 0.47099 | 0.49602 | 0.42504 | 0.42504 | 0.42504 | 0.45126 |
| 6 | 2022-06-01 | 2022-07-01 | 100 | 0.59646 | 0.12189 | 0.41923 | 0.77295 | 0.42133 | 0.45782 | 0.63818 | 0.68855 | 0.76541 | 0.69755 | 0.69755 | 0.69755 | 0.59646 |
| 7 | 1910-01-01 | 2023-12-31 | 100 | 0.43904 | 0.02790 | 0.40853 | 0.48397 | 0.40858 | 0.41318 | 0.43507 | 0.46907 | 0.48337 | 0.43387 | 0.43387 | 0.43387 | 0.43904 |
| 8 | 2023-12-31 | 2024-01-31 | 100 | 0.41053 | 0.03186 | 0.37987 | 0.48111 | 0.38060 | 0.38939 | 0.40025 | 0.42096 | 0.47818 | 0.39375 | 0.39375 | 0.39375 | 0.41053 |
| 9 | 2023-06-01 | 2024-06-01 | 100 | 0.46574 | 0.04402 | 0.41668 | 0.54061 | 0.41733 | 0.43164 | 0.44888 | 0.50992 | 0.53921 | 0.52663 | 0.52663 | 0.52663 | 0.46574 |

Test D, TestData5, AuditConfig0:

| n | Start | End | Audits | Mean | Std | Min | Max | 10th pctl | 25th pctl | 50th pctl | 75th pctl | 90th pctl | Mean [0,25] | Mean [25,50] | Mean [50,75] | Mean [75,100] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1910-01-01 | 2030-01-01 | 100 | 2.47246 | 0.04394 | 2.42721 | 2.58701 | 2.42952 | 2.45036 | 2.45780 | 2.48133 | 2.57744 | 2.45039 | 2.45039 | 2.45039 | 2.47246 |
| 2 | 2024-01-01 | 2025-01-01 | 100 | 2.46092 | 0.04037 | 2.40746 | 2.53485 | 2.40885 | 2.43045 | 2.44890 | 2.49352 | 2.53198 | 2.43348 | 2.43348 | 2.43348 | 2.46092 |
| 3 | 2024-06-01 | 2024-07-01 | 100 | 2.45953 | 0.02890 | 2.40647 | 2.48953 | 2.40747 | 2.43627 | 2.46862 | 2.48266 | 2.48908 | 2.48189 | 2.48189 | 2.48189 | 2.45953 |
| 4 | 2023-01-01 | 2023-12-31 | 100 | 2.44217 | 0.04045 | 2.40338 | 2.52324 | 2.40364 | 2.40662 | 2.43476 | 2.47204 | 2.51849 | 2.47078 | 2.47078 | 2.47078 | 2.44217 |
| 5 | 2022-06-01 | 2022-07-01 | 100 | 2.67365 | 0.16326 | 2.48623 | 2.90087 | 2.49042 | 2.53011 | 2.64036 | 2.86124 | 2.90072 | 2.58670 | 2.58670 | 2.58670 | 2.67365 |
| 6 | 2023-12-01 | 2023-12-31 | 100 | 2.67116 | 0.29335 | 2.44696 | 3.20293 | 2.44739 | 2.46237 | 2.53272 | 3.00094 | 3.19058 | 2.44696 | 2.44696 | 2.44696 | 2.67116 |
| 7 | 1910-01-01 | 2023-12-31 | 100 | 2.47534 | 0.05058 | 2.42470 | 2.58846 | 2.42530 | 2.43905 | 2.45710 | 2.50348 | 2.58189 | 2.45847 | 2.45847 | 2.45847 | 2.47534 |
| 8 | 2023-12-31 | 2024-01-31 | 100 | 2.49193 | 0.17101 | 2.37500 | 2.88335 | 2.37633 | 2.39905 | 2.41760 | 2.52437 | 2.86780 | 2.38825 | 2.38825 | 2.38825 | 2.49193 |
| 9 | 2023-06-01 | 2024-06-01 | 100 | 2.91941 | 0.69531 | 2.44990 | 4.64007 | 2.45072 | 2.47269 | 2.62328 | 3.11229 | 4.53121 | 2.50282 | 2.50282 | 2.50282 | 2.91941 |

1. All partitions, all data
2. Rightmost partition, 1 year
3. Rightmost partition, 1 month
4. Leftmost partition, 1 year
5. Leftmost partition, 1 month (ends at the right edge of the partition)
6. Leftmost partition, 1 month (close to the middle of the partition)
7. Leftmost partition, all data in the partition
8. Intersect 2 partitions, 1 month
9. Intersect 2 partitions, 1 year

Columns:
* Audits - limit on the result set size.
