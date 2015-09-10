#Modeling HL7 FHIR Profiles Using RDF Shapes Expression Language

## FHIR core models

https://github.com/caCDE-QA/ShEX/tree/master/fhir-shapes-separated

## FHIR profile in genomics

http://jamia.oxfordjournals.org/content/early/2015/07/21/jamia.ocv045.long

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

### Sequence
```xml
<Sequence> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/profile#Sequence>)?,
    <http://fhir.org/profile#GenomeBuild> <http://www.w3.org/2001/XMLSchema#string> %{GenX genomeBuild/@value %},
    <http://fhir.org/profile#Type> <http://www.w3.org/2001/XMLSchema#string> %{GenX type/@value %},
    <http://fhir.org/profile#Quantity> @<Quantity>? %{GenX quantity = %},
    <http://fhir.org/profile#ReferenceSeq> <http://www.w3.org/2001/XMLSchema#string>? %{GenX referenceSeq/@value %},
    <http://fhir.org/profile#ObservedSeq> <http://www.w3.org/2001/XMLSchema#string> %{GenX observedSeq/@value %},
    <http://fhir.org/profile#CIGAR> <http://www.w3.org/2001/XMLSchema#string>? %{GenX CIGAR/@value %},
    <http://fhir.org/profile#Source> @<Source> %{GenX source = %},
    <http://fhir.org/profile#Chromosome> <http://www.w3.org/2001/XMLSchema#string> %{GenX chromosome/@value %},
    <http://fhir.org/profile#StartPosition> <http://www.w3.org/2001/XMLSchema#integer> %{GenX startPosition/@value %},
    <http://fhir.org/profile#EndPosition> <http://www.w3.org/2001/XMLSchema#integer> %{GenX endPosition/@value %},  
    <http://fhir.org/profile#Species> @<CodeableConcept> %{GenX species = %},
    <http://fhir.org/profile#PatientID> @<Patient> %{GenX patientId = %},
  
}

<SequencingLab> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/profile#SequencingLab>)?,
    <http://fhir.org/profile#GeneticsLaboratory> @<Organization> %{GenX organization = %},
    <http://fhir.org/profile#Repository> @<uri> %{GenX uri = %},
    <http://fhir.org/profile#DatasetId> <http://www.w3.org/2001/XMLSchema#string> %{GenX datasetId/@value %}
}

<uri> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#uri>)?,
    <http://fhir.org/uri#extension> @<Extension> %{GenX extension = %}
}

<Reference> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Reference>)?,
    <http://fhir.org/Reference#reference> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX reference/@value %},
    <http://fhir.org/Reference#display> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX display/@value %},
    <http://fhir.org/Reference#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Reference#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Period> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Period>)?,
    <http://fhir.org/Period#start> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX start/@value %},
    <http://fhir.org/Period#end> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX end/@value %},
    <http://fhir.org/Period#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Period#extension> @<Extension> %{GenX extension = %}
}

<Organization> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Organization>)?,
    <http://fhir.org/Organization#modifierExtension> @<Extension> %{GenX modifierExtension = %},
    <http://fhir.org/Organization#language> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX language/@value %},
    <http://fhir.org/Organization#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Organization#telecom> @<ContactPoint> %{GenX telecom = %},
    <http://fhir.org/Organization#text> @<Narrative> %{GenX text = %},
    <http://fhir.org/Organization#name> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX name/@value %},
    <http://fhir.org/Organization#contained> @<Resource> %{GenX contained = %},
    <http://fhir.org/Organization#contact> @<Organization.contact> %{GenX contact = %},
    <http://fhir.org/Organization#meta> @<Meta> %{GenX meta = %},
    <http://fhir.org/Organization#address> @<Address> %{GenX address = %},
    <http://fhir.org/Organization#active> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX active/@value %},
    <http://fhir.org/Organization#identifier> @<Identifier> %{GenX identifier = %},
    <http://fhir.org/Organization#type> @<CodeableConcept> %{GenX type = %},
    <http://fhir.org/Organization#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Organization#partOf> @<Reference> %{GenX partOf = %},
    <http://fhir.org/Organization#implicitRules> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX implicitRules/@value %}
}

<Extension> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Extension>)?,
    <http://fhir.org/Extension#url> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX url/@value %},
    <http://fhir.org/Extension#value> @<Extension.value> %{GenX value = %},
    <http://fhir.org/Extension#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Extension#extension> @<Extension> %{GenX extension = %}
}

<Narrative> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Narrative>)?,
    <http://fhir.org/Narrative#status> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX status/@value %},
    <http://fhir.org/Narrative#div> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX div/@value %},
    <http://fhir.org/Narrative#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Narrative#extension> @<Extension> %{GenX extension = %}
}

<CodeableConcept> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#CodeableConcept>)?,
    <http://fhir.org/CodeableConcept#text> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX text/@value %},
    <http://fhir.org/CodeableConcept#coding> @<Coding> %{GenX coding = %},
    <http://fhir.org/CodeableConcept#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/CodeableConcept#extension> @<Extension> %{GenX extension = %}
}

<ContactPoint> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#ContactPoint>)?,
    <http://fhir.org/ContactPoint#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/ContactPoint#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/ContactPoint#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/ContactPoint#value> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX value/@value %},
    <http://fhir.org/ContactPoint#period> @<Period> %{GenX period = %},
    <http://fhir.org/ContactPoint#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Coding> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Coding>)?,
    <http://fhir.org/Coding#code> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX code/@value %},
    <http://fhir.org/Coding#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Coding#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/Coding#primary> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX primary/@value %},
    <http://fhir.org/Coding#version> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX version/@value %},
    <http://fhir.org/Coding#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Coding#display> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX display/@value %}
}

<Identifier> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Identifier>)?,
    <http://fhir.org/Identifier#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/Identifier#assigner> @<Reference> %{GenX assigner = %},
    <http://fhir.org/Identifier#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Identifier#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/Identifier#value> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX value/@value %},
    <http://fhir.org/Identifier#period> @<Period> %{GenX period = %},
    <http://fhir.org/Identifier#type> @<CodeableConcept> %{GenX type = %},
    <http://fhir.org/Identifier#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Meta> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Meta>)?,
    <http://fhir.org/Meta#profile> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX profile/@value %},
    <http://fhir.org/Meta#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Meta#lastUpdated> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX lastUpdated/@value %},
    <http://fhir.org/Meta#versionId> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX versionId/@value %},
    <http://fhir.org/Meta#tag> @<Coding> %{GenX tag = %},
    <http://fhir.org/Meta#security> @<Coding> %{GenX security = %},
    <http://fhir.org/Meta#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Address> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Address>)?,
    <http://fhir.org/Address#city> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX city/@value %},
    <http://fhir.org/Address#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/Address#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Address#country> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX country/@value %},
    <http://fhir.org/Address#period> @<Period> %{GenX period = %},
    <http://fhir.org/Address#state> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX state/@value %},
    <http://fhir.org/Address#text> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX text/@value %},
    <http://fhir.org/Address#postalCode> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX postalCode/@value %},
    <http://fhir.org/Address#line> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX line/@value %},
    <http://fhir.org/Address#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Resource> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Resource>)?,
    <http://fhir.org/Resource#meta> @<Meta> %{GenX meta = %},
    <http://fhir.org/Resource#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Resource#language> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX language/@value %},
    <http://fhir.org/Resource#implicitRules> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX implicitRules/@value %}
}

<Extension> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Extension>)?,
    <http://fhir.org/Extension#url> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX url/@value %},
    <http://fhir.org/Extension#value> @<Extension.value> %{GenX value = %},
    <http://fhir.org/Extension#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Extension#extension> @<Extension> %{GenX extension = %}
}

<CodeableConcept> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#CodeableConcept>)?,
    <http://fhir.org/CodeableConcept#text> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX text/@value %},
    <http://fhir.org/CodeableConcept#coding> @<Coding> %{GenX coding = %},
    <http://fhir.org/CodeableConcept#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/CodeableConcept#extension> @<Extension> %{GenX extension = %}
}

<Coding> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Coding>)?,
    <http://fhir.org/Coding#code> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX code/@value %},
    <http://fhir.org/Coding#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Coding#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/Coding#primary> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX primary/@value %},
    <http://fhir.org/Coding#version> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX version/@value %},
    <http://fhir.org/Coding#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Coding#display> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX display/@value %}
}

<Source> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/profile#Source>)?,
    <http://fhir.org/profile#Sample> @<code>? %{GenX sample = %},
    <http://fhir.org/profile#Lab> @<SequencingLab>? %{GenX lab = %}
}

<code> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#code>)?,
    <http://fhir.org/code#extension> @<Extension> %{GenX extension = %}
}
    
<Reference> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Reference>)?,
    <http://fhir.org/Reference#reference> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX reference/@value %},
    <http://fhir.org/Reference#display> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX display/@value %},
    <http://fhir.org/Reference#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Reference#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Patient> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Patient>)?,
    <http://fhir.org/Patient#maritalStatus> @<CodeableConcept> %{GenX maritalStatus = %},
    <http://fhir.org/Patient#telecom> @<ContactPoint> %{GenX telecom = %},
    <http://fhir.org/Patient#communication> @<Patient.communication> %{GenX communication = %},
    <http://fhir.org/Patient#birthDate> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX birthDate/@value %},
    <http://fhir.org/Patient#meta> @<Meta> %{GenX meta = %},
    <http://fhir.org/Patient#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Patient#managingOrganization> @<Reference> %{GenX managingOrganization = %},
    <http://fhir.org/Patient#modifierExtension> @<Extension> %{GenX modifierExtension = %},
    <http://fhir.org/Patient#multipleBirthInteger> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX multipleBirthInteger/@value %},
    <http://fhir.org/Patient#name> @<HumanName> %{GenX name = %},
    <http://fhir.org/Patient#contained> @<Resource> %{GenX contained = %},
    <http://fhir.org/Patient#animal> @<Patient.animal> %{GenX animal = %},
    <http://fhir.org/Patient#photo> @<Attachment> %{GenX photo = %},
    <http://fhir.org/Patient#deceasedDatetime> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX deceasedDatetime/@value %},
    <http://fhir.org/Patient#multipleBirthBoolean> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX multipleBirthBoolean/@value %},
    <http://fhir.org/Patient#link> @<Patient.link> %{GenX link = %},
    <http://fhir.org/Patient#address> @<Address> %{GenX address = %},
    <http://fhir.org/Patient#active> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX active/@value %},
    <http://fhir.org/Patient#implicitRules> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX implicitRules/@value %},
    <http://fhir.org/Patient#careProvider> @<Reference> %{GenX careProvider = %},
    <http://fhir.org/Patient#language> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX language/@value %},
    <http://fhir.org/Patient#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Patient#gender> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX gender/@value %},
    <http://fhir.org/Patient#deceasedBoolean> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX deceasedBoolean/@value %},
    <http://fhir.org/Patient#contact> @<Patient.contact> %{GenX contact = %},
    <http://fhir.org/Patient#text> @<Narrative> %{GenX text = %},
    <http://fhir.org/Patient#identifier> @<Identifier> %{GenX identifier = %}
}

<Period> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Period>)?,
    <http://fhir.org/Period#start> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX start/@value %},
    <http://fhir.org/Period#end> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX end/@value %},
    <http://fhir.org/Period#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Period#extension> @<Extension> %{GenX extension = %}
}


<Narrative> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Narrative>)?,
    <http://fhir.org/Narrative#status> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX status/@value %},
    <http://fhir.org/Narrative#div> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX div/@value %},
    <http://fhir.org/Narrative#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Narrative#extension> @<Extension> %{GenX extension = %}
}


<ContactPoint> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#ContactPoint>)?,
    <http://fhir.org/ContactPoint#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/ContactPoint#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/ContactPoint#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/ContactPoint#value> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX value/@value %},
    <http://fhir.org/ContactPoint#period> @<Period> %{GenX period = %},
    <http://fhir.org/ContactPoint#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<HumanName> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#HumanName>)?,
    <http://fhir.org/HumanName#given> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX given/@value %},
    <http://fhir.org/HumanName#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/HumanName#family> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX family/@value %},
    <http://fhir.org/HumanName#text> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX text/@value %},
    <http://fhir.org/HumanName#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/HumanName#period> @<Period> %{GenX period = %},
    <http://fhir.org/HumanName#prefix> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX prefix/@value %},
    <http://fhir.org/HumanName#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/HumanName#suffix> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX suffix/@value %}
}


<Identifier> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Identifier>)?,
    <http://fhir.org/Identifier#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/Identifier#assigner> @<Reference> %{GenX assigner = %},
    <http://fhir.org/Identifier#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Identifier#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/Identifier#value> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX value/@value %},
    <http://fhir.org/Identifier#period> @<Period> %{GenX period = %},
    <http://fhir.org/Identifier#type> @<CodeableConcept> %{GenX type = %},
    <http://fhir.org/Identifier#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Meta> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Meta>)?,
    <http://fhir.org/Meta#profile> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX profile/@value %},
    <http://fhir.org/Meta#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Meta#lastUpdated> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX lastUpdated/@value %},
    <http://fhir.org/Meta#versionId> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX versionId/@value %},
    <http://fhir.org/Meta#tag> @<Coding> %{GenX tag = %},
    <http://fhir.org/Meta#security> @<Coding> %{GenX security = %},
    <http://fhir.org/Meta#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Attachment> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Attachment>)?,
    <http://fhir.org/Attachment#contentType> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX contentType/@value %},
    <http://fhir.org/Attachment#language> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX language/@value %},
    <http://fhir.org/Attachment#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Attachment#title> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX title/@value %},
    <http://fhir.org/Attachment#url> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX url/@value %},
    <http://fhir.org/Attachment#creation> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX creation/@value %},
    <http://fhir.org/Attachment#hash> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX hash/@value %},
    <http://fhir.org/Attachment#data> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX data/@value %},
    <http://fhir.org/Attachment#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Attachment#size> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX size/@value %}
}

<Address> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Address>)?,
    <http://fhir.org/Address#city> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX city/@value %},
    <http://fhir.org/Address#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/Address#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Address#country> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX country/@value %},
    <http://fhir.org/Address#period> @<Period> %{GenX period = %},
    <http://fhir.org/Address#state> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX state/@value %},
    <http://fhir.org/Address#text> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX text/@value %},
    <http://fhir.org/Address#postalCode> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX postalCode/@value %},
    <http://fhir.org/Address#line> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX line/@value %},
    <http://fhir.org/Address#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Resource> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Resource>)?,
    <http://fhir.org/Resource#meta> @<Meta> %{GenX meta = %},
    <http://fhir.org/Resource#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Resource#language> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX language/@value %},
    <http://fhir.org/Resource#implicitRules> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX implicitRules/@value %}
}
<Quantity> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Quantity>)?,
    <http://fhir.org/Quantity#code> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX code/@value %},
    <http://fhir.org/Quantity#comparator> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX comparator/@value %},
    <http://fhir.org/Quantity#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Quantity#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/Quantity#value> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX value/@value %},
    <http://fhir.org/Quantity#units> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX units/@value %},
    <http://fhir.org/Quantity#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Extension> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Extension>)?,
    <http://fhir.org/Extension#url> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX url/@value %},
    <http://fhir.org/Extension#value> @<Extension.value> %{GenX value = %},
    <http://fhir.org/Extension#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Extension#extension> @<Extension> %{GenX extension = %}
}
```

### SequencingLab
```xml
<SequencingLab> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/profile#SequencingLab>)?,
    <http://fhir.org/profile#GeneticsLaboratory> @<Organization> %{GenX organization = %},
    <http://fhir.org/profile#Repository> @<uri> %{GenX uri = %},
    <http://fhir.org/profile#DatasetId> <http://www.w3.org/2001/XMLSchema#string> %{GenX datasetId/@value %}
}

<uri> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#uri>)?,
    <http://fhir.org/uri#extension> @<Extension> %{GenX extension = %}
}

<Reference> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Reference>)?,
    <http://fhir.org/Reference#reference> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX reference/@value %},
    <http://fhir.org/Reference#display> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX display/@value %},
    <http://fhir.org/Reference#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Reference#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Period> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Period>)?,
    <http://fhir.org/Period#start> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX start/@value %},
    <http://fhir.org/Period#end> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX end/@value %},
    <http://fhir.org/Period#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Period#extension> @<Extension> %{GenX extension = %}
}

<Organization> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Organization>)?,
    <http://fhir.org/Organization#modifierExtension> @<Extension> %{GenX modifierExtension = %},
    <http://fhir.org/Organization#language> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX language/@value %},
    <http://fhir.org/Organization#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Organization#telecom> @<ContactPoint> %{GenX telecom = %},
    <http://fhir.org/Organization#text> @<Narrative> %{GenX text = %},
    <http://fhir.org/Organization#name> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX name/@value %},
    <http://fhir.org/Organization#contained> @<Resource> %{GenX contained = %},
    <http://fhir.org/Organization#contact> @<Organization.contact> %{GenX contact = %},
    <http://fhir.org/Organization#meta> @<Meta> %{GenX meta = %},
    <http://fhir.org/Organization#address> @<Address> %{GenX address = %},
    <http://fhir.org/Organization#active> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX active/@value %},
    <http://fhir.org/Organization#identifier> @<Identifier> %{GenX identifier = %},
    <http://fhir.org/Organization#type> @<CodeableConcept> %{GenX type = %},
    <http://fhir.org/Organization#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Organization#partOf> @<Reference> %{GenX partOf = %},
    <http://fhir.org/Organization#implicitRules> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX implicitRules/@value %}
}

<Extension> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Extension>)?,
    <http://fhir.org/Extension#url> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX url/@value %},
    <http://fhir.org/Extension#value> @<Extension.value> %{GenX value = %},
    <http://fhir.org/Extension#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Extension#extension> @<Extension> %{GenX extension = %}
}

<Narrative> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Narrative>)?,
    <http://fhir.org/Narrative#status> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX status/@value %},
    <http://fhir.org/Narrative#div> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX div/@value %},
    <http://fhir.org/Narrative#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Narrative#extension> @<Extension> %{GenX extension = %}
}

<CodeableConcept> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#CodeableConcept>)?,
    <http://fhir.org/CodeableConcept#text> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX text/@value %},
    <http://fhir.org/CodeableConcept#coding> @<Coding> %{GenX coding = %},
    <http://fhir.org/CodeableConcept#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/CodeableConcept#extension> @<Extension> %{GenX extension = %}
}

<ContactPoint> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#ContactPoint>)?,
    <http://fhir.org/ContactPoint#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/ContactPoint#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/ContactPoint#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/ContactPoint#value> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX value/@value %},
    <http://fhir.org/ContactPoint#period> @<Period> %{GenX period = %},
    <http://fhir.org/ContactPoint#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Coding> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Coding>)?,
    <http://fhir.org/Coding#code> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX code/@value %},
    <http://fhir.org/Coding#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Coding#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/Coding#primary> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX primary/@value %},
    <http://fhir.org/Coding#version> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX version/@value %},
    <http://fhir.org/Coding#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Coding#display> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX display/@value %}
}

<Identifier> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Identifier>)?,
    <http://fhir.org/Identifier#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/Identifier#assigner> @<Reference> %{GenX assigner = %},
    <http://fhir.org/Identifier#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Identifier#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/Identifier#value> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX value/@value %},
    <http://fhir.org/Identifier#period> @<Period> %{GenX period = %},
    <http://fhir.org/Identifier#type> @<CodeableConcept> %{GenX type = %},
    <http://fhir.org/Identifier#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Meta> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Meta>)?,
    <http://fhir.org/Meta#profile> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX profile/@value %},
    <http://fhir.org/Meta#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Meta#lastUpdated> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX lastUpdated/@value %},
    <http://fhir.org/Meta#versionId> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX versionId/@value %},
    <http://fhir.org/Meta#tag> @<Coding> %{GenX tag = %},
    <http://fhir.org/Meta#security> @<Coding> %{GenX security = %},
    <http://fhir.org/Meta#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Address> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Address>)?,
    <http://fhir.org/Address#city> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX city/@value %},
    <http://fhir.org/Address#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/Address#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Address#country> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX country/@value %},
    <http://fhir.org/Address#period> @<Period> %{GenX period = %},
    <http://fhir.org/Address#state> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX state/@value %},
    <http://fhir.org/Address#text> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX text/@value %},
    <http://fhir.org/Address#postalCode> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX postalCode/@value %},
    <http://fhir.org/Address#line> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX line/@value %},
    <http://fhir.org/Address#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Resource> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Resource>)?,
    <http://fhir.org/Resource#meta> @<Meta> %{GenX meta = %},
    <http://fhir.org/Resource#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Resource#language> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX language/@value %},
    <http://fhir.org/Resource#implicitRules> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX implicitRules/@value %}
}
```

### GeneticObservation
```xml
<GeneticObservation> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/profile#GeneticObservation>)?,
    <http://fhir.org/profile#AssessedCondition> @<Condition> %{GenX assessedCondition = %},
    <http://fhir.org/profile#SourceSeq> @<Sequence>* %{GenX sourceSeq= %},
    <http://fhir.org/profile#DNASequenceVariation> <http://www.w3.org/2001/XMLSchema#string>* %{GenX DNASequenceVariation/@value %},
    <http://fhir.org/profile#GeneId> @<CodeableConcept>* %{GenX geneId = %},
    <http://fhir.org/profile#VariantTranscriptReferenceSequenceId> @<CodeableConcept>* %{GenX variantTranscriptReferenceSequenceId = %},
    <http://fhir.org/profile#DNASequenceVariationType> @<CodeableConcept>* %{GenX DNASequenceVariationType = %},
    <http://fhir.org/profile#DNARegionName> <http://www.w3.org/2001/XMLSchema#string>* %{GenX DNARegionName/@value %},
    <http://fhir.org/profile#ProteinReferenceSequenceId> @<CodeableConcept>* %{GenX proteinReferenceSequenceId = %},
    <http://fhir.org/profile#AminoAcidChange> <http://www.w3.org/2001/XMLSchema#string>* %{GenX aminoAcidChange/@value %},
    <http://fhir.org/profile#AminoAcidChangeType> @<CodeableConcept>* %{GenX aminoAcidChangeType = %},
    <http://fhir.org/profile#VariationId> @<CodeableConcept>* %{GenX variationId= %},
    <http://fhir.org/profile#AlleleName> <http://www.w3.org/2001/XMLSchema#string>* %{GenX alleleName/@value %},
    <http://fhir.org/profile#AllelicState> @<CodeableConcept>* %{GenX allelicState= %},
    <http://fhir.org/profile#Subject> @<Patient> %{GenX subject = %},
    <http://fhir.org/profile#Specimen> @<Specimen> %{GenX specimen = %},
    <http://fhir.org/profile#Interpretation> @<CodeableConcept>* %{GenX interpretation= %},
    <http://fhir.org/profile#Comment> <http://www.w3.org/2001/XMLSchema#string>? %{GenX comment/@value %},  
}

<Sequence> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/profile#Sequence>)?,
    <http://fhir.org/profile#GenomeBuild> <http://www.w3.org/2001/XMLSchema#string> %{GenX genomeBuild/@value %},
    <http://fhir.org/profile#Type> <http://www.w3.org/2001/XMLSchema#string> %{GenX type/@value %},
    <http://fhir.org/profile#Quantity> @<Quantity>? %{GenX quantity = %},
    <http://fhir.org/profile#ReferenceSeq> <http://www.w3.org/2001/XMLSchema#string>? %{GenX referenceSeq/@value %},
    <http://fhir.org/profile#ObservedSeq> <http://www.w3.org/2001/XMLSchema#string> %{GenX observedSeq/@value %},
    <http://fhir.org/profile#CIGAR> <http://www.w3.org/2001/XMLSchema#string>? %{GenX CIGAR/@value %},
    <http://fhir.org/profile#Source> @<Source>? %{GenX source = %},
    <http://fhir.org/profile#Chromosome> <http://www.w3.org/2001/XMLSchema#string> %{GenX chromosome/@value %},
    <http://fhir.org/profile#StartPosition> <http://www.w3.org/2001/XMLSchema#integer> %{GenX startPosition/@value %},
    <http://fhir.org/profile#EndPosition> <http://www.w3.org/2001/XMLSchema#integer> %{GenX endPosition/@value %},  
    <http://fhir.org/profile#Species> @<CodeableConcept> %{GenX species = %},
    <http://fhir.org/profile#PatientID> @<Patient> %{GenX patietId = %},
  
}
<SequencingLab> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/profile#SequencingLab>)?,
    <http://fhir.org/profile#GeneticsLaboratory> @<Organization> %{GenX organization = %},
    <http://fhir.org/profile#Repository> @<uri> %{GenX uri = %},
    <http://fhir.org/profile#DatasetId> <http://www.w3.org/2001/XMLSchema#string> %{GenX datasetId/@value %}
}

<uri> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#uri>)?,
    <http://fhir.org/uri#extension> @<Extension> %{GenX extension = %}
}

<Reference> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Reference>)?,
    <http://fhir.org/Reference#reference> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX reference/@value %},
    <http://fhir.org/Reference#display> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX display/@value %},
    <http://fhir.org/Reference#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Reference#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Period> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Period>)?,
    <http://fhir.org/Period#start> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX start/@value %},
    <http://fhir.org/Period#end> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX end/@value %},
    <http://fhir.org/Period#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Period#extension> @<Extension> %{GenX extension = %}
}

<Organization> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Organization>)?,
    <http://fhir.org/Organization#modifierExtension> @<Extension> %{GenX modifierExtension = %},
    <http://fhir.org/Organization#language> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX language/@value %},
    <http://fhir.org/Organization#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Organization#telecom> @<ContactPoint> %{GenX telecom = %},
    <http://fhir.org/Organization#text> @<Narrative> %{GenX text = %},
    <http://fhir.org/Organization#name> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX name/@value %},
    <http://fhir.org/Organization#contained> @<Resource> %{GenX contained = %},
    <http://fhir.org/Organization#contact> @<Organization.contact> %{GenX contact = %},
    <http://fhir.org/Organization#meta> @<Meta> %{GenX meta = %},
    <http://fhir.org/Organization#address> @<Address> %{GenX address = %},
    <http://fhir.org/Organization#active> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX active/@value %},
    <http://fhir.org/Organization#identifier> @<Identifier> %{GenX identifier = %},
    <http://fhir.org/Organization#type> @<CodeableConcept> %{GenX type = %},
    <http://fhir.org/Organization#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Organization#partOf> @<Reference> %{GenX partOf = %},
    <http://fhir.org/Organization#implicitRules> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX implicitRules/@value %}
}

<Extension> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Extension>)?,
    <http://fhir.org/Extension#url> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX url/@value %},
    <http://fhir.org/Extension#value> @<Extension.value> %{GenX value = %},
    <http://fhir.org/Extension#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Extension#extension> @<Extension> %{GenX extension = %}
}

<Narrative> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Narrative>)?,
    <http://fhir.org/Narrative#status> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX status/@value %},
    <http://fhir.org/Narrative#div> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX div/@value %},
    <http://fhir.org/Narrative#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Narrative#extension> @<Extension> %{GenX extension = %}
}

<CodeableConcept> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#CodeableConcept>)?,
    <http://fhir.org/CodeableConcept#text> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX text/@value %},
    <http://fhir.org/CodeableConcept#coding> @<Coding> %{GenX coding = %},
    <http://fhir.org/CodeableConcept#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/CodeableConcept#extension> @<Extension> %{GenX extension = %}
}

<ContactPoint> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#ContactPoint>)?,
    <http://fhir.org/ContactPoint#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/ContactPoint#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/ContactPoint#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/ContactPoint#value> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX value/@value %},
    <http://fhir.org/ContactPoint#period> @<Period> %{GenX period = %},
    <http://fhir.org/ContactPoint#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Coding> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Coding>)?,
    <http://fhir.org/Coding#code> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX code/@value %},
    <http://fhir.org/Coding#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Coding#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/Coding#primary> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX primary/@value %},
    <http://fhir.org/Coding#version> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX version/@value %},
    <http://fhir.org/Coding#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Coding#display> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX display/@value %}
}

<Identifier> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Identifier>)?,
    <http://fhir.org/Identifier#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/Identifier#assigner> @<Reference> %{GenX assigner = %},
    <http://fhir.org/Identifier#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Identifier#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/Identifier#value> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX value/@value %},
    <http://fhir.org/Identifier#period> @<Period> %{GenX period = %},
    <http://fhir.org/Identifier#type> @<CodeableConcept> %{GenX type = %},
    <http://fhir.org/Identifier#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Meta> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Meta>)?,
    <http://fhir.org/Meta#profile> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX profile/@value %},
    <http://fhir.org/Meta#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Meta#lastUpdated> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX lastUpdated/@value %},
    <http://fhir.org/Meta#versionId> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX versionId/@value %},
    <http://fhir.org/Meta#tag> @<Coding> %{GenX tag = %},
    <http://fhir.org/Meta#security> @<Coding> %{GenX security = %},
    <http://fhir.org/Meta#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Address> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Address>)?,
    <http://fhir.org/Address#city> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX city/@value %},
    <http://fhir.org/Address#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/Address#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Address#country> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX country/@value %},
    <http://fhir.org/Address#period> @<Period> %{GenX period = %},
    <http://fhir.org/Address#state> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX state/@value %},
    <http://fhir.org/Address#text> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX text/@value %},
    <http://fhir.org/Address#postalCode> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX postalCode/@value %},
    <http://fhir.org/Address#line> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX line/@value %},
    <http://fhir.org/Address#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Resource> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Resource>)?,
    <http://fhir.org/Resource#meta> @<Meta> %{GenX meta = %},
    <http://fhir.org/Resource#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Resource#language> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX language/@value %},
    <http://fhir.org/Resource#implicitRules> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX implicitRules/@value %}
}

<Extension> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Extension>)?,
    <http://fhir.org/Extension#url> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX url/@value %},
    <http://fhir.org/Extension#value> @<Extension.value> %{GenX value = %},
    <http://fhir.org/Extension#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Extension#extension> @<Extension> %{GenX extension = %}
}

<CodeableConcept> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#CodeableConcept>)?,
    <http://fhir.org/CodeableConcept#text> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX text/@value %},
    <http://fhir.org/CodeableConcept#coding> @<Coding> %{GenX coding = %},
    <http://fhir.org/CodeableConcept#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/CodeableConcept#extension> @<Extension> %{GenX extension = %}
}

<Coding> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Coding>)?,
    <http://fhir.org/Coding#code> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX code/@value %},
    <http://fhir.org/Coding#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Coding#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/Coding#primary> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX primary/@value %},
    <http://fhir.org/Coding#version> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX version/@value %},
    <http://fhir.org/Coding#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Coding#display> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX display/@value %}
}

<Source> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/profile#Source>)?,
    <http://fhir.org/profile#Sample> @<code>? %{GenX sample = %},
    <http://fhir.org/profile#Lab> @<SequencingLab>? %{GenX lab = %}
}

<code> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#code>)?,
    <http://fhir.org/code#extension> @<Extension> %{GenX extension = %}
}
    
<Reference> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Reference>)?,
    <http://fhir.org/Reference#reference> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX reference/@value %},
    <http://fhir.org/Reference#display> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX display/@value %},
    <http://fhir.org/Reference#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Reference#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Patient> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Patient>)?,
    <http://fhir.org/Patient#maritalStatus> @<CodeableConcept> %{GenX maritalStatus = %},
    <http://fhir.org/Patient#telecom> @<ContactPoint> %{GenX telecom = %},
    <http://fhir.org/Patient#communication> @<Patient.communication> %{GenX communication = %},
    <http://fhir.org/Patient#birthDate> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX birthDate/@value %},
    <http://fhir.org/Patient#meta> @<Meta> %{GenX meta = %},
    <http://fhir.org/Patient#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Patient#managingOrganization> @<Reference> %{GenX managingOrganization = %},
    <http://fhir.org/Patient#modifierExtension> @<Extension> %{GenX modifierExtension = %},
    <http://fhir.org/Patient#multipleBirthInteger> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX multipleBirthInteger/@value %},
    <http://fhir.org/Patient#name> @<HumanName> %{GenX name = %},
    <http://fhir.org/Patient#contained> @<Resource> %{GenX contained = %},
    <http://fhir.org/Patient#animal> @<Patient.animal> %{GenX animal = %},
    <http://fhir.org/Patient#photo> @<Attachment> %{GenX photo = %},
    <http://fhir.org/Patient#deceasedDatetime> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX deceasedDatetime/@value %},
    <http://fhir.org/Patient#multipleBirthBoolean> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX multipleBirthBoolean/@value %},
    <http://fhir.org/Patient#link> @<Patient.link> %{GenX link = %},
    <http://fhir.org/Patient#address> @<Address> %{GenX address = %},
    <http://fhir.org/Patient#active> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX active/@value %},
    <http://fhir.org/Patient#implicitRules> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX implicitRules/@value %},
    <http://fhir.org/Patient#careProvider> @<Reference> %{GenX careProvider = %},
    <http://fhir.org/Patient#language> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX language/@value %},
    <http://fhir.org/Patient#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Patient#gender> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX gender/@value %},
    <http://fhir.org/Patient#deceasedBoolean> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX deceasedBoolean/@value %},
    <http://fhir.org/Patient#contact> @<Patient.contact> %{GenX contact = %},
    <http://fhir.org/Patient#text> @<Narrative> %{GenX text = %},
    <http://fhir.org/Patient#identifier> @<Identifier> %{GenX identifier = %}
}

<Period> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Period>)?,
    <http://fhir.org/Period#start> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX start/@value %},
    <http://fhir.org/Period#end> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX end/@value %},
    <http://fhir.org/Period#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Period#extension> @<Extension> %{GenX extension = %}
}


<Narrative> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Narrative>)?,
    <http://fhir.org/Narrative#status> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX status/@value %},
    <http://fhir.org/Narrative#div> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX div/@value %},
    <http://fhir.org/Narrative#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Narrative#extension> @<Extension> %{GenX extension = %}
}


<ContactPoint> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#ContactPoint>)?,
    <http://fhir.org/ContactPoint#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/ContactPoint#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/ContactPoint#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/ContactPoint#value> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX value/@value %},
    <http://fhir.org/ContactPoint#period> @<Period> %{GenX period = %},
    <http://fhir.org/ContactPoint#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<HumanName> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#HumanName>)?,
    <http://fhir.org/HumanName#given> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX given/@value %},
    <http://fhir.org/HumanName#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/HumanName#family> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX family/@value %},
    <http://fhir.org/HumanName#text> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX text/@value %},
    <http://fhir.org/HumanName#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/HumanName#period> @<Period> %{GenX period = %},
    <http://fhir.org/HumanName#prefix> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX prefix/@value %},
    <http://fhir.org/HumanName#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/HumanName#suffix> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX suffix/@value %}
}


<Identifier> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Identifier>)?,
    <http://fhir.org/Identifier#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/Identifier#assigner> @<Reference> %{GenX assigner = %},
    <http://fhir.org/Identifier#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Identifier#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/Identifier#value> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX value/@value %},
    <http://fhir.org/Identifier#period> @<Period> %{GenX period = %},
    <http://fhir.org/Identifier#type> @<CodeableConcept> %{GenX type = %},
    <http://fhir.org/Identifier#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Meta> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Meta>)?,
    <http://fhir.org/Meta#profile> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX profile/@value %},
    <http://fhir.org/Meta#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Meta#lastUpdated> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX lastUpdated/@value %},
    <http://fhir.org/Meta#versionId> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX versionId/@value %},
    <http://fhir.org/Meta#tag> @<Coding> %{GenX tag = %},
    <http://fhir.org/Meta#security> @<Coding> %{GenX security = %},
    <http://fhir.org/Meta#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Attachment> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Attachment>)?,
    <http://fhir.org/Attachment#contentType> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX contentType/@value %},
    <http://fhir.org/Attachment#language> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX language/@value %},
    <http://fhir.org/Attachment#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Attachment#title> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX title/@value %},
    <http://fhir.org/Attachment#url> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX url/@value %},
    <http://fhir.org/Attachment#creation> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX creation/@value %},
    <http://fhir.org/Attachment#hash> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX hash/@value %},
    <http://fhir.org/Attachment#data> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX data/@value %},
    <http://fhir.org/Attachment#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Attachment#size> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX size/@value %}
}

<Address> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Address>)?,
    <http://fhir.org/Address#city> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX city/@value %},
    <http://fhir.org/Address#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/Address#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Address#country> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX country/@value %},
    <http://fhir.org/Address#period> @<Period> %{GenX period = %},
    <http://fhir.org/Address#state> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX state/@value %},
    <http://fhir.org/Address#text> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX text/@value %},
    <http://fhir.org/Address#postalCode> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX postalCode/@value %},
    <http://fhir.org/Address#line> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX line/@value %},
    <http://fhir.org/Address#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Resource> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Resource>)?,
    <http://fhir.org/Resource#meta> @<Meta> %{GenX meta = %},
    <http://fhir.org/Resource#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Resource#language> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX language/@value %},
    <http://fhir.org/Resource#implicitRules> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX implicitRules/@value %}
}
<Quantity> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Quantity>)?,
    <http://fhir.org/Quantity#code> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX code/@value %},
    <http://fhir.org/Quantity#comparator> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX comparator/@value %},
    <http://fhir.org/Quantity#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Quantity#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/Quantity#value> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX value/@value %},
    <http://fhir.org/Quantity#units> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX units/@value %},
    <http://fhir.org/Quantity#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Extension> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Extension>)?,
    <http://fhir.org/Extension#url> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX url/@value %},
    <http://fhir.org/Extension#value> @<Extension.value> %{GenX value = %},
    <http://fhir.org/Extension#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Extension#extension> @<Extension> %{GenX extension = %}
}

<Reference> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Reference>)?,
    <http://fhir.org/Reference#reference> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX reference/@value %},
    <http://fhir.org/Reference#display> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX display/@value %},
    <http://fhir.org/Reference#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Reference#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Patient> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Patient>)?,
    <http://fhir.org/Patient#maritalStatus> @<CodeableConcept> %{GenX maritalStatus = %},
    <http://fhir.org/Patient#telecom> @<ContactPoint> %{GenX telecom = %},
    <http://fhir.org/Patient#communication> @<Patient.communication> %{GenX communication = %},
    <http://fhir.org/Patient#birthDate> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX birthDate/@value %},
    <http://fhir.org/Patient#meta> @<Meta> %{GenX meta = %},
    <http://fhir.org/Patient#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Patient#managingOrganization> @<Reference> %{GenX managingOrganization = %},
    <http://fhir.org/Patient#modifierExtension> @<Extension> %{GenX modifierExtension = %},
    <http://fhir.org/Patient#multipleBirthInteger> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX multipleBirthInteger/@value %},
    <http://fhir.org/Patient#name> @<HumanName> %{GenX name = %},
    <http://fhir.org/Patient#contained> @<Resource> %{GenX contained = %},
    <http://fhir.org/Patient#animal> @<Patient.animal> %{GenX animal = %},
    <http://fhir.org/Patient#photo> @<Attachment> %{GenX photo = %},
    <http://fhir.org/Patient#deceasedDatetime> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX deceasedDatetime/@value %},
    <http://fhir.org/Patient#multipleBirthBoolean> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX multipleBirthBoolean/@value %},
    <http://fhir.org/Patient#link> @<Patient.link> %{GenX link = %},
    <http://fhir.org/Patient#address> @<Address> %{GenX address = %},
    <http://fhir.org/Patient#active> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX active/@value %},
    <http://fhir.org/Patient#implicitRules> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX implicitRules/@value %},
    <http://fhir.org/Patient#careProvider> @<Reference> %{GenX careProvider = %},
    <http://fhir.org/Patient#language> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX language/@value %},
    <http://fhir.org/Patient#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Patient#gender> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX gender/@value %},
    <http://fhir.org/Patient#deceasedBoolean> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX deceasedBoolean/@value %},
    <http://fhir.org/Patient#contact> @<Patient.contact> %{GenX contact = %},
    <http://fhir.org/Patient#text> @<Narrative> %{GenX text = %},
    <http://fhir.org/Patient#identifier> @<Identifier> %{GenX identifier = %}
}

<Period> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Period>)?,
    <http://fhir.org/Period#start> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX start/@value %},
    <http://fhir.org/Period#end> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX end/@value %},
    <http://fhir.org/Period#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Period#extension> @<Extension> %{GenX extension = %}
}

<Extension> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Extension>)?,
    <http://fhir.org/Extension#url> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX url/@value %},
    <http://fhir.org/Extension#value> @<Extension.value> %{GenX value = %},
    <http://fhir.org/Extension#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Extension#extension> @<Extension> %{GenX extension = %}
}

<Narrative> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Narrative>)?,
    <http://fhir.org/Narrative#status> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX status/@value %},
    <http://fhir.org/Narrative#div> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX div/@value %},
    <http://fhir.org/Narrative#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Narrative#extension> @<Extension> %{GenX extension = %}
}

<CodeableConcept> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#CodeableConcept>)?,
    <http://fhir.org/CodeableConcept#text> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX text/@value %},
    <http://fhir.org/CodeableConcept#coding> @<Coding> %{GenX coding = %},
    <http://fhir.org/CodeableConcept#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/CodeableConcept#extension> @<Extension> %{GenX extension = %}
}

<ContactPoint> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#ContactPoint>)?,
    <http://fhir.org/ContactPoint#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/ContactPoint#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/ContactPoint#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/ContactPoint#value> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX value/@value %},
    <http://fhir.org/ContactPoint#period> @<Period> %{GenX period = %},
    <http://fhir.org/ContactPoint#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<HumanName> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#HumanName>)?,
    <http://fhir.org/HumanName#given> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX given/@value %},
    <http://fhir.org/HumanName#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/HumanName#family> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX family/@value %},
    <http://fhir.org/HumanName#text> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX text/@value %},
    <http://fhir.org/HumanName#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/HumanName#period> @<Period> %{GenX period = %},
    <http://fhir.org/HumanName#prefix> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX prefix/@value %},
    <http://fhir.org/HumanName#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/HumanName#suffix> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX suffix/@value %}
}

<Coding> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Coding>)?,
    <http://fhir.org/Coding#code> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX code/@value %},
    <http://fhir.org/Coding#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Coding#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/Coding#primary> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX primary/@value %},
    <http://fhir.org/Coding#version> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX version/@value %},
    <http://fhir.org/Coding#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Coding#display> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX display/@value %}
}

<Identifier> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Identifier>)?,
    <http://fhir.org/Identifier#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/Identifier#assigner> @<Reference> %{GenX assigner = %},
    <http://fhir.org/Identifier#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Identifier#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/Identifier#value> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX value/@value %},
    <http://fhir.org/Identifier#period> @<Period> %{GenX period = %},
    <http://fhir.org/Identifier#type> @<CodeableConcept> %{GenX type = %},
    <http://fhir.org/Identifier#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Meta> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Meta>)?,
    <http://fhir.org/Meta#profile> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX profile/@value %},
    <http://fhir.org/Meta#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Meta#lastUpdated> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX lastUpdated/@value %},
    <http://fhir.org/Meta#versionId> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX versionId/@value %},
    <http://fhir.org/Meta#tag> @<Coding> %{GenX tag = %},
    <http://fhir.org/Meta#security> @<Coding> %{GenX security = %},
    <http://fhir.org/Meta#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Attachment> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Attachment>)?,
    <http://fhir.org/Attachment#contentType> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX contentType/@value %},
    <http://fhir.org/Attachment#language> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX language/@value %},
    <http://fhir.org/Attachment#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Attachment#title> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX title/@value %},
    <http://fhir.org/Attachment#url> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX url/@value %},
    <http://fhir.org/Attachment#creation> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX creation/@value %},
    <http://fhir.org/Attachment#hash> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX hash/@value %},
    <http://fhir.org/Attachment#data> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX data/@value %},
    <http://fhir.org/Attachment#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Attachment#size> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX size/@value %}
}

<Address> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Address>)?,
    <http://fhir.org/Address#city> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX city/@value %},
    <http://fhir.org/Address#use> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX use/@value %},
    <http://fhir.org/Address#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Address#country> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX country/@value %},
    <http://fhir.org/Address#period> @<Period> %{GenX period = %},
    <http://fhir.org/Address#state> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX state/@value %},
    <http://fhir.org/Address#text> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX text/@value %},
    <http://fhir.org/Address#postalCode> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX postalCode/@value %},
    <http://fhir.org/Address#line> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX line/@value %},
    <http://fhir.org/Address#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}

<Resource> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Resource>)?,
    <http://fhir.org/Resource#meta> @<Meta> %{GenX meta = %},
    <http://fhir.org/Resource#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Resource#language> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX language/@value %},
    <http://fhir.org/Resource#implicitRules> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX implicitRules/@value %}
}



<Specimen> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Specimen>)?,
    <http://fhir.org/Specimen#parent> @<Reference> %{GenX parent = %},
    <http://fhir.org/Specimen#modifierExtension> @<Extension> %{GenX modifierExtension = %},
    <http://fhir.org/Specimen#container> @<Specimen.container> %{GenX container = %},
    <http://fhir.org/Specimen#accessionIdentifier> @<Identifier> %{GenX accessionIdentifier = %},
    <http://fhir.org/Specimen#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Specimen#text> @<Narrative> %{GenX text = %},
    <http://fhir.org/Specimen#receivedTime> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX receivedTime/@value %},
    <http://fhir.org/Specimen#subject> @<Reference> %{GenX subject = %},
    <http://fhir.org/Specimen#collection> @<Specimen.collection> %{GenX collection = %},
    <http://fhir.org/Specimen#language> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX language/@value %},
    <http://fhir.org/Specimen#contained> @<Resource> %{GenX contained = %},
    <http://fhir.org/Specimen#meta> @<Meta> %{GenX meta = %},
    <http://fhir.org/Specimen#treatment> @<Specimen.treatment> %{GenX treatment = %},
    <http://fhir.org/Specimen#identifier> @<Identifier> %{GenX identifier = %},
    <http://fhir.org/Specimen#type> @<CodeableConcept> %{GenX type = %},
    <http://fhir.org/Specimen#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Specimen#implicitRules> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX implicitRules/@value %}
}

<Narrative> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Narrative>)?,
    <http://fhir.org/Narrative#status> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX status/@value %},
    <http://fhir.org/Narrative#div> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX div/@value %},
    <http://fhir.org/Narrative#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Narrative#extension> @<Extension> %{GenX extension = %}
}


<Quantity> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Quantity>)?,
    <http://fhir.org/Quantity#code> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX code/@value %},
    <http://fhir.org/Quantity#comparator> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX comparator/@value %},
    <http://fhir.org/Quantity#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Quantity#system> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX system/@value %},
    <http://fhir.org/Quantity#value> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX value/@value %},
    <http://fhir.org/Quantity#units> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX units/@value %},
    <http://fhir.org/Quantity#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %}
}


<Range> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Range>)?,
    <http://fhir.org/Range#high> @<Quantity> %{GenX high = %},
    <http://fhir.org/Range#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Range#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Range#low> @<Quantity> %{GenX low = %}
}

<Condition> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Condition>)?,
    <http://fhir.org/Condition#dateAsserted> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX dateAsserted/@value %},
    <http://fhir.org/Condition#code> @<CodeableConcept> %{GenX code = %},
    <http://fhir.org/Condition#abatementRange> @<Range> %{GenX abatementRange = %},
    <http://fhir.org/Condition#onsetString> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX onsetString/@value %},
    <http://fhir.org/Condition#text> @<Narrative> %{GenX text = %},
    <http://fhir.org/Condition#abatementString> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX abatementString/@value %},
    <http://fhir.org/Condition#evidence> @<Condition.evidence> %{GenX evidence = %},
    <http://fhir.org/Condition#onsetPeriod> @<Period> %{GenX onsetPeriod = %},
    <http://fhir.org/Condition#meta> @<Meta> %{GenX meta = %},
    <http://fhir.org/Condition#onsetRange> @<Range> %{GenX onsetRange = %},
    <http://fhir.org/Condition#abatementPeriod> @<Period> %{GenX abatementPeriod = %},
    <http://fhir.org/Condition#onsetAge> @<Age> %{GenX onsetAge = %},
    <http://fhir.org/Condition#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Condition#category> @<CodeableConcept> %{GenX category = %},
    <http://fhir.org/Condition#abatementDate> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX abatementDate/@value %},
    <http://fhir.org/Condition#modifierExtension> @<Extension> %{GenX modifierExtension = %},
    <http://fhir.org/Condition#severity> @<CodeableConcept> %{GenX severity = %},
    <http://fhir.org/Condition#onsetDatetime> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX onsetDatetime/@value %},
    <http://fhir.org/Condition#contained> @<Resource> %{GenX contained = %},
    <http://fhir.org/Condition#location> @<Condition.location> %{GenX location = %},
    <http://fhir.org/Condition#stage> @<Condition.stage> %{GenX stage = %},
    <http://fhir.org/Condition#occurredFollowing> @<Condition.occurredFollowing> %{GenX occurredFollowing = %},
    <http://fhir.org/Condition#patient> @<Reference> %{GenX patient = %},
    <http://fhir.org/Condition#clinicalStatus> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX clinicalStatus/@value %},
    <http://fhir.org/Condition#abatementBoolean> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX abatementBoolean/@value %},
    <http://fhir.org/Condition#asserter> @<Reference> %{GenX asserter = %},
    <http://fhir.org/Condition#encounter> @<Reference> %{GenX encounter = %},
    <http://fhir.org/Condition#implicitRules> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX implicitRules/@value %},
    <http://fhir.org/Condition#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Condition#language> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX language/@value %},
    <http://fhir.org/Condition#notes> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX notes/@value %},
    <http://fhir.org/Condition#abatementAge> @<Age> %{GenX abatementAge = %},
    <http://fhir.org/Condition#dueTo> @<Condition.dueTo> %{GenX dueTo = %},
    <http://fhir.org/Condition#identifier> @<Identifier> %{GenX identifier = %}
}
```