# Synchronizer

## Overview

This service's primary role was establishing data consistency between two or more data stores by automatically propagating changes from an authoritative data store to non-authoritative store(s). This function has been extended by adding additional operations which perform additional processing on the data.

## Components

The Synchronizer service is made up of one or more driver component(s) that will trigger scans based on some event. Scans produce a result set that the drivers perform one or more operation(s) on in sequential order. 

### [[Drivers]]

### [[Scanners]]

### [[Operations]]

### [[Handlers]]

## Configuration

The Synchronizer is designed to run in Apache Karaf and be wired together by the use of a blueprint. The following example will walk you through how to set up a Synchronizer to copy and entity from one directory to another. This wont be very useful real world but will illustrate how it works. A real world example would be to replace the file persisters with Postgres, Neo4j, etc. 

Lets get started! First we need to create our blueprint and place it in the deploy folder of our Karaf container. 

    <blueprint xmlns="http://www.osgi.org/xmlns/blueprint/v1.0.0" 
           xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
	   xmlns:jaxws="http://cxf.apache.org/blueprint/jaxws" 
	   xmlns:wsa="http://cxf.apache.org/ws/addressing"
	   xmlns:http="http://cxf.apache.org/transports/http/configuration" 
	   xmlns:cxf="http://cxf.apache.org/blueprint/core" 
	   xmlns:sec="http://cxf.apache.org/configuration/security"
	   xsi:schemaLocation="
                http://www.osgi.org/xmlns/blueprint/v1.0.0 
                http://www.osgi.org/xmlns/blueprint/v1.0.0/blueprint.xsd  
                http://cxf.apache.org/transports/http/configuration  
                http://cxf.apache.org/schemas/configuration/http-conf.xsd  
                http://cxf.apache.org/blueprint/jaxws 
                http://cxf.apache.org/schemas/blueprint/jaxws.xsd 
                http://cxf.apache.org/blueprint/core 
                http://cxf.apache.org/schemas/blueprint/core.xsd">
    </blueprint>

Next we need to create the service which will reference myDriver. You can specify multiple drivers to be executed. 

    <bean id="service" class="com.incadencecorp.coalesce.synchronizer.service.SynchronizerService" init-method="start" destroy-method="stop">
        <property name="drivers">
            <array>
                <ref component-id="myDriver" />
            </array>
        </property>
    </bean>

Now lets configure our driver which will run every 60 seconds after a 30 second delayed start. We will also allocate 100 threads to execute myOpertion.

    <bean id="myDriver" class="com.incadencecorp.coalesce.synchronizer.service.drivers.IntervalDriverImpl" init-method="setup">
        <property name="name" value="Driver" />
        <property name="scan" ref="myScanner" />
        <property name="operations">
            <array>
                <ref component-id="myOperation" />
            </array>
        </property>
        <property name="properties">
            <map>
                <entry key="com.incadencecorp.driver.interval" value="60" />
                <entry key="com.incadencecorp.driver.intervalunits" value="SECONDS" />
                <entry key="com.incadencecorp.driver.threads" value="100" />
                <entry key="com.incadencecorp.driver.delay" value="30" />
            </map>
        </property>
    </bean>

Next we will configure a scanner which will scan the folder db1 (relative to the KARAF_BASE) for newly created entities which will be passed on to our operations. It will read 10 (configurable) entities at a time for processing.

    <bean id="myScanner" class="com.incadencecorp.coalesce.synchronizer.service.scanners.FileScanImpl" init-method="setup">
        <property name="name" value="Scanner" />
        <property name="properties">
            <map>
                <entry key="com.incadencecorp.directory" value="db1" />
                <entry key="com.incadencecorp.blocksize" value="10" />
            </map>
        </property>
    </bean>

Next lets configure an operation to take the results of myScanner to write them to db2.

    <bean id="myOperation" class="com.incadencecorp.coalesce.synchronizer.service.operations.CopyOperationImpl">
        <property name="name" value="Operation" />
        <property name="source" ref="sitedss" />
        <property name="target">
                        <array>
                            <bean class="com.incadencecorp.coalesce.framework.persistance.CoalescePersisterWrapper">
                                <argument>

                                </argument>
                                <argument value="true" />
                                <argument>
                                    <array>
                                        <bean class="com.incadencecorp.coalesce.framework.persistance.ObjectMetaData">
                                            <argument value="*" />
                                            <argument value="Metrics" />
                                            <argument value="*" />
                                            <argument value="*" />
                                        </bean>
                                    </array>
                                </argument>
                            </bean>
                        </array>
                    </property>
                    <property name="properties">
                        <map>
                            <entry key="com.incadencecorp.operations.window" value="4" />
                        </map>
                    </property>
                    <property name="handler">
                        <bean class="com.incadencecorp.coalesce.handlers.FileExceptionHandlerImpl">
                            <property name="properties">
                                <map>
                                    <entry key="com.incadencecorp.directory" value="tmp/errors" />
                                    <entry key="com.incadencecorp.subdirlen" value="2" />
                                </map>
                            </property>
                        </bean>
                    </property>
    </bean>

Finally lets configure the persisters for accessing db1 and db2.

    <bean class="com.incadencecorp.coalesce.framework.persistance.FilePersistorImpl">
        <property name="properties">
            <map>
                <entry key="com.incadencecorp.directory" value="tmp/db" />
                <entry key="com.incadencecorp.subdirlen" value="2" />
                                            </map>
                                        </property>
    </bean>