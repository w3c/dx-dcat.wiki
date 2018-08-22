The requirement [RDSC](https://www.w3.org/TR/dcat-ucr/#RDSC) on 'data citation' indicates that the revision of DCAT should "Provide a way to specify information required for data citation (e.g., dataset authors, title, publication year, publisher, persistent identifier)". The associated GitHub issue with discussions is [#61](https://github.com/w3c/dxwg/issues/61) The related use cases is [ID10](https://www.w3.org/TR/dcat-ucr/#ID10). 

A related requirement is that of [Dereferenceable identifiers](https://github.com/w3c/dxwg/issues/53), [RDID](https://www.w3.org/TR/dcat-ucr/#RDID), indicating that identifiers should be encoded as dereferenceable HTTP URIs.

The FORCE11 organization produced the [Joint Declaration of Data Citation Principles](https://www.force11.org/datacitationprinciples)

The [DataCite metadata schema](http://schema.datacite.org/) consists of "a list of core metadata properties chosen for an accurate and consistent identification of a resource for citation and retrieval purposes". The latest version of the DataCite schema is [4.1](http://schema.datacite.org/meta/kernel-4.1/).

The required elements in DataCite are (see Table 1 from http://schema.datacite.org/meta/kernel-4.1/doc/DataCite-MetadataKernel_v4.1.pdf):
- identifier
- creator
- title
- publisher
- publicationYear
- resourceType (that would be Dataset in our case)

DCAT 2014 is missing the ```creator``` information for a Dataset. 

The proposal would be to rely on dct:identifier (or ADMS, see discussion in related issue) and dct:creator. 

In terms of the relationship with the PROV-O, which is being used to represent the dataset provenance, we might want to consider the [Dublin Core to PROV mapping](https://www.w3.org/TR/prov-dc/). 




