Evidence of implementation of elements added to DCAT in 2019 revision

| New element | implementation |
| -- | -- |
| `dct:conformsTo` |   |
| `dct:creator` |   |
| `dct:hasPart` |   |
| `dct:relation` |   |
| `dct:type` |   |
| `dcat:Resource` | _abstract superclass_ - not implemented directly |
| `dcat:DataService` |   |
| `dcat:DataDistributionService` |  [1] |
| `dcat:catalog` |   |
| `dcat:service` |   |
| `dcat:endpointDescription` |  [2] |
| `dcat:endpointURL` |   |
| `dcat:accessService` |   |
| `dcat:servesDataset` |   |
| `dcat:qualifiedRelation` |   |
| `dcat:hadRole` |   |
| `prov:qualifiedAttribution` |   |
| `prov:wasGeneratedBy` |   |

[1] Three similar implementations where the classes are used to indicate that Linked Data API and SPARQL delivery of a `dcat:Dataset` are `dcat:DataDistributionService` instances:  
http://linked.data.gov.au/dataset/gnaf.ttl,  
http://linked.data.gov.au/dataset/asgs.ttl &  
http://linked.data.gov.au/dataset/geofabric.ttl

[2] ***incomplete***: descriptions of the three SPARQL services in [1] as per the [SPARQL Service description spec](https://www.w3.org/TR/sparql11-service-description/).