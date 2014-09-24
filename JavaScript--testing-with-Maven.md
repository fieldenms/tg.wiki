This is a step-by-step instruction for integrating Jasmine testing framework with maven.
### Requirements
* JDK 1.6+
* Maven 3.0.4+
### Step 1
Update POM file of the project with the following instructions:

{{{
                        <plugin>
				<groupId>com.github.searls</groupId>
				<artifactId>jasmine-maven-plugin</artifactId>
				<version>1.3.1.5</version>
				<executions>
					<execution>
						<goals>
							<goal>test</goal>
						</goals>
					</execution>
				</executions>
			</plugin>
}}}
 