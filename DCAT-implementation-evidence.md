Evidence of implementation of elements added to DCAT in 2019 revision

| New element | implementation |
| -- | -- |
| `dct:conformsTo` | DCAT-AP, GeoDCAT-AP, [DataCite+DCAT-AP](https://ec-jrc.github.io/datacite-to-dcat-ap/)  |
| `dct:creator` | GeoDCAT-AP, [DataCite+DCAT-AP](https://ec-jrc.github.io/datacite-to-dcat-ap/)  |
| `dct:hasPart` | DCAT-AP, GeoDCAT-AP, [DataCite+DCAT-AP](https://ec-jrc.github.io/datacite-to-dcat-ap/)  |
| `dct:relation` | DCAT-AP, GeoDCAT-AP, [DataCite+DCAT-AP](https://ec-jrc.github.io/datacite-to-dcat-ap/) |
| `dct:type` | DCAT-AP, GeoDCAT-AP, [DataCite+DCAT-AP](https://ec-jrc.github.io/datacite-to-dcat-ap/)  |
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
| `prov:qualifiedAttribution` | GeoDCAT-AP |
| `prov:wasGeneratedBy` | [DataCite+DCAT-AP](https://ec-jrc.github.io/datacite-to-dcat-ap/) |

[1] Three similar implementations where the classes are used to indicate that Linked Data API and SPARQL delivery of a `dcat:Dataset` are `dcat:DataDistributionService` instances:  
http://linked.data.gov.au/dataset/gnaf.ttl,  
http://linked.data.gov.au/dataset/asgs.ttl &  
http://linked.data.gov.au/dataset/geofabric.ttl

[2] ***incomplete***: descriptions of the three SPARQL services in [1] as per the [SPARQL Service description spec](https://www.w3.org/TR/sparql11-service-description/).

## Instructions to report DCAT revised implementations
(**Please ignore this section, the following instructions are not final, they are an attempt to exemplify possible instructions for collecting the DCAT implementations, which need to be revised. **)

 For any catalog or dataset implementing the DCAT revised, please send an email at public-dxwg-comments@w3.org, specifying the location of your implementation ( file and/or SPARQL endpoint URI) as well as any piece of information required to query it.