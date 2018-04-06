This page is for proposals related to the [provenance patterns milestone](https://github.com/w3c/dxwg/milestone/2).

# Specifying the input dataset

> :information_source: Source: [UC19: 19 Guidance on the use of qualified forms](https://andrea-perego.github.io/dxwg/ucr/#ID19)

In most cases, the relationships between datasets and related resources (e.g., author, publisher, contact point, publications / documentation, input data, model(s) / software used to create the dataset) can be specified with simple, binary properties available from widely used vocabularies - as [DCTerms] and [VOCAB-DCAT].

As an example, `dcterms:source` can be used to specify a relationship between a dataset (`output:Dataset`), and the dataset it was derived from (`input:Dataset`):

````turtle
output:Dataset a dcat:Dataset ;
  dcterms:source input:Dataset .
  
input:Dataset a dcat:Dataset .
````

However, there may be the need of providing additional information concerning, e.g., the temporal context of a relationship, which requires the use of a more sophisticated representation, similar to the "qualified" forms used in [PROV-O]. For instance, the previous example may be further detailed by saying that the output dataset is an anonymized version of the input dataset, and that the anonymization process started at time <var>t</var> and ended at time <var>t</var>′. By using [PROV-O], this information can be expressed as follows:

````turtle
output:Dataset a dcat:Dataset ;
  prov:qualifiedDerivation [
    a prov:Derivation ;
    prov:entity input:Dataset ; 
    prov:hadActivity   :data_anonymization 
] .

input:Dataset a dcat:Dataset .

# The process of anonymizing the data (load the data, process it, and generate the anonymized version)

:data_anonymization
  a prov:Activity ;
# When the process started  
  prov:startedAtTime  "2018-01-23T01:52:02Z"^^xsd:dateTime;
# When the process ended  
  prov:endedAtTime "2018-01-23T02:00:02Z"^^xsd:dateTime .
````