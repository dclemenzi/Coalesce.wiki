1. Install Eclipse or another IDE for Java

    https://spring.io/tools/sts
1. Obtain the Coalesce binaries (2 Options)
  
    1. If you have access to the InCadence Nexus server update settings.xml within your .m2 as follows

                Example to be written

    1. If not download the tarball from: 

       URL to be provided

       And either extract to your local .m2 or import it into a local repository such as Nexus or Artifactory.

1. Create new maven project
1. Add pom reference to coalesce-core and persister-derby

        <artifact>
            <groupId>com.incadencecorp.coalesce</groupId>
            <artifactId>coalesce-core</artifactId>
            <version>${coalesce.version}</</version>
        </artifact>   

        <artifact>
            <groupId>com.incadencecorp.coalesce.persistance</groupId>
            <artifactId>persister-derby</artifactId>
            <version>${coalesce.version}</</version>
        </artifact>  

1. Initialize the Framework

When writing code you can use the CoalesceFramework to abstract away the persistance layer. To do this you initialize the framework to the DB you desire. For unit testing and debugging you can use the Derby persister which is an in memory persister not requiring a backend DB. 

        CoalesceFramework.setAuthoritativePersister(new CoalesceDerbyPersister());

Or if you want Neo4j it would be: 

        CoalesceFramework.setAuthoritativePersister(new CoalesceNeo4jPersister());

Or if you want multiple persister you can do this: 

        CoalesceFramework.setAuthoritativePersister(new CoalesceDerbyPersister());
        CoalesceFramework.setSecondaryPersister(new CoalesceNeo4jPersister(), new CoalescePostgresPersister(), etc);
 
The secondary persisters will get executed in parallel and not block the user's thread.

1. Using the Framework

Now you can retrieve and store coalesce entities to whatever backend the framework is configured for. Please refer to the javadocs for the framework and persisters for additional configuration options.