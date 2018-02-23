# Deployment Standards

When deploying a mulesoft application, we must run some tasks before committing to the master-build.

1. Add CICD information to pom.xml
```
...
    <properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
		<mule.version>3.8.4</mule.version>
    	<mule.tools.version>1.2</mule.tools.version>    	
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
		<mule.version>3.8.4</mule.version>
		<mule.tools.version>1.2</mule.tools.version>
		<arm.user>service-mspmac</arm.user>
		<arm.password>junk</arm.password>
		<arm.target>dev-esb-384</arm.target>
		<arm.serverType>server</arm.serverType>
		<arm.env>DEV</arm.env>
		<arm.skip>true</arm.skip>
	</properties>
	
	<distributionManagement>
    	<repository>
    		<id>MACDeploy</id>
    		<url>http://nexus.mspairport.com:8081/nexus/content/repositories/releases/</url>
    	</repository>
		<snapshotRepository>
			<id>MACDeploy</id>
			<url>http://nexus.mspairport.com:8081/nexus/content/repositories/mspairport-mule/</url>
		</snapshotRepository>
    </distributionManagement>   
    <scm>
        <url>https://github.com/mspmac/${repository_name}</url>
    	<connection>scm:git:git://github.com/mspmac/${repository_name}</connection>
    	<developerConnection>scm:git:https://github.com/mspmac/${repository_name}</developerConnection>
    	<tag>HEAD</tag>
    </scm>

	<build>
		<plugins>
			<plugin>
				<groupId>org.mule.tools.maven</groupId>
				<artifactId>mule-maven-plugin</artifactId>
				<version>2.1.1</version>                                           
				<configuration>
					<skip>${arm.skip}</skip>
					<deploymentType>arm</deploymentType>
					<username>${arm.user}</username>
					<password>${arm.password}</password>
					<target>${arm.target}</target>
					<!-- One of: server, serverGroup, cluster -->
					<targetType>${arm.serverType}</targetType>
					<environment>${arm.env}</environment>
				</configuration>
				<executions>
					<execution>
						<id>deploy</id>
						<phase>deploy</phase>
						<goals>
							<goal>deploy</goal>
						</goals>
					</execution>
				</executions>
			</plugin>
                ....

        <!-- Remove mspmac domain information, conflict occurs when building release -->    
```
2. Commit the pom.xml changes to the GitHub repository and submit a Pull Request to merge to the stable branch.
  
3. Create a new jenkins job using the following steps.

## Accessing Jenkins

 1. To access Jenkins, click on the following URL: http://jenkins.mspairport.com/8080/
 2. Login to Jenkins using your network login and password.

## Setting Up a Jenkins Release Build Job
 1. From the Jenkins Dashboard, click on New Item to display the New Job page as shown in the following screenshot.
![Figure 1: Create Jenkins Job](https://user-images.githubusercontent.com/20645124/34839605-cd6ad568-f6c7-11e7-8dde-8723cdebf85b.png)
 2. Enter a name for the new job in the “Enter an item name field”
 3. Select the “Maven Project” option and click OK
 4. The Configure Job page is displayed with the Maven project name field automatically filled in as shown in the screenshot below.

![Figure 2: Configure Jenkins Job](https://user-images.githubusercontent.com/20645124/34835618-ec695866-f6ba-11e7-912e-08b623c6b927.png)

 5. Click on the GitHub project checkbox and type the Project URL
 6. Click on the Source Code Management tab at the top of the page.
 7. Click the “Git” radio button
 8. Type the GitHub Repository URL for your project in the “Repository URL” field.
 9. Select “mac-jenkins” in the Credentials dropdown     
10. Type /refs/heads/stable in the “Branch Specifier” field.
11. Click on the Add button next to Additional Behaviors and select the “Check out to specific local branch” button.
12. Enter stable in the Branch name field

![Figure 3: Configure Git Release](https://user-images.githubusercontent.com/20645124/34843069-0c667d3e-f6d3-11e7-8e02-704561ac30ab.png) 

13. Click on the Build Environment tab at the top of the page.
14. Click the Maven release build checkbox and keep the default release build settings

![Figure 4: Configure Maven Release](https://user-images.githubusercontent.com/20645124/34843171-50003062-f6d3-11e7-9470-41b9f04e5d5e.png) 

15. Click on the Build tab at the top of the page.
16. In the Build section, enter pom.xml in the “Root POM” field.
17. Enter clean deploy in the “Goals and options” field
18. Click Save as shown in the screenshot below.

![Figure 5: Save Jenkins Release Config](https://user-images.githubusercontent.com/20645124/34843171-50003062-f6d3-11e7-9470-41b9f04e5d5e.png)

## Running a Jenkins Release Build Job

1. From the Jenkins Dashboard, click on a release build job from the list of active jobs.
2. Click on Perform Maven Release to start the release job manually.
3. The Perform Maven Release page is displayed as shown in the following screenshot.

![Figure 6: Perform Maven Release](https://user-images.githubusercontent.com/20645124/34850338-0895dcfa-f6eb-11e7-9abb-dec125637275.png)

4. Type in the Release Version and Development Version into the fields.
5. Enter GitHub service account and enter the Password obtained from your Team Lead.
6. Click the Schedule Maven Release Build button
7. Observe the build status icon in the Build History section to determine if the job completed successfully as shown in the screenshot below.

![Figure 7: Maven Release Status](https://user-images.githubusercontent.com/20645124/34850356-154c7c42-f6eb-11e7-95a2-9f331769402e.png)