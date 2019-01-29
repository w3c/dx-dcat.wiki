This page is for proposals related to the [alignments and crosswalks milestone](https://github.com/w3c/dxwg/milestone/4). See these [constituent issues](https://github.com/w3c/dxwg/issues?q=is%3Aissue+label%3Aalignment)

Classes in **bold**

## PROF -> [DCAT (rev)](https://www.w3.org/TR/vocab-dcat-2/)
| PROF | DCAT (rev) | Mapping |
|---|---|---|
| **Profile** |**Dataset** | rdfs:subClassOf, via **adms:Asset** |
| prof:hasResource | dcat:distribution | owl:equivalentProperty |
| **Resource Descriptor** | **Distribution** | rdfs:subClassOf, via **adms:AssetDistribution** |
| prof:hasArtifact | dcat:accessURL | owl:equivalentProperty |
| dct:format | dct:format | owl:sameAs |
| **Resource Role** | - | - |

## PROF -> [ADMS](https://www.w3.org/TR/vocab-adms/) alignment

NB: The alignments shown in the table include only the main ADMS classes. 
| PROF | ADMS | Mapping |
|---|---|---|
| **Profile** | **Asset** | rdf:subClassOf | 
| prof:hasResource | dcat:distribution | owl:equivalentProperty |
| prof:token | adms:identifier | soon to be a rdfs:subPropertyOf |
| **Resource Descriptor** | **Asset Distribution** | rdf:subClassOf | 
| prof:hasArtifact | dcat:accessURL | owl:equivalentProperty |
| dct:format | dct:format | owl:sameAs |
| dct:conformsTo | adms:representationTechnique | ? |

## PROF -> [VOAF](http://purl.org/vocommons/voaf) alignment
| PROF | VOAF | Mapping |
|--|--|--|
| **Profile** | **Vocabulary** | rdf:subClassOf | but only if the PROF thing is RDF |
| prof:isProfileOf | voaf:reliesOn | rdfs:subPropertyOf |