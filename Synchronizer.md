# Synchronizer

## Overview

This service's role is establishing data consistency between two or more data stores, automatically propagating changes from an authoritative data store to a non-authoritative store. Data stores can become out of sync due to network interruptions, server down time, data corruption, or other related issues. If we assume the authoritative data store has implemented proper fail over safe guards and data backup it can be used to seed other databases used by Coalesce applications. 

## Components

The Syncrhonizer service is made up of one or more driver component(s) that will trigger scans based on some event. Scans produce a result set that the driver will perform one or more operation(s) on in sequential order with the results of one operation feeding the others. 

### [[Drivers]]

### [[Scanners]]

### [[Operations]]

### [[Handlers]]
