# AttributeValueChangeNotificationStreamer Specification

## Services

### High Level Specification

- [serviceList](./FirmWareManager+services.yaml)
- [forwardingList](./FirmWareManager+forwardings.yaml)
- [profileList](./FirmWareManager+profiles.yaml)
- [profileInstanceList](./FirmWareManager+profileInstances.yaml)

### Open API specification (Swagger)

- [FirmWareManager v1.0](./FirmWareManager.yaml)  

### Service Modules

## Functions

### Administrative

- Ramp-up application
  - [p1ManageFirmware](./Functions/Administrative/p1ManageFirmware/1.0.0/)  
  - [p1LoadEsAddresses](./Functions/Administrative/p1LoadEsAddresses/1.0.0/)
  - [p1LoadParameters](./Functions/Administrative/p1LoadParameters/)  
  - [p1ResolveEsAddress](./Functions/Administrative/p1ResolveEsAddress/)  
  - [p1CreateDcFromStartupDS](./Functions/Administrative/p1CreateDcFromStartupDS/1.0.0/)

- CyclicProcesses
  - [p1Pulser](./Functions/Administrative/p1Pulser/1.0.0/)
  - [p1TrimHistoricalErrorList](./Functions/Administrative/p1TrimHistoricalErrorList/1.0.0/)

## Initial Data

### configFile

- [configFile](./FirmWareManager+config.json)

### Domain

- [UML source](./InformationStructure/Schema/)
- [openApi specification](./InformationStructure/Schema/openApiSpec/informationStructure.yaml)
- [initial DomainController](./InformationStructure/initialData/domain-controller.json)

## Further Design Aspects
