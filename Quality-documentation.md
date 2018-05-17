_This page is for proposals related to the milestone  [Description of quality in DCAT](https://github.com/w3c/dxwg/milestone/12)._

# Introducing the DQV
The [Data Quality Vocabulary (DQV)](https://www.w3.org/TR/vocab-dqv/) is defined as a  W3C Working Group Note and it offers common modelling patterns for different aspects of Data Quality.

For those who are not familiar with DQV, the DQV can relate any items with different types of quality statements including

* dqv:QualityAnnotation, which represents feedback and quality certificates given about the dataset or its distribution.
* dcterms:Standard, which represents a standard to which the dataset or its distribution conforms.
* dqv:QualityPolicy, which represents a policy or agreement that is chiefly governed by data quality concerns.
* dqv:QualityMeasurement, which represents a metric value providing quantitative or qualitative information about the dataset or distribution.

Each type of quality statement can be related to one or more quality dimensions, namely, quality characteristics relevant to the consumer. The practice to see the quality as a multi-dimensional space is consolidated in the field of quality management, it is a sort of pattern which helps in splitting the quality management into addressable chunks.
DQV does not define a normative list of quality dimensions. Starting from use cases included in the [DWBP Use Cases & Requirements document](http://www.w3.org/TR/2015/NOTE-dwbp-ucr-20150224/), DQV offers the quality dimensions proposed in [ISO 25012](http://iso25000.com/index.php/en/iso-25000-standards/iso-250123) and [Zaveri et al.](https://content.iospress.com/articles/semantic-web/sw175) as two possible starting points. It also provides an [RDF representation](https://www.w3.org/2016/05/ldqd) for the quality dimensions and categories defined in the latter. Ultimately, implementers will need to choose themselves the collection of quality dimensions that best fits their needs.
 
## Proposal 1: To reuse DQV  for describing the quality-related information of DCAT Datasets and Distributions.

The properties `dqv:hasQualityAnnotation` and   `dqv:hasQualityMeasurement` can connect  DCAT dataset/distribution to `dqv:QualityAnnotation ` and  `dqv:QualityMeasurement`.
dcterms:Standard, and dqv:QualityPolicy  can be considered as well.
 
### Example 1:

(The following excerpts readapt some examples included in DQV Note)

Considering  (i) a dataset `:busStopInGenoa`, which provides an incomplete georeferenced list of bus stops in Genoa; 
(ii) the quality dimension `ldqd:completeness`, which refers to "the degree to which all required information is present in a particular dataset"; we can provide information about the completeness of the dataset `:busStopInGenoa` by the quality annotation `:qualityNote` included in the following excerpt.
    
    :busStopInGenoa a dcat:Dataset ;
        dqv:hasQualityAnnotation :qualityNote .

    :qualityNote  
        a dqv:UserQualityFeedback ;
        oa:hasTarget :busStopInGenoa ;
        oa:hasBody :textBody ;
        oa:motivatedBy dqv:qualityAssessment ;
        dqv:inDimension ldqd:completeness
    .

    :textBody a oa:TextualBody ;
        rdf:value "This dataset is incomplete, it contains only 20500 out of 30000 existing bus stops" ;
        dc:language "en" ; 
        dc:format "text/plain" 
        . 

The following `:myMeasurement` quality measurement for the `:completenessWRTExpectedNumberOfEntities` metric provides the same quality information.

    :busStopInGenoa
        dqv:hasQualityMeasurement :myMeasurement .

    :myMeasurement
        a dqv:QualityMeasurement ;
        dqv:computedOn :busStopInGenoa ;
        dqv:isMeasurementOf :completenessWRTExpectedNumberOfEntities ;
        dqv:value "0.6833333"^^xsd:decimal  ;
        prov:wasAttributedTo :myQualityChecker ;
        prov:generatedAtTime "2018-05-27T02:52:02Z"^^xsd:dateTime ;
        prov:wasGeneratedBy :myQualityChecking   
        .

    :completenessWRTExpectedNumberOfEntities 
        a dqv:Metric ;
        skos:definition " it returns the degree of completeness as ratio between the actual number of entities included in the dataset and the declared expected number of entities."@en ;
        dqv:expectedDataType xsd:decimal ;
        dqv:inDimension ldqd:completeness .

    # :myQualityChecker is a service computing some quality metrics 
    :myQualityChecker
        a prov:SoftwareAgent ;   
        rdfs:label "A quality assessment service"^^xsd:string .
        # Further details about quality service/software can be provided, for example,
        # deploying  vocabularies such as Dataset Usage Vocabulary (DUV), Dublin Core or ADMS.SW

    # :myQualityChecking is the activity that has generated :myMeasurement from :myDatasetDistribution
    :myQualityChecking
        a prov:Activity;
        rdfs:label "The checking of myDatasetDistribution's quality"^^xsd:string;
        prov:wasAssociatedWith :myQualityChecker;
        prov:used              :busStopInGenoa;
        prov:generated         :myMeasurement;
        prov:endedAtTime      "2018-05-27T02:52:02Z"^^xsd:dateTime;
        prov:startedAtTime     "2018-05-27T00:52:02Z"^^xsd:dateTime .


## Proposal 2: To define new properties for DCAT building upon the DQV

If we want to provide a more specific semantics than in Proposal 1, we might consider specialising `dqv:hasQualityMeasurement` and `dqv:hasQualityAnnotation`. For example, we might consider the extension illustrated in the following figure.
![property hierarchy](https://raw.githubusercontent.com/w3c/dxwg/gh-pages/dcat/images/DCATPropertyExtensionToDQV.png)

This might have sense if we want assuming some sorts of domain restriction for `dcat:hasQualityDescription`, for example,  restricting the property domain to dcat:CatalogItem or an equivalent union of dcat:Dataset, dcat:Distribution, dcat:Catalog and dcat:Service, 


(to be continued ...)


