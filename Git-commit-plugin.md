# What is this for

The Maven git commit plugin generates a file with all the info from the git repository status when the project is packaged. This way you can always know which exact commit the packages was generated from.

# Adding the plugin

```xml
<build>
    <plugins>
        ....
	<!-- Generates git commit info. -->
	<plugin>
            <groupId>pl.project13.maven</groupId>
	    <artifactId>git-commit-id-plugin</artifactId>
	    <version>2.2.4</version>
	    <executions>
	        <execution>
		    <id>get-the-git-infos</id>
		    <goals>
		        <goal>revision</goal>
		    </goals>
		</execution>
	    </executions>
	    <configuration>
	        <dotGitDirectory>${project.basedir}/.git</dotGitDirectory>
		<prefix>git</prefix>
		<verbose>false</verbose>
		<generateGitPropertiesFile>true</generateGitPropertiesFile>
                <generateGitPropertiesFilename>${project.build.outputDirectory}/git.properties</generateGitPropertiesFilename>
		<format>json</format>
		    <gitDescribe>
		    <skip>false</skip>
		    <always>false</always>
  		    <dirty>-dirty</dirty>
		</gitDescribe>
            </configuration>
        </plugin>
    </plugins>
</build>
```

# Using the plugin

Every time the project is build - like in mvn package - a git.properties file will be created in the target/classes directory, containing all the info configured before.








