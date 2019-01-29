This page is for proposals related to the [alignments and crosswalks milestone](https://github.com/w3c/dxwg/milestone/4). See these [constituent issues](https://github.com/w3c/dxwg/issues?q=is%3Aissue+label%3Aalignment)

Classes in **bold**

## PROF -> [DCAT (rev)](https://www.w3.org/TR/vocab-dcat-2/)
| PROF | DCAT (rev) | Mapping |
|---|---|---|
| **Profile** |**Dataset** | rdfs:subClassOf, via **adms:Asset** |
| hasResource | distribution | owl:equivalentProperty |
| **Resource Descriptor** | **Distribution** | rdfs:subClassOf, via **adms:AssetDistribution** |
| hasArtifact | accessURL | owl:equivalentProperty |
| dct:format | dct:format | owl:sameAs |
| **Resource Role** | - | - |

## PROF -> [ADMS](https://www.w3.org/TR/vocab-adms/) alignment

| PROF | ADMS | Mapping |
|---|---|---|
| **Profile** | **Asset** | rdf:subClassOf | 
| hasResource | dcat:distribution | owl:equivalentProperty |
| token | identifier | soon to be a rdfs:subPropertyOf |
| **Resource Descriptor** | **Asset Distribution** | rdf:subClassOf | 
| hasArtifact | dcat:accessURL | owl:equivalentProperty |
| dct:format | dct:format | owl:sameAs |
| dct:conformsTo | representationTechnique | ? |

## PROF -> [VOAF](http://purl.org/vocommons/voaf) alignment
| PROF | VOAF | Mapping |
|--|--|--|
| **Profile** | **Vocabulary** | rdf:subClassOf | but only if the PROF thing is RDF |
| isProfileOf | reliesOn | rdfs:subPropertyOf |