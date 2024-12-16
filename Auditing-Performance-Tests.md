### Test conditions

Let's use a new entity, `TestActivity`, whose structure resembles that of `WorkActivity`, and which is audited.
`TestActivity` has only persistent properties. There are 67 of them and all are audited.

### Variations on test data

1. PK + unique index for key members.
   * Audit entity: PK on `id`, UNIQUE INDEX on (`auditedVersion`, `auditedEntity`).  
   * Audit-prop: PK on `id`, UNIQUE INDEX on (`auditEntity`, `property`).  
2. 1 + FKs.
   * Audit entity: 1 + FK on entity-typed properties.
   * Audit prop: 1 + FK on `auditEntity`.
3. 1 + indices.
4. 1 + 2 + 3.

These are referred to as `TestDataN` with `N` varying.

### Results

*Note*: 1E9 in nanoseconds = 1 second.

Interpreting results:
* `Mean [x,y]` represents an arithmetical mean on a subrange of values from `x%` to `y%`.
  The values in a range are ordered chronologically by their recorded time.
  This information can be used to estimate the effects of database operations that happened prior to
  the range start.
  For exampe, the first value in the range `[75,100]` is recorded after 75% of operations were
  performed.

#### TestData1

##### Test 1.1: save new entity without auditing

1. 1 thread, 1 concurrent task, 30 warmup iters, 100 iters.

This test measures baseline time `T1.1.1`.

```
Mean: 1.6111994788E8 ns
Standard deviation: 3.920886658549173E7 ns
Min: 1.10852638E8 ns
Max: 2.68259683E8 ns
10th percentile: 1.211362764E8 ns
25th percentile: 1.3161261325E8 ns
50th percentile: 1.428170445E8 ns
75th percentile: 1.937649945E8 ns
90th percentile: 2.2759220540000007E8 ns
Mean [0,25]: 1.60547247E8 ns
Mean [25,50]: 1.60547247E8 ns
Mean [50,75]: 1.60547247E8 ns
Mean [75,100]: 1.6111994788E8 ns
```

2. 10 threads, 10 concurrent tasks, 30 warmup iters, 100 iters.

This test measures baseline time `T1.1.2`.

Total saved entities: 1300.

```
Mean: 2.9344062348300016E8 ns
Standard deviation: 7.105534302473229E7 ns
Min: 2.06309062E8 ns
Max: 6.31811144E8 ns
10th percentile: 2.282024973E8 ns
25th percentile: 2.4135107675E8 ns
50th percentile: 2.666915315E8 ns
75th percentile: 3.326615715E8 ns
90th percentile: 3.968688215E8 ns
Mean [0,25]: 6.31811144E8 ns
Mean [25,50]: 6.31811144E8 ns
Mean [50,75]: 6.31811144E8 ns
Mean [75,100]: 2.9344062348300016E8 ns
```

3. 25 threads, 25 concurrent tasks, 30 warmup iters, 100 iters.

This test measures baseline time `T1.1.3`.

```
Mean: 7.386687229787978E8 ns
Standard deviation: 1.6825787793673468E8 ns
Min: 3.70974486E8 ns
Max: 1.735974272E9 ns
10th percentile: 5.735922265E8 ns
25th percentile: 6.19438711E8 ns
50th percentile: 6.88745674E8 ns
75th percentile: 8.3171933E8 ns
90th percentile: 9.881290499000001E8 ns
Mean [0,25]: 5.94233221E8 ns
Mean [25,50]: 5.94233221E8 ns
Mean [50,75]: 5.94233221E8 ns
Mean [75,100]: 7.386687229787978E8 ns
```

4. 50 threads, 50 concurrent tasks, 10 warmup iters, 40 iters.

This test measures baseline time `T1.1.4`.

```
Mean: 1.1447842448055E9 ns
Standard deviation: 2.3861273266490525E8 ns
Min: 4.44653387E8 ns
Max: 1.888599036E9 ns
10th percentile: 8.306052862E8 ns
25th percentile: 9.65329634E8 ns
50th percentile: 1.1415343735E9 ns
75th percentile: 1.32059405175E9 ns
90th percentile: 1.4546179285E9 ns
Mean [0,25]: 9.57824682E8 ns
Mean [25,50]: 9.57824682E8 ns
Mean [50,75]: 9.57824682E8 ns
Mean [75,100]: 1.1447842448055E9 ns
```

5. 100 threads, 100 concurrent tasks, 10 warmup iters, 30 iters.

This test measures baseline time `T1.1.5`.

```
Mean: 1.6003594331973326E9 ns
Standard deviation: 5.333252090468624E8 ns
Min: 4.29904363E8 ns
Max: 3.217839336E9 ns
10th percentile: 8.520383841E8 ns
25th percentile: 1.122320032E9 ns
50th percentile: 1.63244144E9 ns
75th percentile: 2.0266413195E9 ns
90th percentile: 2.2398690247000003E9 ns
Mean [0,25]: 6.16225508E8 ns
Mean [25,50]: 6.16225508E8 ns
Mean [50,75]: 6.16225508E8 ns
Mean [75,100]: 1.6003594331973326E9 ns
```

##### Test 1.2: save new entity with auditing

1. 1 thread, 1 concurrent tasks, 30 warmup iters, 100 iters.

This test measures time `T1.2.1`.

```
Mean: 5.0851725385999995E8 ns
Standard deviation: 1.0944994044628686E8 ns
Min: 4.0022087E8 ns
Max: 8.11068742E8 ns
10th percentile: 4.137339333E8 ns
25th percentile: 4.2971037625E8 ns
50th percentile: 4.520326245E8 ns
75th percentile: 5.73656723E8 ns
90th percentile: 7.048080976E8 ns
Mean [0,25]: 4.8072919E8 ns
Mean [25,50]: 4.8072919E8 ns
Mean [50,75]: 4.8072919E8 ns
Mean [75,100]: 5.0851725385999995E8 ns
```

2. 10 threads, 10 concurrent tasks, 30 warmup iters, 100 iters.

This test measures time `T1.2.2`.

3. 25 threads, 25 concurrent tasks, 20 warmup iters, 80 iters.

This test measures time `T1.2.3`.

```
Mean: 3.6195041182955E9 ns
Standard deviation: 2.619348136960311E8 ns
Min: 1.722167186E9 ns
Max: 4.180763161E9 ns
10th percentile: 3.3738708223E9 ns
25th percentile: 3.5176202925E9 ns
50th percentile: 3.647272841E9 ns
75th percentile: 3.7665472705E9 ns
90th percentile: 3.8875345321E9 ns
Mean [0,25]: 3.205491692E9 ns
Mean [25,50]: 3.205491692E9 ns
Mean [50,75]: 3.205491692E9 ns
Mean [75,100]: 3.6195041182955E9 ns
```

4. 50 threads, 50 concurrent tasks, 10 warmup iters, 40 iters.

This test measures time `T1.2.4`.

```
Mean: 5.323319852786999E9 ns
Standard deviation: 1.438294626111059E9 ns
Min: 2.296205287E9 ns
Max: 9.819394484E9 ns
10th percentile: 3.9319903577000003E9 ns
25th percentile: 4.16907457175E9 ns
50th percentile: 4.663646255E9 ns
75th percentile: 6.8154909865E9 ns
90th percentile: 7.2986428881E9 ns
Mean [0,25]: 4.044807262E9 ns
Mean [25,50]: 4.044807262E9 ns
Mean [50,75]: 4.044807262E9 ns
Mean [75,100]: 5.323319852786999E9 ns
```

5. 100 threads, 100 concurrent tasks, 10 warmup iters, 30 iters.

This test measures time `T1.2.5`.

```
Mean: 7.957570425050333E9 ns
Standard deviation: 3.1254876805519667E9 ns
Min: 2.182052351E9 ns
Max: 1.3169769394E10 ns
10th percentile: 3.9706786253E9 ns
25th percentile: 4.30567728275E9 ns
50th percentile: 8.0776153785E9 ns
75th percentile: 1.1461719084E10 ns
90th percentile: 1.2100028512300001E10 ns
Mean [0,25]: 4.103293255E9 ns
Mean [25,50]: 4.103293255E9 ns
Mean [50,75]: 4.103293255E9 ns
Mean [75,100]: 7.957570425050333E9 ns
```

Some threads have to wait longer. 
The measured times are evenly distributed between threads in the range [2s, 13s].

##### Test 1.3: save new entity with auditing, without audit-props

This test measures time `T1.3.1`.

1. 1 thread, 1 concurrent tasks, 30 warmup iters, 100 iters.

```
Mean: 3.6390640029E8 ns
  Standard deviation: 1.0063375012290812E8 ns
  Min: 2.63401387E8 ns
  Max: 6.1026156E8 ns
  10th percentile: 2.828201893E8 ns
  25th percentile: 2.9233134075E8 ns
  50th percentile: 3.18252464E8 ns
  75th percentile: 4.34071311E8 ns
  90th percentile: 5.591278531E8 ns
  Mean [0,25]: 3.36957102E8 ns
  Mean [25,50]: 3.36957102E8 ns
  Mean [50,75]: 3.36957102E8 ns
  Mean [75,100]: 3.6390640029E8 ns
```

2. 10 threads, 10 concurrent tasks, 30 warmup iters, 100 iters.

This test measures time `T1.3.2`.

```
Mean: 8.142935418520004E8 ns
Standard deviation: 1.8245457429809704E8 ns
Min: 5.79621948E8 ns
Max: 1.574774999E9 ns
10th percentile: 6.551360393E8 ns
25th percentile: 6.9056560675E8 ns
50th percentile: 7.426771765E8 ns
75th percentile: 8.948790195E8 ns
90th percentile: 1.1018216752E9 ns
Mean [0,25]: 7.27170898E8 ns
Mean [25,50]: 7.27170898E8 ns
Mean [50,75]: 7.27170898E8 ns
Mean [75,100]: 8.142935418520004E8 ns
```

3. 25 threads, 25 concurrent tasks, 20 warmup iters, 80 iters.

This test measures time `T1.3.3`.

```
Mean: 2.0537300299984996E9 ns
Standard deviation: 2.6340299639222336E8 ns
Min: 1.363117767E9 ns
Max: 3.256923092E9 ns
10th percentile: 1.7771020596E9 ns
25th percentile: 1.87047651625E9 ns
50th percentile: 2.003730499E9 ns
75th percentile: 2.1840974765E9 ns
90th percentile: 2.4030600461E9 ns
Mean [0,25]: 2.600583877E9 ns
Mean [25,50]: 2.600583877E9 ns
Mean [50,75]: 2.600583877E9 ns
Mean [75,100]: 2.0537300299984996E9 ns
```

4. 50 threads, 50 concurrent tasks, 10 warmup iters, 40 iters.

This test measures baseline time `T1.3.4`.

```
Mean: 3.4333463938894997E9 ns
Standard deviation: 8.92125755254569E8 ns
Min: 1.938992797E9 ns
Max: 5.78285496E9 ns
10th percentile: 2.3505114616E9 ns
25th percentile: 2.58625229925E9 ns
50th percentile: 3.379100271E9 ns
75th percentile: 4.178243374E9 ns
90th percentile: 4.5778641753E9 ns
Mean [0,25]: 3.292929723E9 ns
Mean [25,50]: 3.292929723E9 ns
Mean [50,75]: 3.292929723E9 ns
Mean [75,100]: 3.4333463938894997E9 ns
```

5. 100 threads, 100 concurrent tasks, 10 warmup iters, 30 iters.

This test measures time `T1.3.5`.

```
Mean: 5.460972403712667E9 ns
Standard deviation: 2.0374714890858784E9 ns
Min: 1.877159235E9 ns
Max: 9.306513623E9 ns
10th percentile: 2.5011729539E9 ns
25th percentile: 3.35214320925E9 ns
50th percentile: 5.502783905E9 ns
75th percentile: 7.28699763975E9 ns
90th percentile: 7.9057387761E9 ns
Mean [0,25]: 2.226474653E9 ns
Mean [25,50]: 2.226474653E9 ns
Mean [50,75]: 2.226474653E9 ns
Mean [75,100]: 5.460972403712667E9 ns
```

##### Summary

The following table summarises the results of tests in category 1.
Times are given in seconds.

| Title | Threads | Tasks | Warmup Iters | Iters | Mean | Std. | Min | Max | 10th percentile | 25th percentile | 50th percentile | 75th percentile | 90th percentile | Mean [0,25] | Mean [25,50] | Mean [50,75] | Mean [75,100] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1.1.1 | 1 | 1 | 30 | 100 | 0.16112 | 0.03921 | 0.11085 | 0.26826 | 0.12114 | 0.13161 | 0.14282 | 0.19376 | 0.22759 | 0.16055 | 0.16055 | 0.16055 | 0.16112 |
| 1.1.2 | 10 | 10 | 30 | 100 | 0.28688 | 0.06790 | 0.20001 | 0.56952 | 0.22879 | 0.23922 | 0.26035 | 0.31787 | 0.38722 | 0.31509 | 0.31509 | 0.31509 | 0.28688 |
| 1.1.3 | 25 | 25 | 30 | 100 | 0.73867 | 0.16826 | 0.37097 | 1.73597 | 0.57359 | 0.61944 | 0.68875 | 0.83172 | 0.98813 | 0.59423 | 0.59423 | 0.59423 | 0.73867 |
| 1.1.4 | 50 | 50 | 10 | 40 | 1.14478 | 0.23861 | 0.44465 | 1.88860 | 0.83061 | 0.96533 | 1.14153 | 1.32059 | 1.45462 | 0.95782 | 0.95782 | 0.95782 | 1.14478 |
| 1.1.5 | 100 | 100 | 10 | 30 | 1.60036 | 0.53333 | 0.42990 | 3.21784 | 0.85204 | 1.12232 | 1.63244 | 2.02664 | 2.23987 | 0.61623 | 0.61623 | 0.61623 | 1.60036 |
| 1.2.1 | 1 | 1 | 30 | 100 | 0.50852 | 0.10945 | 0.40022 | 0.81107 | 0.41373 | 0.42971 | 0.45203 | 0.57366 | 0.70481 | 0.48073 | 0.48073 | 0.48073 | 0.50852 |
| 1.2.2 | 10 | 10 | 30 | 100 | 2.36215 | 0.22345 | 1.41063 | 3.17053 | 2.10375 | 2.21166 | 2.37907 | 2.51399 | 2.60570 | 2.11482 | 2.11482 | 2.11482 | 2.36215 |
| 1.2.3 | 25 | 25 | 20 | 80 | 3.61950 | 0.26193 | 1.72217 | 4.18076 | 3.37387 | 3.51762 | 3.64727 | 3.76655 | 3.88753 | 3.20549 | 3.20549 | 3.20549 | 3.61950 |
| 1.2.4 | 50 | 50 | 10 | 40 | 5.32332 | 1.43829 | 2.29621 | 9.81939 | 3.93199 | 4.16907 | 4.66365 | 6.81549 | 7.29864 | 4.04481 | 4.04481 | 4.04481 | 5.32332 |
| 1.2.5 | 100 | 100 | 10 | 30 | 7.95757 | 3.12549 | 2.18205 | 13.16977 | 3.97068 | 4.30568 | 8.07762 | 11.46172 | 12.10003 | 4.10329 | 4.10329 | 4.10329 | 7.95757 |
| 1.3.1 | 1 | 1 | 30 | 100 | 0.36391 | 0.10063 | 0.26340 | 0.61026 | 0.28282 | 0.29233 | 0.31825 | 0.43407 | 0.55913 | 0.33696 | 0.33696 | 0.33696 | 0.36391 |
| 1.3.2 | 10 | 10 | 30 | 100 | 0.81429 | 0.18245 | 0.57962 | 1.57477 | 0.65514 | 0.69057 | 0.74268 | 0.89488 | 1.10182 | 0.72717 | 0.72717 | 0.72717 | 0.81429 |
| 1.3.3 | 25 | 25 | 20 | 80 | 2.05373 | 0.26340 | 1.36312 | 3.25692 | 1.77710 | 1.87048 | 2.00373 | 2.18410 | 2.40306 | 2.60058 | 2.60058 | 2.60058 | 2.05373 |
| 1.3.4 | 50 | 50 | 10 | 40 | 3.43335 | 0.89213 | 1.93899 | 5.78285 | 2.35051 | 2.58625 | 3.37910 | 4.17824 | 4.57786 | 3.29293 | 3.29293 | 3.29293 | 3.43335 |
| 1.3.5 | 100 | 100 | 10 | 30 | 5.46097 | 2.03747 | 1.87716 | 9.30651 | 2.50117 | 3.35214 | 5.50278 | 7.28700 | 7.90574 | 2.22647 | 2.22647 | 2.22647 | 5.46097 |

`Title` represents titles of tests. The numbering scheme has the following meaning:
* `1.1.*` - baseline tests, auditing is disabled.
* `1.2.*` - tests with auditing fully enabled.
* `1.3.*` - tests with auditing partially enabled: audit-entity records are created, but audit-props are not.
