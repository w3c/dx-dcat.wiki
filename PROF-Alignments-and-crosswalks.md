This page is for proposals related to the [alignments and crosswalks milestone](https://github.com/w3c/dxwg/milestone/4). See these [constituent issues](https://github.com/w3c/dxwg/issues?q=is%3Aissue+label%3Aalignment)

Classes in **bold**

## PROF -> [DCAT (rev)](https://www.w3.org/TR/vocab-dcat-2/) alignment
| PROF | DCAT (rev) | Mapping |
|---|---|---|
| **Profile** |**Resource** ? **Dataset** | rdfs:subClassOf, via **adms:Asset** |
| hasResource | distribution | owl:equivalentProperty ? rdfs:subPropertyOf |
| hasRole | hadRole | *had* v. *has* issue | 
| **Resource Descriptor** | **Distribution** | rdfs:subClassOf, via **adms:AssetDistribution** |
| hasArtifact | accessURL | owl:equivalentProperty |
| dct:format | dct:format | same property |
| dct:conformsTo | dct:conformsTo | same property |
| **Resource Role** | **Role** | rdfs:subClassOf |

## PROF -> [ADMS](https://www.w3.org/TR/vocab-adms/) alignment

| PROF | ADMS | Mapping |
|---|---|---|
| **Profile** | **Asset** | rdf:subClassOf | 
| hasResource | dcat:distribution | owl:equivalentProperty |
| token | identifier | rdfs:subPropertyOf (proposed) |
| **Resource Descriptor** | **Asset Distribution** | rdf:subClassOf | 
| hasArtifact | dcat:accessURL | owl:equivalentProperty |
| dct:format | dct:format | owl:sameAs |
| dct:conformsTo | representationTechnique | ? |

## PROF -> [VOAF](http://purl.org/vocommons/voaf) alignment
| PROF | VOAF | Mapping |
|--|--|--|
| **Profile** | **Vocabulary** | rdf:subClassOf, but only if the PROF thing is RDF |
| isProfileOf | reliesOn | rdfs:subPropertyOf |

## PROF -> [PROV](https://www.w3.org/TR/prov-o/) alignment
| PROF | PROV | Mapping |
|--|--|--|
| **Profile** | **Entity** | rdf:subClassOf |
| isProfileOf | wasDerivedFrom| rdfs:subPropertyOf (proposed) |
| hasRole | wasGeneratedBy/ qualifiedAssociation/ hadRole | *had* v. *has* issue | 
| **Resource Descriptor** |  **Entity** | rdf:subClassOf | 
| hasResource | hadMember | *had* v. *has* issue | 
| **Resource Role** | **Entity** | rdf:subClassOf |

## PROF -> [VANN](http://vocab.org/vann/) alignment
| PROF | VANN | Mapping |
|--|--|--|
| hasToken | preferredNamespacePrefix | owl:equivalentProperty ? |

## PROF -> [Dublin Core Terms](http://purl.org/dc/terms/) alignment
| PROF | DCT| Mapping |
|--|--|--|
| **dct:Standard** | **dct:Standard** | owl:sameAs | 
| dct:format | dct:format | owl:sameAs |
| dct:conformsTo | dct:conformsTo| owl:sameAs |

## PROF -> [SKOS](https://www.w3.org/TR/skos-reference/) alignment
| PROF | SKOS | Mapping |
|--|--|--|
| **ResourceRole** | **Concept** | rdfs:subClassOf | 
