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
 
 # Providing a hook for **quality** information (issue [#57](https://github.com/w3c/dxwg/issues/57))  
## The group selected  the proposal 1 as arranged in the DCAT document,   Section [Providing quality information](https://w3c.github.io/dxwg/dcat/#quality-example1)**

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

# Data quality conformance test results (part of [issue #58](https://github.com/w3c/dxwg/issues/58)) 
The  following two sub-requirements seem quite intertwined:
-  the degree a dataset conforms to a stated quality standard.
- details of data quality conformance test results

A list of suggested solutions to consider are 

 1. The use of PROV qualified association  [to specify the conformance test results ](https://github.com/w3c/dxwg/wiki/Provenance-patterns#specifying-conformance-test-results-on-data-quality%60)  
 2. [Evaluation and Report Language (EARL) 1.0  Schema,  W3C Working Group Note 2 February 2017 ](https://www.w3.org/TR/EARL10-Schema/), which provides 
	- Assertor: This can include information about who or what ran the test. For example human evaluators, automated accessibility checkers, or combinations of these.
	 - Test Subject: This can include web content (such as web pages, videos, applets, etc.), software (such as authoring tools, user agents, etc.), or other  _things_  being tested.
	 - Test Criterion: What are we evaluating the test subject against? This could be a specification, a set of guidelines, a test from a test suite, or some other testable statement.
	 - Test Result: What was the outcome of the test? A test result could also include contextual information such as error messages or relevant locations within the test subject.

Other non W3C  related ontologies includes   
- [Test-Driven Data Validation Ontology (RUT)](http://rdfunit.aksw.org/ns/core#), which provides classes such as 
	- [rut:TestCaseResult](http://rdfunit.aksw.org/ns/core#TestCaseResult), a prov:Entity, whose intances are  (prov:wasGeneratedBy) the result of a prov:Activity [rut:TestExecution](http://rdfunit.aksw.org/ns/core#TestExecution) 
- [The Evaluation Result Ontology (EVAL)](http://purl.org/net/EvaluationResult#) , in which   [_Evaluation_](http://vocab.linkeddata.es/eval/index.html#Evaluation) class represents the process of evaluation, where  a particular product, service or action is evaluated ([_EvaluationSubject_](http://vocab.linkeddata.es/eval/index.html#EvaluationSubject) class). Each evaluation produces a quality value (represented by the [_QualityValue_](http://vocab.linkeddata.es/eval/index.html#QualityValue) class) which is related to a particular quality measure ([_qmo:QualityMeasure_](http://vocab.linkeddata.es/eval/index.html#http://purl.org/net/QualityModel#QualityMeasure)), and uses some input data (e.g, a document) which is represented by the [_EvaluationData_](http://vocab.linkeddata.es/eval/index.html#EvaluationData) class. Finally, each evaluation subject belongs to a certain category of products, services or actions, which is represented by the [_SubjectCategory_](http://vocab.linkeddata.es/eval/index.html#SubjectCategory) class.
- The [Quality Problem Report Ontology (QPRO)](http://purl.org/eis/vocab/qpro#) enables the fine-grained description of quality problems found while assessing a dataset.
	- [qpro:QualityReport](http://purl.org/eis/vocab/qpro#QualityReport)  , representing a report on the problems detected during the assessment  of quality on a dataset; 
	-  [qpro:QualityProblem](http://purl.org/eis/vocab/qpro#QualityProblem), representing the individual quality problems contained in that report.

  
## Example 3 : Stating test results with EARL  and PROV
The following _earl:Assertion_ state conformace of a  dataset _a:Dataset_ has been tested with the conformace test _a:conformanceTest_.

    a:assertion a earl:Assertion;
	    earl:subject a:Dataset;
	    earl:test a:conformanceTest;
	    earl:result [ #a:testResult 
		    a earl:TestResult;
		    dcterms:type <http://inspire.ec.europa.eu/metadata-codelist/DegreeOfConformity/conformant>
		    earl:outcome earl:passed .
		    ];
		earl:mode earl:undisclosed.   

    a:conformanceTest a earl:TestRequirement, prov:Plan;
		     dct:title "Conformance to ...";
		     dct:hasPart a:test1, a:test2, ...,  a:testn.   
		     prov:wasDerivedFrom <http://data.europa.eu/eli/reg/2014/1312/oj>.  
	
	# Reference standard / specification
	<http://data.europa.eu/eli/reg/2014/1312/oj> a prov:Entity, dct:Standard ;
		  dcterms:title "Commission Regulation (EU) No 1089/2010 of 23 November 2010 implementing  Directive 2007/2/EC of the European Parliament and of the Council as regards interoperability of spatial data sets and services"@en
		  dcterms:issued "2010-11-23"^^xsd:date . 


## Example 4 :  using PROV Association
	a:Dataset a dcat:Dataset ;
      prov:wasUsedBy a:TestingActivity .
    a:TestingActivity a prov:Activity ;
      prov:generated a:TestResult ;
    # Conformance test result
    a:TestResult a prov:Entity ;
      dcterms:type <http://inspire.ec.europa.eu/metadata-codelist/DegreeOfConformity/conformant> .
      a:ConformanceTest a prov:Plan ;
	# Here you can specify additional information on the test
	  prov:wasDerivedFrom <http://data.europa.eu/eli/reg/2014/1312/oj> .
	# Reference standard / specification
		<http://data.europa.eu/eli/reg/2014/1312/oj> a prov:Entity, dct:Standard ;
		  dcterms:title "Commission Regulation (EU) No 1089/2010 of 23 November 2010 implementing 
                 Directive 2007/2/EC of the European Parliament and of the Council as regards 
                 interoperability of spatial data sets and services"@en
		  dcterms:issued "2010-11-23"^^xsd:date .



<!--stackedit_data:
eyJoaXN0b3J5IjpbLTEzNjgzNDQxNjIsMTE5MjcxODQyOCwtMT
E2MDY0MTY5OCwtMTA4MDYzODIsMTY3ODUzODg5OSwtODg5MTQ0
Nzg0LDE2ODc2NjUxMzYsLTE4NjMzMTU1MDAsNzM0NTY3NTQsLT
E0MTUyNDg0MjQsMTA1MjkwMDk5MCwtMTk0OTg5MDQ1NiwzMTU5
NTM4NDgsLTE1NTkzMDExMTRdfQ==
-->