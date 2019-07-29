1. Add user-specific testing profile in `ttgams-dao/pom.xml` -- e.g.
***
		<profile>
			<id>sqlServer-User1</id>
			<properties>
				<databaseUri.prefix>//192.168.1.142:1433;database=TG_AIR_TEST_DB_</databaseUri.prefix>
				<fork.count>3</fork.count>
			</properties>
		</profile>

2. Create required number of empty database instances according to naming pattern in added profile (i.e. **_TG_AIR_TEST_DB_1_**, **_TG_AIR_TEST_DB_2_**, **_TG_AIR_TEST_DB_3_**)

3. Create database `login` instance named **_junit_** as per expectations in `ttgams-dao/src/main/java/fielden/test_config/SqlServerDomainDrivenTestCaseRunner.java`

4. Execute script to create the required SP `sp_generate_inserts` (from `ttgams-dao/src/main/resources/sql/sp_generate_inserts.sql`)

5. Execute tests with `MsSql` driven testing profile -- `mvn clean compile test -PsqlServer-User1` (use `mvn clean test -PsqlServer-User1 -DfailIfNoTests=false -Dtest=fielden.analysis.reliability.ReReliabilityTest` to run single test.)