We are typically using a three level hierarchy for the names of the checks with "." separating the levels. In general, the form of the names is object.property.checkType.

The first level includes:

|Object|Definition|
|:------|:------|
|repository|An collection of metadata, data, or other items and the organization that manages the collection.|
|metadata|Structured and standard information about a resource, i.e. the metadata record itself. For example, the metadata.identifier.present check tests for the presence of an identifier for the metadata (i.e. not an identifier for the resource).|
|resource|The primary object being described by the metadata. Examples from the DataCite resourceTypeGeneral vocabulary include: Audiovisual, Collection, DataPaper, Dataset, Event, Image, InteractiveResource, Model, PhysicalObject, Service, Software, Sound, Text, Workflow, Other. Ecology Metadata Language includes five resources: dataset, citation, software, and protocol.|
|entity|a thing with distinct and independent existence and properties.|
|award|A grant or contract that provides financial or other support for the work that resulted in creation of the resource.|
|coverage||
|provenance||
|quality||
|sampling||
|reuse||


## Check Names
This Table lists the current check names.

| Level 1  | Level 2  | level 3 |
|:------|:------|:---|
|award|funder|present |
||funderIdentifier|present |
||funderIdentifierType|present |
||identifier|present |
|coverage|contentType|present |
||in|arctic |
|entity|access|public |
||attributeCodeList|congruent |
||attributeDefinition|present |
|||sufficient |
||attributeDomain|present |
||attributeEnumeratedDomains|present |
||attributeMeasurementScale|present |
||attributeMissingValueCodes|present |
||attributeName|differs |
||attributeNames|unique |
||attributePrecision|present |
||attributeStorageType|congruent |
|||present |
||attributeUnits|present |
||constraint|cardinality |
||description|present |
||identifier|present |
|||resolvable |
||identifierType|present |
||items|present |
||name|present |
|||unique |
||qualityDescription|present |
||type|present |
|metadata|creationDate|present |
||identifier|present |
|||resolvable |
||license|present |
||licenseType|present |
||licenseTypeIdentifier|present |
||revisionDate|present |
||schema|isValid |
|provenance|processStepCode|present |
||sourceEntity|present |
||trace|present |
|||sufficient |
|quality|annotations|presence |
|repository|citationLinkages|provided |
||counterUsage|provided |
|resource|abstract|length |
|||sufficient |
||access|anonymous |
|||authenticated |
||accessControlRules|specified |
||checksum|congruent |
|||present |
||citation|present |
||creator|affiliation|
|||Identifier|
|||IdentifierType|
|||present |
||distribution|contact|
|||contactIdentifier|
|||present |
||format|nonproprietary |
|||present |
||geographic|description|
||identifier|present |
|||resolvable |
||identifierType|present |
||keywords|controlled |
|||minimum |
||keywordType|present |
||landingPage|hasSchema|
|||present |
||license|Identifier|
|||IdentifierType|
|||present |
||methods|present |
||naturalLanguageKeywords|present |
||publicationDate|present |
|||timeframe |
||publisher|present |
||publisherIdentifier|present |
||revisionDate|present |
||serviceLocation|present |
||serviceProvider|present |
||serviceType|present |
||spatialExtent|present |
||taxonomicExtent|present |
||temporalExtent|present |
||title|length |
|||sufficient |
||type|present |
||UsageRights|present |
||verticalExtent|present & dataset|
|reuse|citation|count |
|sampling|description|present |