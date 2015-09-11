#Modeling HL7 FHIR Profiles Using RDF Shape Expressions Language

## FHIR core models

https://github.com/caCDE-QA/ShEX/tree/master/fhir-shapes-separated

## FHIR profile in genomics

* https://github.com/caCDE-QA/ShEX/wiki/Sequence-Profile

* https://github.com/caCDE-QA/ShEX/wiki/SequencingLab-Profile

* https://github.com/caCDE-QA/ShEX/wiki/GeneticObservation-Profile

* Reference: http://jamia.oxfordjournals.org/content/early/2015/07/21/jamia.ocv045.long


### Modeling Discussions

* is there a way to capture the metadata about the attributes (e.g., altLabel, or description or textual definition)?
```xml
    *  <S> {
            :foo (1 2 3) ; rdfs:label "foo" ; skos:definition "a foo should have a value of 1, 2 or 3",
            :bar . ; rdfs:label "bar"
           }
     
    * www.w3.org/2005/01/yacker/uploads/ShEx3?markup=html&lang=perl&text=<S>+{%0D%0A++%3Afoo+(1+2+3)+%3B+rdfs%3Alabel+"foo"+%3B+skos%3Adefinition+"a+foo+should+have+a+value+of+1%2C+2+or+3"%2C%0D%0A++%3Abar+.+%3B+rdfs%3Alabel+"bar"%0D%0A}&action=validate+text
    
    * https://github.com/hsolbrig/shexypy/blob/master/static/xml/1dotAnnot3.xml

    * https://github.com/shexSpec/shexTest/blob/master/parsedSchemas/1dotAnnot3.json

    * [9/10/15 9:19:13 AM] Harold Solbrig: http://www.w3.org/2005/01/yacker/uploads/ShEx3/bnf?lang=perl

    * [9/10/15 9:19:52 AM] Harold Solbrig: https://github.com/shexSpec

    * [9/10/15 9:20:25 AM] Harold Solbrig: https://github.com/hsolbrig/shexypy

    * [9/10/15 9:21:11 AM] Harold Solbrig: https://github.com/shexSpec/grammar/blob/master/shExDoc.g4
```
* I use <http://fhir.org/profile#> as the prefix to define the URIs for each attribute in profile. is there a standard URI or conventions?

    * FHIR may have some policy about the conventions of URIs in modeling profiles.

* it turns out that the existing ShEx schema for each core resource is very useful for modeling FHIR profiles as they can be reused. One issue is that there are some common shapes in each resource. Is there a way to filter them out automatically?

    * for the profile Sequence, the core resources Quality, Code, CodeableConcept and Patient are reused; the profile SequenceLab is referenced.

    * for the profile SequenceLab, the core resources Organization and Uri are reused.

    * for the profile GeneticObservation, the core resources Condition, CodeableConcept, Patient, Specimen are reused; the profile Sequence is referenced.

    * **This highlights a requirement for ShEx to have a #include mechanism**; suggest Eric to add this to the formal ShEx requirement document.

* the ShEx schema contains semantic action for GenX. will need to explain what it would be used for.

    * this is a feature to indicate the potential but not implemented yet.

* While we have a library of FHIR ShEx schema in plain text files, is there a mechanism that we can build a repository for them? would a RDF-based representation be a solution so that we can use a RDF triple store? any suggestions?

    * RDF triple store is an option and json/json-ld may be another option; need some examples to test this out.

* is there a mechanism to populate instances in rdf based on the ShEx schema?

    * can be done by buidling some user interface.

* https://github.com/w3c/hcls-fhir-rdf/blob/master/generic/Makefile#L23  captures the dependencies for the generation of shex from fhir resources
