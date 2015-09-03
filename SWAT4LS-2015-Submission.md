#Modeling HL7 FHIR Profiles Using RDF Shapes Expression Language

## FHIR core models

https://github.com/caCDE-QA/ShEX/tree/master/fhir-shapes-separated

## FHIR profile in genomics

http://jamia.oxfordjournals.org/content/early/2015/07/21/jamia.ocv045.long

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
    <http://fhir.org/profile#Source> @<Source>? %{GenX source = %},
    <http://fhir.org/profile#Chromosome> <http://www.w3.org/2001/XMLSchema#string> %{GenX chromosome/@value %},
    <http://fhir.org/profile#StartPosition> <http://www.w3.org/2001/XMLSchema#integer> %{GenX startPosition/@value %},
    <http://fhir.org/profile#EndPosition> <http://www.w3.org/2001/XMLSchema#integer> %{GenX endPosition/@value %},  
    <http://fhir.org/profile#Species> @<CodeableConcept> %{GenX species = %},
    <http://fhir.org/profile#PatientID> @<Patient> %{GenX patietId = %},
  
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
    <http://fhir.org/profile#Sample> @<Code>? %{GenX sample = %},
    <http://fhir.org/profile#Lab> @<SequencingLab>? %{GenX lab = %}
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