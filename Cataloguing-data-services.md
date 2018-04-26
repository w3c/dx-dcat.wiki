_This page is for proposals related to the [cataloguing data services milestone](https://github.com/w3c/dxwg/milestone/5)._

Two of the listed use-cases relate to the description of data services:

* [DCAT Distribution to describe web services - ID6](https://www.w3.org/TR/dcat-ucr/#ID6)
* [Modeling service-based data access - ID18](https://www.w3.org/TR/dcat-ucr/#ID18)

Early drafts of DCAT v1 had WebService, Download and Feed as subclasses of `dcat:Distribution`, but they are marked "deprecated" in the published vocabulary. In the current core DCAT model `dcat:Distribution` is a second-class resource, and individuals are often implemented as RDF blank-nodes because a Distribution is not expected to be accessed or described separately from the `dcat:Dataset` that it represents. GeoDCAT-AP uses `dctype:Service` for WMS, WFS, WCS (etc) services in the catalog.

## Alternative views

There has been discussion of some alternative breakdowns, abstractions, and subclass hierarchies. 
Depending on your point of view these might simplify or complicate the construction of DCAT catalogues. 
In order to support the discussion I've tried to capture some of the options that I've heard in the diagram below. 

![Some options for cataloguing services and other things](https://raw.githubusercontent.com/w3c/dxwg/gh-pages/dcat/images/Catalog-membership-options.png)

## Chosen solution

In the [2018-04-25 meeting of the DCAT sub-group](https://www.w3.org/2018/04/25-dxwgdcat-minutes) it was resolved to adopt a combination of options E and F. 
This appears to offer both backward compatibility and scalability going forward. 
The following figure attempts to summarize this: 

![Chosen solution for cataloguing services and other things](https://raw.githubusercontent.com/w3c/dxwg/gh-pages/dcat/images/Catalog-membership-resolution.png)

Note the following: 
* the DCAT 2014 backbone is shown in **bold**
* new class- and property- names are only indicative and might change
* the set of sub-classes of `Service` is not complete
* the catalog-membership predicates (in blue) are all sub-properties of `dct:hasPart` 
    * `dcat:dataset` is a sub-property of `dct:hasPart` in DCAT 2014 already
* natural extensibility points are shown in green

The sub-classes of `Service` might be constructed using a `dct:type` property rather than by formal sub-classing. 
Type vocabularies such as [the INSPIRE Spatial data service type vocabulary](https://inspire.ec.europa.eu/metadata-codelist/SpatialDataServiceType) are available for this. 

## Simon's original proposal - now superseded

To satisfy this requirement, I propose that we add one class to DCAT, provisionally called `dcat-s:DataService`, with a corresponding catalog-membership property `dcat-s:dataService`. 

_Note: New classes and properties are shown here with the `dcat-s:` prefix - if this proposal is accepted they can be rolled into the `dcat:` namespace._ 

![taxonomy of DCAT web services](https://raw.githubusercontent.com/w3c/dxwg/gh-pages/dcat/images/Service.png)

The `dct:type` of `dcat-s:DataService` is fixed to **download** (value here from the INSPIRE registry). An individual catalog _service_ might be classified as a `dctype:Service` as well as `dcat:Catalog`, with its `dct:type` fixed to **discovery**.   

A **DataService** should indicate the **Datasets** that it serves. So the DCAT model backbone is extended as shown in the next figure -

![DCAT core model with DataService added](https://raw.githubusercontent.com/w3c/dxwg/gh-pages/dcat/images/Backbone.png)

Following the precedent of `dcat:dataset`, each of `dcat-s:dataService` and `dcat-s:servesData` can be sub-properties of `dct:hasPart`. 

This enhanced DCAT model allows both **Datasets** and **DataServices** to be cataloged explicitly, and for **DataServices** to clearly indicate the **Datasets** served. A classification (controlled vocabulary) of service-types will be needed to provide values for the `dcterms:type` property of a service (e.g. discovery, view, download, interpolation, ... e.g. https://inspire.ec.europa.eu/metadata-codelist/SpatialDataServiceType). `dcterms:conformsTo` should be used to indicate the service definition or standard (e.g. WMS, WFS, SOS, WCS, SPARQL-query, OAI-ORE, ...)

The relationship between **DataService** and **Distribution** needs some more thought. In particular the property `dcat:accessURL` might need supplementing or replacing with `dcat-s:accessService`.