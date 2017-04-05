# Synchronizer

## Overview

This service's role is establishing data consistency between two or more data stores, automatically propagating changes from an authoritative data store to a non-authoritative store. Data stores can become out of sync due to network interruptions, server down time, data corruption, or other related issues. If we assume the authoritative data store has implemented proper fail over safe guards and data backup it can be used to seed other databases used by Coalesce applications. 

## Components

The Syncrhonizer service is made up of one or more driver component(s) that will trigger scans based on some event. Scans produce a result set that the driver will perform one or more operation(s) on in sequential order with the results of one operation feeding the others. 

### [[SynchronizerDrivers|Drivers]]

### [[SynchronizerScanners|Scanners]]

### [[SynchronizerOperations|Operations]]

### [[SynchronizerHandlers|Handlers]]

## Modes

### Event Driven Scan

This mode starts a scan when an event triggers from the plug able driver interface. When this scan starts it uses the start time of the last scan to determine which objects needs to be inspected. Any changes made during the scan  will be picked up during the next scan. This may result in duplicate processing but changes wont be lost. Drivers can also specify entity keys that will be checked regardless of when they were last modified.

1. Obtain start time in memory.
2. Query authoritative database for all Coalesce entities that have been modified after the last scan and any specified keys. 
3. Query non-authoritative database for the last modified time stamps for all entities returned in the first query. 
4. Compare time stamps; if they don't match update non-authoritative database with the updated entity. 
5. repeat from step 3 for each non-authoritative databases.
6. Store start time in property file indicating the time of the last successful scan. 

#### Interval Driver

This driver will trigger a scan on a configurable interval. 

#### Property Driver

This driver will trigger a scan when a property value is set on the system. It clears the property just before triggering the scan in case another process needs to set it during the scan.

### Complete Scan

This mode will compare all the Coalesce entities in the database to ensure consistency and can be triggered via the interface or by deleting the last successful scan time stamp. 

1. Obtain start time in memory.
2. Query authoritative database for all Coalesce entities. 
3. Query non-authoritative database for the last modified time stamps for all entities returned in the first query. 
4. Compare time stamps; if they don't match update non-authoritative database with the update entity. 
5. repeat from step 3 for each non-authoritative databases.
6. Store start time in property file indicating the time of the last successful scan. 

### Clone Scan

This mode will wipe out the non-authoritative database(s) specified and repopulate them with fresh data.

1. Obtain start time in memory.
2. Clean the non-authoritative databases. (Some persistors may not support this and will have to be manually cleared)
3. Re-register templates (creates any tables / indexes as required). 
4. Query authoritative database for all Coalesce entities. 
5. Update non-authoritative databases. 
6. Store start time in property file indicating the time of the last successful scan. 

