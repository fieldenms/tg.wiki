The following information on how to crate and execute Web UI unit test has been moved from a comment on issue #106 to this wiki page to facilitate its accessibility.

Web UI unit test can be executed manually. In future these tests are planned to be put on maven runner to be used in CI tools.

1. **Domain extension**.
 1. Use *ua.com.fielden.platform.sample.domain* package in *src/main/java* source folder from *platform-pojo-bl* module to create testing entities (use eclipse plugin to make it properly!).
 2. Implement *createFetchProvider* method for concrete companion objects if necessary.
2. **Db recreation**.
 1. Use *ua.com.fielden.platform.web.test.server.PopulateDb* from *platform-web-resources*.
 2. VM arguments: *-Djava.system.class.loader=ua.com.fielden.platform.classloader.TgSystemClassLoader*
 3. Add if necessary any domain population logic for testing.
3. **TG testing server start**.
 1. Use *ua.com.fielden.platform.web.test.server.Start* from *platform-web-resources*.
 2. VM arguments: *-Djava.system.class.loader=ua.com.fielden.platform.classloader.TgSystemClassLoader*
 3. Add if necessary any Web UI specific logic (i.e. masters, centres registration) into *ua.com.fielden.platform.web.test.server.WebApp*.
4. **Web UI tests start**.
 1. Open browser with *http://localhost:8888/resources/runner.html* URI (all tests in one runner).
 2. If you would like to enable full debugging capabilities in Chrome use the test separately like this: *http://localhost:8888/resources/master/tg-entity-master-test-save-new-entity.html*.
