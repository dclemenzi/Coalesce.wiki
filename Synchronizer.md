# Synchronizer

## Overview

This service's primary role was establishing data consistency between two or more data stores by automatically propagating changes from an authoritative data store to non-authoritative store(s). This function has been extended by adding additional operations which perform additional processing on the data.

## Components

The Synchronizer service is made up of one or more driver component(s) that will trigger scans based on some event. Scans produce a result set that the drivers perform one or more operation(s) on in sequential order with the results of one operation feeding the others. 

### [[Drivers]]

### [[Scanners]]

### [[Operations]]

### [[Handlers]]
