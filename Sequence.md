### Validated Schema

```xml
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX profile: <http://fhir.org/profile#>
PREFIX uri: <http://fhir.org/uri#>
PREFIX reference: <http://fhir.org/Reference#>
PREFIX period: <http://fhir.org/Period#>
PREFIX organization: <http://fhir.org/Organization#>
PREFIX extension: <http://fhir.org/Extension#>
PREFIX narrative: <http://fhir.org/Narrative#>
PREFIX codeableConcept: <http://fhir.org/CodeableConcept#>
PREFIX contactPoint: <http://fhir.org/ContactPoint#>
PREFIX coding: <http://fhir.org/Coding#>
PREFIX identifier: <http://fhir.org/Identifier#>
PREFIX meta: <http://fhir.org/Meta#>
PREFIX address: <http://fhir.org/Address#>
PREFIX resource: <http://fhir.org/Resource#>
PREFIX source: <http://fhir.org/Source#>
PREFIX code: <http://fhir.org/code#>
PREFIX patient: <http://fhir.org/Patient#>
PREFIX humanName: <http://fhir.org/HumanName#>
PREFIX attachment: <http://fhir.org/Attachment#>
PREFIX quantity: <http://fhir.org/Quantity#>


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
#    <http://fhir.org/Organization#contact> @<Organization.contact> %{GenX contact = %},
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
#    <http://fhir.org/Extension#value> @<Extension.value> %{GenX value = %},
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



<Source> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/profile#Source>)?,
    <http://fhir.org/profile#Sample> @<code>? %{GenX sample = %},
    <http://fhir.org/profile#Lab> @<SequencingLab>? %{GenX lab = %}
}

<code> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#code>)?,
    <http://fhir.org/code#extension> @<Extension> %{GenX extension = %}
}



<Patient> {
    <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> (<http://fhir.org/#Patient>)?,
    <http://fhir.org/Patient#maritalStatus> @<CodeableConcept> %{GenX maritalStatus = %},
    <http://fhir.org/Patient#telecom> @<ContactPoint> %{GenX telecom = %},
#    <http://fhir.org/Patient#communication> @<Patient.communication> %{GenX communication = %},
    <http://fhir.org/Patient#birthDate> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX birthDate/@value %},
    <http://fhir.org/Patient#meta> @<Meta> %{GenX meta = %},
    <http://fhir.org/Patient#id> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX id/@value %},
    <http://fhir.org/Patient#managingOrganization> @<Reference> %{GenX managingOrganization = %},
    <http://fhir.org/Patient#modifierExtension> @<Extension> %{GenX modifierExtension = %},
    <http://fhir.org/Patient#multipleBirthInteger> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX multipleBirthInteger/@value %},
    <http://fhir.org/Patient#name> @<HumanName> %{GenX name = %},
    <http://fhir.org/Patient#contained> @<Resource> %{GenX contained = %},
#    <http://fhir.org/Patient#animal> @<Patient.animal> %{GenX animal = %},
    <http://fhir.org/Patient#photo> @<Attachment> %{GenX photo = %},
    <http://fhir.org/Patient#deceasedDatetime> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX deceasedDatetime/@value %},
    <http://fhir.org/Patient#multipleBirthBoolean> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX multipleBirthBoolean/@value %},
#    <http://fhir.org/Patient#link> @<Patient.link> %{GenX link = %},
    <http://fhir.org/Patient#address> @<Address> %{GenX address = %},
    <http://fhir.org/Patient#active> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX active/@value %},
    <http://fhir.org/Patient#implicitRules> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX implicitRules/@value %},
    <http://fhir.org/Patient#careProvider> @<Reference> %{GenX careProvider = %},
    <http://fhir.org/Patient#language> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX language/@value %},
    <http://fhir.org/Patient#extension> @<Extension> %{GenX extension = %},
    <http://fhir.org/Patient#gender> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX gender/@value %},
    <http://fhir.org/Patient#deceasedBoolean> <http://www.w3.org/2013/ShEx/ns#Literal> %{GenX deceasedBoolean/@value %},
#    <http://fhir.org/Patient#contact> @<Patient.contact> %{GenX contact = %},
    <http://fhir.org/Patient#text> @<Narrative> %{GenX text = %},
    <http://fhir.org/Patient#identifier> @<Identifier> %{GenX identifier = %}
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


```

### View as Resource Shape

```xml
PREFIX address:<http://fhir.org/Address#>
PREFIX attachment:<http://fhir.org/Attachment#>
PREFIX code:<http://fhir.org/code#>
PREFIX codeableConcept:<http://fhir.org/CodeableConcept#>
PREFIX coding:<http://fhir.org/Coding#>
PREFIX contactPoint:<http://fhir.org/ContactPoint#>
PREFIX extension:<http://fhir.org/Extension#>
PREFIX humanName:<http://fhir.org/HumanName#>
PREFIX identifier:<http://fhir.org/Identifier#>
PREFIX meta:<http://fhir.org/Meta#>
PREFIX narrative:<http://fhir.org/Narrative#>
PREFIX organization:<http://fhir.org/Organization#>
PREFIX patient:<http://fhir.org/Patient#>
PREFIX period:<http://fhir.org/Period#>
PREFIX profile:<http://fhir.org/profile#>
PREFIX quantity:<http://fhir.org/Quantity#>
PREFIX rdf:<http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX reference:<http://fhir.org/Reference#>
PREFIX resource:<http://fhir.org/Resource#>
PREFIX rs:<http://open-services.net/ns/core#>
PREFIX se:<http://www.w3.org/2013/ShEx/Definition#>
PREFIX shex:<http://www.w3.org/2013/ShEx/ns#>
PREFIX source:<http://fhir.org/Source#>
PREFIX uri:<http://fhir.org/uri#>
<Sequence> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/profile#Sequence> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "GenomeBuild" ;
        rs:propertyDefinition profile:GenomeBuild ;
        rs:valueType <http://www.w3.org/2001/XMLSchema#string> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX genomeBuild/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "Type" ;
        rs:propertyDefinition profile:Type ;
        rs:valueType <http://www.w3.org/2001/XMLSchema#string> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX type/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "Quantity" ;
        rs:propertyDefinition profile:Quantity ;
        rs:valueShape <Quantity> ;
        rs:occurs rs:Zero-or-one ;
        se:extension [
            se:label "" ;
            se:action """GenX quantity = """
        ] ;
    ] ;
    rs:property [
        rs:name "ReferenceSeq" ;
        rs:propertyDefinition profile:ReferenceSeq ;
        rs:valueType <http://www.w3.org/2001/XMLSchema#string> ;
        rs:occurs rs:Zero-or-one ;
        se:extension [
            se:label "" ;
            se:action """GenX referenceSeq/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "ObservedSeq" ;
        rs:propertyDefinition profile:ObservedSeq ;
        rs:valueType <http://www.w3.org/2001/XMLSchema#string> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX observedSeq/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "CIGAR" ;
        rs:propertyDefinition profile:CIGAR ;
        rs:valueType <http://www.w3.org/2001/XMLSchema#string> ;
        rs:occurs rs:Zero-or-one ;
        se:extension [
            se:label "" ;
            se:action """GenX CIGAR/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "Source" ;
        rs:propertyDefinition profile:Source ;
        rs:valueShape <Source> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX source = """
        ] ;
    ] ;
    rs:property [
        rs:name "Chromosome" ;
        rs:propertyDefinition profile:Chromosome ;
        rs:valueType <http://www.w3.org/2001/XMLSchema#string> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX chromosome/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "StartPosition" ;
        rs:propertyDefinition profile:StartPosition ;
        rs:valueType <http://www.w3.org/2001/XMLSchema#integer> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX startPosition/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "EndPosition" ;
        rs:propertyDefinition profile:EndPosition ;
        rs:valueType <http://www.w3.org/2001/XMLSchema#integer> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX endPosition/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "Species" ;
        rs:propertyDefinition profile:Species ;
        rs:valueShape <CodeableConcept> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX species = """
        ] ;
    ] ;
    rs:property [
        rs:name "PatientID" ;
        rs:propertyDefinition profile:PatientID ;
        rs:valueShape <Patient> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX patientId = """
        ] ;
    ] ;
 .
<SequencingLab> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/profile#SequencingLab> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "GeneticsLaboratory" ;
        rs:propertyDefinition profile:GeneticsLaboratory ;
        rs:valueShape <Organization> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX organization = """
        ] ;
    ] ;
    rs:property [
        rs:name "Repository" ;
        rs:propertyDefinition profile:Repository ;
        rs:valueShape <uri> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX uri = """
        ] ;
    ] ;
    rs:property [
        rs:name "DatasetId" ;
        rs:propertyDefinition profile:DatasetId ;
        rs:valueType <http://www.w3.org/2001/XMLSchema#string> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX datasetId/@value """
        ] ;
    ] ;
 .
<uri> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/#uri> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "extension" ;
        rs:propertyDefinition uri:extension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX extension = """
        ] ;
    ] ;
 .
<Reference> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/#Reference> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "reference" ;
        rs:propertyDefinition reference:reference ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX reference/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "display" ;
        rs:propertyDefinition reference:display ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX display/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "extension" ;
        rs:propertyDefinition reference:extension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX extension = """
        ] ;
    ] ;
    rs:property [
        rs:name "id" ;
        rs:propertyDefinition reference:id ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX id/@value """
        ] ;
    ] ;
 .
<Period> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/#Period> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "start" ;
        rs:propertyDefinition period:start ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX start/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "end" ;
        rs:propertyDefinition period:end ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX end/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "id" ;
        rs:propertyDefinition period:id ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX id/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "extension" ;
        rs:propertyDefinition period:extension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX extension = """
        ] ;
    ] ;
 .
<Organization> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/#Organization> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "modifierExtension" ;
        rs:propertyDefinition organization:modifierExtension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX modifierExtension = """
        ] ;
    ] ;
    rs:property [
        rs:name "language" ;
        rs:propertyDefinition organization:language ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX language/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "extension" ;
        rs:propertyDefinition organization:extension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX extension = """
        ] ;
    ] ;
    rs:property [
        rs:name "telecom" ;
        rs:propertyDefinition organization:telecom ;
        rs:valueShape <ContactPoint> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX telecom = """
        ] ;
    ] ;
    rs:property [
        rs:name "text" ;
        rs:propertyDefinition organization:text ;
        rs:valueShape <Narrative> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX text = """
        ] ;
    ] ;
    rs:property [
        rs:name "name" ;
        rs:propertyDefinition organization:name ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX name/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "contained" ;
        rs:propertyDefinition organization:contained ;
        rs:valueShape <Resource> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX contained = """
        ] ;
    ] ;
    rs:property [
        rs:name "meta" ;
        rs:propertyDefinition organization:meta ;
        rs:valueShape <Meta> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX meta = """
        ] ;
    ] ;
    rs:property [
        rs:name "address" ;
        rs:propertyDefinition organization:address ;
        rs:valueShape <Address> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX address = """
        ] ;
    ] ;
    rs:property [
        rs:name "active" ;
        rs:propertyDefinition organization:active ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX active/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "identifier" ;
        rs:propertyDefinition organization:identifier ;
        rs:valueShape <Identifier> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX identifier = """
        ] ;
    ] ;
    rs:property [
        rs:name "type" ;
        rs:propertyDefinition organization:type ;
        rs:valueShape <CodeableConcept> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX type = """
        ] ;
    ] ;
    rs:property [
        rs:name "id" ;
        rs:propertyDefinition organization:id ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX id/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "partOf" ;
        rs:propertyDefinition organization:partOf ;
        rs:valueShape <Reference> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX partOf = """
        ] ;
    ] ;
    rs:property [
        rs:name "implicitRules" ;
        rs:propertyDefinition organization:implicitRules ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX implicitRules/@value """
        ] ;
    ] ;
 .
<Extension> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/#Extension> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "url" ;
        rs:propertyDefinition extension:url ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX url/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "id" ;
        rs:propertyDefinition extension:id ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX id/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "extension" ;
        rs:propertyDefinition extension:extension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX extension = """
        ] ;
    ] ;
 .
<Narrative> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/#Narrative> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "status" ;
        rs:propertyDefinition narrative:status ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX status/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "div" ;
        rs:propertyDefinition narrative:div ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX div/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "id" ;
        rs:propertyDefinition narrative:id ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX id/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "extension" ;
        rs:propertyDefinition narrative:extension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX extension = """
        ] ;
    ] ;
 .
<CodeableConcept> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/#CodeableConcept> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "text" ;
        rs:propertyDefinition codeableConcept:text ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX text/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "coding" ;
        rs:propertyDefinition codeableConcept:coding ;
        rs:valueShape <Coding> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX coding = """
        ] ;
    ] ;
    rs:property [
        rs:name "id" ;
        rs:propertyDefinition codeableConcept:id ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX id/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "extension" ;
        rs:propertyDefinition codeableConcept:extension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX extension = """
        ] ;
    ] ;
 .
<ContactPoint> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/#ContactPoint> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "use" ;
        rs:propertyDefinition contactPoint:use ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX use/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "extension" ;
        rs:propertyDefinition contactPoint:extension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX extension = """
        ] ;
    ] ;
    rs:property [
        rs:name "system" ;
        rs:propertyDefinition contactPoint:system ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX system/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "value" ;
        rs:propertyDefinition contactPoint:value ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX value/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "period" ;
        rs:propertyDefinition contactPoint:period ;
        rs:valueShape <Period> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX period = """
        ] ;
    ] ;
    rs:property [
        rs:name "id" ;
        rs:propertyDefinition contactPoint:id ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX id/@value """
        ] ;
    ] ;
 .
<Coding> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/#Coding> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "code" ;
        rs:propertyDefinition coding:code ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX code/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "extension" ;
        rs:propertyDefinition coding:extension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX extension = """
        ] ;
    ] ;
    rs:property [
        rs:name "system" ;
        rs:propertyDefinition coding:system ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX system/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "primary" ;
        rs:propertyDefinition coding:primary ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX primary/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "version" ;
        rs:propertyDefinition coding:version ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX version/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "id" ;
        rs:propertyDefinition coding:id ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX id/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "display" ;
        rs:propertyDefinition coding:display ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX display/@value """
        ] ;
    ] ;
 .
<Identifier> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/#Identifier> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "use" ;
        rs:propertyDefinition identifier:use ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX use/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "assigner" ;
        rs:propertyDefinition identifier:assigner ;
        rs:valueShape <Reference> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX assigner = """
        ] ;
    ] ;
    rs:property [
        rs:name "extension" ;
        rs:propertyDefinition identifier:extension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX extension = """
        ] ;
    ] ;
    rs:property [
        rs:name "system" ;
        rs:propertyDefinition identifier:system ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX system/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "value" ;
        rs:propertyDefinition identifier:value ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX value/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "period" ;
        rs:propertyDefinition identifier:period ;
        rs:valueShape <Period> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX period = """
        ] ;
    ] ;
    rs:property [
        rs:name "type" ;
        rs:propertyDefinition identifier:type ;
        rs:valueShape <CodeableConcept> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX type = """
        ] ;
    ] ;
    rs:property [
        rs:name "id" ;
        rs:propertyDefinition identifier:id ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX id/@value """
        ] ;
    ] ;
 .
<Meta> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/#Meta> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "profile" ;
        rs:propertyDefinition meta:profile ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX profile/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "extension" ;
        rs:propertyDefinition meta:extension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX extension = """
        ] ;
    ] ;
    rs:property [
        rs:name "lastUpdated" ;
        rs:propertyDefinition meta:lastUpdated ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX lastUpdated/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "versionId" ;
        rs:propertyDefinition meta:versionId ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX versionId/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "tag" ;
        rs:propertyDefinition meta:tag ;
        rs:valueShape <Coding> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX tag = """
        ] ;
    ] ;
    rs:property [
        rs:name "security" ;
        rs:propertyDefinition meta:security ;
        rs:valueShape <Coding> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX security = """
        ] ;
    ] ;
    rs:property [
        rs:name "id" ;
        rs:propertyDefinition meta:id ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX id/@value """
        ] ;
    ] ;
 .
<Address> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/#Address> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "city" ;
        rs:propertyDefinition address:city ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX city/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "use" ;
        rs:propertyDefinition address:use ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX use/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "extension" ;
        rs:propertyDefinition address:extension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX extension = """
        ] ;
    ] ;
    rs:property [
        rs:name "country" ;
        rs:propertyDefinition address:country ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX country/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "period" ;
        rs:propertyDefinition address:period ;
        rs:valueShape <Period> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX period = """
        ] ;
    ] ;
    rs:property [
        rs:name "state" ;
        rs:propertyDefinition address:state ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX state/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "text" ;
        rs:propertyDefinition address:text ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX text/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "postalCode" ;
        rs:propertyDefinition address:postalCode ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX postalCode/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "line" ;
        rs:propertyDefinition address:line ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX line/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "id" ;
        rs:propertyDefinition address:id ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX id/@value """
        ] ;
    ] ;
 .
<Resource> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/#Resource> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "meta" ;
        rs:propertyDefinition resource:meta ;
        rs:valueShape <Meta> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX meta = """
        ] ;
    ] ;
    rs:property [
        rs:name "id" ;
        rs:propertyDefinition resource:id ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX id/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "language" ;
        rs:propertyDefinition resource:language ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX language/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "implicitRules" ;
        rs:propertyDefinition resource:implicitRules ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX implicitRules/@value """
        ] ;
    ] ;
 .
<Source> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/profile#Source> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "Sample" ;
        rs:propertyDefinition profile:Sample ;
        rs:valueShape <code> ;
        rs:occurs rs:Zero-or-one ;
        se:extension [
            se:label "" ;
            se:action """GenX sample = """
        ] ;
    ] ;
    rs:property [
        rs:name "Lab" ;
        rs:propertyDefinition profile:Lab ;
        rs:valueShape <SequencingLab> ;
        rs:occurs rs:Zero-or-one ;
        se:extension [
            se:label "" ;
            se:action """GenX lab = """
        ] ;
    ] ;
 .
<code> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/#code> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "extension" ;
        rs:propertyDefinition code:extension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX extension = """
        ] ;
    ] ;
 .
<Patient> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/#Patient> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "maritalStatus" ;
        rs:propertyDefinition patient:maritalStatus ;
        rs:valueShape <CodeableConcept> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX maritalStatus = """
        ] ;
    ] ;
    rs:property [
        rs:name "telecom" ;
        rs:propertyDefinition patient:telecom ;
        rs:valueShape <ContactPoint> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX telecom = """
        ] ;
    ] ;
    rs:property [
        rs:name "birthDate" ;
        rs:propertyDefinition patient:birthDate ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX birthDate/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "meta" ;
        rs:propertyDefinition patient:meta ;
        rs:valueShape <Meta> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX meta = """
        ] ;
    ] ;
    rs:property [
        rs:name "id" ;
        rs:propertyDefinition patient:id ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX id/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "managingOrganization" ;
        rs:propertyDefinition patient:managingOrganization ;
        rs:valueShape <Reference> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX managingOrganization = """
        ] ;
    ] ;
    rs:property [
        rs:name "modifierExtension" ;
        rs:propertyDefinition patient:modifierExtension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX modifierExtension = """
        ] ;
    ] ;
    rs:property [
        rs:name "multipleBirthInteger" ;
        rs:propertyDefinition patient:multipleBirthInteger ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX multipleBirthInteger/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "name" ;
        rs:propertyDefinition patient:name ;
        rs:valueShape <HumanName> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX name = """
        ] ;
    ] ;
    rs:property [
        rs:name "contained" ;
        rs:propertyDefinition patient:contained ;
        rs:valueShape <Resource> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX contained = """
        ] ;
    ] ;
    rs:property [
        rs:name "photo" ;
        rs:propertyDefinition patient:photo ;
        rs:valueShape <Attachment> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX photo = """
        ] ;
    ] ;
    rs:property [
        rs:name "deceasedDatetime" ;
        rs:propertyDefinition patient:deceasedDatetime ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX deceasedDatetime/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "multipleBirthBoolean" ;
        rs:propertyDefinition patient:multipleBirthBoolean ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX multipleBirthBoolean/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "address" ;
        rs:propertyDefinition patient:address ;
        rs:valueShape <Address> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX address = """
        ] ;
    ] ;
    rs:property [
        rs:name "active" ;
        rs:propertyDefinition patient:active ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX active/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "implicitRules" ;
        rs:propertyDefinition patient:implicitRules ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX implicitRules/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "careProvider" ;
        rs:propertyDefinition patient:careProvider ;
        rs:valueShape <Reference> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX careProvider = """
        ] ;
    ] ;
    rs:property [
        rs:name "language" ;
        rs:propertyDefinition patient:language ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX language/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "extension" ;
        rs:propertyDefinition patient:extension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX extension = """
        ] ;
    ] ;
    rs:property [
        rs:name "gender" ;
        rs:propertyDefinition patient:gender ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX gender/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "deceasedBoolean" ;
        rs:propertyDefinition patient:deceasedBoolean ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX deceasedBoolean/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "text" ;
        rs:propertyDefinition patient:text ;
        rs:valueShape <Narrative> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX text = """
        ] ;
    ] ;
    rs:property [
        rs:name "identifier" ;
        rs:propertyDefinition patient:identifier ;
        rs:valueShape <Identifier> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX identifier = """
        ] ;
    ] ;
 .
<HumanName> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/#HumanName> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "given" ;
        rs:propertyDefinition humanName:given ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX given/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "extension" ;
        rs:propertyDefinition humanName:extension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX extension = """
        ] ;
    ] ;
    rs:property [
        rs:name "family" ;
        rs:propertyDefinition humanName:family ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX family/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "text" ;
        rs:propertyDefinition humanName:text ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX text/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "use" ;
        rs:propertyDefinition humanName:use ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX use/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "period" ;
        rs:propertyDefinition humanName:period ;
        rs:valueShape <Period> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX period = """
        ] ;
    ] ;
    rs:property [
        rs:name "prefix" ;
        rs:propertyDefinition humanName:prefix ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX prefix/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "id" ;
        rs:propertyDefinition humanName:id ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX id/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "suffix" ;
        rs:propertyDefinition humanName:suffix ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX suffix/@value """
        ] ;
    ] ;
 .
<Attachment> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/#Attachment> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "contentType" ;
        rs:propertyDefinition attachment:contentType ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX contentType/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "language" ;
        rs:propertyDefinition attachment:language ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX language/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "extension" ;
        rs:propertyDefinition attachment:extension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX extension = """
        ] ;
    ] ;
    rs:property [
        rs:name "title" ;
        rs:propertyDefinition attachment:title ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX title/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "url" ;
        rs:propertyDefinition attachment:url ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX url/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "creation" ;
        rs:propertyDefinition attachment:creation ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX creation/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "hash" ;
        rs:propertyDefinition attachment:hash ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX hash/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "data" ;
        rs:propertyDefinition attachment:data ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX data/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "id" ;
        rs:propertyDefinition attachment:id ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX id/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "size" ;
        rs:propertyDefinition attachment:size ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX size/@value """
        ] ;
    ] ;
 .
<Quantity> a rs:ResourceShape ;
    rs:property [
        rs:name "a" ;
        rs:propertyDefinition a ;
        rs:allowedValue <http://fhir.org/#Quantity> ;
        rs:occurs rs:Zero-or-one ;
    ] ;
    rs:property [
        rs:name "code" ;
        rs:propertyDefinition quantity:code ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX code/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "comparator" ;
        rs:propertyDefinition quantity:comparator ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX comparator/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "extension" ;
        rs:propertyDefinition quantity:extension ;
        rs:valueShape <Extension> ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX extension = """
        ] ;
    ] ;
    rs:property [
        rs:name "system" ;
        rs:propertyDefinition quantity:system ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX system/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "value" ;
        rs:propertyDefinition quantity:value ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX value/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "units" ;
        rs:propertyDefinition quantity:units ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX units/@value """
        ] ;
    ] ;
    rs:property [
        rs:name "id" ;
        rs:propertyDefinition quantity:id ;
        rs:valueType shex:Literal ;
        rs:occurs rs:Exactly-one ;
        se:extension [
            se:label "" ;
            se:action """GenX id/@value """
        ] ;
    ] ;
 .


```