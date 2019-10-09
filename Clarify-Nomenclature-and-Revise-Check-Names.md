During the September meeting we decided to check all of the check names to make sure that the nomenclature and check naming hierarchy levels were used consistently. After doing this, I recommend the following changes:

1. Replace dataset with resource in all checks  
1. creatorIdentifier > resource.creator.identifier  
1. creatorIdentifierType > resource.creator.IdentifierType  
1. entity.access > delete as resource.access already exists  
1. entity.format.nonproprietary > resource.format.proprietary  
1. keep entity.identifier and entity.identifierType  
1. add resource.identifier and resource.identifierType  
1. entity.checksum.congruent > resource.checksum.congruent  
1. entity.checksum.present > resource.checksum.present  
2. entity.items check should be removed. It is inherently ambiguous.
3. distribution.contact.present > resource.distribution.contact.present
4. distribution.contactIdentifier.present > resource.distribution.contactIdentifier.present
5. add resource.type.present
6. geographic.description.present > resource.geographic.description.present 
7. dataset.entityLicense.present > resource.license.present
8. add resource.license.identifier.present
9. add resource.license.identifierType.present
10. add award.funderidentifierType
11. add metadata.creationDate.present 
12. add metadata.revisionDate.present 
13. add metadata.licenseIdentifier.present 
14. add metadata.licenseIdentifierType.present 
15. entityNames.unique > entity.name.unique
16. delete missing.value.codes as entity.attributeMissingValueCodes.present is there
1. rename repo.* > repository.*
