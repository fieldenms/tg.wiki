1. Add user-specific testing profile in `ttgams-dao/pom.xml` -- e.g.
***
		<profile>
			<id>sqlServer-User1</id>
			<properties>
				<databaseUri.prefix>//localhost:1433;database=TG_AIR_TEST_DB_</databaseUri.prefix>
				<fork.count>3</fork.count>
			</properties>
		</profile>

2. Create database `login` instance named **_junit_** as per expectations in `ttgams-dao/src/main/java/fielden/test_config/SqlServerDomainDrivenTestCaseRunner.java`

3. Create required number of empty database instances according to naming pattern in added profile (i.e. **_TG_AIR_TEST_DB_1_**, **_TG_AIR_TEST_DB_2_**, **_TG_AIR_TEST_DB_3_**)

4. Create database `user` from **_junit_** `login` instance in each database (i.e. **_TG_AIR_TEST_DB_1_**, **_TG_AIR_TEST_DB_2_**, **_TG_AIR_TEST_DB_3_**). Add database role `db_owner` for read / write access.

```bash
sqlcmd -U sa -d TG_AIR_TEST_DB_1 -I -Q "CREATE USER junit FOR LOGIN junit"
sqlcmd -U sa -d TG_AIR_TEST_DB_1 -I -Q "EXEC sp_addrolemember 'db_owner', 'junit'"
```

5. Execute script to create the required SP `sp_generate_inserts` (from `ttgams-dao/src/main/resources/sql/sp_generate_inserts.sql`)

6. Execute tests with `MsSql` driven testing profile -- `mvn clean compile test -PsqlServer-User1` (use `mvn clean test -PsqlServer-User1 -DfailIfNoTests=false -Dtest=fielden.analysis.reliability.ReReliabilityTest` to run single test.)