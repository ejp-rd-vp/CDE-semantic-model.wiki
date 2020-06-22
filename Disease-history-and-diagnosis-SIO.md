### Semantic model figure

<p align="center">
    <a href="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/5_Disease_history_and_diagnosis_SIO.png" target="_blank">
        <img src="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/5_Disease_history_and_diagnosis_SIO.png">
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
@prefix : <http://purl.org/ejp-rd/cde/v020/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .


:person1 a obo:NCBITaxon_9606;
  sio:SIO_000228 :role3 .

:role3 a obo:OBI_0000093;
  sio:SIO_000356 :medicalDiagnosisProcess .

:medicalDiagnosisProcess a sio:SIO_001001;
  dct:date "2020-01-31T12:00:00"^^xsd:dateTime;
  sio:SIO_000229 :SQDiagnosis .

:SQDiagnosis a sio:SIO_000340, <http://www.orpha.net/ORDO/Orphanet_586> .

```