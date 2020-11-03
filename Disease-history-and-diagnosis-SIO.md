### Semantic model figure

<p align="center">
    <a href="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/sio-model/5_Disease_history_and_diagnosis.png" target="_blank">
        <img src="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/sio-model/5_Disease_history_and_diagnosis.png">
    </a>
</p>

***

### ShEx

Person's diagnosis

``` ShEx
PREFIX : <http://purl.org/ejp-rd/cde/v020/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>


:personShape IRI {
  a [obo:NCBITaxon_9606];
  sio:SIO_000228 @:personRoleShape
}

:personRoleShape IRI {
  a [obo:OBI_0000093];
  sio:SIO_000356 @:medicalDiagnosisProcessShape
}

:medicalDiagnosisProcessShape IRI {
  a [sio:SIO_001001];
  dct:date  xsd:dateTime;
  sio:SIO_000229 @:SQDiagnosisShape
}

:SQDiagnosisShape IRI {
  a [sio:SIO_000340];
  a IRI /^http:\/\/www.orpha.net\/ORDO\/Orphanet_/
}
```

***

### Example turtle

An example rdf of person's diagnosis

```ttl
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix dbsnp: <http://identifiers.org/dbsnp:> .
@prefix hgnc: <https://identifiers.org/hgnc:> .
@prefix bioass: <http://www.bioassayontology.org/bao#> .
@prefix rdcmeta: <http://rdf.biosemantics.org/ontologies/rd-connect/> .
@prefix ex: <http://example.org/> .

ex:birthdayquality
    sio:has-measurement-value <http://example.org/birthdayquality#MV1> ;
    a obo:NCIT_C68615 ;
    rdfs:label "Birth Date" .

<http://example.org/birthdayquality#MV1>
    sio:has-value "2015-10-18T13:00:00"^^<http://www.w3.org/2001/XMLSchema#dateTime> ;
    a sio:measurement-value ;
    rdfs:label "2010-10-10" .

ex:patientID
    sio:denotes ex:patientrole ;
    sio:has-value "123456"^^<http://www.w3.org/2001/XMLSchema#int> ;
    a rdcmeta:Pseudonym, sio:identifier ;
    rdfs:label "123456" .

ex:patientX
    obo:RO_0002162 ex:patienttaxon ;
    sio:has-quality ex:birthdayquality, ex:symptomquality ;
    sio:has-role ex:patientrole ;
    a sio:patient .

ex:patientrole
    a sio:patient-role, sio:role ;
    rdfs:label "Patient role" .

ex:patienttaxon
    a obo:NCBITaxon_9606 ;
    rdfs:label "some taxon" .

ex:symptomquality
    sio:has-measurement-value <http://example.org/symptomquality#MV2> ;
    a obo:NCIT_C124353 ;
    rdfs:label "Symptom Onset" .

<http://example.org/symptomquality#MV2>
    sio:has-value "2015-10-18T13:00:00"^^<http://www.w3.org/2001/XMLSchema#dateTime> ;
    a sio:measurement-value .

obo:NCBITaxon_9606
    rdfs:label "Homo sapiens" .

obo:NCIT_C124353
    rdfs:label "Symptom Onset" .

obo:NCIT_C68615
    rdfs:label "Birth Date" .

rdcmeta:Pseudonym
    rdfs:label "Pseudonym" .

sio:identifier
    rdfs:label "identifier" .

sio:measurement-value
    rdfs:label "2010-10-10", "This will depend on what symptom has been measured..." .

sio:patient
    rdfs:label "Patient" .

sio:patient-role
    rdfs:label "Patient role" .

sio:role
    rdfs:label "Role" .


```