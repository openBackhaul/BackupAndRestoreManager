# BackupAndRestoreManager

Autonomously creates backup files of microwave devices required for troubleshooting.

## Location

The BackupAndRestoreManager belongs to the Automated Network Management.  

## Description

BARM is an autonomous maintenance function that ensures a set of backup files for each individual microwave device is continuously maintained and kept up to date.  
It follows the design pattern for AutomationApplications.  

## Relevance

BARM is exclusively responsible for managing the backup file server for microwave devices.  
In case of failure, no backup files are available to restore the microwave network.  

## Resources

- [Specification](./spec/)
- [TestSuite](./testing/)
- [Implementation](./server/)

## Comments

This application is part of the ComarchOSS replacement project, respectively its [_BackupAndRestore](https://github.com/openBackhaul/_BackupAndRestore) module.  
