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

Now lets make out driver. 

    <bean id="copyToFileDB" class="com.incadencecorp.coalesce.synchronizer.service.drivers.IntervalDriverImpl" init-method="setup">
        <property name="name" value="File DB Driver" />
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


