_This page is for proposals related to the [data services milestone](https://github.com/w3c/dxwg/milestone/5)._

Two of the listed use-cases relate to the description of data services:

* [DCAT Distribution to describe web services - ID6](https://www.w3.org/TR/dcat-ucr/#ID6)
* [Modeling service-based data access - ID18](https://www.w3.org/TR/dcat-ucr/#ID18)

It has been suggested that **dcat:Distribution** (or a subclass) can be used for the description of a data service, and early drafts of DCAT v1 had WebService, Download and Feed as subclasses, but they are marked "deprecated" in the published vocabulary. Furthermore, in the current core DCAT model **dcat:Distribution** is a second-class resource, often implemented as an RDF blank-node, and is not expected to be accessed or described separately from the **dcat:Dataset** that it represents.

GeoDCAT-AP took a different approach. The adopted solution followed from considering **dcat:Catalog** as a type of service (corresponding to a geospatial catalog service, as a CSW), and used **dctype:Service** for WMS, WFS, WCS etc services.

So a class for Services is already needed, and while **dctype:Service** has supported some implementations, it looks like cataloging services is a first class requirements and needs to be surfaced in the core DCAT model. To support this, I propose a small service taxonomy in the DCAT model that recognizes that **dcat:Catalog** is a services that might catalog services. It adds two classes:

1. **WebService** - an (abstract) superclass of Catalog and
1. **DataService**
as shown in the next figure -

![taxonomy of DCAT web services](https://raw.githubusercontent.com/w3c/dxwg/gh-pages/dcat/images/WebService.png)

New classes and properties are shown here with the **dcat-s:** prefix - if this proposal is accepted I would expect them to be rolled into the dcat: namespace. 

A description of a data-service may be part of a DCAT **Catalog**. And a **DataService** will indicate the **Datasets** that it serves. So the core DCAT model is enhanced as shown in the next figure -

![DCAT core model with DataService added](https://raw.githubusercontent.com/w3c/dxwg/gh-pages/dcat/images/DataService.png)

This enhanced DCAT model allows both **Datasets** and **DataServices** to be cataloged, and for **DataServices** to clearly indicate the **Datasets** served. A classification (controlled vocabulary) of service-types will be needed to provide values for the dcterms:type property of a service (e.g. discovery, view, download, interpolation, ...). This should be formalized as a **skos:ConceptScheme** and associated with a catalog of services through the **dcat:themeTaxonomy** link. **dcterms:conformsTo** should be used to indicate the service definition or standard (e.g. WMS, WFS, SOS, WCS, SPARQL-query, OAI-ORE, ...)

The relationship between **DataService** and **Distribution** needs some more thought. In particular the property **dcat:accessURL** might need supplementing or replacing with **dcat-s:accessService**