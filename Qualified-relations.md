# Pattern

The [Qualified Relation pattern](http://patterns.dataincubator.org/book/qualified-relation.html) is a solution for refining a relationship between entities. It is helpful when additional information about a relationship is required, such as the time-instant or -interval when a relationship existed, or when the complete set of relationships cannot be defined in the base vocabulary. The qualifier is either (preferably) taken from a set of values maintained separately to the base vocabulary (e.g. in a controlled vocabulary), or may be defined inline, i.e. at 'run-time'. 

<table><tr><td> <img src="https://raw.githubusercontent.com/w3c/dxwg/gh-pages/dcat/images/qr.png" /> </td><td> 
 
    ex:Resource2 :relatedResource ex:Resource1 .

    ex:Resource2 :related [
        a :QualifiedRelation ; 
        :hadRole voc32:roleA ; 
        :atTime "2018-05-31T12:00:00.00"^^xsd:dateTime ;
        :resource ex:Resource1 ] . 
</td></tr></table>

Qualified relations are often implemented as blank-nodes, as shown here. 

# Precedents

Examples of qualified relationships in existing W3C vocabularies include:

1. The [qualified terms in Prov-O](https://www.w3.org/TR/prov-o/#description-qualified-terms) each elaborate one of the simple relationships defined in the 'Starting Point' and 'Expanded' parts of the vocabulary. The qualified forms allow for various kinds of qualification, including time, role, plan etc. 
    * The set of qualified terms is [summarized in this diagram](https://www.w3.org/TR/prov-o/diagrams/qualified-patterns.svg). 

2. In the [Organization Ontology](https://www.w3.org/TR/vocab-org/#membership-roles-posts-and-reporting) relationships between `Organizations` and `Agents` (e.g. `Persons`) are implemented using association classes `Post` and `Membership` which allow the role and timing of the relationship to be specified. 
    * Post and Membership can be seen [in this diagram](https://www.w3.org/TR/vocab-org/img/OrgOntology20130502.png). 

3. The [Sample Relations module in SSN](https://www.w3.org/TR/vocab-ssn/#Sample_Relations) supports the wide variety of relationships between `Samples` that are required to describe all potential scenarios in empirical science. 
    * Qualified sample relations can be seen [in this diagram](https://www.w3.org/TR/vocab-ssn/images/sample-relationships.png). 

# DCAT applications

The code for these applications is currently in 
* [DCAT qualified relations extension](https://github.com/w3c/dxwg/blob/dcat-issue79-simon/dcat/rdf/dcat-qualrel.ttl)
* [Relation examples](https://github.com/w3c/dxwg/blob/dcat-issue79-simon/dcat/examples/relation-examples.ttl)

## Agent roles

A generic attribution relationship from a dataset to an agent can be encoded using `prov:wasAttributedTo`. 

Standard specializations (implicitly sub-properties of `prov:wasAttributedTo`) are available from Dublin Core, `dct:contributor`, `dct:creator`, and `dct:publisher`. However, there are many other potential roles for an agent with respect to an entity or resource. These can be encoded using the qualified form [prov:qualifiedAttribution](https://www.w3.org/TR/prov-o/#qualifiedAttribution) from **PROV-O**, as shown in the following example: 
```
ex:DS987
  a dcat:Dataset ;
  prov:qualifiedAttribution [
    a prov:Attribution ;
    prov:agent <https://www.ala.org.au/> ;
    dcat:hadRole <https://inspire.ec.europa.eu/metadata-codelist/ResponsiblePartyRole/distributor>
  ] ;
  prov:qualifiedAttribution [
    a prov:Attribution ;
    prov:agent <https://www.education.gov.au/> ;
    dcat:hadRole <http://id.loc.gov/vocabulary/relators/fnd>
  ] ;
.    
```
In this example the values of `dcat:hadRole` are taken from the [INSPIRE list of responsible party roles](https://inspire.ec.europa.eu/metadata-codelist/ResponsiblePartyRole) and the [MARC Relators](http://id.loc.gov/vocabulary/relators)

Some **controlled vocabularies of agent roles** are available, including

- CI_RoleCode from [ISO 19115-1:2014](http://standards.iso.org/iso/19115/resources/Codelist/cat/codelists.html)
  - URIs for all of the individual entries are [available from CSIRO](http://registry.it.csiro.au/def/isotc211/CI_RoleCode)
- Subset of CI_RoleCode in [Responsible party role](https://inspire.ec.europa.eu/metadata-codelist/ResponsiblePartyRole) from INSPIRE
- [MARC relators](https://id.loc.gov/vocabulary/relators)
- DataCite contributor types - see [Table 5 in PDF](http://schema.datacite.org/meta/kernel-4.0/doc/DataCite-MetadataKernel_v4.0.pdf) or [XML schema](http://schema.datacite.org/meta/kernel-4.0/include/datacite-contributorType-v4.xsd)

> Note: The `rdfs:domain` of `prov:hadRole` property is `prov:Association` [[PROV-O](https://www.w3.org/TR/prov-o/#hadRole)] i.e. PROV-O roles relate to _activities_, not _entities_. Therefore, a new property `dcat:hadRole` is required to attach a specific role to a `prov:Attribution`. 

## Related datasets

Generic relationships between datasets can be encoded using `dct:relation` (see [Property: resource relation](https://w3c.github.io/dxwg/dcat/#Property:resource_relation)). 

Standard specializations (sub-properties) of `dct:relation` available from [Dublin Core](http://www.dublincore.org/documents/dcmi-terms/#section-2) are: `dct:hasPart` (and its DCAT sub-properties `dcat:distribution`, `dcat:service`, `dcat:catalog` ), `dct:isPartOf`, `dct:conformsTo`, `dct:isFormatOf`, `dct:hasFormat`, `dct:isVersionOf`, `dct:hasVersion`, `dct:replaces`, `dct:isReplacedBy`, `dct:references`, `dct:isReferencedBy`, `dct:requires`, `dct:isRequiredBy`. Entity-entity relations available from [PROV-O](https://www.w3.org/TR/prov-o/#prov-o-at-a-glance) are: `prov:wasInfluencedBy`, `prov:wasDerivedFrom`, `prov:hadRevision`, `prov:alternateOf`, `prov:wasQuotedFrom`, `prov:hadPrimarySource`, `prov:specializationOf`, `prov:hadMember`. The [W3C Data cube vocabulary](https://www.w3.org/TR/vocab-data-cube/) has two properties related to specific sub-setting arrangements:  `qb:slice` for lower dimensional subsets; `qb:observation` for a single item from a dataset . 

![dct:relation sub-properties](https://raw.githubusercontent.com/w3c/dxwg/gh-pages/dcat/images/relation-sub-properties.png)

For cases where none of these are suitable, the qualified relation pattern can be used. 
Standard PROV-O qualified terms to relate entities are `prov:qualifiedDerivation` or `prov:qualifiedInfluence`, but do not appear to cover the full scope required. In particular, they do not fully cover 
- part-whole or entity composition (other than as members of a collection)
- members of a series, including sequential or relative positions within the series
- spatio-temporal and topological relationships

To satisfy this, a new property `dcat:qualifiedRelation` and class `dcat:QualifiedRelationship` could be introduced in DCAT, along with `dcat:hadRole`, and used following this example: 
```
ex:Test987
  a dcat:Dataset ; 
  dcat:qualifiedRelation [
    a dcat:QualifiedRelationship ;
    dcat:target <http://example.org/Test123> ;
    dcat:hadRole "canonical" ;
  ] ;
.
```
In this example the value of `dcat:hadRole` is taken from the [IANA registry of Link Relations](https://www.iana.org/assignments/link-relations/link-relations.xhtml)

Some **controlled vocabularies of dataset relations** are available, including

- DataCite resource relations - see [Table 9 in PDF](http://schema.datacite.org/meta/kernel-4.0/doc/DataCite-MetadataKernel_v4.0.pdf) or [XML schema](http://schema.datacite.org/meta/kernel-4.0/include/datacite-relationType-v4.xsd)
- [MARC relators](https://id.loc.gov/vocabulary/relators) in particular [Relationship sub-types](https://id.loc.gov/search/?q=&q=cs%3Ahttp%3A%2F%2Fid.loc.gov%2Fvocabulary%2Fpreservation%2FrelationshipSubType)
- DS_AssociationTypeCode from [ISO 19115-1:2014](http://standards.iso.org/iso/19115/resources/Codelist/cat/codelists.html)
  - URIs for the individual entries are [available from CSIRO](http://registry.it.csiro.au/def/isotc211/_DS_AssociationTypeCode)
  - URIs for an extended list of entries including PROV-O-aligned terms [available from Geoscience Australia](http://pid.geoscience.gov.au/def/schema/ga/ISO19115-3-2016/codelist/assocTypeCode_codelist.html)
- the [IANA registry of Link Relations](https://www.iana.org/assignments/link-relations/link-relations.xhtml)

## Project context

The term [prov:qualifiedGeneration](https://www.w3.org/TR/prov-o/#qualifiedGeneration) from **PROV-O** may be used to provide details of how an activity provides context for a dataset or other resource, using the following pattern: 
```
ex:DS987 
  a dcat:Dataset ;
  prov:qualifiedGeneration [
    a prov:Generation ;
    prov:activity <https://collections.ala.org.au/public/show/dp3904> ;
    prov:atTime "2014-05-31T12:00:00"^^xsd:dateTime 
  ] ;
.    
```
Here the qualified relation pattern allows us to add a time-stamp to the association between a data set and the (ongoing) activity which generated it. 

# Simple relations

Simple relations can be mapped to qualified relations using **property-chain-axioms**. 
For example, the well known Dublin Core properties `dct:creator`, `dct:contributor`, `dct:publisher` can be related to the qualified forms from PROV-O as follows:
```
dct:publisher
  rdfs:subPropertyOf prov:wasAttributedTo ;  
  owl:propertyChainAxiom (                   
    [                                      
      rdf:type owl:ObjectProperty ;
      rdfs:subPropertyOf prov:qualifiedAttribution ;
      rdfs:range [
        rdf:type owl:Class ;
        rdfs:subClassOf prov:Attribution ;
        rdfs:subClassOf [
          rdf:type owl:Restriction ;
          owl:hasValue <http://inspire.ec.europa.eu/metadata-codelist/ResponsiblePartyRole/publisher> ;
          owl:onProperty dcat:hadRole ;
        ] ;
      ] ;
    ]
    prov:agent
  ) ;
.
```

i.e. `dct:publisher` is 
- a special cases of `prov:wasAttributedTo`
- corresponding to the property-chain `[ prov:qualifiedAttribution , prov:agent ]` 
- with the value of the `dcat:hadRole` property on the `prov:Attribution` fixed to `<http://inspire.ec.europa.eu/metadata-codelist/ResponsiblePartyRole/publisher>`.  

# DCT to PROV mappings

Some specific entity-entity relationships are included in the [Dublin Core Metadata Terms](http://www.dublincore.org/documents/dcmi-terms/) (with mappings to [PROV-O](https://www.w3.org/TR/prov-o/) taken from [prov-dc](https://www.w3.org/TR/prov-dc/)), including
- `dct:hasVersion	rdfs:subPropertyOf	prov:hadRevision` 
- `dct:hasFormat	rdfs:subPropertyOf	prov:alternateOf`
- `dct:references	rdfs:subPropertyOf	prov:wasDerivedFrom` 
- `dct:replaces`        [complex mapping](https://www.w3.org/TR/prov-dc/#dct-replaces)
- `dct:source	        rdfs:subPropertyOf	prov:wasDerivedFrom` 

# DCAT requirements

The following **Use Cases** potentially require solutions using qualified forms
- [Relationships between Datasets [ID32]](https://w3c.github.io/dxwg/ucr/#ID32)
- [Relationships between Distributions of a Dataset [ID34]](https://w3c.github.io/dxwg/ucr/#ID34)
- [Modeling data lineage [ID12]](https://w3c.github.io/dxwg/ucr/#ID12)
- [Dataset business context [ID49]](https://w3c.github.io/dxwg/ucr/#ID49) 
- [Modeling funding sources [ID31]](https://w3c.github.io/dxwg/ucr/#ID31) 
- [Modeling agent roles [ID13]](https://w3c.github.io/dxwg/ucr/#ID13)
- [Guidance on the use of qualified forms [ID19]](https://w3c.github.io/dxwg/ucr/#ID19)

The following **Requirements** derived from these use cases appear to be resolvable using qualified forms
- [Provenance information [RPIF]](https://github.com/w3c/dxwg/issues/76) 
- [Project context [RPCX]](https://github.com/w3c/dxwg/issues/71)
- [Funding source [RFS]](https://github.com/w3c/dxwg/issues/66)
- [Project relation [RPR]](https://github.com/w3c/dxwg/issues/77)
- [Related datasets [RRDS]](https://github.com/w3c/dxwg/issues/81)
- [Qualified forms [RQF]](https://github.com/w3c/dxwg/issues/79)
