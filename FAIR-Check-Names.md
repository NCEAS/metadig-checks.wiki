We are using a hierarchy for the names of the checks with "." separating the levels. In general, the form of the names is object.property.checkType. In some cases the object name has multiple levels (i.e. resource.contact.affiliation)

## Check Names
This Table lists the current check names.

| Level 1  | Level 2  | level 3 |  Level 4  | Level 5  | Level 6 | Type | Labels |
|:---|:---|:---|:---|:---|:---|:---|:---|
|award|funder|identifier|type|present| |Supporting|FAIR Suite,Findable
||||present| | |Supporting|DataCite,FAIR Suite,Findable
||||schemaURI|present| |Supporting|DataCite,FAIR Suite
||identifier|type|present| | |Supporting|FAIR Suite,Findable
|||present| | | |Supporting|DataCite,FAIR Suite,Findable
|||resolvable| | | |Supporting|FAIR Suite,Findable
|||schemaURI|present| | |Supporting|DataCite,FAIR Suite
|coverage|contentType|present| | | |Supporting|FAIR Suite,Interoperable,prototyped,question
|entity|identifier|schemaURI|present| | |Supporting|DataCite,FAIR Suite
||provenance|isSourceOf|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||isPreviousVersionOf|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||isNewVersionOf|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||obsoletes|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||isObsoletedBy|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||isDerivedFrom|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||isIdenticalTo|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||isOriginalFormOf|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||isVariantFormOf|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||hasPart|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||isPartOf|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|metadata|creationDate|present| | | |Essential|Accessible,FAIR Suite,Findable,Interoperable,Reusable
||identifier|type|present| | |Essential|DataCite,FAIR Suite,Findable
|||present| | | |Essential|DataCite,FAIR Suite,Findable,prototyped,question
|||resolvable| | | |Essential|Accessible,DataCite,FAIR Suite,Findable,prototyped
|||schemaURI|present| | |Essential|DataCite,FAIR Suite,Findable
||license|identifier|type|present| |Supporting|Accessible,FAIR Suite,Findable,Interoperable,Reusable
||||present| | |Essential|Accessible,FAIR Suite,Findable,Interoperable,Reusable
||||resolvable| | |Supporting|FAIR Suite
||||schemaURI|present| |Supporting|DataCite,FAIR Suite
|||present| | | |Essential|ESS-DIVE Suite,FAIR Suite,Reusable,prototyped,question
||revisionDate|present| | | |Supporting|FAIR Suite
||schema|isValid| | | |Supporting|FAIR Suite,Interoperable,question
|provenance|trace|present| | | |Supporting|FAIR Suite,Reusable,prototyped,question
|||sufficient| | | |Supporting|FAIR Suite,Reusable,question
||sourceEntity|present| | | |Supporting|FAIR Suite,Reusable,prototyped
||processStepCode|present| | | |Supporting|FAIR Suite,Reusable,prototyped,question
|quality|annotations|presence| | | |Supporting|DocumentationCluster,FAIR Suite,Findable
|repository|counterUsage|provided| | | |Supporting|FAIR Suite,Reusable,question
||citationLinkages|provided| | | |Supporting|FAIR Suite,Reusable,question
|resource|abstract|present| | | |Essential|DataCite,FAIR Suite,Findable
||contact|affiliation|identifier|type|present|Supporting|DataCite,FAIR Suite,Interoperable,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Interoperable,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Interoperable,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
||||present| | |Supporting|DataCite,FAIR Suite,Interoperable,Reusable
|||identifier|type|present| |Supporting|DataCite,FAIR Suite,Interoperable,Reusable
||||present| | |Supporting|DataCite,FAIR Suite,Interoperable,Reusable
||||resolvable| | |Supporting|DataCite,FAIR Suite,Interoperable,Reusable
||||schemaURI|present| |Supporting|DataCite,FAIR Suite
|||email|present| | |Essential|DataCite,FAIR Suite,Findable
|||present| | | |Essential|DataCite,FAIR Suite,Interoperable,Reusable
||creator|affiliation|identifier|type|present|Supporting|DataCite,FAIR Suite
|||||resolvable| |Supporting|DataCite,FAIR Suite
|||||present| |Supporting|DataCite,FAIR Suite,Findable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
||||present| | |Essential|DataCite,FAIR Suite,Findable
|||identifier|type|present| |Supporting|DataCite,FAIR Suite,Findable,question
||||present| | |Supporting|DataCite,ESS-DIVE Suite,FAIR Suite,Findable,prototyped,question
||||resolvable| | |Supporting|DataCite,FAIR Suite
||||schemaURI|present| |Supporting|DataCite,FAIR Suite
|||type|present| | |Supporting|DataCite,FAIR Suite,Reusable
|||email|present| | |Essential|DataCite,FAIR Suite,Findable
|||present| | | |Essential|DataCite,ESS-DIVE Suite,FAIR Suite,Findable,prototyped,question
||distribution|contact|identifier|type|present|Supporting|Accessible,DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|Accessible,DataCite,FAIR Suite,Reusable
|||||present| |Supporting|Accessible,DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
||||present| | |Essential|Accessible,DataCite,FAIR Suite,prototyped
||||email|present| |Essential|DataCite,FAIR Suite,Findable
|||present| | | |Essential|Accessible,FAIR Suite,prototyped
||format|present| | | |Essential|DataCite,FAIR Suite,Interoperable,Reusable
|||nonproprietary| | | |Supporting|ESS-DIVE Suite,FAIR Suite,Reusable,prototyped
||identifier|type|present| | |Essential|Accessible,DataCite,FAIR Suite,Findable
|||present| | | |Essential|Accessible,DataCite,FAIR Suite,Findable
|||resolvable| | | |Essential|Accessible,DataCite,FAIR Suite,Findable
|||schemaURI|present| | |Essential|DataCite,FAIR Suite,Findable
||keywords|type|present| | |Essential|FAIR Suite,Findable,prototyped
|||controlled|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
||||vocabulary|resolvable| |Supporting|DataCite,FAIR Suite,Findable
||||present| | |Essential|DataCite,ESS-DIVE Suite,FAIR Suite,Findable,prototyped
|||present| | | |Essential|DataCite,FAIR Suite,Findable,prototyped
|||overlap| | | |Supporting|ESS-DIVE Suite,Findable
|||minimum| | | |Supporting|ESS-DIVE Suite,Findable
||landingPage|present| | | |Essential|Accessible,DataCite,ESS-DIVE Suite,FAIR Suite,prototyped,question
|||resolvable| | | |Supporting|Accessible,DataCite,FAIR Suite
|||Schema|org|present| |Essential|FAIR Suite,Interoperable
||license|contact|identifier|type| |Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Essential|DataCite,FAIR Suite,Reusable
||||present| | |Essential|DataCite,FAIR Suite,Reusable
||||email|present| |Essential|DataCite,FAIR Suite,Findable
|||identifier|type|present| |Essential|DataCite,FAIR Suite,Reusable
||||present| | |Essential|DataCite,FAIR Suite,Reusable
||||resolvable| | |Supporting|DataCite,FAIR Suite,Reusable
||||schemaURI|present| |Supporting|DataCite,FAIR Suite
|||present| | | |Essential|DataCite,FAIR Suite,Reusable
||publisher|identifier|type|present| |Essential|FAIR Suite
||||present| | |Essential|Accessible,FAIR Suite,prototyped
||||resolvable| | |Supporting|FAIR Suite
||||schemaURI|present| |Supporting|DataCite,FAIR Suite
|||email|present| | |Essential|DataCite,FAIR Suite,Findable
|||present| | | |Essential|DataCite,FAIR Suite,Findable,prototyped
||spatialExtent|placeName|present| | |Supporting|DataCite,FAIR Suite,Reusable
|||polygon|present| | |Supporting|DataCite,FAIR Suite,Reusable
|||boundingBox|present| | |Essential|DataCite,FAIR Suite,Reusable
|||present| | | |Essential|DataCite,ESS-DIVE Suite,FAIR Suite,Findable,prototyped
|||point| | | |Supporting|DataCite,FAIR Suite,Reusable
||title|present| | | |Essential|DataCite,FAIR Suite
|||length| | | |Supporting|Arctic Data Center Suite,ESS-DIVE Suite,FAIR Suite,Findable,KNB Suite,prototyped
|||sufficient| | | |Supporting|DataCite,ESS-DIVE Suite,FAIR Suite,Findable
||type|present| | | |Essential|DataCite,FAIR Suite,Findable
||date|submission|present| | |Supporting|DataCite,FAIR Suite,Findable
|||publication|present| | |Essential|DataCite,ESS-DIVE Suite,FAIR Suite,Findable,prototyped
|||revision|present| | |Supporting|DataCite,FAIR Suite,Findable,prototyped,question
||related||||||
||size|present| | | |Supporting|DataCite,FAIR Suite,Reusable
||provenance|isSourceOf|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||isPreviousVersionOf|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||isNewVersionOf|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||obsoletes|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||isObsoletedBy|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||isDerivedFrom|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||isIdenticalTo|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||isOriginalFormOf|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||isVariantFormOf|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||hasPart|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||isPartOf|identifier|type|present|Supporting|DataCite,FAIR Suite,Reusable
|||||resolvable| |Supporting|DataCite,FAIR Suite,Reusable
|||||present| |Supporting|DataCite,FAIR Suite,Reusable
|||||schemaURI|present|Supporting|DataCite,FAIR Suite
|||processStepCode|present| | |Supporting|DataCite,FAIR Suite
|||sourceEntity|present| | |Supporting|DataCite,FAIR Suite
|||trace|present| | |Supporting|DataCite,FAIR Suite
||||sufficient| | |Supporting|DataCite,FAIR Suite
||geographic|description|present| | |Supporting|Arctic Data Center Suite,DataCite,ESS-DIVE Suite,FAIR Suite,Findable,KNB Suite,prototyped
||publicationDate|timeframe| | | |Supporting|FAIR Suite,Findable
||citation|present| | | |Essential|FAIR Suite,Interoperable,question
||UsageRights|present| | | |Essential|FAIR Suite,Reusable,question
||temporalExtent|present| | | |Essential|DataCite,ESS-DIVE Suite,FAIR Suite,Findable,prototyped
||taxonomicExtent|present| | | |Supporting|FAIR Suite,Findable,prototyped
||service|type|present| | |Essential|FAIR Suite,Interoperable,prototyped
|||provider|present| | |Essential|Accessible,FAIR Suite,prototyped
|||location|present| | |Essential|Accessible,FAIR Suite,prototyped
||methods|present| | | |Essential|Arctic Data Center Suite,DataCite,ESS-DIVE Suite,FAIR Suite,KNB Suite,Reusable,prototyped
||access|public| | | |Essential|Accessible,FAIR Suite,question
||checksum|present| | | |Supporting|FAIR Suite,Interoperable,prototyped
|||congruent| | | |Supporting|FAIR Suite,Interoperable,question
|reuse|citation|count| | | |Supporting|DataCite,FAIR Suite,Reusable
|sampling|description|present| | | |Essential|Arctic Data Center Suite,KNB Suite,prototyped