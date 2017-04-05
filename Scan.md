# Synchronizer's Scanners

## Overview

Scanners based on some criteria create CachedResultSets for [[SynchronizerDrivers|Drivers]] to perform operations on.

<pre-formatted>

    <bean id="driver" class="com.incadencecorp.coalesce.synchronizer.service.drivers.IntervalDriverImpl" init-method="setup" >
        <property name="scan">
            <bean class="com.incadencecorp.coalesce.synchronizer.service.scanners.AfterLastModifiedScanImpl" init-method="setup">

                ...

            </bean>
        </property>
   
        ...

    </bean>

</pre-formatted>

## After Last Modified Scanner

This implementation looks for changes after a given DateTime which is either passed in as a parameter or read from the configured property loader. Setting the last scanned parameter will overrides the property loader.
 
After a successful scan it records the start time of that scan and sequential scans will be from the last successful. If the property loader is configured the last successful scan is persisted between restarts.

##### Parameters

| Parameter | type | Default | Description | 
| --- | --- | --- | --- |
| com.incadencecorp.scanner.lastscan | DateTime | null |  Last time the scan successfully completed. |

##### Example

<pre-formatted>

    <bean class="com.incadencecorp.coalesce.synchronizer.service.scanners.AfterLastModifiedScanImpl" init-method="setup">
        <property name="name" value="Last Modified Scan" />
        <property name="source" ref="postGres" />
        <property name="propertyLoader">
            <bean class="com.incadencecorp.coalesce.synchronizer.api.common.PropertyLoader">
                <argument ref="connector" />
                <argument value="dss-config.properties" />
            </bean>
        </property>
    </bean>

</pre-formatted>

## File Scanner

This implementation checks a directory for files that have been created with their names being keys of entities. You can pair this with the FileHandlerImpl.

##### Parameters

| Parameter | type | Default | Description | 
| --- | --- | --- | --- |
| com.incadencecorp.directory | String | null | Specifies a directory the scanner can use. This can either be absolute "file:/..." or relative from System.getProperty("user.dir"). |

##### Example

<pre-formatted>

    <bean class="com.incadencecorp.coalesce.synchronizer.service.scanners.FileScanImpl" init-method="setup">
        <property name="name" value="File Scan" />
        <property name="parameters">
            <map>
                <entry key="com.incadencecorp.directory" value="/home/evans_home/n78554/fsd-workspace/karaf/instances/DSS-Synchronizer/errors" />
            </map>
        </property>
    </bean>

</pre-formatted>
