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

#### TestData1

##### Test 1.1: save new entity without auditing

This test measures baseline time `T1.1`.

1. 1 thread, 1 operation per thread, 30 warmup iters, 100 iters.

```
[WARMUP] Save time statistics:
  Mean: 1.9915088336666667E8 ns
  Standard deviation: 4.618658471510797E7 ns
  Min: 1.53351755E8 ns
  Max: 3.51975501E8 ns
  10th percentile: 1.575736748E8 ns
  50th percentile: 1.89615115E8 ns
  90th percentile: 2.677326732E8 ns
```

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

##### Test 1.2: save new entity with auditing

This test measures time `T1.2`.

1. 1 thread, 1 op/thread, 30 warmup iters, 100 iters.

```
[WARMUP] Save time statistics:
  Mean: 1.3714112301E9 ns
  Standard deviation: 2.5862924938004375E8 ns
  Min: 1.136137938E9 ns
  Max: 2.420823604E9 ns
  10th percentile: 1.1740889542E9 ns
  25th percentile: 1.21087708325E9 ns
  50th percentile: 1.281714217E9 ns
  75th percentile: 1.45932895025E9 ns
  90th percentile: 1.6936435000000002E9 ns
```

```
Save time statistics:
  Mean: 1.30814262051E9 ns
  Standard deviation: 1.5327958974011683E8 ns
  Min: 1.122716909E9 ns
  Max: 1.977651662E9 ns
  10th percentile: 1.1698713337E9 ns
  25th percentile: 1.1985085255E9 ns
  50th percentile: 1.261179736E9 ns
  75th percentile: 1.374253354E9 ns
  90th percentile: 1.5196335607E9 ns
```

`T1.2` is ~9 times slower than `T1.1`.

##### Test 1.3: save new entity with auditing, without audit-props

This test measures time `T1.3`.

1. 1 thread, 1 op/thread, 30 warmup iters, 100 iters.

```
[WARMUP] Save time statistics:
  Mean: 4.987132896E8 ns
  Standard deviation: 1.2549573887492329E8 ns
  Min: 3.55831606E8 ns
  Max: 7.94750852E8 ns
  10th percentile: 3.63876391E8 ns
  50th percentile: 4.972453245E8 ns
  90th percentile: 7.054543405E8 ns
```

```
Save time statistics:
  Mean: 3.8875159972E8 ns
  Standard deviation: 1.2312170626883343E8 ns
  Min: 2.65888855E8 ns
  Max: 8.95171218E8 ns
  10th percentile: 2.833634818E8 ns
  50th percentile: 3.397568415E8 ns
  90th percentile: 5.945943302E8 ns
```

* `T1.3` is ~2.5 times slower than `T1.1`.
* `T1.3` is ~3 times faster than `T1.2`.

##### Test 1.4: save new entity with auditing, batch insert audit-props

This test measures time `T1.4`.

For each audit-entity, audit-prop records are inserted in batches (a single batch since there are
only 67 of them) instead of one-by-one.

1. 1 thread, 1 op/thread, 30 warmup iters, 100 iters.

```
[WARMUP] Save time statistics:
  Mean: 1.1838073591E9 ns
  Standard deviation: 1.9668499233873746E8 ns
  Min: 1.000341152E9 ns
  Max: 1.797511545E9 ns
  10th percentile: 1.0116076679E9 ns
  25th percentile: 1.049514855E9 ns
  50th percentile: 1.097363975E9 ns
  75th percentile: 1.2578858405E9 ns
  90th percentile: 1.4752655792E9 ns
```

```
Save time statistics:
  Mean: 1.07447548472E9 ns
  Standard deviation: 1.0303446497495797E8 ns
  Min: 9.3832433E8 ns
  Max: 1.39233424E9 ns
  10th percentile: 9.823450024E8 ns
  25th percentile: 1.005975725E9 ns
  50th percentile: 1.036377384E9 ns
  75th percentile: 1.11756704E9 ns
  90th percentile: 1.2549170466000001E9 ns
```

* `T1.4` is ~6.8 times slower than `T1.1`.
* `T1.4` is ~1.2 times faster than `T1.2`.
* `T1.4` is ~2.7 times times slower than `T1.3`.

