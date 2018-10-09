## Research Dataset Discovery

This page is for proposals related to the [data aspects & semantics milestone](https://github.com/w3c/dxwg/milestone/7).

> Related Use Case: [ID7](https://www.w3.org/TR/dcat-ucr/#ID7)
> Related issues:
> https://github.com/w3c/dxwg/issues/60 , https://github.com/w3c/dxwg/issues/83 , https://github.com/w3c/dxwg/issues/119, https://github.com/w3c/dxwg/issues/121 , https://github.com/w3c/dxwg/issues/123 , https://github.com/w3c/dxwg/issues/168 

DCAT supports the indication of dataset semantics through 
* [dcat:keyword](https://w3c.github.io/dxwg/dcat/#Property:dataset_keyword) - which has a literal value
* [dcat:theme](https://w3c.github.io/dxwg/dcat/#Property:dataset_theme) - which uses a `skos:Concept` from a controlled vocabulary
* [dct:subject](http://www.dublincore.org/documents/dcmi-terms/#terms-subject) - intended to be used with a link to a value in a controlled vocabulary

The semantics of these properties are quite weak, so additional predicates, some from existing other vocabularies might be used to support more explicit semantic descriptions of datasets, to support cross-domain research data discovery and initial assessment. 

Note: these additional properties would be expected to correspond with slots within the more specialized domain-specific metadata standards such as DDI, DATS, ISO 19115 (Geospatial). Information would be copied up from the specialized metadata records to support description in the DCAT profile. 

### Properties 

| Vocabulary | properties |
|------------|------------|
| [W3C SSN](https://www.w3.org/TR/vocab-ssn/) | [sosa:observedProperty](https://www.w3.org/TR/vocab-ssn/#SOSAobservedProperty) [sosa:hasFeatureOfInterest](https://www.w3.org/TR/vocab-ssn/#SOSAhasFeatureOfInterest) [sosa:usedProcedure](https://www.w3.org/TR/vocab-ssn/#SOSAusedProcedure) [sosa:madeBySensor](https://www.w3.org/TR/vocab-ssn/#SOSAmadeBySensor) [sosa:phenomenonTime](https://www.w3.org/TR/vocab-ssn/#SOSAphenomenonTime) [ssne:hasUltimateFeatureOfInterest](https://w3c.github.io/sdw/proposals/ssn-extensions/#ssn-ext:hasUltimateFeatureOfInterest) |
| [W3C Data Cube](https://www.w3.org/TR/vocab-data-cube/) | [qb:concept](https://www.w3.org/TR/vocab-data-cube/#reference-concepts) [qb:componentProperty](https://www.w3.org/TR/vocab-data-cube/#reference-compspec) (also sub-properties [qb:dimension](https://www.w3.org/TR/vocab-data-cube/#reference-compspec) [qb:measure](https://www.w3.org/TR/vocab-data-cube/#reference-compspec) [qb:attribute](https://www.w3.org/TR/vocab-data-cube/#reference-compspec) |
| [DDI DISCO](https://htmlpreview.github.io/?https://raw.github.com/linked-statistics/disco-spec/master/discovery.html) | `disco:variable` `disco:universe` `disco:analysisUnit` |
| [DATS](http://www.github.com/biocaddie/WG3-MetadataSpecifications) | [isAbout](https://github.com/biocaddie/WG3-MetadataSpecifications/blob/master/json-schemas/dataset_schema.json) [producedBy](https://github.com/biocaddie/WG3-MetadataSpecifications/blob/master/json-schemas/dataset_schema.json) [types](https://github.com/biocaddie/WG3-MetadataSpecifications/blob/master/json-schemas/dataset_schema.json) [dimensions](https://github.com/biocaddie/WG3-MetadataSpecifications/blob/master/json-schemas/dataset_schema.json) |
| [schema.org](https://schema.org/docs/schemas.html) | [schema:variableMeasured](https://pending.schema.org/variableMeasured) [schema:measurementTechnique](https://schema.org/measurementTechnique) [schema:instrument](https://schema.org/instrument) [schema:usesDevice](http://schema.org/usesDevice) [schema:object](https://schema.org/object) |

#### Approximate equivalences
* `schema:object` ~ `sosa:hasFeatureOfInterest` ~ `disco:analysisUnit` ~ `dats:isAbout`
* `disco:universe` ~ `ssne:hasUltimateFeatureOfInterest`
* `schema:instrument` ~ `sosa:madeBySensor` (also `schema:usesDevice` for medical applications)
* `schema:variableMeasured` ~ `sosa:observedProperty` ~ `qb:concept` ~ `disco:variable`
* `schema:measurementTechnique` ~ `sosa:usedProcedure` ~ `dats:producedBy`

### Strawman proposal - DCAT augmented with properties from [SOSA/SSN](https://w3c.github.io/sdw/proposals/ssn-extensions/), [QB](https://www.w3.org/TR/vocab-data-cube/), [DISCO](https://htmlpreview.github.io/?https://raw.github.com/linked-statistics/disco-spec/master/discovery.html)

![DCAT + SSN + DISCO profile](https://raw.githubusercontent.com/w3c/dxwg/gh-pages/dcat/UML/Research%20dataset%20profile.png)

**res:** is a new namespace for research dataset metadata

### Other concerns
- from **DDI**
* collectionFrequency (different to accrualPeriodicity)
* summary statistics ...
* questionaire is a kind of sensor or instrument
- from **Geospatial**
* spatial resolution
* spatial aggregation level

Other important sources to correlate 
* THREDDS/netCDF 
