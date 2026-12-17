# BackupAndRestoreManager Specification

## Services

### High Level Specification

- serviceList
- forwardingList
- profileList
- profileInstanceList

### Open API specification (Swagger)

- BackupAndRestoreManager v1.0

### Service Modules

> The following list of Services has been copied from the FWM application for encouraging consistency in Service design and reuse (if applicable).  

- **Documenting firmware approvals (Engineering)**
  - Preparing servers
    - /list-existing-servers
    - /list-incomplete-servers
    - /create-server
    - /update-server
    - /delete-server

- **Administrative**
  - Kicking-off application
    - [/embedYourself](./Services/embedYourself/1.0.0/)
  - Administrate ElasticSearch indexes
    - /list-existing-es-addresses
    - /update-es-address
  - Analyzing historical errors
    - /list-historical-errors
  - Administrate Pulsers
    - /list-existing-pulsers
    - /update-pulser

## Functions

> The following list of Functions has been copied from the FWM application for encouraging consistency in Function design and reuse (if applicable).  

### Administrative

- Ramp-up application
  - [p1ManageBackups](./Functions/Administrative/p1ManageBackups/1.0.0/)  
  - p1LoadEsAddresses
  - p1LoadParameters
  - p1ResolveEsAddress
  - p1CreateDcFromStartupDS

- CyclicProcesses
  - p1Pulser
  - p1TrimHistoricalErrorList

### Interpretation

- _[future work]_

### Validation

- p1ValidationManager
- _[future work]_

### Measurement

- p1MeasureDomain
- _[future work]_

### Monitoring

- p1MonitorDomain
- _[future work]_

### Implementation

- _[future work]_

## Initial Data

### configFile

- configFile

### Domain

- [Information Structure](./InformationStructure/Schema/)
- initial DomainController

## Further Design Aspects

The documents linked in this section are NOT part of the official specification.  
They might be helpful for understanding the overall design and functionality of the BackupAndRestoreManager, but they weren't updated regularly during the specification process.  

External design aspects:  

- Integration with Tools

Internal design aspects:  

- [AutomationArchitecture](./diagrams/AutomationArchitecture.png)
- [High-Level Sequence Diagram](./diagrams/hl_sequence.png)
- User Stories
