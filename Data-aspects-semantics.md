## Research Dataset Discovery

This page is for proposals related to the data aspects & semantics requirements for the DCAT revision.

> Related Use Case: [Dataset aspects [RDSAT] ID7](https://www.w3.org/TR/dcat-ucr/#ID7)
>
> Related issues:
> [Dataset aspects [RDSAT] #60](https://github.com/w3c/dxwg/issues/60) , [Spatial coverage [RSC] #83](https://github.com/w3c/dxwg/issues/83) , [Summary statistics [RSS] #84](https://github.com/w3c/dxwg/issues/84) , [Relation to real world entities #168](https://github.com/w3c/dxwg/issues/168) 

Basic DCAT supports the indication of dataset semantics through 
* [dcat:keyword](https://w3c.github.io/dxwg/dcat/#Property:dataset_keyword) - which has a literal value
* [dcat:theme](https://w3c.github.io/dxwg/dcat/#Property:dataset_theme) - which uses a `skos:Concept` from a controlled vocabulary
* [dct:subject](http://www.dublincore.org/documents/dcmi-terms/#terms-subject) - intended to be used with a link to a value in a controlled vocabulary

The semantics of these properties are quite weak. Specializations or additional predicates might be used to support more explicit semantic descriptions of datasets, to support cross-domain research data **discovery** and initial **assessment**. 

This discussion [has been moved](https://github.com/CSIRO-enviro-informatics/research-profile/blob/master/README.md).