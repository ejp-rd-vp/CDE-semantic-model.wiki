### Notes
- 'Patient’s status' (Patient alive or dead). These can be 'Alive', 'Dead', 'Lost in follow-up', or 'Opted-out'. If patients opt-out, their data can no longer be collected. It is unclear whether the data already been collected (before patient opted-out) can be left in or needs to be removed. 'Opted-out' should also be somehow linked to 7.1. (Agreement to be contacted for research purposes) and 7.2. (Consent to the reuse of data) under 'Module: Consent', but it is unclear how this link should look like.

### Semantic model figure

<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/3_Patient_status.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/3_Patient_status.png">
    </a>
</p>

***

### ShEx

``` ShEx
PREFIX : <http://purl.org/ejp-rd/cde/v010/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX snomedct: <http://purl.bioontology.org/ontology/SNOMEDCT/>
PREFIX hl7: <http://purl.bioontology.org/ontology/HL7/>


:personShape IRI {
  a [obo:NCBITaxon_9606];
  sio:SIO_000008 @:statusShape
}

:statusShape IRI {
  a [obo:NCIT_C25688];
  (sio:SIO_000300 [obo:PATO_0001421  snomedct:399307001 hl7:C4291647] |
  sio:SIO_000300 [obo:PATO_0001422];
  sio:SIO_000008 @:deathDateShape
  )
}

:deathDateShape IRI {
  a [obo:NCIT_C70810];
  sio:SIO_000300 xsd:dateTime
}
```

***

### Example turtle

An example rdf of `alive` status status of a person

```ttl
@prefix : <http://purl.org/ejp-rd/cde/v010/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .

:person1
  a obo:NCBITaxon_9606;
  sio:SIO_000008 :status1 .

:status1
  a obo:NCIT_C25688;
  sio:SIO_000300 obo:PATO_0001421 .
```

An example rdf of `dead` status status of a person

```ttl
@prefix : <http://purl.org/ejp-rd/cde/v010/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .


:person1
  a obo:NCBITaxon_9606;
  sio:SIO_000008 :status1 .

:status1
  a obo:NCIT_C25688;
  sio:SIO_000300 obo:PATO_0001422;
  sio:SIO_000008 :deathDate1 .

:deathDate1
  a obo:NCIT_C70810;
  sio:SIO_000300 "1990-01-01T01:12:50"^^xsd:dateTime .
```
