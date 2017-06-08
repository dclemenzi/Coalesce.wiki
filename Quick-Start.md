## Install Eclipse or another IDE for Java

https://spring.io/tools/sts

## Obtain the Coalesce Binaries
  
##### Access to InCadence Nexus

Update settings.xml within your .m2 by adding the repository information:

    Example to be written

And enter your credetntials

    Example to be written

##### No Access to InCadence Nexus

Obtain the Coalesce tar ball (or compile the source code) and either extract to your local .m2 or import it into a local repository such as Nexus or Artifactory. 

## Create New Maven Project

http://www.tech-recipes.com/rx/39279/create-a-new-maven-project-in-eclipse/

## Add pom reference to coalesce-core and persister-derby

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

## Initialize the Framework

When writing code you can use the CoalesceFramework to abstract away the persistance layer. To do this you initialize the framework to the DB you desire. For unit testing and debugging you can use the Derby persister which is an in memory persister not requiring a backend DB. 

        CoalesceFramework.setAuthoritativePersister(new CoalesceDerbyPersister());

Or if you want Neo4j it would be: 

        CoalesceFramework.setAuthoritativePersister(new CoalesceNeo4jPersister());

Or if you want multiple persister you can do this: 

        CoalesceFramework.setAuthoritativePersister(new CoalesceDerbyPersister());
        CoalesceFramework.setSecondaryPersister(new CoalesceNeo4jPersister(), new CoalescePostgresPersister(), etc);
 
The secondary persisters will get executed in parallel and not block the user's thread.

Now you can retrieve and store coalesce entities to whatever backend the framework is configured for. Please refer to the javadocs for the framework and persisters for additional configuration options.