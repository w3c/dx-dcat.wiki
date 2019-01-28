This page is for proposals related to the [alignments and crosswalks milestone](https://github.com/w3c/dxwg/milestone/4). See these [constituent issues](https://github.com/w3c/dxwg/issues?q=is%3Aissue+label%3Aalignment)

# PROF - [VOAF](http://purl.org/vocommons/voaf) - [ADMS](https://www.w3.org/TR/vocab-adms/) alignment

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
| **ASSET** | **VOCABULARY**| **PROFILE** |
| dct:title |  ||
| dct:description | ||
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
| dct:relation | ||
| adms:status |  ||
| adms:interoperabilityLevel |  ||
| dct:type |  ||
| dct:language |  ||
| dct:temporal |  ||
| amds:identifier | | ~prof:token  *(soon to be defined as rdfs:subPropertyOf)* |
| dcat:landingPage |  ||
| wdrs:describedby |  ||
| foaf:page |  ||
| dcat:contactPoint |  ||
| dct:spatial |  ||
| dcat:theme |  ||
|  | ~ voaf:usedBy   | prof:hasProfile |
|  | ~ voaf:reliesOn | prof:isProfileOf  |
| | |?|
| | |?|
| | |?|
| | |?|
| | |?|
| **ASSET DISTRIBUTION** | - |**RESOURCE DESCRIPTOR** |
| dct:issued |  ||
| dct:modified |  ||
| dct:title |  ||
| dct:description | ||
| dcat:accessURL | |prof:hasArtifact |
| dcat:downloadURL ||  |
| dct:publisher |  ||
| dct:format | |dct:format |
| dct:mediaType ||  |
| dct:license |  ||
| adms:status |  ||
| adms:representationTechnique || ~ dct:conformsTo |
| | | prof:resourceRole |


Classes in **bold**
## PROF -> [DCAT (rev)](https://www.w3.org/TR/vocab-dcat-2/)
| PROF | DCAT (rev) |
|---------|---------------------|----------------------------------------------------|
| **Profile** |**Dataset** (rdfs:subClassOf, via **adms:Asset**)|
| **Resource Descriptor** |**Distribution** (rdfs:subClassOf, via **adms:AssetDistribution**)|
| **Resource Role** ||