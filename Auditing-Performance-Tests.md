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
Save time statistics:
  Mean: 1.5684820404000002E8 ns
  Standard deviation: 3.737117102968479E7 ns
  Min: 1.17970991E8 ns
  Max: 2.91448251E8 ns
  10th percentile: 1.235386875E8 ns
  50th percentile: 1.43060434E8 ns
  90th percentile: 2.2437731730000004E8 ns
```

2. 10 threads, 10 concurrent tasks, 30 warmup iters, 100 iters.

This test measures baseline time `T1.1.2`.

Total saved entities: 1300.

```
Save time statistics:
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


* `T1.1.2` is 1.87 times slower than `T1.1.1`.

##### Test 1.2: save new entity with auditing

1. 1 thread, 1 concurrent tasks, 30 warmup iters, 100 iters.

This test measures time `T1.2.1`.

```
Save time statistics:
  Mean: 7.3445700991E8 ns
  Standard deviation: 1.1355240970238604E8 ns
  Min: 5.93401213E8 ns
  Max: 1.111737372E9 ns
  10th percentile: 6.188810838E8 ns
  25th percentile: 6.5730557675E8 ns
  50th percentile: 6.9499498E8 ns
  75th percentile: 7.8875776475E8 ns
  90th percentile: 9.15425315E8 ns
```

`T1.2.1` is ~4.7 times slower than `T1.1`.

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
Mean: 3.8875159972E8 ns
Standard deviation: 1.2312170626883343E8 ns
Min: 2.65888855E8 ns
Max: 8.95171218E8 ns
10th percentile: 2.833634818E8 ns
50th percentile: 3.397568415E8 ns
90th percentile: 5.945943302E8 ns
```

* `T1.3.1` is ~2.5 times slower than `T1.1`.
* `T1.3.1` is ~2 times faster than `T1.2.1`.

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

##### Test 1.4: save new entity with auditing, batch insert audit-props

This test measures time `T1.4`.

For each audit-entity, audit-prop records are inserted in batches (a single batch since there are
only 67 of them) instead of one-by-one.

1. 1 thread, 1 concurrent tasks, 30 warmup iters, 100 iters.

```
Save time statistics:
  Mean: 4.8502605301E8 ns
  Standard deviation: 8.5904473966327E7 ns
  Min: 3.9436093E8 ns
  Max: 7.6263736E8 ns
  10th percentile: 4.23245275E8 ns
  25th percentile: 4.3527134925E8 ns
  50th percentile: 4.515445125E8 ns
  75th percentile: 4.87908608E8 ns
  90th percentile: 6.495762122E8 ns
```

* `T1.4` is ~3 times slower than `T1.1`.
* `T1.4` is ~1.5 times faster than `T1.2.1`.
* `T1.4` is ~1.2 times times slower than `T1.3.1`.

