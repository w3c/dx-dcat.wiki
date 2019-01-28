This page is for proposals related to the [alignments and crosswalks milestone](https://github.com/w3c/dxwg/milestone/4). See these [constituent issues](https://github.com/w3c/dxwg/issues?q=is%3Aissue+label%3Aalignment)

# PROF - VOAF - ADMS alignment

NB: The alignments shown in the table include only the main ADMS classes. 

| ADMS |VOAF |PROF |
|---------|---------------------|----------------------------------------------------|
| **ASSET REPOSITORY** |  ||
| dct:title |  ||
| dct:description |  ||
| dct:issued |  ||
| dct:modified |  ||
| dcat:accessURL |  ||
| adms:supportedSchema |  ||
| **ASSET** | **VOCABULARY**|**BASE SPECIFICATION**, **PROFILE** |
| dct:title |  ||
| dct:description | | dct.description |
| skos:altLabel |  ||
| dct:issued |  ||
| dct:modified |  ||
| dcat:keyword |  ||
| owl:versionInfo | | |
| adms:versionNotes |  ||
| dcat:landingPage |  ||
| dct:publisher |  ||
| dcat:distribution | | prof:hasResource |
| adms:includeAsset |  ||
| adms:sample |  ||
| adms:translation |  ||
| adms:prev |  ||
| adms:last |  ||
| adms:next |  ||
| dct:relation | | dct:relation |
| adms:status |  ||
| adms:interoperabilityLevel |  ||
| dct:type |  ||
| dct:language |  ||
| dct:temporal |  ||
| amds:identifier | | ~prof:token |
| dcat:landingPage |  ||
| wdrs:describedby |  ||
| foaf:page |  ||
| dcat:contactPoint |  ||
| dct:spatial |  ||
| dcat:theme |  ||
|  | ~ voaf:usedBy   | prof:hasProfile |
|  | ~ voaf:reliesOn | prof:profileOf  |
| |voaf:metadataVoc|?|
| |voaf:extends|?|
| |voaf:specializes|?|
| |voaf:generalizes|?|
| |voaf:hasEquivalencesWith|?|
| |voaf:hasDisjunctionsWith|?|
| | |?|
| | |?|
| | |?|
| **ASSET DISTRIBUTION** | - |**RESOURCE DESCRIPTOR** |
| dct:issued |  ||
| dct:modified |  ||
| dct:title |  ||
| dct:description | |dct:description |
| dcat:accessURL | |prof:hasArtifact |
| dcat:downloadURL ||  |
| dct:publisher |  ||
| dct:format | |dct:format |
| dct:mediaType ||  |
| dct:license |  ||
| adms:status |  ||
| adms:representationTechnique || ~ dct:conformsTo |
| | | prof:resourceRole |