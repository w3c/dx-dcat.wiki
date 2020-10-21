# Examples on dataset series


We collect some examples for tuning the DCAT support for dataset series. The following examples are meant to ease the discussion and do not aim to provide official guidance on how Dataset Series must be dealt with DCAT 3.

Let's consider an example of Dataset Series, ex:budget, and list some of the discussions (hereafter, named "aspects"). The group has discussed most of the aspects in [issue 868](https://github.com/w3c/dxwg/issues/868) and related GitHub issues. 

## Example 1: Time series
    #aspect 1: softyping or new class e.g., dcat:DatasetSeries? dcat:DatasetSeries is subclass of dcat:Dataset or dcat:Resource?
    ex:budget a dcat:DatasetSeries;
      dct:type <http://inspire.ec.europa.eu/metadata-codelist/ResourceType/series> ;
    #aspect 2: how to express containment?
      dct:hasPart ex:budget2018 ;
      dct:hasPart ex:budget2019;
      dct:hasPart ex:budget2020;
    # aspect 3: temporal granularity
	  dcat:temporalResolution "PT1Y"^^xsd:duration;
    # aspect 4: temporal coverage 
	  dct:temporal [ a dct:PeriodOfTime ;
	    dcat:startDate "2018-01-01"^^xsd:date ;
	    dcat:endDate   "2020-12-31"^^xsd:date ;
	  ] .
      
    #aspect 5: the parts of a Dataset Series are datasets or distributions? In the following, datasets, The discussion seems to have solved this aspect .
    ex:budget2018 a dcat:Dataset;
	     dct:title "Budget for 2018";
	     dct:temporal [ a dct:PeriodOfTime ;
		    dcat:startDate "2018-01-01"^^xsd:date ;
		    dcat:endDate   "2018-12-31"^^xsd:date ;
		  ] .
	          


Other aspects we might want to consider:

 - #aspect  6: Should Dataset Series declare what is the varying variable? e.g., in the example, it is time, we have a series developed along to years (2018, 2019, 2020). For temporal and spatial series, dcat:temporalResolution and dcat:spatialResolution, if added to the new class dcat:DatasetSeries, might give the gist of the varying variable.      Do we want to support other than spatial and temporal series?   ( in the case,  we might borrow some ideas such as data structures In RDF cube? )
 - #aspect 7:  there are other types of data aggregations ( see Makx's list at [issue 868](https://github.com/w3c/dxwg/issues/868#issuecomment-616628077)), which might be worth modeling and we might want to provide a coherent way to model these aggregations. For example, by mapping the above example into qualified relations.
  
 - Are there other aspects to consider?

